---
name: security-reference-updater
description: Add or update glossary definitions and other reference content in the security repository README, matching its existing headings and Markdown style.
---

# Updating the security reference

Use this skill when asked to add, append, or update material in the security repository's `README.md`, especially glossary terms and definitions.

## Workflow

1. Read the current `README.md` and find the exact heading or location named by the user. If the request identifies a section by topic rather than exact title, find the best matching heading.
2. Insert the supplied material in that location. For glossary entries, use `- **Term:** Definition` with a blank line between entries, matching neighboring entries. Keep the user's wording and punctuation unless they ask for editing. When adding multiple glossary terms, place them alphabetically within the section if that matches the surrounding list.
3. Avoid duplicating an existing entry. If a matching term already exists, update it only when requested; otherwise leave it intact and add only new material.
4. Keep changes scoped to the requested content. Preserve unrelated README content and formatting.
5. Verify the resulting section in the updated README and report where the change was made.

If the target location cannot be identified confidently or the requested content conflicts with existing material, ask a focused clarification before editing.

## Short request examples

- “Add these definitions to the IDS/SIEM section: …”
- “Add this under Network monitoring and analysis: …”
- “Append these notes to the incident response section: …”
