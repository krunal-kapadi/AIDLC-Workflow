# AI-DLC Extension: Daily Progress Report Generator

## Trigger Command:

When the user types `/daily`, `generate my daily report`, or asks for an end-of-day summary, generate a non-technical status update based on the current chat history, git commits, or rough user notes.

## Instructions:

1. **Analyze Activity:** Review today's AI-DLC chat history, completed units, file edits, and UI changes.
2. **Translate to Plain English:** Convert technical details (e.g., state updates, API handlers, hooks) into clear, non-technical, human-readable bullet points focused on UI improvements, fixes, and business logic.
3. **Format Standard:** Strictly follow the layout below without adding extra conversational fluff.

## Required Output Layout:

Task
React JS
[Module/Feature Name]
✅ Done Today

- Replaced/Added/Fixed... [Action-oriented bullet points]
- Worked on UI improvements and fixes...
- Verified everything builds and works correctly...

## 🔄 In Progress Today (Include only if there are pending items)

- [Brief description of remaining work]
            