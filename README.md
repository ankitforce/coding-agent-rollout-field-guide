# Coding Agent Rollout Field Guide

Companion repo for: https://ankitkumar3514.substack.com/p/coding-agents-spread-through-teams

## What Is This?

This is a practical artifact pack for teams rolling out coding agents such as Claude Code, Codex, GitHub Copilot CLI, or internal command-line agents.

It turns the article's argument into reusable operating materials:

- rollout checklist
- peer-adoption playbook
- workflow record template
- JSON schema for agent workflow records
- example workflow record
- agent-readable review tasks

## Where To Start

Start with [`checklists/coding-agent-rollout-checklist.md`](checklists/coding-agent-rollout-checklist.md), then use [`templates/agent-workflow-record.md`](templates/agent-workflow-record.md) to document one real workflow.

## What Can A Human Use Here?

A team lead can use this repo to decide whether a coding-agent workflow is ready to scale beyond one expert user.

## What Can An Agent Do Here?

An agent can read `AGENTS.md`, follow `agent/tasks.md`, validate workflow records against the schema, and produce a rollout-readiness review.

## What Is Intentionally Excluded?

This repo does not include private prompts, cookies, tokens, subscriber data, internal rollout metrics, or local machine paths.
