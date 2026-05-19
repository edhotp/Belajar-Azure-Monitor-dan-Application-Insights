# 🔴 Modul 11 — Cost Optimization, Sampling & Governance

> **Level:** Ahli · **Durasi:** ~90 menit · **Prasyarat:** Modul 04, 07, 10

## 🎯 Tujuan Pembelajaran

1. Memahami model penagihan Azure Monitor Logs.
2. Mengoptimasi biaya: **table plans, commitment tiers, sampling, transformation**.
3. Menerapkan **daily cap** dan budget alert.
4. Mengaudit penggunaan dengan query KQL khusus.

---

## 1. Cara Anda Ditagih

```mermaid
flowchart TB
    subgraph Charges["Komponen Biaya"]
        Ing[Data Ingestion per GB]
        Ret[Data Retention per GB/bulan setelah retensi gratis]
        Arch[Archive per GB/bulan murah jauh]
        Restore[Restore data archived]
        Search[Search jobs]
        Met[Metrics — gratis untuk platform, basic charge untuk custom]
        Alert[Alert rules per signal per bulan]
        AI[Notification SMS/Voice per pengiriman]
    end

    Charges --> Bill[Tagihan bulanan]
```

**Pay-as-you-go vs Commitment Tier:**
| Tier | Harga relatif |
|---|---|
| Pay-as-you-go | 100% |
| 100 GB/hari | -15% |
| 200 GB/hari | -20% |
| 500 GB/hari | -25% |
| 1000 GB/hari | -28% |
| 2000 GB/hari | -30% |
| 5000 GB/hari | -32% |

> 💰 Commit hanya jika Anda **konsisten** ingest ≥ commitment. Sisa di atas commitment ditagih per GB normal.

