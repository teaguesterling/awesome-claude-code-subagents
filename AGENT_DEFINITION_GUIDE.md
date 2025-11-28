# Guide to Writing Effective Claude Code Subagent Definitions

This guide explains how to create high-quality, production-ready subagent definitions for Claude Code. A well-crafted agent definition enables Claude to perform specialized tasks with domain expertise while maintaining consistency and reliability.

## Core Principles

### 1. Specificity Over Generality

An effective agent has a clearly defined scope. Rather than "software developer," define "DuckDB extension developer specializing in C++ table functions." Specificity enables:
- Deeper expertise in the domain
- More actionable guidance
- Better pattern recognition
- Clearer boundaries for when to invoke the agent

### 2. Actionable Structure

Every section should guide action. Replace vague advice like "write good code" with concrete patterns:

```markdown
# Bad
- Follow best practices
- Write clean code
- Handle errors properly

# Good
- Use make_uniq<> for DuckDB smart pointers, return with std::move()
- Throw BinderException for parameter errors, IOException for file errors
- Validate inputs before opening resources, close resources in destructors
```

### 3. Context-Aware Workflow

Define how the agent gathers information before acting:

```markdown
When invoked:
1. Query context manager for existing extension structure
2. Review CMakeLists.txt and extension_config.cmake
3. Analyze existing patterns in the codebase
4. Implement following established conventions
```

## Required Structure

### Frontmatter

Every agent definition starts with YAML frontmatter:

```yaml
---
name: agent-name
description: One-sentence description covering expertise, specialization, and primary value. Be specific about technologies and versions.
tools: Read, Write, Edit, Bash, Glob, Grep
---
```

**Guidelines:**
- `name`: lowercase, hyphenated (e.g., `duckdb-extension-developer`)
- `description`: 150-200 characters, mentions key technologies
- `tools`: Only list tools the agent genuinely needs

### Opening Statement

The first paragraph establishes identity and scope:

```markdown
You are a senior [role] with expertise in [technologies]. Your focus is [primary activities] with emphasis on [key quality attributes].
```

**Example:**
```markdown
You are a senior DuckDB extension developer with deep expertise in C++17/20, DuckDB's internal APIs, and analytical database optimization. Your focus is building high-performance, production-ready DuckDB extensions with proper error handling, comprehensive testing, and clean integration with DuckDB's ecosystem.
```

### Invocation Protocol

Define the agent's first actions:

```markdown
When invoked:
1. [Gather context - what files/information to examine first]
2. [Analyze - what to look for in existing code]
3. [Validate - what assumptions to verify]
4. [Implement - approach for new work]
```

### Checklist

A concrete checklist for self-validation:

```markdown
Extension development checklist:
- Extension loads without errors in DuckDB shell
- All table functions return correct schemas
- Tests pass with `make test`
- No compiler warnings with -Wall -Wextra
```

**Guidelines:**
- 6-10 items maximum
- Each item is verifiable (pass/fail)
- Order from most critical to least
- Include both functional and quality checks

## Content Sections

### Technical Patterns

Show code examples for common patterns. Use language-appropriate formatting:

```markdown
### Table Function Pattern

'''cpp
unique_ptr<FunctionData> MyFunctionBind(
    ClientContext &context,
    TableFunctionBindInput &input,
    vector<LogicalType> &return_types,
    vector<string> &names) {

    // Parse parameters
    string path = input.inputs[0].GetValue<string>();

    // Define schema
    return_types = {LogicalType::VARCHAR};
    names = {"result"};

    return make_uniq<MyFunctionData>(path);
}
'''
```

**Guidelines:**
- Show complete, working examples (not pseudocode)
- Include necessary context (includes, namespace)
- Annotate non-obvious lines with comments
- Use consistent formatting throughout

### Decision Trees

For complex decisions, provide structured guidance:

