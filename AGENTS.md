# Agent Instructions

Read order:

1. `README.md`
2. `checklists/coding-agent-rollout-checklist.md`
3. `docs/peer-adoption-playbook.md`
4. `schemas/agent-workflow-record.schema.json`
5. `templates/agent-workflow-record.md`
6. `agent/tasks.md`

Allowed tasks:

- Review a workflow record for rollout readiness.
- Convert notes into the workflow record template.
- Validate records against the JSON schema.
- Suggest missing review, cost, safety, or visibility evidence.

Safety boundaries:

- Do not request or process secrets, cookies, API keys, private repositories, subscriber data, or production credentials.
- Do not invent adoption metrics.
- Treat output and productivity claims as evidence-backed, not assumed.

Output style:

- Be concise.
- Separate evidence from recommendation.
- Prefer concrete missing fields over generic advice.
