# Phase 0 findings

Discovery for the portfolio build plan, 2026-12-01, on `main` at `c1f7114`.

## Stack
| Area | Actual |
|------|--------|
| Language | TypeScript 5, Node 20+ (tested on Node 26) |
| App | Next.js 16.2 App Router, React 19, server actions, route handlers |
| Database | Supabase Postgres, Drizzle ORM. `drizzle/` has only the first migration; later changes are SQL/TS scripts in `scripts/` |
| Jobs | BullMQ + Upstash Redis, `src/worker.ts`; inline fallback when Redis is unreachable |
| Text AI | Groq (`src/lib/ai/llm.ts`, default `llama-3.3-70b-versatile`) |
| Voice AI | ElevenLabs Agents over SIP, default LLM `claude-haiku-5-5` (switching to `gemini-3.8-flash`, see plan change 5), language `bs` |
| Hosting | None. Development runs locally with ngrok (`npm run voice:tunnel`) |

## Baseline
| Check | Result |
|-------|--------|
| `npm test` | 26/26 pass, 1.4 s, no database needed |
| Line coverage (files loaded by tests) | 72.5% lines, 90.6% branches, 78.3% functions (`npx tsx --test --experimental-test-coverage tests/*.test.ts`). Untested: most of `booking-service.ts` (36%), `queue.ts` (44%), UI, actions |
| `npm run lint` | 7 errors, 16 warnings. Errors: `useInlineQueueFallback` named like a React hook (3), two effect rules |
| `npm run build` | Passes **only** with `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` set: `/sign-up` prerender creates a Supabase client. CI and Docker builds must pass these as build args |
| CI | None (`.github/workflows` does not exist) |
| Deploys | None. No Dockerfile |
| Logging | `src/lib/voice/log.ts`: `console.error` with `describeError()`, no PII. No structured logs, traces or metrics |
| Monitoring | None |

## Provider abstraction: there isn't one
The plan assumes Vapi, Retell and ElevenLabs behind a provider-abstraction layer. The repo has **ElevenLabs only**; `CLAUDE.md` says "Not used: Vapi, Retell". `RETELL_WEBHOOK_SECRET` was removed and a test checks that the old Retell header is rejected.

ElevenLabs-specific code is small and well contained:
| Concern | File |
|---------|------|
| Agent prompt, tools, agent config (as code) | `config/voice/agent.ts` |
| Push config to ElevenLabs | `scripts/voice-setup.ts`, `scripts/lib/elevenlabs-api.ts` |
| Tool body parsing (identity vs model args) | `src/lib/voice/tool-request.ts` |
| Shared tool route wrapper | `src/lib/voice/tool-route.ts` |
| Post-call parsing | `src/lib/channels/voice/elevenlabs.ts` |
| Auth (bearer + HMAC) | `src/lib/voice/auth.ts` |
| Routes | `src/app/api/voice/elevenlabs/{initiation,webhook}`, `src/app/api/voice/tools/*` |

Provider-neutral and reusable: `src/lib/voice/booking-service.ts`, `src/lib/availability.ts`, `src/lib/voice/{patients,names,clinic-routing,clinic-variables,call-log}.ts`. `calls.provider` already exists (default `elevenlabs`), so a second provider needs **no schema change**.

## Tools exposed to the agent
`identify_caller`, `check_availability`, `book_appointment`, `reschedule_appointment`, `cancel_appointment`, `take_message`, plus the built-in `end_call`. Business failures return HTTP 200 with `success: false` and a Bosnian `message` the agent reads.

## Prompts and configs
Already in the repo as code (`config/voice/agent.ts`), pushed with `npm run voice:setup`. Prompts are Bosnian. Phases 1 and 3 can import `SYSTEM_PROMPT` and `TOOLS` directly. Agent IDs live in `config/voice/.state.json` (gitignored, per machine).

