# 🟡 Modul 06 — Alerts, Action Groups & Smart Detection

> **Level:** Menengah · **Durasi:** ~2 jam · **Prasyarat:** Modul 01–05

## 🎯 Tujuan Pembelajaran

1. Membedakan **metric alert**, **log search alert**, **activity log alert**, dan **smart detection**.
2. Membuat **action group** dengan notifikasi multi-channel.
3. Menerapkan **alert processing rules** untuk maintenance window & suppression.
4. Memahami konsep **stateful vs stateless alert**.

---

## 1. Anatomi Alert di Azure Monitor

```mermaid
flowchart LR
    subgraph Rule["Alert Rule"]
        S[Scope<br/>Resource yang dimonitor]
        C[Condition<br/>Signal + Threshold]
        AG[Action Group<br/>Apa yang dilakukan]
        AP[Alert Processing Rule<br/>Modifier]
    end

    Data[(Metrics / Logs<br/>/ Activity Log)] --> Eval[Eval Engine<br/>tiap N menit]
    Rule -.-> Eval
    Eval -->|Condition met| Fire[🔥 Alert Fired]
    Fire --> AG
    AG --> N1[Email]
    AG --> N2[SMS / Push / Voice]
    AG --> N3[Webhook / Logic App / Function]
    AG --> N4[ITSM ticket]
    AG --> N5[Event Hub]
```

📖 [Alerts overview](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)

---

## 2. Jenis Alert

```mermaid
graph TB
    A[Azure Monitor Alerts]
    A --> M[Metric Alert<br/>numerik · sub-menit · murah]
    A --> L[Log Search Alert<br/>KQL · fleksibel · kompleks]
    A --> AL[Activity Log Alert<br/>operasi management plane]
    A --> RH[Resource Health Alert<br/>perubahan health Azure]
    A --> SD[Smart Detection<br/>AI-driven · App Insights]
    A --> PR[Prometheus Alert<br/>PromQL · AMWS]

    style M fill:#86efac
    style L fill:#fde68a
    style AL fill:#bfdbfe
    style RH fill:#fbcfe8
    style SD fill:#d8b4fe
    style PR fill:#fed7aa
```

| Tipe | Kapan dipakai | Frekuensi evaluasi |
|---|---|---|
| **Metric alert** | Threshold metric (CPU, RPS, latency) | 1–60 menit |
| **Log alert** | Pola yang butuh KQL (rate exception, custom event) | 5–1440 menit |
| **Activity log alert** | Audit operasi (delete VM, role assignment) | Near real-time |
| **Resource Health alert** | Azure platform health berubah | Near real-time |
| **Smart Detection** | Anomali otomatis di Application Insights | Otomatis |
| **Prometheus alert** | Berbasis PromQL di Azure Monitor Workspace | 1 menit+ |

---

## 3. Membuat Action Group

```mermaid
flowchart LR
    AG[Action Group: ag-platform-on-call] --> N1[Email - team@example.com]
    AG --> N2[SMS - +62812-xxxx]
    AG --> N3[Webhook - PagerDuty]
    AG --> N4[Azure Function - autoremediate]
    AG --> N5[ITSM connector - ServiceNow]
```

### Azure CLI
```bash
RG="rg-belajar-monitor"
az monitor action-group create \
  -g $RG -n ag-platform-on-call --short-name pltOnCall \
  --action email "on-call" team@example.com \
  --action sms   "on-call-sms" 62 81234567890 \
  --action webhook "pagerduty" "https://events.pagerduty.com/integration/xxx" \
    useCommonAlertSchema=true
```

### Bicep
```bicep
resource ag 'Microsoft.Insights/actionGroups@2023-09-01-preview' = {
  name: 'ag-platform-on-call'
  location: 'global'
  properties: {
    groupShortName: 'pltOnCall'
    enabled: true
    emailReceivers: [
      { name: 'on-call', emailAddress: 'team@example.com', useCommonAlertSchema: true }
    ]
    smsReceivers: [
      { name: 'on-call-sms', countryCode: '62', phoneNumber: '81234567890' }
    ]
    webhookReceivers: [
      {
        name: 'pagerduty'
        serviceUri: 'https://events.pagerduty.com/integration/xxx'
        useCommonAlertSchema: true
      }
    ]
  }
}
```

> 📌 Gunakan **Common Alert Schema** agar payload konsisten di semua tipe alert.

---

## 4. Metric Alert — Contoh: HTTP 5xx > 5% selama 5 menit

### CLI
```bash
APP_ID=$(az webapp show -g $RG -n webapp-belajar --query id -o tsv)
AG_ID=$(az monitor action-group show -g $RG -n ag-platform-on-call --query id -o tsv)

az monitor metrics alert create \
  -g $RG -n alert-webapp-5xx \
  --scopes $APP_ID \
  --condition "total Http5xx > 50" \
  --window-size 5m --evaluation-frequency 1m \
  --severity 2 \
  --description "Web app 5xx tinggi 5 menit" \
  --action $AG_ID
```

### Stateful vs Stateless
- **Stateful (default)**: alert tidak fire ulang sampai kondisi clear & resolved otomatis.
- **Stateless**: fire setiap evaluation period selama kondisi terpenuhi.

  Atur `autoMitigate: false` (Bicep/ARM) atau hapus centang *Automatically resolve alerts* di portal.

---

## 5. Log Search Alert — Contoh KQL

Skenario: kirim alert bila **failure rate > 5% selama 15 menit**.

