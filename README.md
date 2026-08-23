# Beyond the Model

**The Philosophy, Engineering, and Human Meaning of Agent Harnesses**  
*From Claude Code to Codex to DeepSeek Harness*

[中文版说明](README.zh-CN.md) · [Read the English book](BOOK.en.md) · [阅读中文版](BOOK.zh-CN.md)

This repository contains the bilingual 2026-08-23 expanded edition of *Beyond the Model*. It studies the systems around a language model that turn candidate text into bounded, observable, recoverable work: the agent loop, context assembly, tools, permissions, sandboxes, sessions, compaction, extensions, multi-agent coordination, interfaces, and human responsibility.

The book follows the public chronology **Claude Code → Codex → DeepSeek Harness** and connects the evolution of their harnesses to the model developments of 2025–2026. Its central claim is simple: model capability alone does not determine an agent's capacity to do work. The surrounding operating institution does.

## What the book covers

- How a model became an actor through tools, longer reasoning, memory, compaction, and multi-agent work.
- A shared engineering anatomy of a harness: turn, step, context, registry, router, approval, sandbox, event log, and recovery.
- Three distinct design philosophies: Claude Code as a productized interactive organism, Codex as an open protocolized harness platform, and DeepSeek Harness as a composable plugin society.
- Why autonomy should be bounded by authority, scope of effect, reversibility, evidence, and human attention.
- How harness design redistributes judgment, labor, trust, and responsibility among people and systems.

## Editions and formats

| Edition | Markdown | Word | PDF |
|---|---|---|---|
| English | [BOOK.en.md](BOOK.en.md) | [DOCX](releases/Beyond_the_Model_From_Claude_Code_to_Codex_to_DeepSeek_Harness_2026-08-23_Expanded_Edition.docx) | [PDF](releases/Beyond_the_Model_From_Claude_Code_to_Codex_to_DeepSeek_Harness_2026-08-23_Expanded_Edition.pdf) |
| 简体中文 | [BOOK.zh-CN.md](BOOK.zh-CN.md) | [DOCX](releases/模型之外_从Claude_Code到Codex再到DeepSeek_Harness_2026-08-23增订版.docx) | [PDF](releases/模型之外_从Claude_Code到Codex再到DeepSeek_Harness_2026-08-23增订版.pdf) |

The English edition was translated and terminology-checked with GPT-5.6 Terra against the finalized Chinese source. Both editions preserve the same chapter hierarchy, evidence boundary, source identifiers, dates, links, tables, and footnotes.

### Scale and verification

- Chinese: 24 source files, 91,605 characters including Markdown and 51,283 Han characters; 117-page final PDF.
- English: 24 source files, 254,750 characters including Markdown and 38,070 words; 110-page final PDF.
- Independent bilingual structure check: no differences in heading levels, table lines, lists, blockquotes, footnote labels, URLs, or pinned 40-character commits.
- Both DOCX files passed static accessibility auditing with zero high-, medium-, or low-severity findings. Every final PDF page was rasterized and visually inspected, with targeted checks of diagrams, ordered-list resets, split tables, and appendices.
- Release hashes are recorded in [CHECKSUMS.sha256](CHECKSUMS.sha256).

## Research boundary

The study separates four kinds of statement: source facts, engineering interpretations, philosophical judgments, and evidence limitations. Its frozen samples are documented in [research/SOURCES.md](research/SOURCES.md); the 2026-08-23 Codex update is documented separately in [research/CODEX-UPDATE-2026-08-23.md](research/CODEX-UPDATE-2026-08-23.md).

Important limits:

- The official Claude Code repository establishes product identity and public materials, but it does not expose the complete runtime core.
- A locally held third-party Claude Code source snapshot was used only for read-only structural research. It is not an official Anthropic open-source release, is not included here, and no proprietary source code is redistributed.
- OpenAI's repository makes the Codex CLI, SDKs, app-server, and related harness infrastructure open source; it does not make the IDE extension, Codex cloud, model service, or every hosted component open source.
- DeepSeek Harness was studied as a developer-preview project at a fixed commit. A snapshot does not imply future API stability.

## Repository layout

```text
BOOK.en.md                 Complete English manuscript
BOOK.zh-CN.md              中文完整书稿
releases/                  Final DOCX and PDF editions
research/SOURCES.md        Frozen samples, dates, commits, and evidence levels
research/CODEX-UPDATE-...  Official-doc and source-backed Codex update analysis
research/TERMINOLOGY.md    Terra translation glossary and terminology record
```

## Citation and rights

When citing the implementation analysis, include the edition date and the fixed source commit. Product behavior may have changed after 2026-08-23.

This public repository is provided for reading and research. No open-source license is granted for the book text. **All rights reserved.** Product names and trademarks belong to their respective owners.
