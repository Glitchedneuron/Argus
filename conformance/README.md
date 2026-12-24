# Conformance cases

Each file in `cases/` holds one input and the record every language must produce.
A runner in `runners/<lang>/` reads a case, calls the library, and prints the
OTLP/JSON LogRecord. The comparison skips the fields listed in `ignore`.

```json
{
  "name": "http_request_failed",
  "emit": {
    "event": "http.request.failed",
    "attributes": {
      "http.method": "POST",
      "http.route": "/orders",
      "duration.ms": 1200,
      "outcome": "TIMEOUT",
      "error.type": "TimeoutError"
    }
  },
  "expect": {
    "severityNumber": 17,
    "severityText": "ERROR",
    "body": "POST /orders FAILED [TIMEOUT] after 1200ms — TimeoutError",
    "attributes": {
      "event.name": "http.request.failed",
      "http.method": "POST",
      "http.route": "/orders",
      "duration.ms": 1200,
      "outcome": "TIMEOUT",
      "error.type": "TimeoutError"
    }
  },
  "ignore": ["timeUnixNano", "observedTimeUnixNano"]
}
```

For a call that must be refused, `expect` is `{ "rejected": true }`. In `expect`,
`body` and `attributes` are written as plain values; the comparison unwraps the
OTLP `AnyValue` form (`{"stringValue": "POST"}`, integers as strings) first.
