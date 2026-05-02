# NIST AI RMF Profile Worksheet

Use one worksheet per AI system / use case. Fill in fields. Review quarterly or after material change.

System name: __________________________________________
Owner: ____________________  Last review date: __________

---

## GOVERN — organizational context

| Control | Status | Notes |
|---|---|---|
| AI Use Policy applies to this system | ☐ Yes ☐ No | Link: ___________ |
| System listed in AI Use Case Inventory | ☐ Yes ☐ No | Inventory ID: ___ |
| Accountable owner assigned | ☐ Yes ☐ No | Name: __________ |
| Vendor / model providers reviewed | ☐ Yes ☐ No | Last review: ____ |
| BAA in place where PHI is processed | ☐ Yes ☐ N/A | Vendor: _________ |
| Risk tolerance defined for use case | ☐ Yes ☐ No | Tier: __________ |

## MAP — context, intended use, risk

**Workload purpose** (what does this AI system do?):

**Intended users / consumers of output:**

**Inputs** (data type, sensitivity, source):
- Type:
- Sensitivity: ☐ none ☐ business confidential ☐ PHI ☐ regulated other: ___
- Source(s):

**Outputs** (what is produced, who acts on it):

**Stakeholders affected** (direct and indirect):

**Risk tier** (per AI Use Policy):
☐ Tier 1 — advisory / low impact
☐ Tier 2 — consequential decision support
☐ Tier 3 — high-stakes / regulated decision
☐ Tier 4 — prohibited (do not deploy)

**Failure modes considered:**
☐ Hallucination ☐ Prompt injection ☐ Data leakage ☐ Vendor outage
☐ Cost overrun ☐ Bias / disparate impact ☐ Other: __________

## MEASURE — instrumentation

| Measurement | Implemented? | Threshold | Notes |
|---|---|---|---|
| Per-request audit log | ☐ | All requests | |
| Quality eval against reference set | ☐ | ≥ XX% | |
| Latency monitoring (p50/p95/p99) | ☐ | p95 ≤ ___ms | |
| Cost monitoring per request | ☐ | Budget: $___ | |
| Bias / disparate impact testing | ☐ | Per applicable law | |
| Incident event logging | ☐ | All events | |

## MANAGE — risk treatment

**Routing / model selection policy** (if applicable):

**Approved models for this tier:**

**Incident response runbook location:**

**Decommissioning trigger conditions:**

**Quarterly review owner:**

**Last incident date / outcome:**

---

## Sign-off

System owner: ________________  Date: __________
Reviewer: ____________________  Date: __________
