# Voice AI Receptionist & Reactivation Engine for Auto Workshops

[![Retell AI](https://img.shields.io/badge/Retell_AI-Voice_Agent-blue.svg)](https://retellai.com)
[![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-orange.svg)](https://n8n.io)
[![GoHighLevel](https://img.shields.io/badge/GoHighLevel-CRM-purple.svg)](https://gohighlevel.com)
[![Twilio](https://img.shields.io/badge/Twilio-Telephony-red.svg)](https://twilio.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A production-deployed voice AI system for automotive workshops. Answers 100% of after-hours calls, books service appointments live, and reactivates dormant customer databases via automated SMS and voice sequences — all integrated into GoHighLevel CRM.

**Built by [Autooly](https://autooly.com) | Kulthum Nour**

---

## Results (30 Days Post-Launch)

| Metric | Before | After |
|--------|--------|-------|
| After-hours calls answered | ~40% (voicemail) | 100% |
| Web lead response time | 4 hours | 38 seconds |
| Lead-to-booking conversion | baseline | +48% |
| Reactivated service bookings | 0 | 189 in 30 days |
| Revenue from reactivations | $0 | $42,000+ |
| Cost per booked call | — | $1.80 |

---

## System Architecture

```
[ Inbound Call / Web Form / Lead Ad ]
                |
   ┌────────────┴────────────┐
   ▼                         ▼
[ Retell Voice Agent ]   [ Speed-to-Lead Flow ]
  (SIP / ElevenLabs)      (n8n Webhook → GHL)
   |                         |
   ▼                         ▼
[ n8n Booking Router ]   [ Twilio Whisper Call ]
  (Calendar sync)          (Agent → Press 1 → Lead)
   |                         |
   └────────────┬────────────┘
                ▼
     [ GHL CRM + Reporting Dashboard ]
```

**Three modules:**

1. **Voice Receptionist** — Retell AI agent with ElevenLabs voice, VAD-tuned for natural pacing (600ms silence threshold). Books appointments live into GHL calendar.
2. **Speed-to-Lead Bridge** — n8n webhook catches web/Facebook leads. Twilio dials the manager immediately. Manager presses 1, gets connected to the prospect within 38 seconds.
3. **Database Reactivation** — Automated SMS + voice sequence targeting customers dormant 6+ months. AI agent handles replies and books live.

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Voice AI | Retell AI (SIP/WebSocket) |
| Voice synthesis | ElevenLabs |
| LLM backbone | Groq (Llama-3-70B, sub-1.2s latency) |
| Workflow routing | n8n |
| CRM | GoHighLevel |
| Telephony | Twilio (SIP trunk, REST API) |
| Reactivation sequences | GHL Workflows + n8n |

---

## Repo Contents

- `blueprints/` — n8n workflow JSON exports (import directly into your n8n instance)
- `prompts/` — Retell AI system prompts with VAD settings and conversation logic
- `ghl-workflows/` — GoHighLevel workflow exports (JSON) for speed-to-lead and reactivation

---

## Setup Guide

### 1. Retell AI Agent

Import the system prompt from `prompts/retell_voice_agent_prompt.txt`. Key settings:
- VAD silence threshold: `600ms`
- Back-channel interruption: disabled for short fillers ("uh-huh", "yeah", "right")
- LLM: route to Groq Llama-3-70B for lowest latency

### 2. n8n Workflows

Import the JSON blueprints from `blueprints/`:
- `booking_router.json` — handles voice agent → GHL calendar sync
- `speed_to_lead.json` — web form webhook → Twilio whisper call
- `reactivation_sequence.json` — dormant list → SMS/voice drip

Set environment variables in n8n:
```
GHL_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
RETELL_API_KEY=
```

### 3. GoHighLevel

Import the workflow JSONs from `ghl-workflows/`. Workflows handle:
- New lead tagging and pipeline stage assignment
- Appointment confirmation SMS
- No-show re-scheduling sequence

---

## Want This Built for Your Business?

This system was built and deployed by [Autooly](https://autooly.com). We build Claude AI and GoHighLevel automation systems for marketing agencies and service businesses.

[Book a free 30-minute audit call](https://autooly.com)

---

## License

MIT — free to use, modify, and deploy. Attribution appreciated.
