# 🟡 Modul 04 — Log Analytics & KQL Dasar

> **Level:** Menengah · **Durasi:** ~2 jam · **Prasyarat:** Modul 01–03

## 🎯 Tujuan Pembelajaran

1. Menggunakan Log Analytics di Azure Portal.
2. Menguasai **operator KQL** dasar: `where`, `project`, `summarize`, `extend`, `order`.
3. Melakukan agregasi & visualisasi sederhana (`render`).
4. Melakukan **join** dan **cross-workspace / cross-resource query**.

---

## 1. Apa itu KQL?

**Kusto Query Language (KQL)** adalah bahasa query *read-only* untuk Azure Monitor Logs (dan Azure Data Explorer). Sintaksnya menyerupai pipeline shell — data mengalir lewat tanda pipe `|`.

```mermaid
flowchart LR
    T[(Table)] --> Op1[where] --> Op2[extend] --> Op3[summarize] --> Op4[order] --> Op5[render]
    style T fill:#0078D4,color:#fff
```

Skema mental:
- **Tabel** = sumber data (`requests`, `exceptions`, `Perf`, dll).
- **Operator** dipisah `|`, urutan mempengaruhi performa.
- KQL **case-sensitive** untuk nama kolom & string equality.

---

## 2. Operator Esensial

### 2.1 `take` / `limit` — Sampel cepat
```kql
requests
| take 10
```

### 2.2 `where` — Filter baris
```kql
requests
| where timestamp > ago(1h)
| where success == false
| where resultCode startswith "5"
```

### 2.3 `project` / `project-away` — Pilih kolom
```kql
requests
| where timestamp > ago(1d)
| project timestamp, name, resultCode, duration, operation_Id
```

### 2.4 `extend` — Tambah kolom hitungan
```kql
requests
| extend durationSec = duration / 1000.0,
         isSlow = duration > 1000
| where isSlow
```

### 2.5 `summarize` — Agregasi
```kql
// Rata-rata & p95 latency per operation
requests
| where timestamp > ago(6h)
| summarize
    avgDur = avg(duration),
    p95Dur = percentile(duration, 95),
    cnt    = count()
  by name
| order by p95Dur desc
```

Fungsi agregasi populer: `count()`, `sum()`, `avg()`, `min()`, `max()`, `percentile(col, n)`, `dcount()`, `make_set()`, `arg_max()`, `arg_min()`.

### 2.6 `bin()` — Group berdasarkan waktu
```kql
requests
| where timestamp > ago(24h)
| summarize rps = count() / 60.0 by bin(timestamp, 1m), success
| render timechart
```

### 2.7 `render` — Visualisasi
- `timechart` — deret waktu
- `barchart`, `columnchart`, `piechart`, `scatterchart`
- `table` (default)

---

## 3. Pola Query yang Sering Dipakai

### 3.1 Top failing operations (24 jam terakhir)
```kql
requests
| where timestamp > ago(24h)
| where success == false
| summarize failureCount = count() by name, resultCode
| top 10 by failureCount
```

### 3.2 Failure rate per jam
```kql
requests
| where timestamp > ago(24h)
| summarize total = count(), failed = countif(success == false) by bin(timestamp, 1h)
| extend failureRate = todouble(failed) / total * 100
| project timestamp, failureRate
| render timechart
```

### 3.3 Dependency paling lambat
```kql
dependencies
| where timestamp > ago(1d)
| summarize p95 = percentile(duration, 95), cnt = count() by target, type
| where cnt > 10
| top 10 by p95 desc
```

### 3.4 Exception unik & stack trace
```kql
exceptions
| where timestamp > ago(6h)
| summarize occurrences = count(),
            firstSeen = min(timestamp),
            sample = any(outerMessage)
          by problemId, type
| top 10 by occurrences desc
```

### 3.5 User flow sederhana
```kql
pageViews
| where timestamp > ago(1d)
| summarize visits = count(), users = dcount(user_Id) by name
| order by visits desc
```

---

## 4. Join Antar-Tabel

```mermaid
graph LR
    R[requests<br/>operation_Id] -- kind=inner --> J{join}
    E[exceptions<br/>operation_Id] -- kind=inner --> J
    J --> Out[Request + exception<br/>terkorelasi]
```

```kql
// Korelasi: request gagal + exception-nya
let timeRange = 6h;
requests
| where timestamp > ago(timeRange) and success == false
| join kind=inner (
    exceptions
    | where timestamp > ago(timeRange)
    | project operation_Id, exType=type, exMsg=outerMessage
  ) on operation_Id
| project timestamp, name, resultCode, exType, exMsg
| take 50
```

Jenis join utama:
| `kind` | Arti |
|---|---|
| `inner` | Hanya baris yang match di kedua sisi (default) |
| `leftouter` | Semua kiri + match kanan |
| `rightouter` | Semua kanan + match kiri |
| `fullouter` | Semua dari kedua sisi |
| `leftanti` | Kiri yang **tidak** ada di kanan |

