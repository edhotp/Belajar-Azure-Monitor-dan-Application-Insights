# 🔴 Modul 10 — Arsitektur Enterprise Monitoring

> **Level:** Ahli · **Durasi:** ~2 jam · **Prasyarat:** Semua modul sebelumnya

## 🎯 Tujuan Pembelajaran

1. Merancang **landing zone monitoring** ala Cloud Adoption Framework.
2. Memilih jumlah & lokasi workspace dengan tepat.
3. Memahami **dedicated cluster** dan kapan dipakai.
4. Mengintegrasikan dengan **Microsoft Sentinel**, **ITSM**, **multi-cloud**.

---

## 1. Enterprise Monitoring Architecture (CAF)

Diagram referensi resmi Microsoft:

```mermaid
flowchart TB
    subgraph SubMgmt["Management Subscription"]
        LAW1[(Log Analytics Workspace<br/>region East US)]
        LAW2[(Log Analytics Workspace<br/>region SEA)]
        AMW1[(Azure Monitor Workspace<br/>Prometheus)]
        Rules[Alert Rules<br/>Action Groups]
        Wbk[Workbooks]
        Graf[Managed Grafana]
        SOC[Microsoft Sentinel]
    end

    subgraph SubProd["Production Subscriptions"]
        ResP[Resources<br/>App Service · AKS · DB]
    end
    subgraph SubDev["Dev/Test Subscriptions"]
        ResD[Resources]
    end
    subgraph OnPrem["On-prem / Multi-cloud (via Arc)"]
        VMOP[VMs]
        K8sOP[Kubernetes]
    end

    ResP -- Diagnostic Settings + AMA --> LAW1
    ResP -- Diagnostic Settings + AMA --> LAW2
    ResD --> LAW2
    VMOP -- AMA --> LAW1
    K8sOP -- AMA + Prom add-on --> AMW1
    K8sOP -- Container Insights --> LAW1

    LAW1 --> Rules
    LAW1 --> Wbk
    AMW1 --> Graf
    AMW1 --> Rules
    LAW1 --> SOC

    Rules --> Webhook[ITSM connector<br/>ServiceNow]
    Rules --> Email[Email/SMS/Teams]
```

