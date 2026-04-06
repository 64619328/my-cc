---
description: Run a 3-stage PRD workflow with planner, writer, and reviewer agents
argument-hint: <requirement description>
allowed-tools:
  - Agent
context: fork
agent: general-purpose
---

Run the PRD workflow for the following user requirement:

$ARGUMENTS

Workflow requirements:

Important:
- `run-prd-workflow` is this project command.
- `prd_planner`, `prd_writer`, and `prd_reviewer` are custom agents loaded from `.claude/agents`.
- They are NOT skills.
- Do NOT use the Skill tool to invoke `prd_planner`, `prd_writer`, or `prd_reviewer`.
- You must use the Agent tool for all three stages.

Execution steps:

1. First, call the Agent tool with `subagent_type: "prd_planner"`.
Use it to analyze the original user request and generate a structured planning result.

2. After the planner completes, call the Agent tool with `subagent_type: "prd_writer"`.
Pass the writer:
- the original user request
- the full planner output

3. After the writer completes, call the Agent tool with `subagent_type: "prd_reviewer"`.
Pass the reviewer:
- the original user request
- the full writer output

Execution rules:
- Run the three agent calls strictly in sequence.
- Do not run them in parallel.
- Do not replace any stage with a skill invocation.
- Do not try to invoke `/prd_planner`, `/prd_writer`, or `/prd_reviewer` as slash commands.
- If an agent is unavailable or the Agent tool call fails, stop immediately and report which stage failed.
- Preserve each subagent's output as-is as much as possible.
- Do not rewrite or summarize intermediate outputs before all three stages are complete.

