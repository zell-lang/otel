# otel

OpenTelemetry for [Zell](https://github.com/zell-lang/zell): OTLP/HTTP
traces and metrics on top of `diag`, next to the Prometheus endpoint.

```sh
zell add github.com/zell-lang/otel@^1.0
```

```zell
import otel

var p = otel.Start(otel.Config{
    Endpoint: "http://collector:4318",   // "" = Prometheus only
    Service: "orders",
    MetricInterval: 15000,               // ms
    TraceBatch: 64,
})
defer await p.Shutdown()

// spans: the same diag spans the web middlewares and net.http create
var s = diag.StartSpan("load-orders")
defer s.End()
```

What it does:

- registers the `diag` OTLP/HTTP trace exporter (`/v1/traces`, JSON, batches
  of `TraceBatch` spans);
- pushes every `diag` counter, gauge and histogram to `/v1/metrics` as an
  `ExportMetricsServiceRequest` (OTLP/JSON: sum with cumulative temporality
  and `isMonotonic`, gauge, histogram with explicit bounds);
- leaves `diag.PrometheusText()` and `diag.ServeMetrics` untouched, so one
  process serves Prometheus and OTLP at the same time;
- `Shutdown` flushes the last batch of each signal.

Metrics are a structured snapshot of the `diag` registry (`diag.Snapshot`),
so any metric the application already declares is exported with no extra
registration.

Tests: `zell test` (OTLP/JSON shape, a real collector over `httptest`).