---

## 5. Cross-workspace / Cross-resource Query

```kql
// Query lintas workspace
workspace("law-belajar-monitor").Perf
| where TimeGenerated > ago(1h)

// Query lintas Application Insights (workspace-based)
app("appi-belajar").requests
| where timestamp > ago(1h)

// Query lintas Azure resource langsung
resource("/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Web/sites/<site>")
| union AppServiceHTTPLogs, AppServiceConsoleLogs
| take 50
```

📖 Lihat: [Cross-workspace query](https://learn.microsoft.com/azure/azure-monitor/logs/cross-workspace-query)

---

## 6. Variabel, Function, dan Pattern Lanjut

```kql
// Variabel dengan let
let slowThresholdMs = 1000;
let timeRange = 24h;

requests
| where timestamp > ago(timeRange)
| where duration > slowThresholdMs
| summarize count() by name, bin(timestamp, 1h)
| render timechart
```

```kql
// User-defined function
let topFailing = (lookback:timespan) {
    requests
    | where timestamp > ago(lookback) and success == false
    | summarize n=count() by name
    | top 5 by n
};
topFailing(1h)
```

```kql
// Parse string (mis. URL path)
requests
| where timestamp > ago(1h)
| extend pathParts = parse_url(url)
| extend path = tostring(pathParts.Path)
| summarize count() by path
| top 10 by count_
```

---

## 7. Tabel Referensi — Tabel KQL yang Paling Sering Dipakai

| Tabel | Sumber | Kolom kunci |
|---|---|---|
| `requests` | App Insights | `timestamp`, `name`, `url`, `resultCode`, `duration`, `success`, `operation_Id` |
| `dependencies` | App Insights | `target`, `type`, `data`, `duration`, `success` |
| `exceptions` | App Insights | `type`, `outerMessage`, `details`, `problemId` |
| `traces` | App Insights | `message`, `severityLevel` |
| `customEvents` | App Insights | `name`, `customDimensions` |
| `pageViews` | App Insights (JS) | `name`, `url`, `duration` |
| `AppServiceHTTPLogs` | App Service | `CsHost`, `CsUriStem`, `ScStatus` |
| `Perf` | VM via AMA | `CounterName`, `CounterValue`, `Computer` |
| `Syslog` | Linux VM | `Facility`, `SeverityLevel`, `SyslogMessage` |
| `Event` | Windows VM | `EventLog`, `EventID`, `RenderedDescription` |
| `AzureActivity` | Subscription | `OperationName`, `ActivityStatus`, `Caller` |
| `AzureDiagnostics` | Diagnostic settings (legacy) | `ResourceProvider`, `Category` |

---

## 8. Best Practice Penulisan KQL

```mermaid
flowchart TD
    A[Mulai dari filter sempit<br/>where TimeGenerated > ago - kecil] --> B[Project kolom secepat mungkin]
    B --> C[Hindari has/contains jika bisa pakai == /startswith]
    C --> D[Summarize sebelum join jika memungkinkan]
    D --> E[Pakai bin pada timestamp untuk timechart]
    E --> F[Gunakan let untuk threshold & konstanta]
```

Tips performa:
- ⚡ Selalu mulai dengan `where TimeGenerated > ago(...)` paling kecil.
- ⚡ Hindari `*` — gunakan `project` untuk kurangi data scan.
- ⚡ `has` lebih cepat dari `contains` untuk full-text.
- ⚡ Hindari subquery ber-`join` besar; pre-aggregate dulu.

---

## 🧪 Latihan Mandiri

1. Buat query: **top 5 URL terlambat (p95)** dalam 12 jam terakhir.
2. Buat timechart: **failure rate per 15 menit** dalam 24 jam terakhir.
3. Join `requests` + `dependencies` berdasar `operation_Id` untuk satu URL tertentu.
4. Cari semua exception dengan `type` mengandung "SqlException" dalam 6 jam terakhir.

---

## ✅ Checkpoint

- [ ] Saya bisa menulis query KQL dasar dengan `where`, `project`, `summarize`.
- [ ] Saya bisa membuat timechart agregasi per menit/jam.
- [ ] Saya bisa melakukan inner join antar dua tabel.
- [ ] Saya tahu kapan menggunakan cross-workspace query.

## 📚 Bacaan Lanjut

- [KQL reference](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
- [Log queries in Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/logs/log-query-overview)
- [Log Analytics overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-overview)
- [Best practices for Log Analytics queries](https://learn.microsoft.com/azure/azure-monitor/logs/best-practices-queries)

➡️ **Lanjut ke** [Modul 05 — Metrics, Diagnostic Settings & Visualisasi](modul-05-metrics-diagnostik.md)
