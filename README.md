# Distill Session

## Overview

Distill Session turns an agent conversation into durable project knowledge.

Agent sessions often uncover things worth keeping: where information lives and how to reach it, goals and strategy shifts, decisions, constraints, and next steps. When the chat ends, that knowledge is lost unless someone writes it down.

The skill extracts operational, strategic, and future-work facts from the current conversation and merges them into the project's existing knowledge files. It follows the project's own storage conventions. When the right place is unclear, it asks instead of inventing one.

## Installation

```bash
npx skills add tymzap/distill-session --skill distill-session
```

Run `/distill-session` at the end of a session you want to keep.
