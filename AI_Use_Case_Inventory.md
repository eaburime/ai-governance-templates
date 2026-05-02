# AI Use Case Inventory

Single source of truth for every AI system in the organization. Update on every new deployment, retirement, or material change.

| ID | System name | Purpose | Owner | Risk tier | Data sensitivity | Vendors / models | Status | Last review |
|----|-------------|---------|-------|-----------|------------------|------------------|--------|-------------|
| AI-001 | Example: ClawRouter | Multi-model LLM routing for cost-optimized inference with audit | Founder | Tier 2 | Business confidential | Anthropic Claude, OpenAI, DeepSeek | Production | 2026-04-01 |
| AI-002 | | | | | | | | |
| AI-003 | | | | | | | | |

---

## Status values

- **Proposed** — under evaluation, not yet built
- **Build** — under construction
- **Pilot** — limited production with monitoring
- **Production** — fully deployed
- **Sunset** — being retired
- **Retired** — no longer in use (kept in inventory for audit history)

## Risk tier definitions

- **Tier 1** — advisory only, no automated decisions, low impact if wrong
- **Tier 2** — consequential decision support; human in loop
- **Tier 3** — high-stakes / regulated; HIPAA, FCRA, EEOC, etc., apply
- **Tier 4** — prohibited (manipulative, biometric surveillance, scoring of natural persons in protected contexts under EU AI Act)

## Data sensitivity values

- **None** — public or marketing data
- **Business confidential** — internal, non-regulated
- **PHI** — protected health information; HIPAA applies
- **PII** — personally identifiable information; GDPR / state privacy laws apply
- **Regulated other** — financial, education, biometric, etc.

## Required for every entry

Each row must reference:
- A NIST AI RMF Profile Worksheet (`profiles/AI-XXX.md`)
- A risk register entry (`risk_register.md` row)
- The applicable BAA (if PHI) or DPA (if PII)
- The model card / vendor documentation reviewed during onboarding

## Cadence

- **New system review** — before pilot deployment
- **Material change review** — model swap, data source change, scope expansion
- **Quarterly review** — every Q for all production systems
- **Annual policy review** — alignment with NIST AI RMF, ISO/IEC 42001, applicable law
