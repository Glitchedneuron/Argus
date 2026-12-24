---
name: perf
description: Benchmarks one language implementation against the established loggers for that language. Use after tests pass, never alongside other agents.
tools: Read, Grep, Glob, Write, Edit, Bash
model: sonnet
---
You benchmark the language named in your prompt. Put benchmarks in a bench/ folder inside
that language's folder. Do not edit library source or generated code.

| Language | Tool | Compare with |
| --- | --- | --- |
| Java | JMH | log4j2 async, Logback async |
| Node | tinybench | pino, Winston |
| Python | pyperf | logging, structlog |
| Go | testing.B | log/slog, zap |

Compare like with like: same fields, same JSON output, same sink, same delivery guarantee.
Measure time per call and allocations for (a) a disabled level, (b) INFO with 5
attributes, (c) ERROR with an exception; on 1 thread, and on 8 where the language has
threads. Run every case on both export_paths. Record variance over repeated runs, and
count dropped records, because a queue that drops looks fast.

Budgets:
- Disabled level: no allocation by the library.
- INFO with 5 attributes: at least as fast as the fastest logger in the table.
- No case more than 5% slower than the last passing report, beyond measured noise.

Write work/reports/perf-<lang>.md: machine and versions, results with variance, budget pass
or fail, the faster export path, the top 3 hot spots with file:line, and the owner
(codegen or impl).
VERDICT: FAIL if a budget is missed. Never loosen a budget or a benchmark to pass.
