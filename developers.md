# Developer guidance

Use [RULES.md](RULES.md) as the canonical complete source. This file summarizes the rules most relevant to project work.

## Plan and implement

- Discuss the request, ask focused questions, and get approval before editing. When Astra is active, get the additional confirmation required by Rule 2.
- For visual UI work, create a self-contained prompt that names the target screen, elements, appearance, assets or references, and checks. Summarize the request and proposed changes separately for approval. Preserve existing behavior and logic.
- Before image work, inspect the request, project context, and supplied assets. Prefer approved references from the same category and scene. Number image versions, confirm the user's selection, and record reusable details only with approval. Keep private assets and notes out of public backups.

## Commit and publish

- Obtain explicit commit and push authorization. Approval to edit alone does not authorize either. “Commit and push” authorizes the two steps in order.
- Group commits by purpose. Give distinct features and use cases separate commits. Keep visual changes separate from functionality. Group related changes on one screen together. Group small shared style updates together, and split substantial layout changes by screen.
- Use a clear commit title. Push only the authorized commits, preserving their separation.
