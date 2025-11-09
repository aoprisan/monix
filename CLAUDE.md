# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Monix is a high-performance Scala/Scala.js library for composing asynchronous, event-based programs. It's a Typelevel project that provides:
- **Task** and **Coeval** for suspending side effects
- **Observable** for reactive, push-based streams with back-pressure
- **Iterant** for purely functional pull-based streaming
- Low-level concurrency primitives (Scheduler, Cancelable, Atomic, etc.)

## Build Commands

### Standard Development Workflow

```bash
# Run all CI checks (JVM + JS + meta checks)
sbt ci-all

# Run JVM tests only
sbt ci-jvm

# Run JavaScript tests only
sbt ci-js

# Run meta checks (binary compatibility + unidoc)
sbt ci-meta

# Run specific module tests
sbt "monix-eval/test"
sbt "reactiveTests/test"
sbt "tracingTests/test"

# Compile specific modules
sbt "coreJVM/Test/compile"
sbt "coreJS/Test/compile"
```

### Running Single Tests

```bash
# Run a single test class
sbt "monix-eval/testOnly monix.eval.TaskSuite"

# Run tests matching a pattern
sbt "monix-eval/testOnly *Task*"
```

### Code Formatting

```bash
# Check formatting without making changes
sbt scalafmtCheckAll scalafmtSbtCheck

# Format all code (happens automatically on compile when not in CI)
sbt scalafmtAll scalafmtSbt
```

### Binary Compatibility

```bash
# Check binary compatibility with MiMa
sbt mimaReportBinaryIssues
```

If `mimaReportBinaryIssues` fails:
- On stable versions (e.g., 3.x.x), implement changes to maintain compatibility
- On pre-release versions (e.g., 3.0.0-RC3), add filters in `project/MimaFilters.scala`

### Documentation

```bash
# Generate unified API documentation
sbt unidoc
```

### Benchmarks

```bash
# Compile benchmarks
sbt "benchmarksPrev/compile ;benchmarksNext/compile"
```

## Module Architecture

Monix is modular by design with cross-compilation for JVM and JavaScript:

### Module Dependency Graph

```
monix (root aggregator)
├── monix-execution        # Low-level execution primitives
│   ├── monix-execution-atomic  # Atomic references (sub-module)
│   └── monix-internal-jctools  # Shaded JCTools (JVM only)
├── monix-catnap          # Pure abstractions on Cats-Effect
│   └── depends on: monix-execution
├── monix-eval            # Task and Coeval
│   └── depends on: monix-execution, monix-catnap
├── monix-tail            # Iterant (pull-based streams)
│   └── depends on: monix-catnap
├── monix-reactive        # Observable (push-based streams)
│   └── depends on: monix-execution, monix-eval
└── monix-java            # Java interop (JVM only)
    └── depends on: monix-execution, monix-eval
```

### Module Details

- **monix-execution**: Provides `Scheduler`, `Cancelable`, `Atomic`, `Local`, `CancelableFuture`
- **monix-catnap**: Pure abstractions built on Cats-Effect (MVars, Semaphores, Circuit Breakers, etc.)
- **monix-eval**: Core effect types `Task[A]` and `Coeval[A]` for suspending side effects
- **monix-reactive**: `Observable[A]` for Reactive Streams with back-pressure support
- **monix-tail**: `Iterant[F[_], A]` for purely functional pull-based streaming
- **monix-java**: Java interop utilities (CompletableFuture conversion, etc.)

### Cross-Platform Structure

Each cross-compiled module has:
- `shared/src/main/scala` - Cross-platform code
- `jvm/src/main/scala` - JVM-specific code
- `js/src/main/scala` - Scala.js-specific code
- Per-version sources: `scala-2`, `scala-2.12`, `scala-2.13`, `scala-3`

## Code Architecture Patterns

### Task Implementation

`Task[A]` is implemented as an abstract sealed trait with internal case classes representing different computation stages. The core run loop is in `monix.eval.internal.TaskRunLoop`.

Key internal modules:
- `TaskRunLoop` - Main execution engine
- `TaskBracket` - Resource management
- `TaskConnection` - Cancellation handling
- Stack tracing support in `TracingPlatform` and `StackTracedContext`

