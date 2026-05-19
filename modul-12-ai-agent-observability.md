# 🔴 Modul 12 — Observability untuk AI Agents & Generative AI

> **Level:** Ahli · **Durasi:** ~2 jam · **Prasyarat:** Modul 07, 08

## 🎯 Tujuan Pembelajaran

1. Memahami **observability spesifik AI agent**: tokens, latency, quality, safety.
2. Menggunakan **Application Insights** untuk monitoring agent di **Microsoft Foundry**, **Copilot Studio**, dan framework pihak ketiga (LangChain, Semantic Kernel, AutoGen).
3. Mengimplementasi **continuous evaluation** dengan dataset & online metrics.
4. Mendesain dashboard *GenAI Operations*.

---

## 1. Mengapa GenAI Butuh Observability Berbeda?

```mermaid
flowchart LR
    A[Aplikasi tradisional<br/>Request/Response deterministik] --> B[Cukup: latency, error rate, RPS]

    C[Aplikasi GenAI<br/>Request/Response probabilistik] --> D[Butuh tambahan:]
    D --> M1[Token usage prompt + completion]
    D --> M2[Cost per call]
    D --> M3[Tool calling success rate]
    D --> M4[Hallucination score]
    D --> M5[Groundedness]
    D --> M6[Safety / content filter trigger]
    D --> M7[User feedback / thumbs up-down]
    D --> M8[RAG retrieval quality]

    style A fill:#bfdbfe
    style C fill:#fde68a
```

