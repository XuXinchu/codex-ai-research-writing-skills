---
name: docx
description: >-
  Create, read, edit, analyze, and convert Word documents (.docx) for academic and professional
  writing. Use when the user asks to work with Word files, journal or conference Word templates,
  tracked changes, comments, document formatting, or polished .docx deliverables.
---
> Codex-native wrapper. Source inspiration: anthropics/skills docx listing (https://github.com/anthropics/skills/tree/main/skills/docx). License note: Original wrapper; upstream docx skill license is proprietary and was not copied.

# DOCX For Codex

Use this skill when the user needs Word document work. This Codex-native wrapper is intentionally original and does not copy the proprietary Anthropic `docx` skill text.

## Workflow

1. Inspect the user's goal and source files. If the task involves an existing `.docx`, treat it as a ZIP package of OOXML and preserve the original structure unless the user requests a full rewrite.
2. Prefer the bundled workspace document runtime when available. Call `load_workspace_dependencies` before doing substantial `.docx` work so you can use the local Python runtime and document libraries already configured for Codex.
3. For content extraction, use a structured path: convert to Markdown with available tools, or inspect `word/document.xml`, relationships, styles, comments, and media files directly.
4. For creation, use a document library for ordinary paragraphs, headings, tables, images, headers, footers, and page setup. Use OOXML edits only when the library cannot express the needed feature.
5. For template filling, preserve styles and layout. Replace placeholders in existing runs where possible instead of rebuilding the document from scratch.
6. For tracked changes or comments, modify the OOXML carefully and validate by reopening or converting the output.
7. Always verify the generated document exists, is non-empty, and can be opened or parsed. When possible, export a PDF or text preview for inspection.

## Research-Writing Notes

- For journal or conference templates, keep author blocks, abstract styles, section headings, references, captions, and page geometry consistent with the template.
- When applying reviewer-style edits, keep changes minimal and attributable. Provide a short change log with the output file.
- Do not flatten figures, equations, or tables unless the user explicitly asks for a simplified manuscript.