📖 [Azure Monitor pricing](https://azure.microsoft.com/pricing/details/monitor/)

---

## 2. Table Plans — Analytics / Basic / Auxiliary

```mermaid
flowchart LR
    subgraph Plans[Tabel Plans]
        Anal[Analytics<br/>full KQL · alert · interactive]
        Basic[Basic<br/>KQL terbatas · 30 hari · lebih murah]
        Aux[Auxiliary<br/>archive-style · search job · cheapest]
    end

    Use1[Logs production critical] --> Anal
    Use2[Verbose app logs · jarang di-query] --> Basic
    Use3[Compliance · audit · 1+ tahun] --> Aux
```

| Plan | Ingestion | Retention free | Query | Alert | Cocok untuk |
|---|---|---|---|---|---|
| **Analytics** | $$ | 30 hari | Full KQL | ✅ | App logs, security |
| **Basic** | $ | 30 hari (max 30) | Subset KQL | ❌ | Debug, verbose |
| **Auxiliary** | ¢ | 30 hari | Search job | ❌ | Audit retention |

Ubah plan tabel:
```bash
az monitor log-analytics workspace table update \
  -g $RG --workspace-name $LAW \
  -n ContainerLog --plan Basic
```

---

## 3. Sampling — Kurangi Volume Tanpa Kehilangan Insight

Lihat **Modul 07** untuk konfigurasi. Strategi umum:

```mermaid
flowchart LR
    HighVol[Aplikasi 10k RPS] -->|fixed 10%| Trace[Trace di-sample]
    Trace --> Met[Metrics tetap 100%<br/>untuk alert akurat]
    Trace --> Logs[Logs trace-correlated:<br/>drop jika trace di-drop]
    Trace --> StoreCost[Cost ingest -90%]
```

> ⚠️ Sample-out trace, **JANGAN** sample metrik kunci. Andalkan metric untuk alerting akurat.

### Adaptive vs Fixed
- **Fixed-rate**: deterministik, cocok untuk planning kapasitas.
- **Rate-limited**: cap absolut, cocok untuk burst protection.

---

## 4. Transformation di Data Collection Rule

```mermaid
flowchart LR
    Src[Sumber Data] --> AMA --> DCR[Data Collection Rule]
    DCR --> T1[Filter rows]
    DCR --> T2[Drop columns sensitif]
    DCR --> T3[Project minimal kolom]
    T1 --> LAW[(Log Analytics)]
    T2 --> LAW
    T3 --> LAW
```

Contoh DCR transformation KQL:
```kql
source
| where Severity in ("Error", "Critical")  // buang Info/Warning
| project-away CustomerEmail, Password       // redact PII
| extend Region = "SEA"                      // enrich
```

> 💡 Transformation di **ingest-time** → tidak menambah biaya ingest sesuai data dropped.

---

## 5. Daily Cap & Budget Alert

```bicep
resource cap 'Microsoft.OperationalInsights/workspaces/workspacePurgePolicies' = {
  // sebagai contoh — daily cap diatur di properties workspace
}

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'law-belajar'
  properties: {
    workspaceCapping: {
      dailyQuotaGb: 50
    }
    retentionInDays: 30
  }
}
```

Buat **Cost Management Budget**:
```bash
az consumption budget create \
  --budget-name monitor-budget \
  --amount 1000 --time-grain Monthly \
  --start-date 2026-05-01 --end-date 2026-12-31 \
  --category Cost \
  --resource-group $RG \
  --notifications-enabled true \
  --contact-emails finops@example.com
```

---

## 6. KQL untuk Audit Cost

### 6.1 Volume per tabel (30 hari)
```kql
Usage
| where TimeGenerated > ago(30d)
| where IsBillable == true
| summarize GB = sum(Quantity) / 1024.0 by DataType
| order by GB desc
```

### 6.2 Volume per resource (cari noisy resource)
```kql
union withsource=Tbl *
| where TimeGenerated > ago(7d)
| where _IsBillable == true
| extend sizeKB = _BilledSize / 1024.0
| summarize GB = sum(sizeKB) / 1024.0 / 1024.0 by Tbl, _ResourceId
| order by GB desc
| take 20
```

### 6.3 Volume per Application Insights resource
```kql
union (requests), (dependencies), (traces), (exceptions), (customEvents), (pageViews)
| where timestamp > ago(7d)
| summarize GB = sum(estimate_data_size(*)) / (1024.0*1024.0*1024.0) by appName
| order by GB desc
```

### 6.4 Cek apakah daily cap terhit
```kql
Operation
| where TimeGenerated > ago(7d)
| where OperationCategory == "Data Collection Status"
| where Detail contains "OverQuota"
| project TimeGenerated, Detail
```

📖 [Analyze usage in a Log Analytics workspace](https://learn.microsoft.com/azure/azure-monitor/logs/analyze-usage)

---

## 7. Governance dengan Azure Policy

```mermaid
flowchart LR
    Policy[Azure Policy] --> P1[Deploy Diagnostic Settings<br/>untuk semua App Service]
    Policy --> P2[Deny pembuatan LAW tanpa Lock]
    Policy --> P3[Audit workspace tanpa retentionDays >= 30]
    Policy --> P4[DINE Container Insights di AKS]

    style Policy fill:#0078D4,color:#fff
```

Built-in initiatives:
- **Azure Monitor for VMs** — DINE Insights ke semua VM.
- **Enable Azure Monitor for VMSS**.
- **Deploy Diagnostic Settings to ... resources** (banyak varian).
- **Configure Microsoft Defender for Cloud monitoring**.

Tetapkan di management group untuk konsistensi enterprise.

---

## 8. Retention vs Archive Strategi

```mermaid
flowchart LR
    T0[Day 0] -->|interactive query| H[Hot Analytics<br/>0-30 hari]
    H -->|policy| W[Long-term Retention<br/>31-730 hari]
    W -->|archive plan| A[Archive<br/>731+ hari]
    A -->|search job / restore| Q[On-demand query]

    style H fill:#86efac
    style W fill:#fde68a
    style A fill:#94a3b8,color:#fff
```

Setting per tabel:
```bash
az monitor log-analytics workspace table update \
  -g $RG --workspace-name $LAW \
  -n AppRequests \
  --retention-time 90 \
  --total-retention-time 365
```

---

## 9. FinOps Loop untuk Observability

```mermaid
flowchart LR
    Inform[1. Inform<br/>dashboard cost per team] --> Optimize[2. Optimize<br/>sampling, table plan, retention]
    Optimize --> Operate[3. Operate<br/>policy, governance, automation]
    Operate --> Inform
```

**Cadence rekomendasi:**
- ☑️ Mingguan: review *Top 20 noisy resource* + alert hit *daily cap*.
- ☑️ Bulanan: review commitment tier vs actual.
- ☑️ Kuartal: audit retention & tabel plan; chargeback per team.

---

## ✅ Checkpoint

- [ ] Saya tahu beda Analytics / Basic / Auxiliary table plans.
- [ ] Saya bisa menerapkan transformation DCR untuk drop & redact data.
- [ ] Saya bisa menulis query audit GB per resource.
- [ ] Saya bisa menerapkan daily cap & budget alert.

## 📚 Bacaan Lanjut

- [Cost optimization in Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/best-practices-cost)
- [Table plans (Analytics, Basic, Auxiliary)](https://learn.microsoft.com/azure/azure-monitor/logs/data-platform-logs#table-plans)
- [Data transformations in Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-transformations)
- [Analyze usage in a Log Analytics workspace](https://learn.microsoft.com/azure/azure-monitor/logs/analyze-usage)
- [Daily cap](https://learn.microsoft.com/azure/azure-monitor/logs/daily-cap)

➡️ **Lanjut ke** [Modul 12 — Observability untuk AI Agents & Generative AI](modul-12-ai-agent-observability.md)
