# DuckDB LATERAL Table Functions Deep Dive

This guide covers the implementation of LATERAL-compatible table functions in DuckDB extensions - functions that receive dynamic input from query rows and produce output for each input row.

## What are LATERAL Functions?

In SQL, a LATERAL join allows a table function to reference columns from preceding tables in the FROM clause:

```sql
-- Standard function: path is a constant
SELECT * FROM my_function('/fixed/path');

-- LATERAL function: path comes from query results
SELECT r.name, f.*
FROM repositories r
CROSS JOIN LATERAL my_function_each(r.path) f;
```

LATERAL functions enable powerful patterns:
- Processing multiple inputs in a single query
- Dynamic parameterization from other tables
- Efficient batching of operations

## Architecture Overview

### Regular vs LATERAL Function Flow

**Regular Table Function:**
```
Bind (once) → Init (once) → Execute (repeated) → Done
    ↓
Parameters known at planning time
```

**LATERAL Table Function:**
```
Bind (once) → Init (once) → Execute receives input chunk → Process each row → Output results
    ↓                              ↓
Schema only, no validation    Parameters come from DataChunk at runtime
```

### Key Differences

| Aspect | Regular Function | LATERAL Function |
|--------|-----------------|------------------|
| Parameter source | Bind-time constants | Runtime DataChunk |
| Validation | At bind time | At execution time |
| Execution function | `function` | `in_out_function` |
| Signature | `void Func(ClientContext&, TableFunctionInput&, DataChunk& output)` | `OperatorResultType Func(ExecutionContext&, TableFunctionInput&, DataChunk& input, DataChunk& output)` |

## Implementation Pattern

### 1. Bind Data Structure

For LATERAL functions, bind data stores only static configuration - not the dynamic parameter:

```cpp
struct MyFunctionEachData : public TableFunctionData {
    // Static parameters (e.g., options that apply to all inputs)
    string ref;           // Optional ref/version parameter
    bool include_header;  // Configuration options

    // Note: NO path/uri field - that comes from input DataChunk

    MyFunctionEachData(const string &ref, bool include_header = false)
        : ref(ref), include_header(include_header) {}
};
```

### 2. Local State Structure

Local state tracks position across input rows and caches resources:

```cpp
struct MyFunctionEachLocalState : public LocalTableFunctionState {
    // Input row tracking
    idx_t current_input_row = 0;
    bool initialized_row = false;

    // Output row tracking for current input
    idx_t current_output_row = 0;
    vector<OutputRow> current_rows;

    // Resource caching for performance
    string cached_path;
    ResourceHandle *cached_resource = nullptr;

    ~MyFunctionEachLocalState() {
        if (cached_resource) {
            CloseResource(cached_resource);
        }
    }
};
```

### 3. Bind Function

Schema definition only - no validation of the dynamic parameter:

```cpp
unique_ptr<FunctionData> MyFunctionEachBind(
    ClientContext &context,
    TableFunctionBindInput &input,
    vector<LogicalType> &return_types,
    vector<string> &names) {

    // Define output schema (same as regular function)
    return_types = {
        LogicalType::VARCHAR,    // path (echoed back)
        LogicalType::VARCHAR,    // name
        LogicalType::INTEGER     // value
    };
    names = {"path", "name", "value"};

    // Parse optional static parameters
    string ref = "HEAD";
    if (input.inputs.size() > 1) {
        ref = input.inputs[1].GetValue<string>();
    }

    // Return bind data with static config only
    return make_uniq<MyFunctionEachData>(ref);
}
```

### 4. LATERAL Execution Function

The core pattern for processing input rows:

