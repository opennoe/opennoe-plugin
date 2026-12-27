---
name: handoff
description: Record what this session settled in OpenNöe project memory before stopping or handing over - confirmed decisions, results with sources, events, requirements and open questions, tasks, and a handoff note for the next session or agent. Use at the end of a task or turn, before a break, or when the user asks to save, record or hand off progress.
---

# Record and hand off to OpenNöe

Use the OpenNöe connector's tools on the project you are working on (find it with `find_projects` if you have not
yet). This skill only says how to use them; it makes no other call.

Go through what this session settled and record each kind with its own tool:

| What | Tool | Notes |
|---|---|---|
| A decision the user confirmed | `record_decision` | Only what the user adopted. A recommendation, hypothesis or open option is not a decision. Give the source (the user's words, a document). |
| A result, measurement or finding | `record_result` | Include where it came from and how it was checked. |
| Progress, a release, an incident | `record_event` | |
| A project requirement, correction or open question | `record_fact` | Namespace `working_context`. |
| A task with an owner and a due date | `upsert_task` | Update the existing task instead of adding a second one. |
| The current state in a few lines | `update_project_state` | When the overall state changed. If the summary says auto-recording is off, keep saying so. |
| What the next session needs | `record_handoff` | What was done, open questions, next steps. Each decision is still its own `record_decision`. |

Rules:
- If auto-recording is off for this project (its `auto_record` note or its state summary says off), record only what
  the user asked for.
- Never record secrets, tokens, passwords or personal data.
- Do not record what the repository already holds (code, commit history); record what someone would otherwise
  have to ask about.
- When you are done, tell the user in one last line what you recorded. If the connector was not available, say
  which records were not saved.
