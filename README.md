# 📚 Belajar Azure Monitor & Application Insights — dari Pemula ke Ahli

Seri pembelajaran terstruktur untuk menguasai **observability** di Microsoft Azure menggunakan **Azure Monitor** dan **Application Insights**. Materi disusun dari level dasar hingga ekspert, lengkap dengan diagram arsitektur (Mermaid), contoh KQL, contoh kode OpenTelemetry, dan rujukan langsung ke [Microsoft Learn](https://learn.microsoft.com/azure/azure-monitor/).

> ⏱️ **Estimasi total pembelajaran:** 4–6 minggu (belajar mandiri, 1–2 jam/hari)
> 🎯 **Tujuan akhir:** Mampu merancang, mengimplementasi, dan mengoperasikan platform observability skala enterprise di Azure.

---

## 🗺️ Peta Pembelajaran

```mermaid
flowchart LR
    A[🟢 PEMULA<br/>Modul 01-03] --> B[🟡 MENENGAH<br/>Modul 04-06]
    B --> C[🟠 LANJUTAN<br/>Modul 07-09]
    C --> D[🔴 AHLI<br/>Modul 10-12]

    A -.-> A1[Konsep Observability]
    A -.-> A2[Azure Monitor Basics]
    A -.-> A3[Application Insights Basics]

    B -.-> B1[KQL & Log Analytics]
    B -.-> B2[Metrics & Visualisasi]
    B -.-> B3[Alerts & Action Groups]

    C -.-> C1[OpenTelemetry & Distributed Tracing]
    C -.-> C2[Workbooks & Dashboards]
    C -.-> C3[Auto-instrumentation]

    D -.-> D1[Enterprise Architecture]
    D -.-> D2[Cost Optimization & Governance]
    D -.-> D3[AI/Agent Observability]

    style A fill:#22c55e,color:#fff
    style B fill:#eab308,color:#fff
    style C fill:#f97316,color:#fff
    style D fill:#ef4444,color:#fff
```

---

## 📖 Daftar Modul

### 🟢 Level Pemula — *Fondasi*
| # | Modul | Topik Utama | Durasi |
|---|---|---|---|
| 01 | [Pengantar Observability & Azure Monitor](modul-01-pengantar-observability.md) | Pillars of observability, peran Azure Monitor | 60 menit |
| 02 | [Arsitektur & Data Platform Azure Monitor](modul-02-arsitektur-azure-monitor.md) | Logs, Metrics, Workspaces, sumber data | 90 menit |
| 03 | [Pengenalan Application Insights](modul-03-pengenalan-application-insights.md) | APM, workspace-based AI, connection string | 90 menit |

### 🟡 Level Menengah — *Analisis & Aksi*
| # | Modul | Topik Utama | Durasi |
|---|---|---|---|
| 04 | [Log Analytics & KQL Dasar](modul-04-kql-dasar.md) | Operator KQL, filter, agregasi, joins | 2 jam |
| 05 | [Metrics, Diagnostic Settings & Visualisasi](modul-05-metrics-diagnostik.md) | Platform metrics, custom metrics, Metrics Explorer | 90 menit |
| 06 | [Alerts, Action Groups & Smart Detection](modul-06-alerts-action-groups.md) | Metric/log/activity-log alerts, processing rules | 2 jam |

### 🟠 Level Lanjutan — *Instrumentasi & Diagnostik Mendalam*
| # | Modul | Topik Utama | Durasi |
|---|---|---|---|
| 07 | [Instrumentasi Aplikasi dengan OpenTelemetry](modul-07-opentelemetry-instrumentasi.md) | Azure Monitor OTel Distro, custom telemetry | 2 jam |
| 08 | [Distributed Tracing & Application Map](modul-08-distributed-tracing.md) | Trace propagation, sampling, end-to-end transaksi | 2 jam |
| 09 | [Workbooks, Dashboards & Managed Grafana](modul-09-workbooks-dashboard.md) | Visualisasi interaktif, kolaborasi tim | 90 menit |

### 🔴 Level Ahli — *Enterprise Scale & Specialisasi*
| # | Modul | Topik Utama | Durasi |
|---|---|---|---|
| 10 | [Arsitektur Enterprise Monitoring](modul-10-enterprise-architecture.md) | Workspace design, hub-spoke, multi-tenant, dedicated cluster | 2 jam |
| 11 | [Cost Optimization, Sampling & Governance](modul-11-cost-governance.md) | Commitment tiers, table plans, retention, RBAC | 90 menit |
| 12 | [Observability untuk AI Agents & Generative AI](modul-12-ai-agent-observability.md) | Foundry, tokens, latency, quality scoring | 2 jam |

---

## 🧑‍💻 Prasyarat

- Akun Azure aktif ([gratis 30 hari](https://azure.microsoft.com/free/))
- Azure CLI ≥ 2.60 atau Azure Portal
- Pengalaman dasar dengan cloud computing
- Untuk modul 07+: pemahaman dasar bahasa pemrograman (.NET / Python / Node.js / Java)

## 🎓 Rekomendasi Jalur Belajar

```mermaid
flowchart TD
    Start([Mulai]) --> Q1{Latar belakang Anda?}
    Q1 -->|Developer aplikasi| Path1[01 → 03 → 07 → 08 → 04 → 06 → 09]
    Q1 -->|SRE / DevOps / Ops| Path2[01 → 02 → 04 → 05 → 06 → 10 → 11]
    Q1 -->|Arsitek Cloud| Path3[01 → 02 → 10 → 11 → 09 → 06 → 12]
    Q1 -->|Data / AI Engineer| Path4[01 → 03 → 04 → 07 → 12 → 09]

    Path1 --> Cert[🏆 Sertifikasi terkait:<br/>AZ-204, AZ-400]
    Path2 --> Cert
    Path3 --> Cert2[🏆 Sertifikasi terkait:<br/>AZ-305, AZ-400]
    Path4 --> Cert3[🏆 Sertifikasi terkait:<br/>AI-102, DP-203]
```

## 📚 Sumber Rujukan Utama

- [Azure Monitor overview (MS Learn)](https://learn.microsoft.com/azure/azure-monitor/fundamentals/overview)
- [Application Insights overview (MS Learn)](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Azure Monitor data platform](https://learn.microsoft.com/azure/azure-monitor/fundamentals/data-platform)
- [Enterprise monitoring architecture](https://learn.microsoft.com/azure/azure-monitor/fundamentals/enterprise-monitoring-architecture)
- [Kusto Query Language reference](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
- [Azure Well-Architected Framework — Operational Excellence](https://learn.microsoft.com/azure/well-architected/operational-excellence/observability)

## ✅ Checklist Kemajuan

- [ ] Modul 01 — Pengantar Observability
- [ ] Modul 02 — Arsitektur Azure Monitor
- [ ] Modul 03 — Pengenalan Application Insights
- [ ] Modul 04 — KQL Dasar
- [ ] Modul 05 — Metrics & Diagnostic Settings
- [ ] Modul 06 — Alerts & Action Groups
- [ ] Modul 07 — OpenTelemetry Instrumentasi
- [ ] Modul 08 — Distributed Tracing
- [ ] Modul 09 — Workbooks & Dashboard
- [ ] Modul 10 — Enterprise Architecture
- [ ] Modul 11 — Cost & Governance
- [ ] Modul 12 — AI Agent Observability

---

## ⚠️ Disclaimer

> **Materi pembelajaran ini disusun untuk tujuan edukasi dan pengembangan diri.**

- Repository ini **bukan merupakan dokumentasi resmi** dari Microsoft Corporation atau tim produk Azure. Penulis **tidak berafiliasi** dengan Microsoft. Nama produk seperti *Azure*, *Azure Monitor*, *Application Insights*, *Log Analytics*, *Microsoft Foundry*, dan *Azure OpenAI* adalah merek dagang milik **Microsoft Corporation**.
- Seluruh contoh kode, query KQL, diagram arsitektur, dan konfigurasi disediakan **sebagaimana adanya (*AS IS*) tanpa garansi apa pun**, baik tersurat maupun tersirat. Selalu uji coba di lingkungan non-produksi (dev/test) sebelum diterapkan ke produksi.
- **Harga, kuota, batas layanan (service limits), dan API Azure dapat berubah sewaktu-waktu** tanpa pemberitahuan. Selalu rujuk ke [Microsoft Learn](https://learn.microsoft.com/azure/) dan halaman [pricing Azure Monitor](https://azure.microsoft.com/pricing/details/monitor/) untuk informasi paling mutakhir.
- Penulis dan kontributor **tidak bertanggung jawab** atas biaya tak terduga, kehilangan data, downtime, atau insiden operasional yang timbul dari penggunaan materi ini. Pertimbangkan untuk mengatur **budget alerts** dan **cost caps** pada subscription Azure Anda sebelum melakukan eksperimen berskala besar.
- Konten dapat mengandung kesalahan, ketidaksesuaian versi, atau informasi yang telah usang. **Kontribusi, koreksi, dan saran perbaikan** melalui *Issue* atau *Pull Request* sangat diterima.
- Gunakan materi ini dengan **risiko Anda sendiri** (*use at your own risk*).

_Terakhir diperbarui: Mei 2026_

---

> 💡 *Setiap modul dapat dipelajari mandiri, tapi sangat disarankan mengikuti urutan untuk pembangunan konsep yang utuh.*
