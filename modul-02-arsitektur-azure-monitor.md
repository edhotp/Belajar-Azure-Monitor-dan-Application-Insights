# 🟢 Modul 02 — Arsitektur & Data Platform Azure Monitor

> **Level:** Pemula · **Durasi:** ~90 menit · **Prasyarat:** Modul 01

## 🎯 Tujuan Pembelajaran

1. Menjelaskan arsitektur end-to-end Azure Monitor.
2. Membedakan **Log Analytics Workspace** dan **Azure Monitor Workspace**.
3. Memahami jenis-jenis sumber data: platform logs/metrics, activity log, resource logs, custom data.
4. Membuat Log Analytics workspace pertama.

---

## 1. Arsitektur Azure Monitor — Bird's-eye View

```mermaid
flowchart TB
    subgraph Sources["🌐 SUMBER DATA"]
        direction TB
        AppT[Telemetri Aplikasi<br/>SDK / OpenTelemetry]
        OS[Guest OS<br/>VM / VMSS / Arc]
        AzRes[Azure Resources<br/>Diagnostic Settings]
        Sub[Subscription<br/>Activity Log]
        Tenant[Tenant<br/>Entra ID logs]
        K8s[Kubernetes<br/>AKS / Arc]
        Ext[External / Custom<br/>Logs Ingestion API]
    end

    subgraph Collection["🚚 LAYER PENGUMPULAN"]
        DCR[Data Collection Rules<br/>DCR]
        AMA[Azure Monitor Agent<br/>AMA]
        OTel[OpenTelemetry Distro]
        DS[Diagnostic Settings]
    end

    subgraph DataPlatform["💾 DATA PLATFORM"]
        LAW[(Log Analytics Workspace<br/>Logs / Traces<br/><b>KQL</b>)]
        AMWS[(Azure Monitor Workspace<br/>Prometheus Metrics<br/><b>PromQL</b>)]
        PMS[(Platform Metrics Store<br/>Time-series numerik)]
    end

    subgraph Consume["⚙️ FITUR & KONSUMSI"]
        AppI[Application Insights]
        Insights[Insights<br/>VM / Container / App]
        Wkbk[Workbooks]
        Graf[Managed Grafana]
        Met[Metrics Explorer]
        Alerts[Alerts &<br/>Action Groups]
        Sentinel[Microsoft<br/>Sentinel SIEM]
        Logic[Logic Apps /<br/>Functions]
    end

    AppT --> OTel --> LAW
    OS --> AMA --> DCR --> LAW
    AzRes --> DS --> LAW
    AzRes --> DS --> PMS
    Sub --> LAW
    Tenant --> LAW
    K8s --> AMA --> LAW
    K8s --> AMWS
    Ext --> LAW

    LAW --> AppI
    LAW --> Insights
    LAW --> Wkbk
    LAW --> Alerts
    LAW --> Sentinel
    AMWS --> Graf
    AMWS --> Met
    AMWS --> Alerts
    PMS --> Met
    PMS --> Alerts
    Alerts --> Logic
```

---

## 2. Dua Workspace, Dua Bahasa Query

```mermaid
graph LR
    subgraph LAW["Log Analytics Workspace"]
        L1[Logs]
        L2[Traces]
        L3[Custom logs]
        L4[Application Insights data]
        L5{{KQL}}
    end

    subgraph AMWS["Azure Monitor Workspace"]
        M1[Prometheus metrics]
        M2[OpenTelemetry metrics]
        M3{{PromQL}}
    end

    style LAW fill:#dbeafe
    style AMWS fill:#fef3c7
    style L5 fill:#0078D4,color:#fff
    style M3 fill:#f59e0b,color:#fff
```

| Aspek | Log Analytics Workspace | Azure Monitor Workspace |
|---|---|---|
| Tipe data | Logs, traces (semi-terstruktur) | Time-series metrics (numerik) |
| Query language | **KQL** (Kusto) | **PromQL** |
| Cocok untuk | Investigasi, audit, diagnostic | Dashboard real-time, SLI/SLO |
| Retensi default | 30 hari (extensible 12 tahun) | 18 bulan |
| Konsumen utama | Log Analytics UI, Workbooks, Sentinel | Grafana, Metrics Explorer |

> 📌 Meskipun namanya mirip, keduanya adalah **resource Azure terpisah** dengan data store berbeda.

---

## 3. Jenis Sumber Data Azure Monitor

