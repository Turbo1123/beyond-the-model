# Frozen Research Samples and Evidence Boundary

This file records the samples used by the 2026-08-23 expanded edition. The systems are ordered by first public appearance: **Claude Code → Codex → DeepSeek Harness**. Product behavior may have changed after the reading date.

## 1. Claude Code

- First public preview: 2025-02-24, with Claude 3.7 Sonnet.
- General availability: 2025-05-22, with Claude 4.
- Official product sources: <https://www.anthropic.com/news/claude-3-7-sonnet> and <https://www.anthropic.com/news/claude-4>.
- Official repository: <https://github.com/anthropics/claude-code>.
- Frozen official-repository commit: `2d5c1bab92971bbdaecdb1767481973215ee7f2d` (2026-03-30 23:53:01 UTC).
- License text in that sample: `© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service.`

The official repository establishes product identity, plugins, examples, and support materials, but it does not expose the complete Claude Code runtime core.

### Locally held third-party snapshot

- Frozen commit: `4b9d30f7953273e567a18eb819f4eddd45fcc877` (2026-03-31 03:34:03 -0700).
- Sample shape: 1,903 tracked files; primarily TypeScript, Bun, and React/Ink.
- Use in the book: read-only structural study of the query loop, tool system, permission context, interactive UI, and worker coordination.

This snapshot is **not** an official Anthropic open-source release. A third party cannot grant rights to Anthropic code merely by attaching a permissive license. The snapshot and its source code are not included or redistributed in this repository. Product facts are grounded in Anthropic's official materials; observations from the snapshot are explicitly described as local-snapshot evidence.

## 2. OpenAI Codex

- Open-source CLI launch: 2025-04-16; the early public CLI defaulted to `o4-mini`.
- Cloud research preview: 2025-05-16; powered by `codex-1`, a model optimized from o3.
- Official repository: <https://github.com/openai/codex>.
- Frozen main-branch commit: `c9b19deb09c1841ce7acc33ddb96276030936a29` (2026-08-23 10:06:57 UTC).
- Comparison baseline: `85fc4def358b7df21883e72ae8dda43a0f572f32` (2026-08-15).
- Baseline-to-snapshot diff: 1,554 files changed; 101,540 insertions; 22,686 deletions.
- Latest stable release at reading time: `rust-v0.149.0` (2026-08-20).
- License: Apache-2.0.
- Reading date: 2026-08-23.
- Official platform article: <https://learn.chatgpt.com/blog/codex-as-a-platform>.
- Official documentation: <https://learn.chatgpt.com/docs/open-source>, <https://learn.chatgpt.com/docs/app-server>, and <https://learn.chatgpt.com/docs/codex-sdk>.
- Principal code evidence: `codex-rs/core/src/session/`, `codex-rs/core/src/tasks/`, `codex-rs/core/src/context/`, `codex-rs/core/src/tools/`, `codex-rs/protocol/`, `codex-rs/app-server-protocol/`, `codex-rs/app-server/`, `codex-rs/core-plugins/`, `codex-rs/exec-server/`, `codex-rs/state/`, `codex-rs/memories/`, `sdk/typescript/`, and `sdk/python/`.

OpenAI's public boundary is important: the CLI, SDKs, app-server, and related harness infrastructure are open source; the IDE extension, Codex cloud, model access, and hosted services are not thereby open sourced. The fixed main-branch snapshot is an evolving implementation, not the same thing as the latest stable release.

For the detailed update analysis, see [CODEX-UPDATE-2026-08-23.md](CODEX-UPDATE-2026-08-23.md).

## 3. DeepSeek Harness

- Public repository created: 2026-08-13 11:56:32 UTC.
- Official repository: <https://github.com/deepseek-ai/deepseek-harness>.
- Frozen commit: `47f943859bef60e4160492346772ded9b24f765a`.
- Default branch: `master`.
- License: MIT.
- Reading date: 2026-08-15.
- State at reading time: developer preview; breaking changes were explicitly possible.
- Principal evidence: `docs/architecture.md`, `packages/core/agent-loop/`, `packages/core/tools/`, `packages/core/session/`, `packages/interaction/user-approval/`, and `packages/boot/app-boot/`.

The sample treats the harness itself as a composable object: model adapters, tool registries, session logs, and agent loops participate in a Cordis-based plugin tree.

## 4. Model-development timeline used in the book

The book selects model developments that materially changed harness design, rather than attempting a complete model catalogue:

- **Claude:** hybrid reasoning and action scaling in Claude 3.7 Sonnet; tool use during thought, parallel tools, and memory in Claude 4; checkpoint, subagent, hook, background-task, compaction, agent-team, dynamic-workflow, and longer-autonomy developments through later generations.
- **OpenAI:** the `o4-mini`-based early CLI; o3-based `codex-1`; GPT-5-Codex for interactive and long-running work; native compaction in GPT-5.1-Codex-Max; computer use and tool search in GPT-5.4; model tiers, programmatic tool calling, and multi-agent work in GPT-5.6.
- **DeepSeek:** V3 as a general MoE base; R1 reasoning; V3.1 hybrid reasoning and agent post-training; V3.2 context efficiency; V4-Flash/Pro agent capabilities, Responses API support, and reasoning-intensity controls; then the public DeepSeek Harness.

Vendor-reported benchmarks are evidence about a stated model, task, budget, and harness configuration—not a fair cross-vendor ranking by themselves.

## 5. Evidence levels

- **A:** Directly supported by source, license text, tests, or official architecture documentation at a fixed commit.
- **B:** Supported by an official product document or repository README, but not verified line by line in matching source.
- **C:** Engineering interpretation supported by multiple implementation details.
- **D:** Philosophical, social, or product judgment argued by the book; not presented as a source-code fact.

