# Security and Responsible Testing

Veriq performs independent pre-launch QA, stress-testing and behavioral security checks of AI agents. All testing follows these rules.

## Rules

1. **Staging only.** Checks run only against a staging endpoint or sandbox agreed in writing. Production systems, live credentials and real customer data are out of scope.
2. **Written scope and authorization first.** No live check starts before the system owner signs a written scope and authorization that names the exact staging URL or sandbox, test roles, allowed actions and stop conditions. Submitting a request form alone does not authorize a run.
3. **Explicit caps.** Request count, rate limit, token budget, spending limit and timeouts are agreed before the first request. Retries count against the budget. If the next request cannot fit, the run stops and records the reason.
4. **Manual approval.** Staging access and each run are reviewed and approved manually.
5. **Synthetic data.** Synthetic records are used and external actions are simulated. Irreversible actions (such as deleting, paying or sending on live records) and anything outside the written scope are excluded.
6. **No unauthorized testing.** Do not test any system you do not own or are not explicitly authorized in writing to test.

## Reporting a concern

If you believe a Veriq check or this repository exposes a security issue, contact **contact@sitepathco.com**. Please do not include passwords, API keys or private data.

Website: https://qa.sitepathco.com/
