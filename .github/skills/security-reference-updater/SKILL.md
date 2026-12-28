---
name: security-reference-updater
description: Add or update glossary definitions and other reference content in the security repository README, matching its existing headings and Markdown style.
---

# Updating the security reference

Use this skill when asked to add, append, or update material in the security repository's `README.md`, especially glossary terms and definitions.

## Workflow

1. Read the current `README.md`. Treat each request as a new topic unless the user explicitly asks to update an existing section. Use the supplied topic title and definitions; if the title or placement is unclear, ask a focused clarification.
2. Add a new section for the topic near the end of the README, before the Notes section, matching the heading style of neighboring sections. Format glossary entries as `- **Term:** Definition` with a blank line between entries. Preserve the user's wording and punctuation unless asked to edit; alphabetize multiple terms when that matches the surrounding glossary style.
3. Add a matching bookmark entry to the Table of Contents near the start of the README. Link it to the new heading using the same Markdown link and anchor style as neighboring entries.
4. Check for duplicate terms or an existing topic. Do not duplicate or silently replace existing content; update existing material only when requested.
5. Keep changes scoped to the new section and its Table of Contents entry. Preserve unrelated README content and formatting, then verify both the new section and bookmark in the updated README.

## Short request examples

- “Add a new topic called [topic] with these definitions: …”
- “Create a new README section for [topic] and add these terms: …”
- “Update the existing [topic] section with these definitions: …”
