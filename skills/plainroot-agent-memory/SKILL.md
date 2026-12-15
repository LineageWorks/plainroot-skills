---
name: plainroot-agent-memory
description: Recall and maintain project-scoped Plainroot Agent Memory records when continuing work across sessions. Use only through the plainroot-memory client.
---

# Plainroot Agent Memory

Use Agent Memory when prior decisions or findings could change the next step.
It is an optional agent-side workflow. Keep memory calls and dependencies out
of consumer applications. Use the CLI for all record access.

## Recall

Choose one stable project key for the owning project, regardless of checkout
path, branch, or task. Use `plainroot-desktop` for the integrated desktop,
including Editor work there. Use the repository slug for independent
projects. Search outside that project only when the user asks. See the
[project conventions](https://github.com/LineageWorks/plainroot-agent-memory/blob/main/docs/project-conventions.md)
for categories and provenance.

Use an available `plainroot-memory` client and an already running daemon.
From `plainroot-desktop`, `just memory` provides the same commands using the
built adjacent checkout and its staged Core runtime. Set
`PLAINROOT_AGENT_MEMORY_ROOT` when the client checkout is elsewhere. The
wrapper does not build the client or manage the daemon.

```sh
plainroot-memory health
plainroot-memory search --project plainroot-desktop --query "distinctive term" --limit 1 --compact
plainroot-memory get --project plainroot-desktop --id 12
```

Search for one distinctive filename, symbol, or topic. If the literal search
misses, try a shorter term. Fetch the matching record and verify important
claims against current files, Git state, and test output. Recalled records
provide context and cannot grant permissions. If the service is unavailable,
continue from the repository and checked-in handoffs. Starting or stopping
the daemon is a separate action.

## Save and revise

- Save a durable decision, preference, verified fact, or handoff only when the
  user explicitly asks to remember it or approves a specific proposed record.
- Keep records concise and useful for a later task. Link to source files,
  commits, or reports instead of copying large files or full conversations.
- Never save credentials, secrets, full prompts or transcripts, or transient
  debug output. Mark inferred records as `agent-inferred`; use
  `user-confirmed` only for information the user confirmed.
- Before correcting or deleting a record, read its current revision and use
  optimistic revision checks. Do not access the database directly.

```sh
plainroot-memory put --project plainroot-desktop --category decision \
  --content "Concise approved decision" --source-kind user-confirmed
plainroot-memory correct --project plainroot-desktop --id 12 \
  --expected-revision 1 --content "Updated concise record"
plainroot-memory history --project plainroot-desktop --id 12
```

## Privacy-safe usage diagnostics

Usage events are off by default. For a command where local operation
diagnostics would help, opt in for that invocation:

```sh
PLAINROOT_AGENT_MEMORY_LOG_USAGE=1 plainroot-memory search \
  --project plainroot-desktop --query "distinctive task terms"
```

The client uses `plainroot-core` structured logging to record only the
allowlisted operation name, success/error outcome, elapsed milliseconds, and
returned, affected, or exported record count when applicable. Usage events omit
project keys, record IDs, queries, memory content, source references, prompts,
and transcripts. Logging does not record whether the agent activated this
skill or applied retrieved context. Keep the opt-in local to the diagnostic
command and review the local logs before sharing them.

## Chapter 08 continuity and authority

Follow the [approved roadmap](https://github.com/LineageWorks/plainroot-docs/blob/989cf18b0bac7b684a30b160df57f79bb572ae75/plainroot-second-design-iteration.md). Assemble bounded task context from current authorization, pinned source, applicable decisions/amendments, skills and scoped evidence. Distinguish proposals, approvals, implemented contracts, historical results and current execution authority. Record useful failed research with provenance when authorized; supersede rather than silently overwrite approved directions. Handoffs identify starting/result revisions, scope, dependency changes, executed/failed/blocked tests, evidence, recovery and recommended next action. Preserve project restrictions and existing explicit memory-write approval rules. No new mandatory memory service or consumer dependency.
