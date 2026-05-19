# 🟠 Modul 07 — Instrumentasi Aplikasi dengan OpenTelemetry

> **Level:** Lanjutan · **Durasi:** ~2 jam · **Prasyarat:** Modul 01–06

## 🎯 Tujuan Pembelajaran

1. Memahami arsitektur **OpenTelemetry** dan posisi **Azure Monitor OpenTelemetry Distro**.
2. Menginstrumentasi aplikasi .NET, Python, Node.js, dan Java.
3. Menambahkan **custom span**, **custom metric**, dan **enrichment** atribut.
4. Memahami **sampling** dan trade-off-nya.

---

## 1. Mengapa OpenTelemetry?

```mermaid
flowchart LR
    subgraph Sebelum["Sebelum: vendor lock-in"]
        A1[App] --> SDK1[App Insights SDK]
        SDK1 --> AI1[Application Insights]
    end

    subgraph Sekarang["Dengan OpenTelemetry"]
        A2[App] --> OT[OpenTelemetry SDK]
        OT --> E1[Azure Monitor Exporter] --> AI2[Application Insights]
        OT --> E2[Jaeger / Zipkin Exporter] --> J[Jaeger]
        OT --> E3[Prometheus Exporter] --> Prom[Prometheus]
    end

    style Sebelum fill:#fee2e2
    style Sekarang fill:#dcfce7
```

OpenTelemetry (OTel) adalah **standar CNCF** untuk telemetri (traces, metrics, logs). Microsoft merekomendasikan **Azure Monitor OpenTelemetry Distro** sebagai jalur instrumentasi utama untuk aplikasi server-side.

> 📌 Browser SPA masih pakai **Application Insights JavaScript SDK**, bukan OTel.

---

## 2. Arsitektur OpenTelemetry

```mermaid
flowchart LR
    subgraph SDK["OpenTelemetry SDK in-process"]
        I1[Instrumentation Libraries<br/>HTTP, DB, Kafka, ...]
        I2[Tracer Provider]
        I3[Meter Provider]
        I4[Logger Provider]
        Sampler[Sampler]
        Proc[Processors]
    end

    I1 --> I2 --> Sampler --> Proc
    I1 --> I3 --> Proc
    I1 --> I4 --> Proc

    Proc --> Exp[Exporters]
    Exp --> AzMon[Azure Monitor]
    Exp --> OTLP[OTLP Collector]
```

Komponen kunci:
- **Tracer / Meter / Logger Provider** — pabrik instrumen.
- **Instrumentation Libraries** — auto-collect dari framework (HTTP client, SQL, Service Bus, dll).
- **Sampler** — keputusan trace mana yang disimpan.
- **Processors** — batch, enrich, filter.
- **Exporters** — kirim ke backend (Azure Monitor, OTLP, Console).

---

## 3. Instrumentasi per Bahasa

### 3.1 ASP.NET Core (.NET 8/9)

**NuGet:**
```bash
dotnet add package Azure.Monitor.OpenTelemetry.AspNetCore
```

**Program.cs:**
```csharp
using Azure.Monitor.OpenTelemetry.AspNetCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenTelemetry().UseAzureMonitor(options =>
{
    options.ConnectionString =
        Environment.GetEnvironmentVariable("APPLICATIONINSIGHTS_CONNECTION_STRING");
});

var app = builder.Build();
app.MapGet("/", () => "Hello OTel!");
app.Run();
```

### 3.2 Python (FastAPI / Flask / Django)
```bash
pip install azure-monitor-opentelemetry
```
```python
from azure.monitor.opentelemetry import configure_azure_monitor
configure_azure_monitor(
    connection_string=os.environ["APPLICATIONINSIGHTS_CONNECTION_STRING"]
)

# FastAPI, Flask, Django auto-instrumented setelah configure_azure_monitor()
```

### 3.3 Node.js (Express / Fastify)
```bash
npm install @azure/monitor-opentelemetry
```
```js
const { useAzureMonitor } = require("@azure/monitor-opentelemetry");
useAzureMonitor({
  azureMonitorExporterOptions: {
    connectionString: process.env.APPLICATIONINSIGHTS_CONNECTION_STRING
  }
});

const express = require("express");
const app = express();
app.get("/", (_, res) => res.send("Hello OTel!"));
app.listen(3000);
```

### 3.4 Java (Spring Boot / Servlet)

Pakai **Application Insights Java agent** (auto-attach, tanpa kode):
```bash
java -javaagent:applicationinsights-agent-3.x.x.jar -jar app.jar
```
Set `APPLICATIONINSIGHTS_CONNECTION_STRING` di environment.

Untuk kode-first OTel:
```java
import com.azure.monitor.opentelemetry.exporter.*;
AzureMonitorTraceExporter exporter = new AzureMonitorExporterBuilder()
    .connectionString(System.getenv("APPLICATIONINSIGHTS_CONNECTION_STRING"))
    .buildTraceExporter();
```

---

## 4. Custom Span (Trace Manual)

Skenario: bungkus operasi bisnis penting agar terlihat sebagai span sendiri.

### .NET
```csharp
using System.Diagnostics;
private static readonly ActivitySource Source = new("ShopApi");

public async Task Checkout(Cart cart) {
    using var activity = Source.StartActivity("Checkout");
    activity?.SetTag("cart.id", cart.Id);
    activity?.SetTag("cart.itemCount", cart.Items.Count);
    try {
        await ProcessPayment(cart);
        activity?.SetStatus(ActivityStatusCode.Ok);
    } catch (Exception ex) {
        activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
        throw;
    }
}
```
Daftarkan source di `UseAzureMonitor`:
```csharp
.WithTracing(t => t.AddSource("ShopApi"));
```

