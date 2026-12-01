# 0001. Add Vapi as the second voice provider

Status: accepted, 2026-12-01

## Context
The build plan asks for a provider comparison and automatic failover between voice providers. The repo has only ElevenLabs, with no provider interface (`docs/phase0-findings.md`). ElevenLabs code is contained in a few files: tool parsing, post-call parsing, auth, setup script.

## Decision
Add one provider, Vapi. Introduce a minimal interface in `src/lib/voice/providers/`: parse a tool request, parse a post-call event, verify auth, push agent config. Wrap the existing ElevenLabs functions without changing behavior. Both agents are built from the same `config/voice/agent.ts` prompt and tools. Store the provider in the existing `calls.provider` column.

## Alternatives
- Vapi and Retell, as in the original plan: about twice the adapter work and two more accounts, for little extra signal.
- ElevenLabs only, comparing LLM/TTS settings: cheapest, but no real provider failover.

## Consequences
The comparison covers two providers. One more account and API key for the owner. Failover covers new web and SIP-test sessions, since the landing number is bound to one provider at the SIP side.
