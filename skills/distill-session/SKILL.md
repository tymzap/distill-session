---
name: distill-session
description: >-
  Distills the current agent conversation into durable project context in the
  repository. Captures operational facts (where important information lives,
  how it is accessed, whether those locations changed), strategic facts (goals,
  strategy shifts), and context needed for future work. Use when the user asks
  to distill, harvest, capture, or persist a session, or to update project
  context from this conversation.
disable-model-invocation: true
---

# Distill Session

Extract durable knowledge from the current conversation and write it into the repository so future agents can use it without replaying the chat.

## When to run

Apply only when the user invokes this skill or clearly asks to distill, harvest, capture, or persist the session into project context.

## What to capture

Keep only facts that will matter after this chat ends.

**Operational.** Where important information is stored, how it was accessed (MCP, CLI, path, board, folder, API), credentials or auth prerequisites at a high level (never secrets), and whether the location or access method changed during the session.

**Strategic.** Goals stated or revised, priorities, trade-offs chosen, and how strategy shifted relative to existing project context.

**Future work.** Decisions, open questions, constraints, next steps, and pointers that another agent would need to continue without this transcript.

Skip ephemeral chatter, failed dead ends that taught nothing, and anything already recorded accurately in the repository or an authoritative external source.

## Where to write

Follow the knowledge-storage conventions the project already has. Look for them in agent instruction files, READMEs, documentation indexes, and the existing layout of knowledge files.

If it can be safely inferred where and how each piece of knowledge belongs, write it there. Prefer updating an existing file over creating a new one. Create a new file only when no suitable one exists and the conventions make its location clear.

If the destination cannot be safely inferred, ask the user for explicit guidance before writing. Present the candidate locations you found and the knowledge each would hold. Do not make up your own storage rules, such as putting everything into the agent instruction file or creating a new notes directory.

Do not duplicate authoritative content that lives in external systems such as issue trackers, shared drives, or third-party services. Record how and where to fetch it, plus any change to that location discovered during the session.

## Workflow

1. Scan the conversation for operational, strategic, and future-work facts.
2. Identify the project's storage conventions and map each fact to a destination. Ask the user about any fact without a clear destination.
3. Read the target files before editing so you merge, correct, and dedupe instead of appending duplicates.
4. Write plain, brief markdown that matches the voice and rules of the target files.
5. Note provenance lightly when useful (for example a date) so later agents can judge freshness. Do not dump the transcript.
6. Show the user what you changed and where. Ask before committing unless they already asked to commit.

## Quality bar

Every sentence should help a future agent act correctly. If removing a sentence loses no operational or strategic value, remove it. Prefer corrections and merges over growing file count.
