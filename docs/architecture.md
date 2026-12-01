# Architecture

ClinicOS is one Next.js 16 app (dashboard, server actions, webhooks) plus one BullMQ worker. Both talk to the same Supabase Postgres. The phone agent runs at ElevenLabs and calls back into the app for clinic data and bookings.

```mermaid
flowchart LR
  subgraph Phone["Phone network"]
    Caller([Caller]) --> Biz[Business number]
    Biz -- "forward on no answer / busy / off" --> Landing["+387 landing number"]
  end

  Landing -- SIP --> EL["ElevenLabs agent<br/>prompt + tools from config/voice/agent.ts"]

  subgraph App["Next.js app (src/app)"]
    Init["/api/voice/elevenlabs/initiation<br/>clinic data while ringing"]
    Tools["/api/voice/tools/*<br/>identify, check, book,<br/>reschedule, cancel, take-message"]
    Post["/api/voice/elevenlabs/webhook<br/>transcript after the call"]
    Msg["/api/whatsapp, /api/meta, /api/sms<br/>messaging webhooks"]
    Cron["/api/cron/scheduler"]
    Dash["Dashboard pages + server actions<br/>(Supabase Auth)"]
  end

  EL -- "bearer key" --> Init
  EL -- "bearer key" --> Tools
  EL -- "HMAC signature" --> Post

  Tools --> Booking["src/lib/voice/booking-service.ts<br/>src/lib/availability.ts"]
  Booking --> DB[("Supabase Postgres<br/>Drizzle, every query by clinic_id")]
  Init --> DB
  Post --> Q
  Msg --> Q
  Cron --> Q
  Dash --> DB

  Q[["BullMQ queues<br/>Upstash Redis<br/>(inline fallback in dev)"]] --> Worker["src/worker.ts<br/>reminders, replies, call logging"]
  Worker --> DB
  Worker --> Out["WhatsApp / SMS (Twilio) / email (Resend)"]
  Worker --> Groq["Groq LLM<br/>text replies"]
```

## Voice call, step by step
1. The caller rings the business. The operator forwards unanswered calls to a Bosnian landing number, which routes over SIP to ElevenLabs.
2. While it rings, ElevenLabs calls the **initiation** webhook. The **called number** picks the clinic (`voice_numbers`), and the app returns clinic name, hours, doctors and treatments as prompt variables.
3. During the call, the agent calls **tool** routes. Every route goes through `voiceTool()` in `src/lib/voice/tool-route.ts`: bearer check, then `parseVoiceToolRequest()`, then clinic routing, then the handler. `conversation_id`, `caller_number` and `called_number` are bound to ElevenLabs system variables, so the language model cannot set them.
4. After the call, the **post-call** webhook (HMAC-signed) stores transcript and summary through the queue (`src/jobs/process-voice-call.ts`).

## Trust boundaries
| Boundary | Control |
|----------|---------|
| ElevenLabs → tools, initiation | Bearer key `VOICE_TOOLS_API_KEY`, fails closed |
| ElevenLabs → post-call | HMAC `ElevenLabs-Signature`, 30 min replay window |
| Model-written tool args → DB | Never used for identity; only caller ID may reveal, move or cancel |
| Staff → dashboard | Supabase Auth, roles `admin` / `staff`, `src/proxy.ts` |
| Public API prefixes | `/api/whatsapp/`, `/api/meta/`, `/api/sms/`, `/api/voice/`, `/api/cron/` skip session auth and verify their own signatures/keys |
