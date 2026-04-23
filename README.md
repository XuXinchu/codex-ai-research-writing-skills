# Codex AI Research Writing Skills

Codex-adapted Agent Skills for academic AI research writing, based on the skill list collected by XuXinchu/awesome-ai-research-writing and its related upstream project Leey21/awesome-ai-research-writing.

## Credits

Original collection credit: XuXinchu/awesome-ai-research-writing, with related upstream project Leey21/awesome-ai-research-writing. Individual skill authors and licenses are credited in `THIRD_PARTY_NOTICES.md`.

## Included Skills

- `academic-plotting`: publication-quality figures and research diagrams.
- `ml-paper-writing`: ML/AI paper drafting, citation workflow, templates, and conference checklists.
- `presenting-conference-talks`: conference talks and slide preparation from papers.
- `systems-paper-writing`: systems paper structure, patterns, and venue guidance.
- `humanizer`: reduce obvious AI-writing traces while preserving meaning.
- `canvas-design`: static visual design and concept figures.
- `docx`: Codex-native wrapper for Word document creation/editing workflows.
- `doc-coauthoring`: Codex-native staged coauthoring workflow.
- `arxiv-translator`: Codex-native wrapper for translating arXiv papers into Chinese.

## Install

Copy the folders under `skills/` into your Codex skills directory:

```powershell
$skillsDir = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME "skills" } else { Join-Path $HOME ".codex\skills" }
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
Copy-Item -Recurse -Force .\skills\* $skillsDir
```

Restart Codex after installing new skills.

## Licensing

This repository is a mixed-license adaptation. MIT and Apache-licensed upstream skills are adapted directly with attribution. Entries whose upstream licensing does not permit redistribution, or where no explicit license was available, are implemented as original Codex-native wrappers and do not copy upstream skill text.

See `THIRD_PARTY_NOTICES.md` for source and license details.
