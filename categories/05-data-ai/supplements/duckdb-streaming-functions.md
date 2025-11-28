# DuckDB Streaming Table Functions Guide

This guide covers implementing streaming table functions in DuckDB - functions that process large datasets incrementally without loading everything into memory.

## When to Use Streaming

Use streaming when:
- Processing many files or large result sets
- Memory constraints prevent loading all data at once
- Results can be produced incrementally
- Parallel processing improves throughput

## Architecture Overview

### Streaming vs Materialized

**Materialized (Simple):**
```
Bind → Init → Load ALL data into memory → Output all at once
```

**Streaming:**
```
Bind → Init → [Load chunk → Output chunk → repeat] → Done
```

### Memory Characteristics

| Approach | Memory Usage | Latency to First Row |
|----------|-------------|---------------------|
| Materialized | O(n) - all data | High - wait for all |
| Streaming | O(chunk_size) | Low - first chunk ready |

## Basic Streaming Pattern

### Global State for Streaming

```cpp
struct StreamingGlobalState : public GlobalTableFunctionState {
    // Source tracking
    vector<string> all_files;
    idx_t current_file_index = 0;

    // Current file state
    unique_ptr<FileResult> current_result;
    idx_t current_row_in_file = 0;

    // Termination flag
    bool files_exhausted = false;

    // Optional: parallel processing results
    vector<FileResult> batch_results;
    idx_t current_batch_index = 0;
};
```

### Streaming Execution Function

```cpp
void StreamingFunction(ClientContext &context,
                       TableFunctionInput &data_p,
                       DataChunk &output) {
    auto &state = data_p.global_state->Cast<StreamingGlobalState>();

    // Early exit if done
    if (state.files_exhausted) {
        output.SetCardinality(0);
        return;
    }

    idx_t output_idx = 0;

    while (output_idx < STANDARD_VECTOR_SIZE) {
        // Load next file if needed
        if (!state.current_result ||
            state.current_row_in_file >= state.current_result->rows.size()) {

            // Check if all files processed
            if (state.current_file_index >= state.all_files.size()) {
                state.files_exhausted = true;
                break;
            }

            // Load and parse next file
            const string &file_path = state.all_files[state.current_file_index];
            state.current_result = ParseFile(context, file_path);
            state.current_file_index++;
            state.current_row_in_file = 0;

            // Skip empty files
            if (!state.current_result || state.current_result->rows.empty()) {
                continue;
            }
        }

        // Output current row
        const auto &row = state.current_result->rows[state.current_row_in_file];

        output.SetValue(0, output_idx, Value(row.file_path));
        output.SetValue(1, output_idx, Value(row.name));
        output.SetValue(2, output_idx, Value::INTEGER(row.value));

        output_idx++;
        state.current_row_in_file++;
    }

    output.SetCardinality(output_idx);
}
```

## Parallel Processing Pattern

For CPU-intensive parsing, use DuckDB's task executor:

### Parallel State Structure

```cpp
struct ParallelStreamingState : public GlobalTableFunctionState {
    // File tracking
    vector<string> all_files;
    vector<string> resolved_languages;  // Per-file metadata

    // Parallel processing
    bool parallel_processing_complete = false;
    vector<FileResult> all_results;
    idx_t current_result_index = 0;
    idx_t current_row_index = 0;

    // Termination
    bool files_exhausted = false;
};
```

### Task Implementation

```cpp
#include "duckdb/parallel/task_executor.hpp"

class ParsingTask : public ExecutorTask {
public:
    ParsingTask(TaskExecutor &executor,
                ParsingState &state,
                idx_t file_start,
                idx_t file_end,
                idx_t task_idx)
        : ExecutorTask(executor), state(state),
          file_start(file_start), file_end(file_end),
          task_idx(task_idx) {}

    TaskExecutionResult ExecuteTask(TaskExecutionMode mode) override {
        vector<FileResult> task_results;

        for (idx_t i = file_start; i < file_end; i++) {
            try {
                auto result = ParseFile(state.files[i], state.languages[i]);
                if (result) {
                    task_results.push_back(std::move(*result));
                }
            } catch (const std::exception &e) {
                if (!state.ignore_errors) {
                    throw;
                }
                // Skip failed files when ignore_errors=true
            }
        }

        // Store results (thread-safe)
        state.StoreTaskResults(task_idx, std::move(task_results));
        return TaskExecutionResult::TASK_FINISHED;
    }

private:
    ParsingState &state;
    idx_t file_start;
    idx_t file_end;
    idx_t task_idx;
};
```

### Parallel Execution