📖 [Enterprise monitoring architecture](https://learn.microsoft.com/azure/azure-monitor/fundamentals/enterprise-monitoring-architecture)

---

## 2. Prinsip Desain

```mermaid
mindmap
    root((Prinsip<br/>Desain<br/>Monitoring))
        Subscription democratization
            Management subscription terpisah
            Per-business-unit subscription
        Data sovereignty
            Workspace di region data berada
            Compliance HIPAA, PCI, GDPR
        Cost efficiency
            Commitment tier
            Dedicated cluster jika 100 GB/hari
            Basic table plan untuk log volume tinggi tapi jarang di-query
        Centralisasi alerting
            Alert rules di management subscription
            Action groups bersama
        RBAC granular
            Workspace-level + Table-level + Row-level
        High availability
            Replikasi workspace cross-region preview
            Backup ke storage
```

---

## 3. Workspace Design Patterns

```mermaid
flowchart LR
    subgraph P1["Pattern A — Centralized"]
        OneLAW[(Single LAW)]
        AppA --> OneLAW
        AppB --> OneLAW
        AppC --> OneLAW
    end

    subgraph P2["Pattern B — Federated"]
        BUlaw[(Per Business Unit)]
        AppA2 --> BUlaw
        AppB2 --> OtherLAW[(BU 2 LAW)]
    end

    subgraph P3["Pattern C — Regional"]
        EUlaw[(LAW EU)]
        USlaw[(LAW US)]
        ASlaw[(LAW APAC)]
    end

    style P1 fill:#bfdbfe
    style P2 fill:#fde68a
    style P3 fill:#fbcfe8
```

### Matrix keputusan
| Kriteria | Centralized | Federated | Regional |
|---|---|---|---|
| Kemudahan query lintas service | ✅ | ⚠️ pakai `workspace()` | ⚠️ |
| RBAC isolasi tim | ❌ | ✅ | ⚠️ |
| Egress cost cross-region | ⚠️ | ⚠️ | ✅ |
| Compliance data residency | ❌ | ⚠️ | ✅ |
| Operasional simpel | ✅ | ❌ | ⚠️ |

> 🧠 Pendekatan paling umum: **Regional + per-environment workspace**, dengan dedicated SOC workspace untuk Sentinel.

---

## 4. Dedicated Cluster

Jika satu region mengingest **≥ 100 GB/hari**, gabungkan beberapa workspace ke **dedicated cluster**:

```mermaid
flowchart LR
    LAW1[(LAW App A)] --> DC[(Dedicated Cluster)]
    LAW2[(LAW App B)] --> DC
    LAW3[(LAW Sentinel)] --> DC
    DC --> Benefit[💰 Commitment tier 500/1000/2000/5000 GB<br/>🔐 Customer-managed keys<br/>🌐 Cross-workspace query lebih cepat<br/>📦 Capacity reservation predictable]
```

Setup:
```bash
az monitor log-analytics cluster create \
  -g $RG -n cluster-belajar \
  --sku-name CapacityReservation \
  --capacity 500

# Link workspace ke cluster
az monitor log-analytics workspace linked-storage create ...
```

---

## 5. RBAC & Security Layer

```mermaid
flowchart TB
    subgraph Workspace[Log Analytics Workspace]
        WACL{Workspace-level RBAC}
        TACL{Table-level RBAC}
        RLS{Row-level Security<br/>via Functions}
    end

    User1[Dev Team A] --> WACL --> ReadA[Read access ke LAW]
    User2[SOC Analyst] --> WACL --> ReadSec[Read SecurityEvent saja]
    User2 --> TACL
    User3[Customer X Operator] --> RLS --> CustomerRows[Hanya rows dengan TenantId=X]
```

**Roles bawaan:**
- `Log Analytics Reader` — read workspace.
- `Log Analytics Contributor` — manage.
- `Monitoring Reader` / `Monitoring Contributor` — alerts & actions.
- `Application Insights Component Contributor`.

**Resource-context vs workspace-context:**
- Default: user butuh akses ke workspace.
- **Use Azure RBAC**: user dengan akses ke resource boleh lihat log resource itu tanpa akses workspace.

Aktifkan di workspace:
```bash
az monitor log-analytics workspace update -g $RG -n $LAW \
  --query-access-mode "ResourceOrWorkspacePermissions"
```

---

## 6. Integrasi dengan Microsoft Sentinel

```mermaid
flowchart LR
    LAW[(Log Analytics Workspace)] --> Sen[Microsoft Sentinel<br/>SIEM + SOAR]
    Sen --> Hunt[Hunting Queries KQL]
    Sen --> Inc[Incidents]
    Sen --> Pb[Playbooks Logic Apps]
    Sen --> UEBA[UEBA + ML]
```

> 📌 Sentinel **menumpang** di Log Analytics workspace yang sama (jika diinginkan). Biaya Sentinel ≠ biaya LA — keduanya ditagih terpisah.

---

## 7. Integrasi ITSM & Notifikasi

```mermaid
flowchart LR
    Alert[Azure Monitor Alert] --> CommonSchema[Common Alert Schema]
    CommonSchema --> CN1[ServiceNow]
    CommonSchema --> CN2[BMC Helix]
    CommonSchema --> CN3[Jira via webhook]
    CommonSchema --> CN4[PagerDuty / Opsgenie]
    CommonSchema --> CN5[Microsoft Teams<br/>Adaptive Card]
```

- **ITSM Connector** (deprecated 2026) → migrasi ke **Secure Webhook + Workflow**.
- **Logic Apps** + Common Alert Schema = solusi serbaguna.

---

## 8. Multi-cloud & Hybrid via Azure Arc

```mermaid
flowchart TB
    subgraph Azure[Azure]
        AM[Azure Monitor]
    end

    subgraph AWS[AWS]
        EC2[EC2 instance<br/>+ Arc Agent + AMA]
    end
    subgraph GCP[GCP]
        GCE[GCE instance<br/>+ Arc Agent + AMA]
    end
    subgraph OnPrem[On-prem DC]
        VM[Bare metal / VM<br/>+ Arc Agent + AMA]
        K8s[Kubernetes<br/>+ Arc-enabled]
    end

    EC2 --> AM
    GCE --> AM
    VM --> AM
    K8s --> AM

    AM --> Single[Single pane of glass<br/>Workbook · Alert · KQL lintas environment]
```

---

## 9. High Availability & DR Strategi

| Sumber kegagalan | Mitigasi |
|---|---|
| Region outage | Workspace replikasi (preview) ATAU multi-region workspace + cross-workspace query |
| Workspace accidentally deleted | RBAC ketat + Lock `CanNotDelete` + export ke Storage |
| Diagnostic Settings drift | Azure Policy `DeployIfNotExists` |
| Cost runaway | Daily cap + Budget alert + Workbook usage |

```bicep
resource lock 'Microsoft.Authorization/locks@2020-05-01' = {
  name: 'cannot-delete'
  scope: law
  properties: { level: 'CanNotDelete' }
}
```

---

## 10. Health Models (Azure Monitor)

Konsep baru: **Azure Monitor Health Models** memungkinkan menggabungkan banyak signal menjadi *health states* per service.

```mermaid
flowchart LR
    M1[Metric A] --> Eval{Health Logic}
    M2[Metric B] --> Eval
    L1[Log query] --> Eval
    T1[Availability test] --> Eval
    Eval --> H[Service Health<br/>🟢 Healthy / 🟡 Degraded / 🔴 Critical]
    H --> Roll[Aggregated to Workload Health]
```

📖 [Azure Monitor health models](https://learn.microsoft.com/azure/azure-monitor/health-models/overview)

---

## ✅ Checkpoint

- [ ] Saya bisa mendesain landing zone monitoring multi-subscription.
- [ ] Saya tahu kapan menggunakan dedicated cluster.
- [ ] Saya bisa menerapkan RBAC table-level & resource-context.
- [ ] Saya tahu strategi multi-cloud monitoring via Azure Arc.

## 📚 Bacaan Lanjut

- [Enterprise monitoring architecture](https://learn.microsoft.com/azure/azure-monitor/fundamentals/enterprise-monitoring-architecture)
- [Workspace design](https://learn.microsoft.com/azure/azure-monitor/logs/workspace-design)
- [Dedicated clusters](https://learn.microsoft.com/azure/azure-monitor/logs/logs-dedicated-clusters)
- [Manage access to workspaces](https://learn.microsoft.com/azure/azure-monitor/logs/manage-access)
- [Azure Monitor Baseline Alerts (AMBA)](https://aka.ms/amba)
- [Azure landing zone — Management & monitoring](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/management)

➡️ **Lanjut ke** [Modul 11 — Cost Optimization, Sampling & Governance](modul-11-cost-governance.md)
