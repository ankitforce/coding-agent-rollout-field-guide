# Coding Agent Rollout Checklist

Use this before scaling a coding-agent workflow beyond one expert user.

## Task Fit

- The task is real team work, not a toy prompt.
- The task has a clear owner.
- The task has acceptance criteria.
- The task has a known review path.
- The task can be completed without exposing secrets.

## Visibility

- A credible user has demonstrated the workflow on real work.
- The task, context, agent steps, output, and review notes are visible to peers.
- At least two non-expert users can explain when to use the workflow.

## Reuse

- The workflow has a written record.
- Successful instructions are captured as a template, skill, command, or checklist.
- Known failure modes are listed.
- The next user does not need to rediscover the setup.

## Governance

- Repository or workspace boundaries are clear.
- Allowed commands are listed.
- Commands requiring approval are listed.
- Network and secret-access boundaries are clear.
- Human review is required before merge, deploy, or external send.

## Measurement

- Active use is tracked.
- Retention after first use is tracked.
- Review acceptance is tracked.
- Cost or token band is estimated.
- Output proxy is named and caveated.
- Rework or incident evidence is captured.