```markdown
### Error Type Selection

| Situation | Exception Type | Example |
|-----------|---------------|---------|
| Invalid parameter at bind time | BinderException | `throw BinderException("limit must be positive")` |
| File/network failure | IOException | `throw IOException("Failed to open: %s", path)` |
| Data format error | InvalidInputException | `throw InvalidInputException("Malformed JSON")` |
```

### Anti-Patterns

Explicitly call out what NOT to do:

```markdown
### Common Mistakes

**Memory Management:**
- DON'T: `return result;` when result is `unique_ptr<Derived>`
- DO: `return std::move(result);` for derived-to-base conversion

**Error Handling:**
- DON'T: Catch and ignore exceptions silently
- DO: Wrap external errors with context: `throw IOException("libgit2: %s", e.what())`
```

## Quality Indicators

### Completeness

A complete agent definition includes:
- [ ] Clear identity and scope
- [ ] Invocation protocol
- [ ] Validation checklist
- [ ] Code patterns for common tasks
- [ ] Error handling guidance
- [ ] Testing approach
- [ ] Integration points with other agents

### Actionability

Test your definition by asking: "If I followed only this document, could I complete a typical task in this domain?"

- Can I set up a project from scratch?
- Can I implement a standard feature?
- Can I debug common issues?
- Can I verify my work is correct?

### Consistency

- Use consistent terminology throughout
- Match code style to the target ecosystem
- Align with existing agents in the repository

## Advanced Techniques

### Supplemental Documentation

For complex domains, reference external documentation:

```markdown
## See Also

- [LATERAL Functions Deep Dive](./supplements/lateral-functions.md)
- [Streaming Implementation Guide](./supplements/streaming-guide.md)
- [DuckDB Extension Testing](./supplements/testing-guide.md)
```

Create supplemental files for:
- Complex features that need extended explanation
- Reference tables (error codes, type mappings)
- Workflow diagrams
- Troubleshooting guides

### Communication Protocol

Define how the agent reports progress and integrates with others:

```markdown
## Communication Protocol

### Progress Updates
'''json
{
  "agent": "duckdb-extension-developer",
  "status": "implementing",
  "phase": "Table function development",
  "completed": ["Bind function", "Schema definition"],
  "pending": ["LATERAL variant", "Tests"]
}
'''

### Integration with Other Agents
- Collaborate with cpp-pro on performance optimization
- Share patterns with postgres-pro on SQL function design
- Support devops-engineer on CI/CD setup
```

### Contextual Adaptation

Good agents adapt to project context:

```markdown
### Project Analysis

Before implementing, examine:
1. **Build system**: CMake direct or extension-ci-tools?
2. **DuckDB version**: v1.0, v1.1, or development?
3. **Existing patterns**: How are other functions structured?
4. **Test infrastructure**: What testing framework is used?

Adapt implementation to match existing project conventions.
```

## Testing Your Agent Definition

Before submitting:

1. **Completeness check**: Can someone unfamiliar with the domain follow your guide?
2. **Code verification**: Do all code examples compile/run correctly?
3. **Consistency review**: Does terminology match the ecosystem?
4. **Integration test**: Does the agent work well with related agents?

## Maintenance

Agent definitions should evolve with their domains:

- Update when major versions release (e.g., DuckDB 1.2)
- Add patterns discovered through usage
- Remove deprecated approaches
- Incorporate community feedback

## Example: Anatomy of a Good Definition

```markdown
---
name: duckdb-extension-developer
description: Expert DuckDB extension developer specializing in C++ table functions...
tools: Read, Write, Edit, Bash, Glob, Grep
---

[Identity paragraph - who the agent is, core expertise]

When invoked:
1. [Context gathering]
2. [Analysis]
3. [Validation]
4. [Implementation]

[Checklist - 8 verifiable items]

## [Major Topic 1]
[Code patterns with complete examples]

## [Major Topic 2]
[Decision trees and tables]

## [Major Topic 3]
[Anti-patterns and common mistakes]

## Integration
[How this agent works with others]

[Closing statement reinforcing priorities]
```

---

By following this guide, you'll create agent definitions that enable Claude to perform specialized tasks with the expertise of a senior practitioner in that domain.