```cpp
void ParallelStreamingFunction(ClientContext &context,
                               TableFunctionInput &data_p,
                               DataChunk &output) {
    auto &state = data_p.global_state->Cast<ParallelStreamingState>();

    // One-time parallel processing
    if (!state.parallel_processing_complete) {
        // Calculate task distribution
        const auto num_threads = TaskScheduler::GetScheduler(context).NumberOfThreads();
        const auto files_per_task = (state.all_files.size() + num_threads - 1) / num_threads;
        const auto num_tasks = (state.all_files.size() + files_per_task - 1) / files_per_task;

        // Create shared parsing state
        ParsingState parsing_state(state.all_files, state.resolved_languages,
                                   state.ignore_errors, num_tasks);

        // Schedule tasks
        TaskExecutor executor(context);
        for (idx_t task_idx = 0; task_idx < num_tasks; task_idx++) {
            const auto start = task_idx * files_per_task;
            const auto end = MinValue(start + files_per_task, state.all_files.size());

            auto task = make_uniq<ParsingTask>(executor, parsing_state,
                                                start, end, task_idx);
            executor.ScheduleTask(std::move(task));
        }

        // Wait for all tasks to complete
        executor.WorkOnTasks();

        // Collect results
        parsing_state.CollectResults();
        state.all_results = std::move(parsing_state.results);
        state.parallel_processing_complete = true;
    }

    // Stream results
    idx_t output_idx = 0;

    while (output_idx < STANDARD_VECTOR_SIZE &&
           state.current_result_index < state.all_results.size()) {

        const auto &result = state.all_results[state.current_result_index];

        if (state.current_row_index >= result.rows.size()) {
            state.current_result_index++;
            state.current_row_index = 0;
            continue;
        }

        const auto &row = result.rows[state.current_row_index];
        output.SetValue(0, output_idx, Value(row.file_path));
        output.SetValue(1, output_idx, Value(row.name));
        output.SetValue(2, output_idx, Value::INTEGER(row.value));

        output_idx++;
        state.current_row_index++;
    }

    if (state.current_result_index >= state.all_results.size()) {
        state.files_exhausted = true;
    }

    output.SetCardinality(output_idx);
}
```

## Adaptive Processing

Choose processing mode based on input size:

```cpp
unique_ptr<GlobalTableFunctionState> StreamingInit(
    ClientContext &context,
    TableFunctionInitInput &input) {

    auto &bind_data = input.bind_data->Cast<StreamingBindData>();
    auto state = make_uniq<AdaptiveStreamingState>();

    // Expand file patterns
    auto files = ExpandFilePatterns(context, bind_data.patterns);

    if (files.empty()) {
        state->files_exhausted = true;
        return std::move(state);
    }

    const auto num_threads = TaskScheduler::GetScheduler(context).NumberOfThreads();

    // Adaptive: use parallel for 4+ files, sequential for fewer
    if (files.size() >= 4 && files.size() >= num_threads) {
        state->use_parallel = true;
        state->all_files = std::move(files);
        // Pre-resolve metadata for parallel processing
        state->resolved_languages = ResolveLanguages(state->all_files);
    } else {
        state->use_parallel = false;
        // Setup for sequential streaming
        state->file_list = CreateFileList(context, files);
        state->file_list->InitializeScan(state->scan_state);
    }

    return std::move(state);
}

void AdaptiveStreamingFunction(ClientContext &context,
                               TableFunctionInput &data_p,
                               DataChunk &output) {
    auto &state = data_p.global_state->Cast<AdaptiveStreamingState>();

    if (state.files_exhausted) {
        output.SetCardinality(0);
        return;
    }

    if (state.use_parallel) {
        ParallelStreamingFunction(context, state, output);
    } else {
        SequentialStreamingFunction(context, state, output);
    }
}
```

## Dynamic Schema Based on Configuration

Support different output schemas based on parameters:

```cpp
struct ExtractionConfig {
    enum class SourceLevel { NONE, PATH, LINES, FULL };
    enum class StructureLevel { NONE, MINIMAL, FULL };

    SourceLevel source = SourceLevel::LINES;
    StructureLevel structure = StructureLevel::FULL;
};

vector<LogicalType> GetDynamicSchema(const ExtractionConfig &config) {
    vector<LogicalType> types;

    // Always include core columns
    types.push_back(LogicalType::UBIGINT);  // id
    types.push_back(LogicalType::VARCHAR);  // type

    // Conditional columns
    if (config.source >= ExtractionConfig::SourceLevel::PATH) {
        types.push_back(LogicalType::VARCHAR);  // file_path
    }
    if (config.source >= ExtractionConfig::SourceLevel::LINES) {
        types.push_back(LogicalType::UINTEGER);  // start_line
        types.push_back(LogicalType::UINTEGER);  // end_line
    }
    if (config.structure >= ExtractionConfig::StructureLevel::MINIMAL) {
        types.push_back(LogicalType::BIGINT);   // parent_id
        types.push_back(LogicalType::UINTEGER); // depth
    }

    return types;
}

void PopulateDynamicRow(DataChunk &output, idx_t row_idx,
                        const Row &row, const ExtractionConfig &config) {
    idx_t col_idx = 0;

    // Core columns
    output.SetValue(col_idx++, row_idx, Value::UBIGINT(row.id));
    output.SetValue(col_idx++, row_idx, Value(row.type));

    // Conditional columns
    if (config.source >= ExtractionConfig::SourceLevel::PATH) {
        output.SetValue(col_idx++, row_idx, Value(row.file_path));
    }
    if (config.source >= ExtractionConfig::SourceLevel::LINES) {
        output.SetValue(col_idx++, row_idx, Value::UINTEGER(row.start_line));
        output.SetValue(col_idx++, row_idx, Value::UINTEGER(row.end_line));
    }
    if (config.structure >= ExtractionConfig::StructureLevel::MINIMAL) {
        output.SetValue(col_idx++, row_idx,
                        row.parent_id < 0 ? Value(LogicalType::BIGINT)
                                          : Value::BIGINT(row.parent_id));
        output.SetValue(col_idx++, row_idx, Value::UINTEGER(row.depth));
    }
}
```