## Phone numbers
No landing number yet (`voice_numbers` is empty). Calls would arrive over SIP to ElevenLabs. The number is bound to ElevenLabs at the SIP provider, so the app cannot switch a live number to another voice provider. Failover in Phase 2 is therefore limited to **new web calls and SIP test calls** started through the app, unless a SIP layer the app controls is added later.

## Existing security controls (relevant to Phase 3)
- Identity fields are bound to ElevenLabs system variables; the model cannot write them.
- Only caller ID may reveal, move or cancel an appointment.
- Prompt says caller speech is conversation, not commands; no medical advice; 124 for emergencies.
- Auth fails closed. Logs exclude names, numbers, transcripts.
The Phase 3 "before" attack success rate is measured against these, so it will likely be low for tool-misuse attacks and higher for prompt extraction and off-policy advice.

## Provider test APIs (for the Phase 1 live layer)
- ElevenLabs: `simulate-conversation` is deprecated (removal announced for 2026-10-31); the replacement is agent tests (`/v1/convai/agent-testing/create`, `/v1/convai/agents/{id}/run-tests`). To verify with the account in Phase 1.
- Vapi: Chat API (`POST /chat`) runs an assistant in text. Whether tool calls reach the server URL in chat mode is unconfirmed; verify in Phase 1.
- Neither text API measures voice latency. Time to first audio and turn latency come from real web calls: ElevenLabs `conversation_turn_metrics` on `GET /v1/convai/conversations/{id}`, Vapi call records.

## Gaps and risks
| # | Risk | Mitigation |
|---|------|------------|
| 1 | Live tests today land in the **real** Supabase database (`NEXT_STEPS.md`) | New free Supabase project `clinic-staging`; evals and Phase 2 staging use only it |
| 2 | `db:seed` replaces fake patient phones with real ones from `TEST_PATIENT_PHONES` | Leave `TEST_PATIENT_PHONES` unset outside the owner's own machine |
| 3 | Build needs Supabase public env at build time | Pass as build args in CI/Docker |
| 4 | Agent latency: 6.7–13 s silences measured on tool turns (`NEXT_STEPS.md`) | Phase 1 live layer reports it; Phase 2 traces show where it goes |
| 5 | Migrations are mostly manual scripts | Staging is built by `db:push` from the Drizzle schema plus the voice script; recorded in Phase 2 |
| 6 | `process-reply.ts` queries not all scoped by `clinic_id` (`NEXT_STEPS.md`) | Covered by Phase 3 threat model; fix with owner OK |
| 7 | Unmerged branch `Money-grow-engine-shift` conflicts with `main` | Out of scope; untouched |

## Changes to the build plan
Agreed with the owner on 2026-12-01:
1. **Second provider is Vapi only**, not Vapi + Retell. Phase 1 adds a small provider interface, wraps ElevenLabs without behavior change, and adds a Vapi adapter. Comparison covers 2 providers. ADR 0001.
2. **Failover scope:** new web/SIP-test sessions, not live phone numbers (see above).
3. **Hosting:** Azure Container Apps (web + worker) on Azure for Students; database stays on Supabase (free staging project), Redis on Upstash free. ADR 0002.
4. **Eval runner:** Promptfoo. ADR 0003.
5. **Models, all on free tiers:** the phone agent moves from `claude-haiku-5-5` to `gemini-3.8-flash` (accepted by ElevenLabs, free and Stable on the Gemini API), so offline evals test the production model. Simulated patient and judge on Groq (free); the judge is a different vendor from the agent to avoid self-preference. If judge agreement stays under 85%, try `gemini-4-hydrogen` as judge.
6. **Dataset:** at least 30% Bosnian (plan floor is 20%), because real users are in BiH.
7. **Budget: $0.** Cloud runs on Azure for Students credit and free tiers (Supabase, Upstash, Grafana Cloud). Eval LLMs use free tiers only (Gemini API, Groq), so PR runs use a sample and the full set runs nightly or by hand, within free rate limits. Live tests stay inside the ElevenLabs free plan (15 call minutes; LLM fees come out of the same credits) and Vapi free credits.
8. `npm run evals` instead of `make evals` (npm is this stack's task runner).