```mermaid
mindmap
  root((Azure Monitor<br/>Data Sources))
    Aplikasi
      Application Insights SDK
      OpenTelemetry Distro
      Auto-instrumentation
    Infrastruktur
      Azure Monitor Agent
      Diagnostic Extension
      Container Insights
    Azure Platform
      Diagnostic Settings
      Activity Log
      Resource Logs
      Platform Metrics
    Tenant & Identity
      Entra ID sign-in logs
      Audit logs
    Custom
      Logs Ingestion API
      Data Collector API legacy
      Logstash plugin
    Hybrid / Multi-cloud
      Azure Arc
      AWS CloudWatch
      GCP Logging
```

### Tingkatan sumber log
| Sumber | Cakupan | Aktivasi |
|---|---|---|
| **Activity Log** | Subscription | Otomatis, gratis 90 hari |
| **Resource Log** | Per resource (App Service, Storage, dll) | **Diagnostic Settings** wajib di-set |
| **Guest OS Log** | VM, VMSS | Memerlukan AMA + DCR |
| **Application telemetry** | Aplikasi | SDK / OpenTelemetry |
| **Custom log** | Apapun via REST/API | Logs Ingestion API |

---

## 4. Alur Data: Dari VM ke Alert

```mermaid
sequenceDiagram
    autonumber
    participant App as Aplikasi di VM
    participant AMA as Azure Monitor Agent
    participant DCR as Data Collection Rule
    participant LAW as Log Analytics Workspace
    participant Rule as Log Alert Rule
    participant AG as Action Group
    participant Eng as Engineer

    App->>AMA: Tulis log ke syslog
    AMA->>DCR: Baca aturan filter & transform
    DCR->>LAW: Kirim ke tabel Syslog
    Rule->>LAW: Jalankan KQL setiap 5 menit
    LAW-->>Rule: Hasil melebihi threshold
    Rule->>AG: Picu alert
    AG->>Eng: Kirim email + SMS + webhook
```

---

## 5. Hands-on: Membuat Log Analytics Workspace

### Lewat Azure CLI

```bash
# Variabel
RG="rg-belajar-monitor"
LOC="southeastasia"
LAW="law-belajar-monitor"

# Buat resource group
az group create --name $RG --location $LOC

# Buat Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group $RG \
  --workspace-name $LAW \
  --location $LOC \
  --sku PerGB2018 \
  --retention-time 30
```

### Lewat Bicep (deklaratif & repeatable)

```bicep
param location string = resourceGroup().location
param workspaceName string = 'law-belajar-monitor'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: { name: 'PerGB2018' }
    retentionInDays: 30
    features: { enableLogAccessUsingOnlyResourcePermissions: true }
  }
}

output workspaceId string = law.id
```

### Verifikasi
```bash
az monitor log-analytics workspace show -g $RG -n $LAW --query "id" -o tsv
```

---

## 6. Best Practice Awal Workspace Design

```mermaid
flowchart TD
    Q[Berapa workspace yang saya butuhkan?] --> Q1{Satu region?}
    Q1 -->|Ya| Q2{Satu tim?}
    Q1 -->|Tidak — multi-region| MultiR[Workspace per region<br/>untuk hindari egress cost]
    Q2 -->|Ya| Single[1 Workspace cukup]
    Q2 -->|Tidak — multi-tim/regulated| Multi[Workspace per environment<br/>atau per business unit]

    MultiR --> Cross[Gunakan Cross-workspace query]
    Multi --> RBAC[Atur RBAC granular<br/>Table-level + Row-level]
```

**Rule of thumb:**
- ✅ Pisahkan berdasarkan **kepemilikan data** & **regulasi**, bukan per aplikasi.
- ✅ Gunakan satu workspace per region untuk hindari biaya egress.
- ✅ Gunakan workspace terpisah untuk **Microsoft Sentinel** jika perlu retensi panjang & RBAC SOC.

📖 Detail: [Design a Log Analytics workspace architecture](https://learn.microsoft.com/azure/azure-monitor/logs/workspace-design)

---

## ✅ Checkpoint

- [ ] Saya bisa menggambar arsitektur Azure Monitor dari sumber hingga alert.
- [ ] Saya tahu perbedaan Log Analytics Workspace vs Azure Monitor Workspace.
- [ ] Saya bisa menyebut 4 sumber data berbeda.
- [ ] Saya berhasil membuat Log Analytics workspace via CLI atau Bicep.

## 📚 Bacaan Lanjut

- [Azure Monitor data platform](https://learn.microsoft.com/azure/azure-monitor/fundamentals/data-platform)
- [Log Analytics workspace overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)
- [Azure Monitor workspace overview](https://learn.microsoft.com/azure/azure-monitor/essentials/azure-monitor-workspace-overview)
- [Azure Monitor Agent overview](https://learn.microsoft.com/azure/azure-monitor/agents/azure-monitor-agent-overview)

➡️ **Lanjut ke** [Modul 03 — Pengenalan Application Insights](modul-03-pengenalan-application-insights.md)
