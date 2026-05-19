# 🟠 Modul 09 — Workbooks, Dashboards & Managed Grafana

> **Level:** Lanjutan · **Durasi:** ~90 menit · **Prasyarat:** Modul 04, 05

## 🎯 Tujuan Pembelajaran

1. Memahami perbedaan **Azure Dashboard**, **Workbook**, dan **Managed Grafana**.
2. Membuat workbook interaktif dengan parameter & tab.
3. Membuat dashboard yang shareable.
4. Mengintegrasikan **Azure Managed Grafana** dengan Azure Monitor + Prometheus.

---

## 1. Tiga Pilihan Visualisasi

```mermaid
flowchart TB
    AM[Azure Monitor data] --> WB[Workbooks<br/>Built-in · KQL/JSON template · Parameter]
    AM --> DB[Azure Dashboards<br/>Tile cepat · Pin from anywhere]
    AM --> GR[Azure Managed Grafana<br/>Multi-source · PromQL · Plugin ekosistem]

    WB --> Use1[Operasional & laporan internal]
    DB --> Use2[At-a-glance · status board]
    GR --> Use3[SRE · multi-cluster · ekosistem Grafana]

    style WB fill:#86efac
    style DB fill:#bfdbfe
    style GR fill:#fed7aa
```

| Fitur | Workbooks | Dashboards | Grafana |
|---|---|---|---|
| Interaktif (parameter) | ✅ | ⚠️ terbatas | ✅ |
| KQL & multi-data source | ✅ | ✅ | ✅ |
| PromQL native | ⚠️ via plugin | ❌ | ✅ |
| Templating & versioning | ✅ JSON | ✅ JSON | ✅ JSON |
| Drill-down conditional | ✅ | ❌ | ⚠️ |
| Biaya | Gratis | Gratis | Berbayar (SKU) |

---

## 2. Workbooks — Kanvas Interaktif

```mermaid
flowchart LR
    subgraph Wbk[Workbook]
        P[Parameters<br/>Subscription, Time, Service]
        Q1[Query / KQL]
        Q2[Query / KQL]
        V1[Grid Visualisasi]
        V2[Time chart]
        L[Link / Tab]
        M[Markdown teks]
    end

    P --> Q1 --> V1
    P --> Q2 --> V2
    V1 -.drill.-> L --> SubWbk[Sub-workbook]
```

### Membuat workbook
1. Azure Portal → **Monitor → Workbooks → + New**.
2. Tambah **Parameter** (mis. `TimeRange` = TimeRangePicker, `Env` = dropdown).
3. Tambah **Query** dengan KQL — referensi parameter via `{TimeRange}`.
4. Visualization: Grid, Chart, Tiles, Map.
5. **Save** → bisa di-share via RBAC.

### Contoh: workbook SLO web app
```kql
let timeRange = {TimeRange};
requests
| where timestamp > ago(timeRange)
| summarize
    total = count(),
    failed = countif(success == false),
    p95 = percentile(duration, 95)
  by bin(timestamp, {TimeRange:grain})
| extend availability = (total - failed) * 100.0 / total
| project timestamp, availability, p95
| render timechart
```

> 💡 Gunakan **Workbook Gallery** — banyak template siap pakai (App Service, AKS, Cosmos DB, Storage).

---

## 3. Azure Dashboard

```mermaid
flowchart LR
    M[Metrics Explorer] -.Pin.-> DB
    L[Log Analytics chart] -.Pin.-> DB
    W[Workbook tile] -.Pin.-> DB
    AppI[App Insights view] -.Pin.-> DB

    DB[Azure Dashboard]
    DB --> Share[Share via RBAC<br/>publish to subscription]
```

**Kapan pakai dashboard:**
- Status board NOC / TV besar.
- Snapshot harian untuk manajemen.
- Tidak butuh interaktivitas tinggi.

**Limit:**
- Maksimum 100 tile per dashboard.
- Auto-refresh terbatas (manual).
- Tidak support cross-subscription parameter (tidak fleksibel seperti workbook).

---

## 4. Managed Grafana

```mermaid
flowchart LR
    subgraph Sources["Data Sources"]
        AM[Azure Monitor]
        AMW[Azure Monitor Workspace<br/>Prometheus]
        AKS[AKS]
        DB[(SQL / Postgres)]
        Custom[Prometheus self-hosted]
    end

    Sources --> G[Azure Managed Grafana]
    G --> Dash[Dashboards]
    G --> Alert[Grafana Alerting<br/>opsional]
    G --> User[Tim SRE / DevOps]
```