```kql
requests
| where timestamp > ago(15m)
| summarize total = count(), failed = countif(success == false)
| extend failureRate = todouble(failed) / total * 100
| where failureRate > 5
```

### CLI
```bash
az monitor scheduled-query create \
  -g $RG -n alert-failure-rate \
  --scopes $APP_ID \
  --condition "count 'AppRequests' > 0" \
  --condition-query "requests | where timestamp > ago(15m) | summarize total = count(), failed = countif(success == false) | extend failureRate = todouble(failed)/total*100 | where failureRate > 5" \
  --window-size 15m --evaluation-frequency 5m \
  --severity 2 \
  --action $AG_ID \
  --description "Failure rate > 5% over 15 min"
```

> 💡 Log alert butuh waktu eval **lebih panjang** dari metric. Gunakan metric alert untuk yang sub-menit.

---

## 6. Activity Log Alert — Audit Operasi Berisiko

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant ARM as Azure Resource Manager
    participant Act as Activity Log
    participant AL as Activity Log Alert
    participant AG as Action Group

    U->>ARM: Delete VM "prod-vm-01"
    ARM->>Act: Catat event "Microsoft.Compute/.../delete"
    AL->>Act: Listen
    Act-->>AL: Match condition
    AL->>AG: Trigger
    AG->>U: Notify Security & Owner
```

Contoh: alert untuk *role assignment* di subscription.
```bash
az monitor activity-log alert create \
  -g $RG -n alert-role-assignment \
  --scope "/subscriptions/<sub-id>" \
  --condition category=Administrative operationName=Microsoft.Authorization/roleAssignments/write \
  --action-group $AG_ID
```

---

## 7. Alert Processing Rules

Gunakan untuk:
- **Maintenance window**: suppress alert selama deployment.
- **Multiplex**: tambah action group ke banyak alert sekaligus.
- **Filter scope**: hanya berlaku resource tertentu.

```mermaid
flowchart LR
    A1[Alert Rule 1] --> APR[Alert Processing Rule:<br/>Suppress weekend 00:00-04:00]
    A2[Alert Rule 2] --> APR
    A3[Alert Rule 3] --> APR
    APR --> AG[Action Group]
    APR -.suppress.-> X((Tidak notify))
```

### CLI
```bash
az monitor alert-processing-rule create \
  -g $RG -n maintenance-window \
  --scopes "/subscriptions/<sub-id>/resourceGroups/$RG" \
  --rule-type RemoveAllActionGroups \
  --schedule recurrence-type=Weekly \
    recurrence-values=Saturday,Sunday \
    start-time=00:00:00 end-time=04:00:00 time-zone="Asia/Jakarta"
```

---

## 8. Smart Detection (Application Insights)

Aktif otomatis untuk workspace-based AI. Mendeteksi:
- ⚡ **Response time degradation**
- ⚡ **Failure rate anomaly**
- ⚡ **Trace severity anomaly**
- ⚡ **Memory leak**
- ⚡ **Slow page load**

Smart Detection mengirim email default; bisa diarahkan ke Action Group via `Microsoft.AlertsManagement/smartDetectorAlertRules`.

---

## 9. Severity & On-call Strategy

```mermaid
graph LR
    Sev0[Sev 0 — Critical<br/>Service down<br/>Page + escalation] --> R0[< 5 min ack]
    Sev1[Sev 1 — Major<br/>Functional impact] --> R1[< 15 min ack]
    Sev2[Sev 2 — Warning<br/>Degradation] --> R2[business hours]
    Sev3[Sev 3 — Info<br/>Trending] --> R3[no page]
    Sev4[Sev 4 — Verbose] --> R4[ticket only]

    style Sev0 fill:#dc2626,color:#fff
    style Sev1 fill:#f97316,color:#fff
    style Sev2 fill:#eab308
    style Sev3 fill:#84cc16
    style Sev4 fill:#94a3b8,color:#fff
```

**Anti-pattern:** terlalu banyak Sev 0/1 → alert fatigue → engineer mengabaikan.

> 💡 Targetkan **< 5 page per on-call shift**. Sisanya audit ticket.

---

## 10. Azure Monitor Baseline Alerts (AMBA)

Untuk implementasi skala enterprise, gunakan **AMBA** — kumpulan template metric/log alert + Bicep + Azure Policy yang merepresentasikan baseline best practice.
- 🔗 [aka.ms/amba](https://aka.ms/amba)

---

## 🧪 Latihan

1. Buat metric alert untuk **CPU > 80% selama 10 menit** pada satu VM, kirim ke email.
2. Buat log alert untuk **exceptions yang mengandung "OutOfMemory" > 3 dalam 5 menit**.
3. Buat activity log alert untuk **delete pada storage account** apa pun di subscription.
4. Buat alert processing rule yang suppress semua alert tag `env=dev` di weekend.

---

## ✅ Checkpoint

- [ ] Saya bisa membuat 4 tipe alert (metric, log, activity, smart).
- [ ] Saya tahu cara membuat action group multi-channel.
- [ ] Saya paham stateful vs stateless metric alerts.
- [ ] Saya bisa menerapkan alert processing rules.

## 📚 Bacaan Lanjut

- [Alerts overview](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)
- [Create metric alert rule](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-create-metric-alert-rule)
- [Action groups](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Common alert schema](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-common-schema)
- [Improve incident response — MS Learn module](https://learn.microsoft.com/training/modules/incident-response-with-alerting-on-azure/)

➡️ **Lanjut ke** [Modul 07 — Instrumentasi Aplikasi dengan OpenTelemetry](modul-07-opentelemetry-instrumentasi.md)
