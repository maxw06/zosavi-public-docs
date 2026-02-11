# ADR 0002: Guardrail-first LLM orchestration

Status: Accepted

Context: Model calls must stay bounded and auditable to prevent untrusted outputs from reaching clients.

Decision: Run all LLM work inside a lightweight orchestrator that enforces tool allowlists, step limits, schema validation, and deterministic decoding where needed.

Consequences: Orchestrator logic becomes a critical path component, but it centralizes safety policy and observability.
