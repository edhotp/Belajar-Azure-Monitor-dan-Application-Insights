# 🟠 Modul 08 — Distributed Tracing & Application Map

> **Level:** Lanjutan · **Durasi:** ~2 jam · **Prasyarat:** Modul 07

## 🎯 Tujuan Pembelajaran

1. Memahami **trace context propagation** (W3C Trace Context).
2. Menggunakan **Application Map** dan **End-to-end Transaction**.
3. Mendiagnosis bottleneck lintas microservice.
4. Memahami struktur `operation_Id`, `operation_ParentId`, dan tabel telemetri.

---

## 1. Apa itu Distributed Tracing?

```mermaid
flowchart LR
    U[User] -->|HTTP request| A[Frontend API]
    A -->|HTTP| B[Auth Service]
    A -->|HTTP| C[Catalog Service]
    C -->|SQL| D[(Database)]
    A -->|Service Bus| E[Order Worker]
    E -->|HTTP| F[Payment Gateway]

    style U fill:#22c55e,color:#fff
```

Tanpa distributed tracing, satu request user di atas hanya terlihat sebagai 6 log terpisah. Dengan distributed tracing, semuanya digabungkan dalam **satu trace** lewat `traceparent` header.

---

## 2. W3C Trace Context

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as Service A
    participant B as Service B
    participant C as Service C

    U->>A: GET /order<br/>(no header)
    Note over A: Generate trace-id<br/>traceparent: 00-{traceId}-{spanA}-01
    A->>B: GET /catalog<br/>traceparent: 00-{traceId}-{spanA}-01
    Note over B: span-B parent=spanA
    B->>C: GET /inventory<br/>traceparent: 00-{traceId}-{spanB}-01
    Note over C: span-C parent=spanB
    C-->>B: 200
    B-->>A: 200
    A-->>U: 200
```

Header standar: `traceparent: 00-<trace-id>-<span-id>-<flags>`
- **trace-id** sama untuk semua span dalam satu request.
- **span-id** baru di setiap layanan.
- **parent-id** = span-id pemanggil.

> ✅ Semua SDK OpenTelemetry sudah otomatis propagasi W3C Trace Context.

---

## 3. Korelasi di Application Insights

Tabel-tabel AI dihubungkan oleh field korelasi:

```mermaid
classDiagram
    class requests {
        +string id
        +string operation_Id  // = trace-id
        +string operation_ParentId  // = parent span
    }
    class dependencies {
        +string id
        +string operation_Id
        +string operation_ParentId
    }
    class exceptions {
        +string operation_Id
        +string operation_ParentId
    }
    class traces {
        +string operation_Id
        +string operation_ParentId
    }

    requests "1" -- "n" dependencies : same operation_Id
    requests "1" -- "n" exceptions : same operation_Id
    requests "1" -- "n" traces : same operation_Id
```

### KQL: ambil semua telemetri 1 transaksi
```kql
let opId = "<paste-operation-Id>";
union requests, dependencies, exceptions, traces
| where operation_Id == opId
| project timestamp, itemType, name, target, resultCode, duration, message
| order by timestamp asc
```

---

## 4. Application Map

**Application Map** dibangun otomatis dari telemetri request + dependency. Menampilkan:
- **Node** = service / dependency external.
- **Edge** = call relationship, warna = health (error rate).
- **Tooltip** = avg duration, error %, RPS.

```mermaid
graph LR
    subgraph Inferred["Application Map (otomatis)"]
        FE[Frontend API<br/>500 rpm · 1% err]
        AU[Auth Service<br/>p95 50 ms]
        CA[Catalog Service<br/>p95 120 ms ⚠️]
        DB[(SQL Database)]
        SB[Service Bus]
        OW[Order Worker]
        PG[Payment Gateway<br/>p95 800 ms 🔴]

        FE --> AU
        FE --> CA --> DB
        FE --> SB --> OW --> PG
    end

    style CA fill:#fde68a
    style PG fill:#fca5a5
```

Cara baca:
1. Cari **node merah** (error tinggi) atau **edge tebal** (volume besar).
2. Klik node → lihat **Failures** & **Performance** untuk node tersebut.
3. **Drill-in** → buka transaksi end-to-end → trace lengkap.

---

## 5. End-to-end Transaction View

Setiap request bisa di-explore di **Transaction Search** → klik 1 row → muncul timeline waterfall.

```mermaid
gantt
    title End-to-end Transaction (operation_Id=abc123)
    dateFormat  X
    axisFormat  %L ms

    section Frontend
    Request GET /order   :a, 0, 320

    section Calls
    HTTP Auth Service    :b, 10, 30
    HTTP Catalog Service :c, 45, 165
    SQL SELECT items     :d, 80, 90
    SB Send OrderCreated :e, 220, 30