### Python
```python
from opentelemetry import trace
tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("checkout") as span:
    span.set_attribute("cart.id", cart.id)
    process_payment(cart)
```

### Node.js
```js
const { trace } = require("@opentelemetry/api");
const tracer = trace.getTracer("shop-api");

const span = tracer.startSpan("checkout");
span.setAttribute("cart.id", cart.id);
try { await processPayment(cart); }
finally { span.end(); }
```

---

## 5. Custom Metric

### .NET
```csharp
using System.Diagnostics.Metrics;
var meter = new Meter("ShopApi");
var checkoutCounter = meter.CreateCounter<long>("checkout.completed");
checkoutCounter.Add(1, new("payment", "creditcard"));
```
Daftarkan:
```csharp
.WithMetrics(m => m.AddMeter("ShopApi"));
```

### Python
```python
from opentelemetry import metrics
meter = metrics.get_meter("shop-api")
counter = meter.create_counter("checkout.completed")
counter.add(1, {"payment": "creditcard"})
```

> Lihat custom metrics di **Metrics Explorer** → namespace `azure.applicationinsights`.

---

## 6. Enrichment & Filtering dengan Processor

Skenario: tambahkan `tenant.id` ke semua telemetri, drop request `/health`.

### .NET
```csharp
builder.Services.ConfigureOpenTelemetryTracerProvider(tracer =>
{
    tracer.AddProcessor(new EnrichmentProcessor());
});

public class EnrichmentProcessor : BaseProcessor<Activity> {
    public override void OnEnd(Activity a) {
        a.SetTag("tenant.id", TenantContext.Current);
        if (a.DisplayName == "GET /health")
            a.IsAllDataRequested = false; // drop
    }
}
```

### Python
```python
from opentelemetry.sdk.trace import SpanProcessor

class Enricher(SpanProcessor):
    def on_end(self, span):
        span._attributes["tenant.id"] = tenant_context.get()
```

---

## 7. Sampling

### Jenis Sampler di Azure Monitor OTel Distro
| Sampler | Argumen | Contoh |
|---|---|---|
| `microsoft.fixed_percentage` | rasio 0.0–1.0 | `0.1` = 10% trace |
| `microsoft.rate_limited` | trace per detik | `5.0` = 5 trace/detik |

### Konfigurasi via env var
```bash
export OTEL_TRACES_SAMPLER=microsoft.fixed_percentage
export OTEL_TRACES_SAMPLER_ARG=0.1
```

### Konfigurasi kode (.NET)
```csharp
.UseAzureMonitor(o => {
    o.SamplingRatio = 0.1f; // 10%
});
```

```mermaid
flowchart LR
    Spans[Banyak span / detik] --> S{Sampler}
    S -->|tetap simpan| Keep[Dikirim ke AI]
    S -->|drop| X((Dibuang))

    note[💡 Metrics TIDAK pernah di-sample<br/>Logs: dropped jika parent trace di-drop trace-based sampling]
```

> ⚠️ **Metrics tidak pernah di-sample**, gunakan untuk alert kunci.
> ⚠️ Jika trace di-drop, log yang terkait juga di-drop secara default (trace-based sampling for logs).

📖 [Sampling in App Insights with OpenTelemetry](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-sampling)

---

## 8. Best Practice Instrumentasi

```mermaid
flowchart TD
    A[Mulai dengan auto-instrumentation] --> B[Tambah custom span untuk operasi bisnis]
    B --> C[Tambah counter untuk KPI bisnis]
    C --> D[Enrich dengan tenant.id, region, build.version]
    D --> E[Tune sampling: 100% saat awal, turunkan jika ingest tinggi]
    E --> F[Periksa Cost Logs tiap minggu]
```

**Atribut wajib di semua telemetri:**
- `service.name`, `service.version`, `service.namespace`, `deployment.environment`
- `cloud.region`, `cloud.provider`
- Bisnis: `tenant.id`, `user.id` (hash!), `feature.flag`

> 🔐 Jangan kirim PII mentah. Hash atau redact sebelum export.

---

## 🧪 Latihan

1. Instrumentasi aplikasi *Hello World* di bahasa pilihan Anda.
2. Tambahkan custom span "DoExpensiveWork" yang sleep 200 ms.
3. Tambahkan counter `requests.processed`.
4. Set sampling ke 50% lewat env var dan verifikasi di Application Map.

---

## ✅ Checkpoint

- [ ] Saya berhasil mengirim telemetri ke AI menggunakan OpenTelemetry Distro.
- [ ] Saya bisa membuat custom span dan custom metric.
- [ ] Saya tahu cara enrich dan filter telemetri.
- [ ] Saya paham trade-off antara fixed percentage vs rate limited sampling.

## 📚 Bacaan Lanjut

- [Azure Monitor OpenTelemetry overview](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-overview)
- [Enable OpenTelemetry](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-enable)
- [Configure OpenTelemetry](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-configuration)
- [Add and modify telemetry](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-add-modify)
- [Autoinstrumentation overview](https://learn.microsoft.com/azure/azure-monitor/app/codeless-overview)

➡️ **Lanjut ke** [Modul 08 — Distributed Tracing & Application Map](modul-08-distributed-tracing.md)