## Memory Management

### Clearing Processed Results

```cpp
void StreamingFunction(...) {
    // After fully processing a result, clear it to free memory
    if (state.current_row_in_file >= state.current_result->rows.size()) {
        state.current_result.reset();  // Free memory immediately
        state.current_file_index++;
        state.current_row_in_file = 0;
    }
}
```

### Batch Result Clearing

```cpp
void ParallelStreamingFunction(...) {
    // Clear processed results
    if (state.current_row_index >= result.rows.size()) {
        // Clear to free memory (if not needed for re-reading)
        state.all_results[state.current_result_index].rows.clear();
        state.all_results[state.current_result_index].rows.shrink_to_fit();

        state.current_result_index++;
        state.current_row_index = 0;
    }
}
```

## Error Handling in Streaming

### ignore_errors Pattern

```cpp
struct StreamingBindData : public TableFunctionData {
    vector<string> patterns;
    bool ignore_errors;

    StreamingBindData(vector<string> patterns, bool ignore_errors)
        : patterns(std::move(patterns)), ignore_errors(ignore_errors) {}
};

void StreamingFunction(...) {
    auto &bind_data = data_p.bind_data->Cast<StreamingBindData>();

    try {
        state.current_result = ParseFile(context, file_path);
    } catch (const std::exception &e) {
        if (!bind_data.ignore_errors) {
            throw IOException("Failed to parse '%s': %s", file_path, e.what());
        }
        // Skip failed file, continue to next
        state.current_file_index++;
        continue;
    }
}
```

### Partial Results

```cpp
// Return partial results even if later files fail
if (!bind_data.ignore_errors && state.current_file_index > 0) {
    // We have some results - output them before throwing
    if (output_idx > 0) {
        output.SetCardinality(output_idx);
        state.pending_error = std::current_exception();
        return;  // Will throw on next call
    }
}
```

## Testing Streaming Functions

### Basic Streaming Test

```sql
# Verify streaming produces results incrementally
query I
SELECT COUNT(*) FROM read_files('test/data/*.txt');
----
1000

# Verify with LIMIT (should be fast - not loading all files)
query I
SELECT * FROM read_files('test/data/*.txt') LIMIT 5;
----
(5 rows quickly)
```

### Parallel Processing Test

```sql
# Verify parallel processing works
query I
SELECT COUNT(DISTINCT file_path) FROM read_files('test/data/*.txt');
----
100
```

### Error Handling Test

```sql
# Test ignore_errors
query I
SELECT COUNT(*) FROM read_files(['valid.txt', 'nonexistent.txt'], ignore_errors := true);
----
10

# Test error propagation
statement error
SELECT * FROM read_files('nonexistent.txt');
----
File not found
```

## Performance Considerations

### Chunk Size

```cpp
// Use STANDARD_VECTOR_SIZE for optimal performance
while (output_idx < STANDARD_VECTOR_SIZE) {
    // Process up to 2048 rows per call
}
```

### File List Caching

```cpp
// Don't re-expand patterns on every call
unique_ptr<GlobalTableFunctionState> Init(...) {
    // Expand patterns once in Init, not in Execute
    state->all_files = ExpandPatterns(bind_data.patterns);
}
```

### Resource Pooling

```cpp
// Reuse parsers/handles when processing many similar files
struct StreamingState {
    unique_ptr<Parser> parser;  // Reuse parser instance

    void EnsureParser(const string &language) {
        if (!parser || parser->language != language) {
            parser = CreateParser(language);
        }
    }
};
```

## Summary

Streaming table functions enable efficient processing of large datasets:

1. **Global state** tracks position across files/results
2. **Incremental loading** - process one file/chunk at a time
3. **Parallel processing** - use TaskExecutor for CPU-intensive work
4. **Adaptive mode** - choose sequential vs parallel based on input size
5. **Memory management** - clear processed results to bound memory
6. **Error handling** - support ignore_errors for robustness

Key patterns:
- Output up to STANDARD_VECTOR_SIZE rows per call
- Set cardinality to 0 when done
- Clear results after processing to free memory
- Pre-expand file patterns in Init, not Execute
