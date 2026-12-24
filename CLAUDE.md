# Argus build rules (all agents)
- contracts/log-contract.yaml is the source of truth. Never change it unless you are the architect.
- Every log record must follow the OTel Logs Data Model: Timestamp, ObservedTimestamp,
  TraceId, SpanId, TraceFlags, SeverityNumber, SeverityText, Body, Attributes,
  Resource, InstrumentationScope. Event identity goes in event.name.
- Attribute names follow OTel semantic conventions (dot.separated, lowercase).
- Each language lives in its own folder and must pass conformance/cases/ unchanged.
- Finish every task by writing your report file and ending it with exactly one line:
  VERDICT: PASS  or  VERDICT: FAIL
- Never push, open PRs, or touch another agent's folder.