```cpp
OperatorResultType MyFunctionEach(
    ExecutionContext &context,
    TableFunctionInput &data_p,
    DataChunk &input,
    DataChunk &output) {

    auto &bind_data = data_p.bind_data->Cast<MyFunctionEachData>();
    auto &state = data_p.local_state->Cast<MyFunctionEachLocalState>();

    while (true) {
        // === PHASE 1: Initialize for current input row ===
        if (!state.initialized_row) {
            // Check if we've processed all input rows
            if (state.current_input_row >= input.size()) {
                state.current_input_row = 0;
                state.initialized_row = false;
                return OperatorResultType::NEED_MORE_INPUT;
            }

            // Flatten input for reliable access
            input.Flatten();

            // Skip NULL values
            if (FlatVector::IsNull(input.data[0], state.current_input_row)) {
                state.current_input_row++;
                continue;
            }

            // Extract string from input DataChunk
            auto data = FlatVector::GetData<string_t>(input.data[0]);
            string path(data[state.current_input_row].GetData(),
                       data[state.current_input_row].GetSize());

            // Validate the dynamic parameter
            if (path.empty()) {
                throw BinderException("my_function_each: path cannot be empty");
            }

            // === OPTIMIZATION: Cache resources ===
            if (state.cached_path != path) {
                if (state.cached_resource) {
                    CloseResource(state.cached_resource);
                }
                state.cached_resource = OpenResource(path);
                state.cached_path = path;
            }

            // Process this path - generate output rows
            state.current_rows.clear();
            ProcessPath(state.cached_resource, bind_data.ref, state.current_rows);

            state.initialized_row = true;
            state.current_output_row = 0;
        }

        // === PHASE 2: Output rows for current input ===
        idx_t output_count = 0;

        while (output_count < STANDARD_VECTOR_SIZE &&
               state.current_output_row < state.current_rows.size()) {

            auto &row = state.current_rows[state.current_output_row];

            // Echo back the input path
            output.SetValue(0, output_count, Value(state.cached_path));
            output.SetValue(1, output_count, Value(row.name));
            output.SetValue(2, output_count, Value::INTEGER(row.value));

            output_count++;
            state.current_output_row++;
        }

        output.SetCardinality(output_count);

        // === PHASE 3: Advance to next input row if done ===
        if (state.current_output_row >= state.current_rows.size()) {
            state.current_input_row++;
            state.initialized_row = false;
        }

        return OperatorResultType::HAVE_MORE_OUTPUT;
    }
}
```

### 5. Registration

Key: use `in_out_function` instead of the regular function pointer:

```cpp
void RegisterMyFunctionEach(ExtensionLoader &loader) {
    TableFunction func(
        "my_function_each",
        {LogicalType::VARCHAR},  // First arg comes from LATERAL context
        nullptr,                  // No main function
        MyFunctionEachBind,
        nullptr,                  // No global init needed
        MyFunctionEachLocalInit
    );

    // Critical: use in_out_function for LATERAL support
    func.in_out_function = MyFunctionEach;

    // Optional: named parameters still work
    func.named_parameters["ref"] = LogicalType::VARCHAR;

    loader.RegisterFunction(func);
}
```

## Advanced Patterns

### Resource Caching

For LATERAL joins over many rows with repeated values, cache resources:

```cpp
// In local state
string cached_repo_path;
git_repository *cached_repo = nullptr;

// In execution
if (state.cached_repo_path != repo_path) {
    // Different repo - close old, open new
    if (state.cached_repo) {
        git_repository_free(state.cached_repo);
        state.cached_repo = nullptr;
    }

    int error = git_repository_open(&state.cached_repo, repo_path.c_str());
    if (error != 0) {
        throw IOException("Failed to open: %s", repo_path);
    }

    state.cached_repo_path = repo_path;
}

// Use cached_repo for operations
```

### Error Handling for Dynamic Parameters

Since validation happens at runtime, provide clear error context:

```cpp
try {
    auto ctx = ProcessInput(path, bind_data.ref);
    // ...
} catch (const std::exception &e) {
    throw BinderException("my_function_each: %s (input row %llu, path='%s')",
                          e.what(),
                          state.current_input_row,
                          path);
}
```

### Multiple Input Columns

LATERAL functions can receive multiple columns from the input:

```cpp
// Registration with multiple inputs
TableFunction func(
    "my_function_each",
    {LogicalType::VARCHAR, LogicalType::VARCHAR},  // path, ref
    nullptr,
    MyFunctionEachBind,
    nullptr,
    MyFunctionEachLocalInit
);

// Execution - access both columns
auto paths = FlatVector::GetData<string_t>(input.data[0]);
auto refs = FlatVector::GetData<string_t>(input.data[1]);

string path(paths[state.current_input_row].GetData(), ...);
string ref(refs[state.current_input_row].GetData(), ...);
```

