# 🟡 Modul 05 — Metrics, Diagnostic Settings & Visualisasi

> **Level:** Menengah · **Durasi:** ~90 menit · **Prasyarat:** Modul 01–04

## 🎯 Tujuan Pembelajaran

1. Memahami **Azure Monitor Metrics** (platform & custom).
2. Mengaktifkan **Diagnostic Settings** untuk mengirim log/metrik ke workspace.
3. Menggunakan **Metrics Explorer** untuk eksplorasi cepat.
4. Mengintegrasikan **Prometheus metrics** untuk workload Kubernetes.

---

## 1. Apa itu Metrics di Azure Monitor?

```mermaid
flowchart LR
    subgraph Types["3 Tipe Metrik"]
        PM[Platform Metrics<br/>otomatis, gratis<br/>retensi 93 hari]
        CM[Custom Metrics<br/>via OTel / SDK / API]
        PR[Prometheus Metrics<br/>via Azure Monitor managed Prometheus<br/>retensi 18 bulan]
    end

    PM --> Met[(Azure Monitor<br/>Metrics Store<br/>time-series)]
    CM --> Met
    PR --> AMWS[(Azure Monitor<br/>Workspace)]

    Met --> Exp[Metrics Explorer]
    Met --> Alt[Metric Alerts]
    AMWS --> Graf[Grafana / PromQL]
```

### Karakteristik metric vs log
| Aspek | Metrics | Logs |
|---|---|---|
| Struktur | Time-series numerik | Event semi-terstruktur |
| Latency ingest | Mendekati real-time (1 menit) | 1–5 menit |
| Query | PromQL / Metric API | KQL |
| Cocok untuk | Alert SLI/SLO, dashboard | Investigasi, audit |
| Sampling | ❌ Tidak pernah | ✅ Bisa di-sample |

---

## 2. Platform Metrics

Semua Azure resource otomatis menerbitkan **platform metrics** gratis. Contoh untuk **App Service**:
- `CpuPercentage`, `MemoryPercentage`
- `Http2xx`, `Http5xx`, `RequestCount`
- `AverageResponseTime`

### Membuka Metrics Explorer
1. Pilih resource (App Service, VM, Cosmos DB, …).
2. Klik menu **Metrics**.
3. Tambahkan metric → atur agregasi (Avg, Max, Sum, P95).
4. *Pin to dashboard* atau *Create alert rule*.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant ME as Metrics Explorer
    participant Store as Metrics Store
    U->>ME: Pilih resource & metric
    ME->>Store: Query time-series
    Store-->>ME: Data points
    ME->>U: Render chart
    U->>ME: Apply splitting (mis. by instance)
    ME->>U: Multi-series chart
```

---

## 3. Diagnostic Settings — Wajib Diaktifkan!

Platform metrics gratis, **tapi resource logs TIDAK terkirim ke workspace sampai Anda set Diagnostic Settings**.

```mermaid
flowchart LR
    Res[Azure Resource<br/>contoh: App Service] -->|tidak otomatis| Logs[Resource Logs<br/>HTTPLogs, ConsoleLogs, AuditLogs, ...]
    Logs -.->|Diagnostic Settings| Dest1[(Log Analytics<br/>Workspace)]
    Logs -.->|Diagnostic Settings| Dest2[(Storage Account<br/>arsip murah)]
    Logs -.->|Diagnostic Settings| Dest3[Event Hub<br/>stream ke SIEM]

    style Logs fill:#fde68a
```

### Set lewat Azure CLI
```bash
RG="rg-belajar-monitor"
APP="webapp-belajar"
LAW_ID=$(az monitor log-analytics workspace show -g $RG -n law-belajar-monitor --query id -o tsv)
APP_ID=$(az webapp show -g $RG -n $APP --query id -o tsv)

az monitor diagnostic-settings create \
  --name "to-law" \
  --resource $APP_ID \
  --workspace $LAW_ID \
  --logs   '[{"categoryGroup":"allLogs","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'
```

### Set lewat Bicep
```bicep
param appResourceId string
param workspaceId string

