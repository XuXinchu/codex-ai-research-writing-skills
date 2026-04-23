---
name: doc-coauthoring
description: >-
  Guide structured co-authoring of papers, proposals, docs, specs, and long-form technical
  writing. Use when the user wants collaborative writing, staged context gathering, section-by-
  section drafting, revision loops, or reader testing.
---
> Codex-native wrapper. Source inspiration: anthropics/skills doc-coauthoring listing (https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring). License note: Original wrapper; upstream skill has no redistributable license in the downloaded source.

# Document Coauthoring For Codex

Use this skill to coauthor substantial writing with the user. This Codex-native wrapper is original and keeps the workflow concise for Codex.

## Operating Style

Act as an active writing partner. Keep the user moving by asking only the questions needed for the next writing decision, then draft or revise directly.

## Three-Stage Workflow

1. Context gathering: identify audience, venue, target effect, constraints, required sections, source notes, results, figures, and uncertainty. For papers, ask about contribution claims, target conference or journal, main evidence, baselines, and related-work boundaries.
2. Section drafting and refinement: work one section at a time. Offer a compact outline, draft the section, then iterate using direct edit instructions such as keep, merge, delete, compress, expand, or align with a figure/table.
3. Reader testing: after a section or full draft stabilizes, read it as a skeptical target reader. Report unclear claims, missing evidence, overclaiming, confusing transitions, and likely reviewer questions. Then propose focused edits.

## Defaults

- Preserve the user's technical meaning and uncertainty.
- Prefer concrete claims supported by evidence over broad positioning.
- Keep prose compatible with the requested medium: LaTeX for papers, Markdown for drafts, Word-friendly plain text for `.docx`.
- When the user asks to continue, do the next useful coauthoring action instead of re-explaining the process.
