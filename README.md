# Recordatorios-seguimientos-
[README_recordatorios_seguimiento.md](https://github.com/user-attachments/files/27977280/README_recordatorios_seguimiento.md)
# ⏰ Appointment Reminder System + 6-Month Patient Follow-Up

> Two autonomous n8n workflows for a dental clinic.  
> Sends WhatsApp reminders before appointments and reactivates patients after 6 months — fully automated, no human trigger.

**Status:** ✅ Production (Clínica Odontológica — active client)  
**Runs:** Every hour (reminders) · Every weekday at 9am (follow-up)

---

## 📦 Workflows included

### 1. `raphael - Recordatorios 24h y 1h`
Sends WhatsApp reminders to patients **24 hours and 1 hour** before their appointment.

### 2. `raphael - Seguimiento 6 Meses`
Detects patients whose last appointment was exactly **6 months ago** and sends a personalized WhatsApp re-engagement message.

---

## 📊 Impact

| Metric | Result |
|---|---|
| Reminder timing | 24h before + 1h before |
| Follow-up detection | Exact 6-month window (daily scan) |
| Duplicate prevention | Flag written back to Google Calendar |
| Missing phone handling | Auto-alert to operator |
| Human intervention | Zero (error alerts only) |

---

## 🛠️ Stack

- **Automation:** n8n (self-hosted)
- **Scheduling:** n8n Schedule Trigger (cron)
- **Calendar:** Google Calendar API
- **Messaging:** Evolution API (WhatsApp Business)
- **Scripting:** JavaScript (custom node logic)
- **Timezone:** America/Montevideo

---

## ⚙️ Reminder workflow — how it works

```
[Schedule Trigger] — runs every hour
        │
        ▼
[Google Calendar API] — reads all upcoming events
        │
        ▼
[JS Code Node] — for each event:
  • Extracts patient name + phone (from attendees or description)
  • Normalizes Uruguayan phone format (+598...)
  • Calculates minutes until appointment
  • Checks: is appointment in ~24h window? → send 24h reminder
  • Checks: is appointment in ~1h window?  → send 1h reminder
  • Checks: was reminder already sent?     → skip (dedup flag)
  • No phone found?                        → alert operator
        │
        ▼
[IF node] — any reminders to send?
        │
        ├── YES ──► [Evolution API] sends WhatsApp message
        │                   │
        │                   ├── Success ──► [Google Calendar update] writes flag
        │                   │              "Recordatorio24h: enviado" to event description
        │                   └── Error   ──► [Evolution API] notifies operator
        └── NO  ──► end (nothing to do)
```

---

## ⚙️ 6-Month follow-up — how it works

```
[Schedule Trigger] — runs Mon–Fri at 09:00 (Montevideo)
        │
        ▼
[Google Calendar API] — reads all past events
        │
        ▼
[JS Code Node] — for each event:
  • Extracts patient name, phone, and service from description
  • Checks: was appointment exactly 6 months ago (±1 day window)?
  • Checks: was follow-up already sent? → skip
  • Builds personalized re-engagement message
        │
        ▼
[IF node] — any follow-ups to send?
        │
        ├── YES ──► [Evolution API] sends WhatsApp message
        │                   │
        │                   ├── Success ──► [Google Calendar update] writes "Seguimiento6m: enviado"
        │                   └── Error   ──► [Evolution API] notifies operator
        └── NO  ──► end
```

---

## 🏗️ Technical highlights

- **Custom JS logic** for phone normalization (handles Uruguayan formats: 8-digit, 09x, +598x)
- **Deduplication via Calendar flags** — no external database needed, state lives in the event itself
- **Dual data source** — reads patient data from Google Calendar attendees OR event description (supports both booking methods)
- **Graceful degradation** — if phone is missing, operator is notified instead of silently failing
- **Idempotent design** — safe to run multiple times, never sends duplicate messages

---

## 📁 Repository contents

```
📁 appointment-reminders-dental/
│
├── README.md
├── flows/
│   ├── recordatorios_24h_1h.json     # Reminder workflow (n8n export)
│   └── seguimiento_6_meses.json      # Follow-up workflow (n8n export)
└── .gitignore
```

---

## 🔒 Privacy note

Exported flows contain no real credentials, patient names, or phone numbers. All sensitive values are anonymized. Live demo available upon request.

---

## 📫 Contact

**Lautaro Benelli** — AI Automation Developer  
[linkedin.com/in/lautaro-benelli-681819335](https://www.linkedin.com/in/lautaro-benelli-681819335/) · lautarobe73@gmail.com