### Kenapa Grafana?
- Tim sudah familiar dengan Grafana / OSS.
- Butuh **PromQL** & ekosistem dashboard publik (Grafana.com).
- Multi-cloud / multi-cluster dengan satu UI.

### Setup cepat
```bash
RG="rg-belajar-monitor"
GRAFANA="grafana-belajar"

az grafana create -g $RG -n $GRAFANA --location southeastasia

# Hubungkan Azure Monitor Workspace
AMW_ID=$(az monitor account show -g $RG -n amw-belajar --query id -o tsv)
az grafana data-source create -g $RG -n $GRAFANA --definition '{
  "name": "AzureMonitorWorkspace",
  "type": "prometheus",
  "url": "<promql-endpoint-from-AMW>",
  "access": "proxy"
}'
```

### Dashboard rekomendasi
- ID 18814 — *Kubernetes / Compute Resources / Cluster* untuk AKS.
- ID 15282 — *Azure SQL Database*.
- Import via UI: **Dashboards → New → Import** → paste ID.

---

## 5. Insights — Workbook Terkurasi Microsoft

Tersedia di menu **Monitor → Insights**:

```mermaid
mindmap
    root((Azure Monitor<br/>Insights))
        Application
            Application Insights
        Compute
            VM Insights
            VMSS Insights
        Containers
            Container Insights AKS
        Data & AI
            SQL Insights
            Cosmos DB Insights
            Azure OpenAI Insights
        Networking
            Network Insights
            Connection Monitor
        Storage
            Storage Insights
            Backup Insights
```

Insights memberi out-of-the-box experience: topology, health, performance — semuanya berbasis workbook + query yang sudah dioptimalkan Microsoft.

---

## 6. Best Practice Dashboard SRE

```mermaid
flowchart TD
    SLO[SLO Dashboard] --> R1[Availability % per service]
    SLO --> R2[Latency p50, p95, p99]
    SLO --> R3[Error budget remaining]

    Ops[Operasional Dashboard] --> O1[Top 5 slow operations]
    Ops --> O2[Top 5 failing dependencies]
    Ops --> O3[Active alerts]
    Ops --> O4[Recent deployments / activity]

    Cost[Cost & Capacity] --> C1[Daily GB ingested per workspace]
    Cost --> C2[Top tables by volume]
    Cost --> C3[Retention status]
```

**Prinsip:**
- 1 dashboard = 1 audiens (eksekutif vs on-call vs dev team).
- Maks 6–8 tile per layar.
- Tampilkan **time range** & **last refresh** dengan jelas.
- Berikan tautan ke runbook untuk setiap chart kritis.

---

## 🧪 Latihan

1. Buat workbook **"Web App Health"** dengan 2 parameter (TimeRange, AppName) dan 3 chart: availability, p95 latency, top 5 failures.
2. Pin 3 chart kunci ke **Azure Dashboard** baru bernama `db-prod-overview`.
3. (Opsional) Deploy Managed Grafana minimal-SKU dan import dashboard publik untuk AKS.

---

## ✅ Checkpoint

- [ ] Saya bisa membedakan kapan pakai Workbook, Dashboard, atau Grafana.
- [ ] Saya berhasil membuat workbook dengan parameter dinamis.
- [ ] Saya berhasil membuat dashboard yang shareable.
- [ ] Saya tahu cara import dashboard publik di Grafana.

## 📚 Bacaan Lanjut

- [Workbooks overview](https://learn.microsoft.com/azure/azure-monitor/visualize/workbooks-overview)
- [Azure Dashboards](https://learn.microsoft.com/azure/azure-portal/azure-portal-dashboards)
- [Azure Managed Grafana](https://learn.microsoft.com/azure/managed-grafana/overview)
- [Visualize Azure Monitor data — best practices](https://learn.microsoft.com/azure/azure-monitor/visualize/best-practices-visualize)
- [Azure Monitor Insights](https://learn.microsoft.com/azure/azure-monitor/insights/insights-overview)

➡️ **Lanjut ke** [Modul 10 — Arsitektur Enterprise Monitoring](modul-10-enterprise-architecture.md)
