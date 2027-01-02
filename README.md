# AI Field Notes

Personal notes by Min-Kuan Chen on AI tools, concepts and workflows. The table below says what each note covers and when it is worth reading, so that people and AI agents can decide from this page alone.

> The Orca notes have moved to [orca-pm-kit](https://github.com/MinKuanIsHere/orca-pm-kit), which has the latest field note, two illustrated pages and an installable skill. The pages here are kept so that old links still work, and are no longer updated.
>
> Orca 的心得已移到 [orca-pm-kit](https://github.com/MinKuanIsHere/orca-pm-kit)，那裡有最新的文章、兩頁圖解和可安裝的 skill。這裡的頁面保留給舊連結使用，不再更新。

## Contents

| Article | What it covers | Read this when | Languages | Date |
| --- | --- | --- | --- | --- |
| [Multi-Agent Orca: A User's Field Notes](orca/multi-agent-pm.md) | Using Orca with one PM bot per project: the problem it addresses, how it differs from running agents in parallel, a PM bot template, two example projects, benefits, costs and limits.<br>用 Orca 讓每個專案有一個 PM bot：要解決的問題、與平行 agent 用法的差異、PM bot template、兩個範例、優點與代價。 | You are juggling many AI agent sessions across several repos, or deciding whether to put a PM agent between you and your workers. Not an install or setup guide. | [English](orca/multi-agent-pm.md) · [繁體中文](orca/multi-agent-pm.zh-TW.md) | 2026-12-24 |
| [PM Bot Kit for Orca](https://minkuanishere.github.io/ai-field-notes/orca/pm-bot-kit.html) | Two `SOUL.md` files (an incubator PM and a project PM) and three skills (`handoff-brief`, `research-experiment`, `legacy-audit`), ready to copy.<br>可直接複製的兩份 `SOUL.md`（孵化 PM、專案 PM）與三個 skill（`handoff-brief`、`research-experiment`、`legacy-audit`）。 | You want to set up your own PM bot. | [Traditional Chinese](https://minkuanishere.github.io/ai-field-notes/orca/pm-bot-kit.html); prompts also in English | 2026-12-25 |
| [PDF to Markdown: Choosing a Tool](https://minkuanishere.github.io/ai-field-notes/pdf2md/pdf-to-markdown.html) | An illustrated comparison of MarkItDown, PyMuPDF4LLM, Docling, Marker and MinerU: how each pipeline works, which components they share, throughput, hardware, licenses, benchmarks and limits.<br>圖解五個 PDF 轉 Markdown 工具：各自的架構、共用的零件、速度與硬體、授權、評測分數和選法。 | You need to feed PDFs to an LLM or a RAG system and are deciding which tool and mode to use. Not an install guide. | [Traditional Chinese](https://minkuanishere.github.io/ai-field-notes/pdf2md/pdf-to-markdown.html) | 2026-12-28 |

## Example: Orca with one PM bot per project

Orca's Bots list shows five bots (PMs), most of them named after the one project they manage. Three of them have workers listed underneath. See [the article](orca/multi-agent-pm.md) for how this works.

Orca 的 Bots 列表中有五個 bot（PM），大多以各自管理的 project 命名，其中三個底下列出了 worker。詳見[文章](orca/multi-agent-pm.zh-TW.md)。

<img src="orca/images/orca-bots-overview.png" alt="Orca's Bots list with five bots, most named after a project; each of the first three has worker sessions listed under its main chat (Orca 的 Bots 列表：五個 bot，前三個的主聊天底下列有 worker)" width="322">

## Adding a note

- Same topic: add a file to the existing folder. New topic: create a new folder.
- Add one row to the table: what the note covers, when to read it, languages and date, plus a one-line description in Traditional Chinese.
- Keep the content in the note, not in this README.

## License

[CC BY 4.0](LICENSE) © 2026 Min-Kuan Chen