```

Yang terlihat:
- Setiap **span** dengan durasi & status.
- **Exception** (jika ada) inline.
- **Logs** terkorelasi.
- Bisa langsung lompat ke **profiler / snapshot debugger** untuk .NET.

---

## 6. KQL untuk Diagnostic Trace

### 6.1 Top operation paling lambat (p95) & tail dependency-nya
```kql
let slow =
    requests
    | where timestamp > ago(1h)
    | summarize p95 = percentile(duration, 95) by name
    | top 5 by p95;
slow
| join kind=inner (
    requests
    | where timestamp > ago(1h)
    | project operation_Id, name, duration
  ) on name
| join kind=inner (
    dependencies
    | where timestamp > ago(1h)
    | project operation_Id, depTarget=target, depDur=duration
  ) on operation_Id
| summarize totalReqDur = sum(duration),
            totalDepDur = sum(depDur)
          by name
```

### 6.2 Hitung self-time per service di trace
```kql
let opId = "abc123";
let reqs = requests | where operation_Id == opId | project parentId=id, name=strcat("REQ:", name), duration;
let deps = dependencies | where operation_Id == opId | project parentId=id, name=strcat("DEP:", target), duration;
reqs
| union deps
| order by duration desc
```

### 6.3 Lacak satu user across services
```kql
union requests, dependencies, exceptions
| where timestamp > ago(2h)
| where user_Id == "user-42"
| project timestamp, itemType, name, target, resultCode, duration
| order by timestamp asc
```

---

## 7. Auto-instrumentation Lintas Layanan

```mermaid
flowchart LR
    subgraph AppSvc[App Service - autoinstrument]
        N[Node.js]
    end
    subgraph Func[Azure Functions]
        P[Python<br/>telemetryMode: OpenTelemetry]
    end
    subgraph AKS[AKS - preview autoinstrument]
        J[Java pod]
    end
    subgraph ContainerApps[Container Apps]
        D[.NET]
    end

    N -->|propagate traceparent| P
    P -->|propagate traceparent| J
    J -->|propagate traceparent| D
    N --> AI[(Application Insights<br/>satu workspace)]
    P --> AI
    J --> AI
    D --> AI
```

Yang harus Anda pastikan:
- ✅ Connection string **sama** di seluruh service (atau workspace yang sama, beda AI resource pun OK).
- ✅ HTTP client menggunakan library standar (otomatis propagate).
- ✅ Untuk messaging (Service Bus, Event Hub, Kafka), instrumentasi otomatis ada di SDK terbaru.

---

## 8. Live Metrics — Real-time Telemetry

```mermaid
flowchart LR
    App[Aplikasi Production] -->|stream 1 detik| LM[Live Metrics endpoint]
    LM --> UI[Live Metrics UI<br/>Portal Azure]
    UI --> Eng[Engineer melihat<br/>RPS, latency, failures<br/>real-time saat deploy]
```

Live Metrics:
- Stream **detik per detik** (tidak masuk Log Analytics).
- Tidak terkena sampling.
- Ideal saat **canary deployment** atau load test.

---

## 9. Anti-pattern Distributed Tracing

| Anti-pattern | Dampak | Solusi |
|---|---|---|
| Connection string berbeda per service | Trace terpotong | Gunakan satu AI atau workspace bersama |
| Sampling agresif (1%) di traffic rendah | Trace banyak yang hilang | Pakai rate-limited atau dinaikkan saat dev |
| Lupa propagate header di custom HTTP client | Span jadi root baru, "broken trace" | Pakai standard SDK / inject manual |
| Span name pakai PII (`/users/budi@example.com`) | Cardinality eksplosif | Route template: `/users/{id}` |
| Sync log ke ILogger tapi sampling drop trace | Log juga di-drop default | Set `excludedTypes: "Request"` atau opt-out trace-based |

---

## 🧪 Latihan

1. Deploy dua service (mis. `frontend` + `backend`) di App Service, instrumentasi keduanya ke satu AI.
2. Picu satu request, salin `operation_Id` dari log.
3. Jalankan KQL union untuk melihat semua telemetri trace tsb.
4. Buka Application Map dan identifikasi edge dengan latency tertinggi.

---

## ✅ Checkpoint

- [ ] Saya paham W3C Trace Context dan field korelasi di AI.
- [ ] Saya bisa membaca Application Map dan transaksi end-to-end.
- [ ] Saya bisa menulis query KQL union untuk diagnostic 1 transaksi.
- [ ] Saya menghindari anti-pattern distributed tracing.

## 📚 Bacaan Lanjut

- [Distributed tracing & telemetry correlation](https://learn.microsoft.com/azure/azure-monitor/app/distributed-tracing-telemetry-correlation)
- [Application Map](https://learn.microsoft.com/azure/azure-monitor/app/app-map)
- [Transaction diagnostics](https://learn.microsoft.com/azure/azure-monitor/app/transaction-diagnostics)
- [Live Metrics](https://learn.microsoft.com/azure/azure-monitor/app/live-stream)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)

➡️ **Lanjut ke** [Modul 09 — Workbooks, Dashboards & Managed Grafana](modul-09-workbooks-dashboard.md)
