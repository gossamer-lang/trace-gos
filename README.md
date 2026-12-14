# trace-gos

Distributed tracing for Gossamer in the W3C trace-context format.

A `Tracer` hands out spans and keeps each one that ends. A span's
`SpanContext` crosses a process boundary as a `traceparent` header, and the
service that reads it starts its own spans as children of the caller's, so
both ends of a request land in one trace. An ended span exports as the OTLP
JSON an OTLP/HTTP collector accepts.

## Install

```toml
[dependencies]
"github.com/gossamer-lang/trace-gos" = { git = "https://github.com/gossamer-lang/trace-gos", tag = "v0.1.0" }
```

## Use

```gossamer
use trace

fn main() {
    let tracer = trace::Tracer::new()
    let mut request = tracer.start_span("GET /cart")
    request.set_attribute("http.method", "GET")

    // The header another service reads to join this trace.
    let header = request.context().to_traceparent()
    if let Some(parent) = trace::SpanContext::parse_traceparent(header) {
        let mut child = tracer.start_span_with_parent("load cart", parent)
        child.set_status(trace::SpanStatus::Ok)
        let _ = child.end()
    }

    let _ = request.end()
    for span in tracer.ended_spans() {
        println(span.to_otlp_json())
    }
}
```

A `Tracer` is a shared handle: copies of it, and the spans it starts, all
record into one list, from any goroutine. `ended_spans()` reads that list and
`drain_ended_spans()` empties it, for an exporter that sends spans in batches.

`web-gos` builds HTTP request tracing on this library.

## Develop

- `./quick-check.sh`: formatting and lint.
- `gos test .`: the unit tests.
- `tests/parity/run.sh`: the parity program on the bytecode VM, the JIT, and
  debug and release native builds, compared with `expected.txt`.
