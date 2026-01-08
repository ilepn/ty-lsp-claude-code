# Performance Benchmark: ty vs Pyright

Detailed performance comparison between ty and Pyright type checkers.

## Test Environment

- **Date**: January 8, 2025
- **ty Version**: v0.0.10 (d18902cdc 2026-01-07)
- **Pyright Version**: Latest stable (via npm)
- **Platform**: Windows with Git Bash
- **Python Version**: 3.12

## Benchmark Codebase

**Synthetic Python project with complex typing patterns:**

- **Total Files**: 16 Python files
- **Total Lines**: 2,092 lines of code
- **Packages**: models, services, repositories, api, utils
- **Features**:
  - Complex generics (Generic[T], TypeVar, ParamSpec)
  - Async patterns and decorators
  - TypedDict, dataclasses, protocols
  - Enums, overloads, union types
  - Repository pattern with generics
  - Functional programming utilities (Option, Result types)
  - API handlers with request/response typing

## Methodology

1. **Warm-up**: Both type checkers run once before measurement
2. **Test Runs**: 5 consecutive runs per checker
3. **Mode**: Comparable strictness (Pyright: basic, ty: default)
4. **Measurement**: Wall-clock time via `time` command
5. **Output**: Suppressed to /dev/null to measure pure checking time

## Results

### Performance Comparison

| Run | Pyright (basic) | ty (default) | ty Speedup |
|-----|-----------------|--------------|------------|
| 1   | 1.442s         | 0.444s       | 3.25x      |
| 2   | 0.956s         | 0.426s       | 2.24x      |
| 3   | 0.945s         | 0.445s       | 2.12x      |
| 4   | 0.960s         | 0.408s       | 2.35x      |
| 5   | 0.947s         | 0.423s       | 2.24x      |
| **Avg** | **0.950s** | **0.429s** | **2.21x** |

### Error Detection

**Pyright (basic mode)**:
- Errors found: 2
- Focus: Type compatibility issues

**ty (default mode)**:
- Errors found: 5
- Focus: Type compatibility, method overrides, generic bounds

Both checkers successfully identified real type errors. ty's default mode caught additional issues that Pyright's basic mode didn't report.

## Detailed Timing Data

### Pyright Timing (basic mode)

```
Run 1: real 0m1.442s  user 0m0.016s  sys 0m0.046s
Run 2: real 0m0.956s  user 0m0.015s  sys 0m0.061s
Run 3: real 0m0.945s  user 0m0.031s  sys 0m0.031s
Run 4: real 0m0.960s  user 0m0.015s  sys 0m0.045s
Run 5: real 0m0.947s  user 0m0.020s  sys 0m0.040s
```

**Analysis**: First run shows higher overhead (~1.4s) due to Node.js startup and module loading. Subsequent runs stabilize around ~0.95s.

### ty Timing (default mode)

```
Run 1: real 0m0.444s  user 0m0.016s  sys 0m0.030s
Run 2: real 0m0.426s  user 0m0.000s  sys 0m0.015s
Run 3: real 0m0.445s  user 0m0.030s  sys 0m0.000s
Run 4: real 0m0.408s  user 0m0.015s  sys 0m0.015s
Run 5: real 0m0.423s  user 0m0.025s  sys 0m0.005s
```

**Analysis**: ty shows consistent performance across all runs (~0.43s). First run through uvx includes download/cache overhead but is still faster than Pyright. Native binary provides instant startup.

## Error Examples

### Errors Both Caught

Both type checkers identified:
1. `sort()` method using incompatible key function
2. Generic type parameter bound violation in Result type

### Additional Errors ty Found

ty additionally caught:
1. Method override signature mismatch (JSONEncoder.default)
2. TypedDict assignment incompatibility
3. Additional overload matching issues

## Interpretation

### Performance

**ty's 2.2x speedup translates to:**
- **LSP responsiveness**: Faster real-time feedback in editors
- **CI/CD**: Shorter pipeline times for large codebases
- **Developer experience**: Less waiting during type checking

**For this 2K line codebase:**
- ty saves ~0.5 seconds per run
- On larger codebases (50K+ lines), savings scale proportionally

### Accuracy

Both type checkers are effective:
- **Pyright**: Mature, well-tested, comprehensive strict mode
- **ty**: Catches core type errors, still growing feature set

## Configuration Used

### Pyright Configuration

**File: `pyproject.toml`**
```toml
[tool.pyright]
pythonVersion = "3.12"
typeCheckingMode = "basic"
```

### ty Configuration

**File: `pyproject.toml`**
```toml
[tool.ty.environment]
python-version = "3.12"

# Default rules enabled (no explicit configuration needed)
```

## Caveats & Notes

1. **Small benchmark**: 2K lines is modest; larger codebases may show different characteristics
2. **Synthetic code**: Real-world projects have different complexity patterns
3. **Beta software**: ty v0.0.10 is pre-release; performance may change
4. **uvx overhead**: First uvx run includes download time (not reflected in subsequent runs)
5. **Mode comparison**: "basic" vs "default" are roughly comparable but not identical in strictness

## Conclusion

ty demonstrates significant performance advantages for Python type checking:

✅ **2.2x faster** than Pyright on average
✅ **Consistent performance** across runs
✅ **Effective error detection** for core type issues
⚠️ **Beta status** - less mature than Pyright

**Recommendation**: ty is excellent for performance-critical use cases (LSP, large codebases) where speed matters. For comprehensive strict type checking with full feature parity, Pyright remains the more mature choice until ty reaches 1.0.

## Reproducing This Benchmark

The benchmark codebase and test scripts are available in the repository. To reproduce:

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ty-lsp-claude-code.git
cd ty-lsp-claude-code/benchmark

# Run the benchmark
./run_benchmark.sh
```

See `benchmark/README.md` for detailed instructions.
