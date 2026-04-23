---
name: arxiv-translator
description: >-
  Translate arXiv papers into Chinese from arXiv IDs, URLs, titles, PDFs, or LaTeX source. Use
  when the user wants a Chinese reading version, section-by-section translation, or a translated
  PDF/Markdown manuscript.
---
> Codex-native wrapper. Source inspiration: Leey21/arxiv-translator listing (https://github.com/Leey21/arxiv-translator). License note: Original wrapper; upstream repository has no explicit open-source license.

# arXiv Translator For Codex

Use this skill when the user asks to translate an arXiv paper or produce a Chinese reading version. This is an original Codex wrapper inspired by the public project listing, not a copy of the unlicensed upstream skill text.

## Workflow

1. Identify the paper. Extract an arXiv ID from a URL or ID. If the user gives only a title, search for the exact paper and ask for confirmation only when several candidates remain plausible.
2. Choose the input form. Prefer LaTeX source when the user wants a compilable translated version. Use the PDF or extracted text when the user mainly wants reading notes or section translation.
3. Preserve technical structure. Keep equations, citations, labels, figure/table references, algorithms, and section hierarchy stable. Translate prose into clear academic Chinese.
4. Work in sections for long papers. Translate title, abstract, introduction, method, experiments, results, limitations, and conclusion in order unless the user asks for selected sections.
5. For a translated LaTeX/PDF deliverable, keep commands and environments intact, translate only human-readable prose, then compile or at least validate that the LaTeX source remains syntactically plausible.
6. Provide a compact summary of any untranslated fragments, compile failures, missing source files, or figures that require manual checking.

## Translation Style

- Use precise Chinese academic prose without adding claims.
- Keep standard technical terms in English when that is the field norm, especially model names, datasets, metrics, and method names.
- Do not use external machine-translation services unless the user explicitly asks for them.