### Observable Implementation

`Observable[A]` is built around the observer pattern with back-pressure. Internal implementations are in:
- `monix.reactive.internal.builders` - Observable construction
- `monix.reactive.internal.operators` - Transformations (map, filter, etc.)
- `monix.reactive.internal.rstreams` - Reactive Streams integration

### Scheduler System

The `Scheduler` abstraction extends `ExecutionContext` and provides:
- Time-based scheduling (`scheduleOnce`, `scheduleWithFixedDelay`)
- Execution models (synchronous, async, batched)
- Tracing support via `TracingScheduler`

## Testing Framework

Monix uses **Minitest** as its test framework (not ScalaTest or MUnit).

Test structure:
```scala
import minitest.SimpleTestSuite

object MySuite extends SimpleTestSuite {
  test("description") {
    // assertions
    assertEquals(actual, expected)
  }
}
```

Special test configurations:
- **tracingTests**: Tests with stack tracing enabled
- **reactiveTests**: Reactive Streams TCK compliance tests (TestNG-based)

## Code Style Guidelines

### Formatting

- Uses Scalafmt 3.5.2 with `scala213source3` dialect
- Max column: 120 characters
- Trailing commas: preserve
- Imports: sorted and de-duplicated

### Compiler Plugins

For Scala 2.x:
- **kind-projector**: Type lambda syntax (`Lambda[A => F[A]]`)
- **better-monadic-for**: Enhanced for-comprehension desugaring
- **silencer**: Suppress specific warnings

### Copyright Headers

All source files must include the Apache 2.0 copyright header:
```scala
/*
 * Copyright (c) 2014-2022 Monix Contributors.
 * See the project homepage at: https://monix.io
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * ...
 */
```

When adding yourself as a contributor, update the AUTHORS file.

## Scala Version Support

- **Scala 2.12.15** - Maintained
- **Scala 2.13.8** - Primary version
- **Scala 3.3.1** - Supported (some features use Scala 3 syntax)

Cross-version code is handled via:
- Source directories: `src/main/scala-2`, `scala-2.13`, `scala-3`
- Compiler conditionals for macro implementations

## Key Dependencies

- **Cats** 2.7.0 - Functional abstractions
- **Cats Effect** 2.5.5 - Effect type classes
- **Reactive Streams** 1.0.3 - Back-pressure protocol
- **JCTools** 3.3.0 - High-performance concurrent queues (shaded on JVM)

## Continuous Integration

The CI pipeline runs:
1. **jvm-tests**: JVM tests on Java 8 & 17, all Scala versions
2. **js-tests**: JavaScript tests on Node.js 14
3. **mima**: Binary compatibility checks
4. **scalafmt**: Code formatting validation
5. **unidoc**: Documentation generation

All checks must pass before merging.

## Common Patterns

### Creating Effects

```scala
// Eager evaluation
Task.now(42)
Task.raiseError(new Exception)

// Lazy evaluation
Task.eval(println("hello"))
Task.defer(Task.now(42))

// Async boundaries
Task.evalAsync(computation)
```

### Resource Management

Always use `bracket` for resource safety:
```scala
Task(acquireResource)
  .bracket(use = resource => useResource(resource))(
    release = resource => Task(resource.close())
  )
```

### Stack Safety

Monix handles stack safety automatically, but be aware:
- Recursive `Task` compositions are trampolined
- `Observable` uses internal trampolining
- Deep `flatMap` chains are optimized

### Tracing

Task provides optional stack tracing:
- Controlled via JVM properties: `-Dmonix.eval.tracing=true`
- Modes: `cached` (default) or `full` (complete stack traces)
- Useful for debugging asynchronous call chains

## Working with Internals

Internal packages (`monix.*.internal`) are not part of the public API:
- May change between minor versions
- Excluded from ScalaDoc via filters in `build.sbt`
- Document reasoning if modifying internal code

## Release Process

Only maintainers can publish, but contributors should know:
- Uses sbt-sonatype for publishing to Maven Central
- Binary compatibility is enforced via MiMa
- Version tags follow `v4.x.x` format (series/4.x branch)
