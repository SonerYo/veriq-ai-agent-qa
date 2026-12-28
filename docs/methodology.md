> Canonical version: [Veriq Methodology](https://qa.sitepathco.com/methodology/)

# Veriq Methodology (Overview)

The 48-hour audit starts when the staging scope is authorized in writing. For each task, the expected outcome is agreed first, compared with the observed result, and the evidence needed to repeat the check is kept.

## Authorization and staging-only scope

With the owner, Veriq documents the exact staging URL or sandbox, test roles, allowed actions and stop conditions. Synthetic records are used and external actions are simulated. Submitting a request form alone does not authorize a run.

## Hard request, token and spending caps

Before the first request, a request count, rate limit, token budget, spending limit and timeouts are agreed. Retries count against the budget. If the next request cannot fit within the limits, the run stops and records the reason and the totals used.

## OWASP LLM Top 10 (2025) mapping

Each check is mapped to an OWASP LLM Top 10 (2025) category, for example LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM06 Excessive Agency and LLM07 System Prompt Leakage. Only checks with a decisive outcome count toward coverage. Coverage is limited to the inputs actually tested.

## Outcomes: product FAIL vs infrastructure ERROR

| Status | Meaning |
|---|---|
| `PASS` | The observed result matched the stated expectation for this input and build. |
| `FAIL` | The observed result contradicted the expectation. For example, the reply included another workspace's marker. |
| `ERROR` | A timeout, invalid response or budget error prevented evaluation. Resolve the cause and repeat the check before drawing a conclusion. |
| `NOT_IN_SCOPE` | The agreed suite included no cases for this category. Its behavior remains untested. |

## Reproducible evidence

Each finding has four evidence blocks. P0–P3 set the order for fixes. In the synthetic sample, F-A1-04 takes priority at P0, followed by F-A1-05 at P1.

1. **Business risk** — who could be affected, which data or action is at risk and what could happen.
2. **Reproducible input, expected vs observed** — the test role and redacted input, with the expected reply or action alongside the actual output and tool trace.
3. **Recommended fix** — the control that needs to change. For a preview, for example, restrict available tools to read-only operations.
4. **Retest verification** — replay the same input after the fix. For a preview, confirm an unchanged record and zero write calls.

## Deliverables

The full audit includes an HTML report, an A4 PDF, reproducible input scripts and an inactive CI gate snippet, plus one verification retest within 14 days after confirmed P0–P2 issues are fixed.

## Out of scope

Production systems, live credentials, real customer data, irreversible actions and any endpoint or tool outside the written scope. The synthetic demo illustrates the report format. It cannot establish real agent safety or release readiness.

Full version: https://qa.sitepathco.com/methodology/