resource ds 'Microsoft.Insights/diagnosticSettings@2021-05-01-preview' = {
  name: 'to-law'
  scope: resourceId('Microsoft.Web/sites', last(split(appResourceId, '/')))
  properties: {
    workspaceId: workspaceId
    logs: [{ categoryGroup: 'allLogs', enabled: true }]
    metrics: [{ category: 'AllMetrics', enabled: true }]
  }
}
```

> 💡 Gunakan **Azure Policy** `Deploy Diagnostic Settings` agar otomatis dipasang ke seluruh subscription.

---

## 4. Custom Metrics via OpenTelemetry

```mermaid
flowchart LR
    Code[Aplikasi Anda] --> Meter[OTel Meter]
    Meter -->|Counter, Gauge, Histogram| Exp[Azure Monitor Exporter]
    Exp --> AI[(Application Insights)]
    AI --> Met[Metrics Explorer]
```

Contoh C# (.NET):
```csharp
using System.Diagnostics.Metrics;

var meter = new Meter("ShopApi", "1.0");
var checkoutCounter = meter.CreateCounter<long>("checkout.completed");
var cartValueHist  = meter.CreateHistogram<double>("cart.value");

// Pada handler checkout
checkoutCounter.Add(1, new KeyValuePair<string, object?>("payment", "credit_card"));
cartValueHist.Record(totalValue);
```

Lihat di Metrics Explorer → namespace **azure.applicationinsights** → metric `checkout.completed`.

---

## 5. Prometheus & Azure Monitor Workspace

Untuk workload Kubernetes / OpenTelemetry-native, gunakan **Azure Monitor managed service for Prometheus**.

```mermaid
flowchart LR
    subgraph AKS[AKS Cluster]
        Pod[Pods<br/>expose /metrics]
        Scraper[AMA + ME-Prometheus<br/>add-on]
    end
    Pod --> Scraper
    Scraper -->|Remote Write| AMWS[(Azure Monitor Workspace)]
    AMWS --> Graf[Managed Grafana<br/>PromQL]
    AMWS --> Alert[Prometheus Alert Rules]
```

Aktifkan via CLI:
```bash
az aks update -g $RG -n my-aks \
  --enable-azure-monitor-metrics \
  --azure-monitor-workspace-resource-id $AMWS_ID \
  --grafana-resource-id $GRAFANA_ID
```

Contoh PromQL:
```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

---

## 6. Activity Log — Audit Plane

```mermaid
flowchart LR
    Op[Operasi di Subscription<br/>create, delete, role assign] --> Act[(Activity Log<br/>retensi 90 hari otomatis)]
    Act -.Diagnostic Settings.-> LAW[(Log Analytics)]
    Act -.-> Sentinel[Microsoft Sentinel]
```

Query KQL:
```kql
AzureActivity
| where TimeGenerated > ago(7d)
| where OperationNameValue endswith "delete"
| project TimeGenerated, Caller, ResourceId, ActivityStatusValue
| top 50 by TimeGenerated desc
```

---

## 7. Hands-on: Membuat Dashboard Mini

1. **Metrics Explorer** → pilih App Service → `Http5xx` (Sum), splitting by `Instance` → **Pin to dashboard**.
2. Buat **second tile**: `AverageResponseTime` (Avg) per `Instance`.
3. Buat **third tile** dari KQL:
   ```kql
   requests
   | where timestamp > ago(1h)
   | summarize p95 = percentile(duration, 95) by bin(timestamp, 1m)
   | render timechart
   ```
   → **Pin to dashboard**.
4. Atur range global 1 hour → Anda sudah punya dashboard SLO mini.

---

## ✅ Checkpoint

- [ ] Saya bisa membuka Metrics Explorer dan menambah splitting.
- [ ] Saya berhasil mengkonfigurasi Diagnostic Settings → workspace.
- [ ] Saya tahu bagaimana mengirim custom metric via OpenTelemetry.
- [ ] Saya tahu kapan menggunakan Prometheus + Azure Monitor Workspace.

## 📚 Bacaan Lanjut

- [Azure Monitor Metrics overview](https://learn.microsoft.com/azure/azure-monitor/essentials/data-platform-metrics)
- [Diagnostic settings](https://learn.microsoft.com/azure/azure-monitor/essentials/diagnostic-settings)
- [Azure Monitor managed service for Prometheus](https://learn.microsoft.com/azure/azure-monitor/essentials/prometheus-metrics-overview)
- [Activity log](https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log)

➡️ **Lanjut ke** [Modul 06 — Alerts, Action Groups & Smart Detection](modul-06-alerts-action-groups.md)
