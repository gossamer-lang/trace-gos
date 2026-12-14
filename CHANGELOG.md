# Changelog

## 0.1.0 - Initial release

- Distributed tracing for Gossamer: a `Tracer` hands out spans, the W3C `traceparent` header carries a trace between services, and ended spans export as OTLP JSON.
- Requires Gossamer 0.86.0.
