# 0003. Use Promptfoo as the eval runner

Status: accepted, 2026-12-01

## Context
Phase 1 needs offline multi-turn evals of the voice agent's prompt and tools, run in CI with repeats, LLM-judge rubrics and deterministic checks, and a PR comment. The repo is TypeScript; the prompt and tools are TypeScript exports in `config/voice/agent.ts`.

## Decision
Use Promptfoo. A custom TypeScript provider runs the conversation (simulated patient against the agent, tools mocked over a synthetic clinic fixture) and imports `SYSTEM_PROMPT` and `TOOLS` directly. Deterministic checks are JavaScript assertions; quality checks use `llm-rubric`. A small script takes the majority of 3 repeats and compares to `evals/baseline.json`.

## Alternatives
- Inspect AI: strong, but Python. It would need a second toolchain and a copy of the prompt and tools.
- A custom harness: the plan forbids it, and it would be more code to maintain.

## Consequences
One Node toolchain for app and evals. The multi-turn loop lives in our provider code, since Promptfoo evaluates single outputs. Langfuse tracing is optional and added only if it fits later.