### Graceful Handling of Invalid Inputs

For robustness, handle invalid inputs gracefully:

```cpp
// Option 1: Skip invalid inputs (return 0 rows)
if (!IsValidPath(path)) {
    state.current_rows.clear();  // No output for this input
    state.initialized_row = true;
    state.current_output_row = 0;
    // Will immediately advance to next input
}

// Option 2: Return error row
if (!IsValidPath(path)) {
    OutputRow error_row;
    error_row.name = "ERROR";
    error_row.value = -1;
    state.current_rows.push_back(error_row);
}
```

## Testing LATERAL Functions

### Basic LATERAL Test

```sql
# Test single value
query II
SELECT * FROM my_function_each('test/path');
----
test/path	result1	42

# Test with LATERAL join
query III
WITH inputs AS (SELECT * FROM (VALUES ('a'), ('b'), ('c')) t(path))
SELECT i.path, f.name, f.value
FROM inputs i, LATERAL my_function_each(i.path) f;
----
a	result_a	1
b	result_b	2
c	result_c	3
```

### NULL Handling Test

```sql
query I
WITH inputs AS (SELECT * FROM (VALUES ('valid'), (NULL), ('also_valid')) t(path))
SELECT COUNT(*) FROM inputs i, LATERAL my_function_each(i.path) f;
----
2
```

### Error Handling Test

```sql
statement error
SELECT * FROM my_function_each('/nonexistent/path');
----
my_function_each: File not found
```

### Performance Test

```sql
# Test with generate_series for repeated calls
query II
SELECT g.i, COUNT(*)
FROM generate_series(1, 100) g(i),
     LATERAL my_function_each('test/path') f
GROUP BY g.i
ORDER BY g.i
LIMIT 5;
----
1	10
2	10
3	10
4	10
5	10
```

## Common Pitfalls

### 1. Forgetting to Reset State

```cpp
// WRONG: state not reset between input rows
if (state.current_output_row >= state.current_rows.size()) {
    state.current_input_row++;
    // Missing: state.initialized_row = false;
}

// CORRECT: always reset initialized_row
if (state.current_output_row >= state.current_rows.size()) {
    state.current_input_row++;
    state.initialized_row = false;
}
```

### 2. Not Flattening Input

```cpp
// WRONG: input might be in dictionary format
auto data = FlatVector::GetData<string_t>(input.data[0]);

// CORRECT: always flatten first
input.Flatten();
auto data = FlatVector::GetData<string_t>(input.data[0]);
```

### 3. Resource Leaks

```cpp
// WRONG: resource opened but never closed
void *resource = OpenResource(path);
ProcessResource(resource);
// Missing: CloseResource(resource);

// CORRECT: use RAII or explicit cleanup in destructor
~MyFunctionEachLocalState() {
    if (cached_resource) {
        CloseResource(cached_resource);
    }
}
```

### 4. Missing NEED_MORE_INPUT Return

```cpp
// WRONG: infinite loop when input exhausted
if (state.current_input_row >= input.size()) {
    continue;  // Will loop forever
}

// CORRECT: request more input
if (state.current_input_row >= input.size()) {
    state.current_input_row = 0;
    state.initialized_row = false;
    return OperatorResultType::NEED_MORE_INPUT;
}
```

## Summary

LATERAL table functions enable powerful query patterns by accepting dynamic parameters from query results. The key implementation points are:

1. Use `in_out_function` instead of regular function pointer
2. Bind defines schema only - no validation of dynamic parameter
3. Local state tracks position across input rows
4. Execution extracts parameters from input DataChunk
5. Cache resources for performance with repeated inputs
6. Return `NEED_MORE_INPUT` when input rows exhausted
7. Return `HAVE_MORE_OUTPUT` after outputting rows

Following these patterns enables building efficient, robust LATERAL functions that integrate seamlessly with DuckDB's query engine.
