# ⚡ Optimization / Performance Pull Request

## Related Issue

<!-- Link the issue(s) this PR addresses. -->

Closes #<issue_number>

## Description

- What is being optimized or improved?
- Why is this optimization necessary?
- What performance bottleneck has been identified?
- What is the expected performance improvement?

## Changes

### Performance Improvements

- Optimization 1
- Optimization 2

### Code Changes

- Algorithm improvements
  - ...
- Data structure changes
  - ...
- Memory allocation improvements
  - ...
- Concurrency or execution improvements
  - ...

### Dependencies

- Added / Updated / Removed (if applicable)

### Compatibility

- Behavior changes
  - [ ] No
  - [ ] Yes (explain below)

- Backward compatible
  - [ ] Yes
  - [ ] No (explain below)

## Benchmarks and Measurements

### Performance Comparison

| Metric              | Before | After | Change |
|---------------------|--------|-------|--------|
| Execution time      |        |       |        |
| Latency             |        |       |        |
| Throughput          |        |       |        |
| Memory usage        |        |       |        |
| Memory allocations  |        |       |        |
| CPU usage           |        |       |        |
| Binary size         |        |       |        |
| Compilation time    |        |       |        |

<!-- Remove irrelevant metrics and include measurement units. -->

### Benchmark Environment

- Operating system
- CPU / Architecture
- Available memory
- Rust toolchain version
- Compilation target
- Build profile
- Enabled Cargo features

### Benchmark Methodology

- Benchmark tool or framework
- Benchmark command
- Input data and workload
- Number of samples or iterations
- Baseline commit
- Optimized commit
- Measurement variance

### Benchmark Results

<!-- Include benchmark output, profiling reports, graphs, or links. -->

- ...

## Testing

### Verification

- [ ] Performance improvement verified
- [ ] Benchmarks executed under comparable conditions
- [ ] Results are reproducible
- [ ] Existing functionality preserved
- [ ] Edge cases verified
- [ ] No unexpected performance regressions observed

### Automated Tests

- [ ] Unit tests passing
- [ ] Integration tests passing
- [ ] Regression tests added or updated (if applicable)
- [ ] Benchmarks added or updated (if applicable)
- [ ] All CI checks pass

### Rust Validation

- [ ] Code formatted with `cargo fmt`
- [ ] Clippy checks pass
- [ ] All relevant Cargo feature combinations verified
- [ ] Minimum Supported Rust Version (MSRV) compatibility verified
- [ ] Supported target platforms verified (if applicable)
- [ ] Memory safety and concurrency guarantees preserved

## Risk Assessment

### Risk Level

- [ ] None
- [ ] Low
- [ ] Medium
- [ ] High
- [ ] Critical

### Potential Risks

- Functional regressions
  - ...
- Performance regressions under different workloads
  - ...
- Platform-specific behavior
  - ...
- Memory safety or concurrency concerns
  - ...

### Performance Trade-offs

- Memory usage vs. execution speed
  - ...
- CPU usage vs. latency
  - ...
- Throughput vs. latency
  - ...
- Binary size vs. execution speed
  - ...
- Compilation time vs. runtime performance
  - ...
- Code complexity vs. performance improvement
  - ...

### Unsafe Rust

- [ ] No new unsafe code introduced
- [ ] Unsafe code introduced or modified (explain below)

<!--
If unsafe code is introduced or modified, document the safety
invariants, justification, and validation performed.
-->

### Mitigation and Rollback

- Mitigation steps
  - ...
- Rollback strategy
  - ...

## Documentation

- [ ] Changelog updated (if applicable)
- [ ] Documentation updated (if needed)
- [ ] Performance characteristics documented
- [ ] Benchmark instructions updated (if applicable)
- [ ] Relevant technical decisions documented

## Checklist

- [ ] Related issue linked
- [ ] Optimization is measurable or technically justified
- [ ] Performance improvements outweigh introduced complexity
- [ ] No unrelated changes included
- [ ] No undocumented breaking changes introduced
- [ ] Code follows Vulcan development standards
- [ ] Architectural boundaries and dependency rules preserved
- [ ] Changes self-reviewed

## Notes

### Technical Notes

- ...

### Benchmark Notes

- Additional performance observations
- Known measurement limitations
- Workload-specific considerations

### QA / Reviewer Notes

- Areas requiring additional verification
- Additional context or instructions

<!-- Remove irrelevant sections and checklist items before submitting. -->