# 模型之外

**Agent Harness 的哲学、工程与人**  
*从 Claude Code 到 Codex，再到 DeepSeek Harness*

[English README](README.md) · [阅读中文版](BOOK.zh-CN.md) · [Read the English edition](BOOK.en.md)

这里发布《模型之外》2026-08-23 增订版的中英文完整书稿。它研究的是模型周围那套把候选文本变成有限、可观察、可恢复工作的系统：agent loop、上下文、工具、权限、沙箱、会话、压缩、扩展、多智能体协作、界面，以及最终由谁承担责任。

全书按照公开时间，以 **Claude Code → Codex → DeepSeek Harness** 为主线，同时追踪 2025—2026 年模型能力与 Harness 设计怎样共同演化。核心命题是：模型能力并不自动等于工作能力；决定模型能否真正工作的，是模型之外的运行制度。

## 本书讨论什么

- 模型怎样通过工具、长程推理、记忆、压缩和多智能体协作，从回答者变成行动者。
- 一台 Harness 的共同工程解剖：turn、step、上下文、注册表、路由器、批准、沙箱、事件日志和恢复。
- 三种不同设计哲学：产品化交互有机体 Claude Code、开放协议化 Harness 平台 Codex、可组合插件社会 DeepSeek Harness。
- 为什么自主必须受到委托权限、作用范围、后果可逆性、证据和人类注意力的共同约束。
- Harness 怎样在人与系统之间重新分配判断、劳动、信任和责任。

## 版本与格式

| 版本 | Markdown | Word | PDF |
|---|---|---|---|
| 简体中文 | [BOOK.zh-CN.md](BOOK.zh-CN.md) | [DOCX](releases/模型之外_从Claude_Code到Codex再到DeepSeek_Harness_2026-08-23增订版.docx) | [PDF](releases/模型之外_从Claude_Code到Codex再到DeepSeek_Harness_2026-08-23增订版.pdf) |
| English | [BOOK.en.md](BOOK.en.md) | [DOCX](releases/Beyond_the_Model_From_Claude_Code_to_Codex_to_DeepSeek_Harness_2026-08-23_Expanded_Edition.docx) | [PDF](releases/Beyond_the_Model_From_Claude_Code_to_Codex_to_DeepSeek_Harness_2026-08-23_Expanded_Edition.pdf) |

英文版由 GPT-5.6 Terra 依据定稿后的中文源稿完成翻译与术语核对。中英文版保持相同的章节层级、证据边界、源码标识、日期、链接、表格和脚注。

### 规模与验证

- 中文版：24 个源文件，含 Markdown 共 91,605 字符、51,283 个汉字；最终 PDF 117 页。
- 英文版：24 个源文件，含 Markdown 共 254,750 字符、38,070 个英文词；最终 PDF 110 页。
- 独立中英结构校验：标题层级、表格行、列表、引用块、脚注标签、URL 与 40 位固定提交号均无差异。
- 两份 DOCX 的静态可访问性审计均为 0 个高、中、低级问题；两份最终 PDF 已逐页栅格化检查，并重点复核流程图、编号重置、跨页表格和附录。
- 发布文件哈希见 [CHECKSUMS.sha256](CHECKSUMS.sha256)。

## 研究边界

本书把四类内容明确分开：源码事实、工程解释、哲学判断和证据缺口。固定研究样本见 [research/SOURCES.md](research/SOURCES.md)，Codex 2026-08-23 更新的官方资料与源码分析见 [research/CODEX-UPDATE-2026-08-23.md](research/CODEX-UPDATE-2026-08-23.md)。

需要特别说明：

- Claude Code 官方仓库能够证明产品身份和公开材料，但不包含完整运行内核。
- 本书只在用户本机对一份第三方 Claude Code 源码快照做只读结构研究。它不是 Anthropic 官方开源发布，本仓库不包含该快照，也不再分发任何专有源码。
- OpenAI 开源的是 Codex CLI、SDK、app-server 及相关 Harness 基础设施，不等于 IDE extension、Codex cloud、模型服务和全部托管组件都已开源。
- DeepSeek Harness 以固定提交的开发者预览版本为样本；一次快照不代表未来接口稳定性。

## 仓库结构

```text
BOOK.zh-CN.md              中文完整书稿
BOOK.en.md                 Complete English manuscript
releases/                  中英文最终 DOCX 与 PDF
research/SOURCES.md        固定样本、日期、提交与证据等级
research/CODEX-UPDATE-...  Codex 本次更新的官方资料与源码分析
research/TERMINOLOGY.md    Terra 翻译术语表与最终术语记录
```

## 引用与权利

引用源码分析时，请同时注明本书版本日期和固定提交。2026-08-23 之后产品行为可能已经变化。

本公开仓库供阅读与研究使用，不因公开访问而授予书稿的开源许可。**保留所有权利。** 产品名称与商标归各自权利人所有。
