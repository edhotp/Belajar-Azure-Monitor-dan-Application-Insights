# 🟢 Modul 03 — Pengenalan Application Insights

> **Level:** Pemula · **Durasi:** ~90 menit · **Prasyarat:** Modul 01–02

## 🎯 Tujuan Pembelajaran

1. Menjelaskan apa itu **Application Insights** dan posisinya sebagai APM.
2. Memahami konsep **workspace-based Application Insights** dan managed workspace.
3. Membuat resource Application Insights dan mendapatkan **connection string**.
4. Memahami jenis telemetri yang dikumpulkan (request, dependency, exception, trace, metric, page view).

---

## 1. Apa itu Application Insights?

[Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview) adalah fitur dari Azure Monitor untuk **Application Performance Management (APM)**. Ia memberi developer dan operator visibilitas dalam ke perilaku, performa, error, dan penggunaan aplikasi.

```mermaid
flowchart LR
    subgraph App["Aplikasi Anda"]
        Web[Web App]
        Api[REST API]
        Func[Azure Function]
        Spa[SPA / Browser]
        Mob[Mobile / Backend]
    end

    subgraph AI["Application Insights"]
        Conn[Connection String]
        Coll[Telemetry Collector]
        Store[(Log Analytics<br/>Workspace)]
    end

    subgraph Insight["Insight Experience"]
        Map[Application Map]
        Live[Live Metrics]
        Fail[Failures]
        Perf[Performance]
        Tx[Transaction Search]
        Usg[Usage / Funnels]
        Avail[Availability tests]
    end

    Web -->|OpenTelemetry| Coll
    Api -->|OpenTelemetry| Coll
    Func -->|Auto-instrument| Coll
    Spa -->|JavaScript SDK| Coll
    Mob -->|SDK / OTel| Coll

    Conn -.identifies.-> Coll
    Coll --> Store
    Store --> Map & Live & Fail & Perf & Tx & Usg & Avail
```

---

## 2. Workspace-based Application Insights

Sejak Februari 2024, *classic Application Insights* sudah pensiun. Semua resource baru adalah **workspace-based**: data telemetri disimpan di **Log Analytics workspace** sehingga Anda mendapat satu tempat untuk query log infrastruktur + aplikasi.

```mermaid
graph TB
    subgraph Old["⛔ Classic AI (deprecated)"]
        AI1[App Insights Resource]
        DB1[(Storage internal terpisah)]
        AI1 --> DB1
    end

    subgraph New["✅ Workspace-based AI"]
        AI2[App Insights Resource]
        LAW[(Log Analytics Workspace<br/>Bersama dengan log lain)]
        AI2 --> LAW
        Other[Other resources<br/>VM, AKS, App Service] --> LAW
    end

    style Old fill:#fee2e2
    style New fill:#dcfce7
```

**Keuntungan workspace-based:**
- ✅ Query lintas tabel: gabungkan `requests` (AI) dengan `Perf` (VM) dalam satu KQL.
- ✅ **Customer-managed keys** & **Private Link**.
- ✅ **Commitment tiers** untuk hemat hingga 30%.
- ✅ RBAC terpadu via Azure RBAC.
- ✅ **Managed workspace**: jika Anda tidak menentukan workspace, Azure membuatkan otomatis.

