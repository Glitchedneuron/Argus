# Argus build rules (all agents)
- contracts/log-contract.yaml is the source of truth. Never change it unless you are the architect.
- Domain contracts add events for one business domain on top of it. They follow
  contracts/README.md and never change core events or rules.
- Every log record must follow the OTel Logs Data Model: Timestamp, ObservedTimestamp,
  TraceId, SpanId, TraceFlags, SeverityNumber, SeverityText, Body, Attributes,
  Resource, InstrumentationScope. Event identity goes in event.name.
- Attribute names follow OTel semantic conventions (dot.separated, lowercase).
- Each language lives in its own folder and must pass conformance/cases/ unchanged.
- Libraries are plain native code generated from the contract. No FFI, no WebAssembly,
  no shared runtime. Never edit generated code: change the contract or the template.
- Speed is the main goal. Follow language_bindings and performance in the contract, and
  back every speed claim with a benchmark in the repo.
- Hot path (the log call): check the level first; pre-built constants for attribute keys;
  no reflection, format strings, or locks. Batching and export happen off the caller's path.
- Finish every task by writing your report file and ending it with exactly one line:
  VERDICT: PASS  or  VERDICT: FAIL
- Subagents never push, open PRs, or touch another agent's folder. The lead commits and
  pushes the working branch only; it opens a PR only when the user asks.
