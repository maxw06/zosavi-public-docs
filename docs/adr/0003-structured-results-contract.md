# ADR 0003: Structured results contract

Status: Accepted

Context: Downstream features need predictable outputs from scan analysis and should not depend on free-form model text.

Decision: Require scan processors to emit structured results that conform to a versioned schema, with validation and safe fallback states on errors.

Consequences: Increases upfront schema work, but simplifies client integrations, migrations, and incident triage.
