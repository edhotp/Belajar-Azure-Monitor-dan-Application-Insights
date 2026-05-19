# 🟢 Modul 01 — Pengantar Observability & Azure Monitor

> **Level:** Pemula · **Durasi:** ~60 menit · **Prasyarat:** Pemahaman dasar cloud

## 🎯 Tujuan Pembelajaran

Setelah modul ini, Anda akan mampu:
1. Menjelaskan apa itu *observability* dan tiga pilarnya (logs, metrics, traces).
2. Memahami peran **Azure Monitor** dalam ekosistem observability Microsoft.
3. Membedakan **monitoring**, **observability**, dan **APM**.

---

## 1. Apa itu Observability?

**Observability** adalah kemampuan untuk memahami kondisi internal sebuah sistem hanya dari sinyal eksternal yang dihasilkannya. Tiga pilar utamanya:

```mermaid
graph TB
    subgraph "🔍 Tiga Pilar Observability"
        L[📝 Logs<br/>Catatan peristiwa diskrit<br/>contoh: error, audit, request log]
        M[📊 Metrics<br/>Angka numerik time-series<br/>contoh: CPU%, RPS, latency]
        T[🔗 Traces<br/>Alur request lintas service<br/>contoh: distributed trace]
    end

    L --> O((Observability))
    M --> O
    T --> O

    O --> A[🚨 Alerting]
    O --> B[📈 Dashboards]
    O --> C[🔬 Root Cause Analysis]
    O --> D[⚡ Auto-remediation]

    style O fill:#0078D4,color:#fff
    style L fill:#22c55e
    style M fill:#eab308
    style T fill:#f97316
```

| Pilar | Karakteristik | Contoh Pertanyaan yang Dijawab |
|---|---|---|
| **Logs** | Event terstruktur/teks dengan timestamp | *"Apa yang terjadi pukul 14:32?"* |
| **Metrics** | Angka teragregasi sepanjang waktu | *"Berapa rata-rata latency 5 menit terakhir?"* |
| **Traces** | Korelasi request melewati banyak service | *"Komponen mana yang lambat dalam request ini?"* |

---

## 2. Monitoring vs Observability vs APM

```mermaid
flowchart LR
    Mon[Monitoring<br/>known-unknowns<br/>dashboard tetap] --> Obs[Observability<br/>unknown-unknowns<br/>query ad-hoc]
    Obs --> APM[APM<br/>Application Performance Monitoring<br/>fokus aplikasi & user experience]

    style Mon fill:#94a3b8,color:#fff
    style Obs fill:#0078D4,color:#fff
    style APM fill:#7c3aed,color:#fff
```

- **Monitoring**: memantau metrik yang sudah diketahui penting (CPU, memory, RPS).
- **Observability**: memungkinkan investigasi terhadap kondisi yang belum pernah terjadi sebelumnya.
- **APM**: subset observability khusus aplikasi — termasuk dependency tracking, exception, user flow.

---

## 3. Azure Monitor — Gambaran Umum

[Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/fundamentals/overview) adalah platform observability terpadu di Azure. Ia mengumpulkan telemetri dari aplikasi, infrastruktur, dan layanan, lalu memberikan kemampuan analisis, visualisasi, alerting, dan automasi.

```mermaid
flowchart LR
    subgraph Sumber["🌐 Sumber Data"]
        S1[Aplikasi]
        S2[VM / Container]
        S3[Azure Resources]
        S4[On-premises & Multi-cloud]
        S5[Custom sources]
    end

    subgraph Platform["📦 Azure Monitor Data Platform"]
        LA[(Log Analytics<br/>Workspace<br/>— logs & traces)]
        AMW[(Azure Monitor<br/>Workspace<br/>— Prometheus metrics)]
        PM[(Platform Metrics<br/>— time-series)]
    end

    subgraph Konsumsi["🎯 Konsumsi & Aksi"]
        K1[Log Analytics / KQL]
        K2[Metrics Explorer / PromQL]
        K3[Workbooks & Grafana]
        K4[Alerts & Action Groups]
        K5[Application Insights]
        K6[Microsoft Sentinel SIEM]
    end

    Sumber --> Platform --> Konsumsi
```

### Komponen utama
| Komponen | Fungsi |
|---|---|
| **Log Analytics Workspace** | Repositori utama log & trace; dianalisis dengan KQL |
| **Azure Monitor Workspace** | Menyimpan metrik Prometheus & OpenTelemetry |
| **Application Insights** | APM untuk aplikasi web/mobile/API |
| **Azure Monitor Agent (AMA)** | Mengirim log/metrik dari VM, container |
| **Workbooks** | Laporan & dashboard interaktif |
| **Alerts** | Notifikasi proaktif berbasis kondisi |
| **Insights** | Pengalaman terkurasi per layanan (VM, AKS, App Service) |

---

## 4. Mengapa Observability Penting?

```mermaid
graph LR
    A[😟 Tanpa Observability] --> A1[MTTR tinggi]
    A --> A2[Pelanggan komplain dulu]
    A --> A3[Trial & error saat insiden]

    B[😎 Dengan Observability] --> B1[Deteksi proaktif]
    B --> B2[MTTR < 30 menit]
    B --> B3[Pengambilan keputusan berbasis data]

    style A fill:#fca5a5
    style B fill:#86efac
```

**Manfaat bisnis:**
- Mengurangi downtime → menjaga SLA & reputasi.
- Mempercepat diagnosis bug & insiden.
- Memberikan data untuk capacity planning & cost optimization.
- Menjadi syarat utama untuk DevOps maturity & SRE.

---

## 🧪 Praktik Cepat (5 menit)

1. Buka [Azure Portal](https://portal.azure.com).
2. Cari **Monitor** di kotak pencarian — Anda akan melihat halaman Azure Monitor.
3. Telusuri menu sidebar: **Activity log**, **Alerts**, **Metrics**, **Logs**, **Workbooks**, **Application Insights**.
4. Buka **Activity log** — Anda sudah melihat data observability gratis (semua subscription).

---

## ✅ Checkpoint

- [ ] Saya bisa menyebut 3 pilar observability dan contohnya.
- [ ] Saya bisa membedakan monitoring, observability, dan APM.
- [ ] Saya tahu di mana letak Azure Monitor di Azure Portal.
- [ ] Saya bisa menyebutkan minimal 3 komponen Azure Monitor.

## 📚 Bacaan Lanjut

- [Azure Monitor overview](https://learn.microsoft.com/azure/azure-monitor/fundamentals/overview)
- [Azure Monitor data platform](https://learn.microsoft.com/azure/azure-monitor/fundamentals/data-platform)
- [Architecture strategies for designing a monitoring system (WAF)](https://learn.microsoft.com/azure/well-architected/operational-excellence/observability)

➡️ **Lanjut ke** [Modul 02 — Arsitektur & Data Platform Azure Monitor](modul-02-arsitektur-azure-monitor.md)
