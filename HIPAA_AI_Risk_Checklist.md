# HIPAA + AI Risk Assessment Checklist

For any AI workflow in a healthcare environment that touches PHI or operates in a covered context.

System: __________________  Reviewer: __________________  Date: __________

---

## Phase 1 — Scope & data flow

- [ ] Documented data flow showing every place PHI enters, transforms, and exits the AI workflow
- [ ] Identified all parties touching PHI (covered entity, BA, sub-BA, AI vendor)
- [ ] Inventoried each AI model / API the workflow uses
- [ ] Confirmed BAA in place with every vendor that processes PHI (including LLM API providers)
- [ ] Confirmed minimum-necessary standard applied — only the PHI required for the function is sent

## Phase 2 — Privacy Rule compliance (45 CFR §164.500–.534)

- [ ] Use is permitted under TPO (treatment, payment, operations) OR a valid authorization is on file
- [ ] Patient notice (Notice of Privacy Practices) reflects AI use where required
- [ ] Right of access — patients can obtain their records including any AI-generated content used in care
- [ ] Right to amendment — process exists to correct AI-generated content if patient disputes accuracy
- [ ] Accounting of disclosures — AI-related disclosures captured in disclosure log if outside TPO
- [ ] De-identification standard applied where AI doesn't actually need PHI (Safe Harbor or Expert Determination)

## Phase 3 — Security Rule compliance (45 CFR §164.302–.318)

### Administrative safeguards
- [ ] Security risk analysis includes the AI workflow
- [ ] Workforce training updated to cover AI-specific risks
- [ ] Sanction policy applies to AI misuse

### Physical safeguards
- [ ] Facility access controls cover AI infrastructure
- [ ] Workstation security policies updated for AI tools

### Technical safeguards
- [ ] Access controls — role-based access to AI systems and outputs
- [ ] Audit logs — who triggered what AI action, against what data, with what output
- [ ] Integrity — AI-generated records distinguished from clinician records and protected from improper alteration
- [ ] Transmission security — TLS / encrypted channels to all model APIs
- [ ] Encryption at rest where required

## Phase 4 — AI-specific risks

- [ ] Prompt injection defense in place (input filtering, instruction reinforcement, output validation)
- [ ] Model output validation before any clinical or administrative action
- [ ] Hallucination risk assessed; mitigation in place for high-stakes outputs
- [ ] Bias / disparate impact testing performed against applicable populations
- [ ] Re-identification risk evaluated when "de-identified" data is used

## Phase 5 — Breach response readiness

- [ ] Breach Response Plan covers AI-specific incident types (model leak, prompt injection success, vendor breach)
- [ ] Notification thresholds and procedures documented (60-day individual, HHS, media as applicable)
- [ ] Vendor notification clauses in BAA require timely upstream notification

## Phase 6 — Sign-off

System owner: ________________________  Date: __________
HIPAA Privacy Officer: _________________  Date: __________
HIPAA Security Officer: ________________  Date: __________
