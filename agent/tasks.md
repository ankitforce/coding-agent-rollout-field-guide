# Agent Tasks

## Audit Rollout Readiness

Input: one completed agent workflow record.

Output:

- readiness verdict: `ready`, `needs evidence`, or `not ready`
- missing context
- missing review evidence
- missing cost evidence
- missing safety boundary
- suggested next experiment

## Convert Notes To Workflow Record

Input: rough notes about a coding-agent task.

Output: a completed Markdown workflow record using `templates/agent-workflow-record.md`.

Do not invent metrics. Mark unknown fields as `unknown`.

## Validate Workflow Record

Input: JSON workflow record.

Output:

- schema validity
- missing required fields
- fields that need human confirmation
- one practical improvement