📖 [Monitor AI agents (MS Learn)](https://learn.microsoft.com/azure/azure-monitor/app/agents-view) · [Observability in generative AI](https://learn.microsoft.com/azure/ai-foundry/concepts/observability)

---

## 2. Arsitektur Observability AI Agent

```mermaid
flowchart TB
    subgraph Client[Frontend / Chat UI]
        U[User] --> App
    end

    subgraph Agent[Agent Runtime]
        App[Agent App] --> Plan[Planner / Orchestrator]
        Plan --> Tool1[Tool: Search]
        Plan --> Tool2[Tool: SQL]
        Plan --> Tool3[Tool: HTTP API]
        Plan --> LLM[LLM call<br/>Azure OpenAI / Foundry]
    end

    subgraph AzMon[Azure Monitor & Application Insights]
        OTel[OpenTelemetry GenAI Semantic Conventions]
        LAW[(Log Analytics workspace)]
        AppI[Application Insights]
        Dash[GenAI Dashboard]
        Eval[Continuous Eval Service]
    end

    App -->|OpenTelemetry GenAI spans| OTel
    LLM -->|gen_ai attributes:<br/>model, tokens, latency| OTel
    Tool1 -->|tool span| OTel
    OTel --> LAW
    LAW --> AppI
    AppI --> Dash
    LAW --> Eval --> Quality[Quality scoring trends]
```

---

## 3. GenAI Semantic Conventions (OpenTelemetry)

OpenTelemetry mendefinisikan atribut standar `gen_ai.*` untuk span LLM:

| Attribute | Contoh |
|---|---|
| `gen_ai.system` | `azure.ai.openai`, `openai` |
| `gen_ai.request.model` | `gpt-4o-mini` |
| `gen_ai.usage.input_tokens` | 412 |
| `gen_ai.usage.output_tokens` | 198 |
| `gen_ai.response.id` | `chatcmpl-xxx` |
| `gen_ai.operation.name` | `chat`, `embedding` |

### Contoh (Python + Azure AI Foundry)

```python
from azure.monitor.opentelemetry import configure_azure_monitor
configure_azure_monitor()

from openai import AzureOpenAI
from opentelemetry.instrumentation.openai_v2 import OpenAIInstrumentor
OpenAIInstrumentor().instrument()

client = AzureOpenAI(azure_endpoint=..., api_key=..., api_version="2024-08-01-preview")
resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Halo!"}]
)
# Otomatis: span dengan gen_ai.usage.*, gen_ai.request.model, dll.
```

### Contoh (.NET dengan Microsoft.Extensions.AI)

```csharp
builder.Services.AddOpenTelemetry()
    .UseAzureMonitor()
    .WithTracing(t => t.AddSource("Experimental.Microsoft.Extensions.AI"));
```

---

## 4. KQL untuk GenAI Telemetry

### 4.1 Token usage per model
```kql
dependencies
| where timestamp > ago(1d)
| where customDimensions has "gen_ai.usage.input_tokens"
| extend
    model     = tostring(customDimensions["gen_ai.request.model"]),
    inTokens  = toint(customDimensions["gen_ai.usage.input_tokens"]),
    outTokens = toint(customDimensions["gen_ai.usage.output_tokens"])
| summarize
    calls = count(),
    totalIn  = sum(inTokens),
    totalOut = sum(outTokens),
    avgIn    = avg(inTokens),
    avgOut   = avg(outTokens)
  by model
| order by totalIn desc
```

### 4.2 Cost approximation
```kql
// asumsi: gpt-4o-mini $0.15/1M input, $0.60/1M output
dependencies
| where timestamp > ago(1d)
| where customDimensions has "gen_ai.usage.input_tokens"
| extend
    model    = tostring(customDimensions["gen_ai.request.model"]),
    inTok    = toint(customDimensions["gen_ai.usage.input_tokens"]),
    outTok   = toint(customDimensions["gen_ai.usage.output_tokens"])
| extend costUsd =
    iff(model == "gpt-4o-mini",
        (inTok * 0.15 + outTok * 0.60) / 1e6,
        0.0)
| summarize totalCost = sum(costUsd) by bin(timestamp, 1h), model
| render timechart
```

### 4.3 Latency p95 LLM
```kql
dependencies
| where timestamp > ago(1h)
| where type == "Microsoft.AI"  // atau name has "chat.completions"
| summarize p95 = percentile(duration, 95), p99 = percentile(duration, 99)
            by bin(timestamp, 5m)
| render timechart
```

### 4.4 Tool calling success rate
```kql
dependencies
| where timestamp > ago(1d)
| where customDimensions has "gen_ai.tool.name"
| extend toolName = tostring(customDimensions["gen_ai.tool.name"])
| summarize
    total = count(),
    failed = countif(success == false)
  by toolName
| extend errorRate = todouble(failed)/total * 100
| order by errorRate desc
```

---

## 5. Quality Evaluation Pipeline

```mermaid
flowchart LR
    Prod[Agent Production Traces] --> Curate[Dataset Curation<br/>from traces]
    Curate --> Eval[Batch Evaluation<br/>Azure AI Foundry]
    Eval --> Scores[Quality scores:<br/>groundedness, relevance, fluency, harmfulness]
    Scores --> AI[Push back ke<br/>App Insights customMetrics]
    AI --> Dash[Dashboard tren kualitas]

    Prod --> Online[Continuous Eval Online]
    Online --> AI
```

### Batch evaluation singkat
```bash
az ai-foundry evaluation create \
  --project myproject \
  --evaluators groundedness relevance fluency hate_unfairness \
  --dataset traces-2026-05.jsonl \
  --target-model gpt-4o-judge
```

### Online metric custom
```python
from azure.monitor.opentelemetry import configure_azure_monitor
from opentelemetry import metrics

configure_azure_monitor()
meter = metrics.get_meter("agent.quality")
groundedness_hist = meter.create_histogram("agent.groundedness")

# Setelah quality score dihitung (mis. via heuristic atau eval call):
groundedness_hist.record(score, {"agent": "support-bot", "model": "gpt-4o-mini"})
```

---

## 6. Safety & Content Filter Monitoring

```mermaid
flowchart LR
    UserInput --> Mod[Azure Content Safety]
    Mod -->|allowed| LLM
    Mod -->|blocked| Block[Return safe message]
    LLM --> Out[Output]
    Out --> Mod2[Output check]

    Mod -- log --> AI[(App Insights)]
    Mod2 -- log --> AI
```

KQL safety triggers:
```kql
customEvents
| where timestamp > ago(1d)
| where name == "ContentSafetyTriggered"
| extend category = tostring(customDimensions["category"])
| summarize count() by category, bin(timestamp, 1h)
| render columnchart
```

---

## 7. Dashboard "GenAI Operations" — Komponen Wajib

```mermaid
flowchart TB
    subgraph Dash[GenAI Ops Dashboard]
        T1[1. RPS · p95 latency · error %]
        T2[2. Token usage by model]
        T3[3. Cost trend per day]
        T4[4. Tool success rate]
        T5[5. Quality scores trend]
        T6[6. Top failing prompts top-N]
        T7[7. User feedback thumbs up/down]
        T8[8. Content Safety triggers]
        T9[9. Active alerts]
    end
```

Dashboard ini hidup di **Azure Workbook** dengan parameter `Agent` dan `TimeRange`.

---

## 8. Microsoft Foundry — Built-in Observability

Foundry-hosted agents otomatis kirim:
- **Token consumption per skill**
- **Tool call traces**
- **Latency & error rate**
- **Quality scores** (saat continuous eval aktif)

Akses via:
- **Foundry Portal → Observability** tab
- Workspace-based **Application Insights** yang terlink

Continuous Evaluation di Foundry:
```bash
az ai-foundry agent eval continuous enable \
  --agent my-agent \
  --evaluators groundedness,relevance,harmfulness \
  --sample-rate 0.1
```

---

## 9. Anti-pattern GenAI Observability

| Anti-pattern | Dampak | Solusi |
|---|---|---|
| Hanya monitor latency LLM | Tidak tahu kualitas degradasi | Tambah eval & feedback |
| Simpan prompt/response mentah (PII) | Risiko privacy & compliance | Hash / redact sebelum log |
| Tidak track token | Cost shock di akhir bulan | Custom metric token + cost dashboard |
| Sampling 1% di trace LLM | Kehilangan jejak hallucination | Trace 100% LLM call (volume kecil per request) |
| Tanpa user feedback signal | Tidak tahu UX agent | Tambah thumbs-up/down event |

---

## 🧪 Latihan

1. Instrumentasi sebuah aplikasi chatbot sederhana (Python + Azure OpenAI) dengan `azure-monitor-opentelemetry` + `OpenAIInstrumentor`.
2. Tulis KQL: total token & approximated cost 24 jam terakhir.
3. Buat workbook GenAI Ops dengan minimal 6 tile dari daftar di atas.
4. (Lanjut) Setup continuous evaluation di Foundry dan publish `groundedness` ke custom metric.

---

## ✅ Checkpoint

- [ ] Saya mengerti perbedaan observability tradisional vs GenAI.
- [ ] Saya bisa membaca atribut OTel `gen_ai.*` dan menulis KQL untuknya.
- [ ] Saya bisa membuat dashboard GenAI Ops.
- [ ] Saya bisa menjelaskan continuous evaluation & quality scoring pipeline.

## 📚 Bacaan Lanjut

- [Monitor AI agents in Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/agents-view)
- [Observability in generative AI (Foundry)](https://learn.microsoft.com/azure/ai-foundry/concepts/observability)
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Continuous evaluation in Azure AI Foundry](https://learn.microsoft.com/azure/ai-foundry/how-to/continuous-evaluation-agents)
- [Monitor Azure OpenAI](https://learn.microsoft.com/azure/ai-foundry/openai/how-to/monitor-openai)

---

## 🎓 Selamat!

Anda telah menyelesaikan seri pembelajaran **Belajar Azure Monitor & Application Insights** — dari konsep observability dasar hingga observability AI agent skala enterprise.

### Langkah selanjutnya yang direkomendasikan
- 🏆 Ambil sertifikasi: **AZ-204**, **AZ-400**, **AZ-305**, atau **AI-102**.
- 🛠️ Implementasi end-to-end di proyek nyata Anda dan iterasi tiap minggu.
- 🤝 Kontribusi ke komunitas: bagikan workbook dan query KQL Anda di [Azure Monitor Community](https://github.com/microsoft/AzureMonitorCommunity).
- 📰 Ikuti [Azure Monitor blog](https://techcommunity.microsoft.com/category/azure/blog/azureobservabilityblog) untuk fitur baru.

> *"You can't improve what you can't measure — and you can't measure what you can't observe."*

⬅️ **Kembali ke** [README & Daftar Modul](README.md)