📖 Detail: [Workspace-based Application Insights resources](https://learn.microsoft.com/azure/azure-monitor/app/create-workspace-resource) · [Managed workspaces](https://learn.microsoft.com/azure/azure-monitor/app/managed-workspaces)

---

## 3. Jenis Telemetri yang Dikumpulkan

```mermaid
mindmap
  root((Application<br/>Insights<br/>Telemetry))
    Server-side
      requests
        URL, status, durasi, success
      dependencies
        SQL, HTTP, Cosmos DB, Blob, Queue
      exceptions
        stack trace, exception type
      traces
        log message, severity
      performanceCounters
        CPU, memory, GC
      customEvents
        bisnis spesifik
      customMetrics
        numerik bebas
    Client-side
      pageViews
        URL, durasi load
      ajax
        XHR & fetch dependency
      browserExceptions
        uncaught error JS
      userAuthEvents
        sign-in events
    Sintetis
      availabilityTests
        ping, multi-step
      LiveMetrics
        real-time 1-second
```

Tabel utama di Log Analytics setelah enabling AI:

| Tabel | Berisi |
|---|---|
| `requests` | HTTP request masuk ke server |
| `dependencies` | Outbound call (DB, HTTP, Redis, dll) |
| `exceptions` | Error + stack trace |
| `traces` | Log message dari `ILogger`, `logging`, `console` |
| `customEvents` | Event bisnis: `trackEvent("CheckoutCompleted")` |
| `customMetrics` | Metric numerik kustom |
| `pageViews` | Halaman yang dibuka user |
| `browserTimings` | Performance page load (FCP, DCL) |
| `availabilityResults` | Hasil availability test |

---

## 4. Hands-on: Membuat Application Insights

### Skenario
Buat AI yang **terhubung ke workspace yang sudah ada** (dari Modul 02).

### Azure CLI

```bash
RG="rg-belajar-monitor"
LOC="southeastasia"
LAW="law-belajar-monitor"
APPI="appi-belajar"

# Ambil resource ID workspace
WS_ID=$(az monitor log-analytics workspace show \
  -g $RG -n $LAW --query id -o tsv)

# Buat Application Insights (workspace-based)
az monitor app-insights component create \
  --app $APPI \
  --location $LOC \
  --resource-group $RG \
  --workspace $WS_ID \
  --kind web

# Ambil connection string
az monitor app-insights component show \
  -g $RG -a $APPI --query connectionString -o tsv
```

### Bicep

```bicep
param location string = resourceGroup().location
param appInsightsName string = 'appi-belajar'
param workspaceId string

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: workspaceId
    IngestionMode: 'LogAnalytics'
    publicNetworkAccessForIngestion: 'Enabled'
    publicNetworkAccessForQuery: 'Enabled'
  }
}

output connectionString string = appi.properties.ConnectionString
```

---

## 5. Connection String vs Instrumentation Key

```mermaid
flowchart LR
    IKEY[❌ InstrumentationKey<br/>Format: GUID<br/>Deprecated 2025]
    CONN[✅ Connection String<br/>Multi-region endpoint<br/>Direkomendasikan]

    IKEY -.. ganti dengan .-> CONN

    style IKEY fill:#fecaca
    style CONN fill:#86efac
```

Contoh connection string:
```
InstrumentationKey=abcd1234-5678-90ab-cdef-1234567890ab;IngestionEndpoint=https://southeastasia-3.in.applicationinsights.azure.com/;LiveEndpoint=https://southeastasia.livediagnostics.monitor.azure.com/
```

**Simpan dengan aman** (Key Vault / App Service Settings / env var):
```bash
APPLICATIONINSIGHTS_CONNECTION_STRING="<paste>"
```

> ⚠️ Gunakan **Connection String** — InstrumentationKey saja sudah deprecated dan tidak mendukung regional endpoint.

---

## 6. Tour UI Application Insights

```mermaid
graph TD
    AI[App Insights Resource] --> Tab1[Overview]
    AI --> Tab2[Application Map]
    AI --> Tab3[Live Metrics]
    AI --> Tab4[Failures]
    AI --> Tab5[Performance]
    AI --> Tab6[Transaction Search]
    AI --> Tab7[Availability]
    AI --> Tab8[Usage]
    AI --> Tab9[Logs - KQL]
    AI --> Tab10[Workbooks]

    Tab2 -.-> Map[Topology dependency<br/>otomatis]
    Tab3 -.-> Live[1-second refresh<br/>load testing real-time]
    Tab4 -.-> Fail[Top failing operations]
    Tab5 -.-> Perf[Top slow operations]
    Tab6 -.-> Tx[End-to-end transaction view]
```

### Yang wajib Anda coba di hari pertama
1. **Live Metrics** → load test kecil → lihat RPS real-time.
2. **Application Map** → setelah aplikasi jalan beberapa menit, peta dependency muncul otomatis.
3. **Failures** → akan menonjolkan operation dengan failure rate tinggi.
4. **Logs** → coba query `requests | take 10`.

---

## 7. Kapan Pakai SDK, Kapan Pakai Auto-instrumentation?

```mermaid
flowchart TD
    Q{Platform & bahasa?} --> AppSvc[Azure App Service<br/>Node/.NET/Java/Python]
    Q --> Func[Azure Functions]
    Q --> AKS[AKS / Container]
    Q --> VM[VM / On-prem]
    Q --> Browser[Browser SPA]

    AppSvc --> Auto1[✨ Aktifkan toggle<br/>Application Insights<br/>tanpa ubah kode]
    Func --> Auto2[telemetryMode:<br/>OpenTelemetry di host.json]
    AKS --> Auto3[AKS auto-instrumentation<br/>preview]
    VM --> SDK1[Pasang Azure Monitor<br/>OpenTelemetry Distro]
    Browser --> SDK2[Application Insights<br/>JavaScript SDK]

    Auto1 --> More[Butuh kustomisasi lebih?]
    Auto2 --> More
    Auto3 --> More
    More -->|Ya| SDK1
```

> 🧠 **Rekomendasi**: mulai dengan auto-instrumentation. Pindah ke SDK / OpenTelemetry Distro saat butuh custom span, custom metric, atau enrichment.

📖 Detail: [Autoinstrumentation overview](https://learn.microsoft.com/azure/azure-monitor/app/codeless-overview)

---

## ✅ Checkpoint

- [ ] Saya berhasil membuat resource Application Insights (workspace-based).
- [ ] Saya menyalin connection string dengan benar.
- [ ] Saya tahu 5 jenis telemetri berbeda dan tabel KQL-nya.
- [ ] Saya bisa menjelaskan kapan pakai SDK vs auto-instrumentation.

## 📚 Bacaan Lanjut

- [Application Insights overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Create Application Insights resource](https://learn.microsoft.com/azure/azure-monitor/app/create-workspace-resource)
- [Connection strings](https://learn.microsoft.com/azure/azure-monitor/app/connection-strings)
- [Application Insights FAQ](https://learn.microsoft.com/azure/azure-monitor/app/application-insights-faq)

➡️ **Lanjut ke** [Modul 04 — Log Analytics & KQL Dasar](modul-04-kql-dasar.md)
