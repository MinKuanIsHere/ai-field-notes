# 一個專案，一個 PM：我如何用 Orca 管理多個 AI agent

[English](multi-agent-pm.md) | 繁體中文

Min-Kuan Chen · 2026-12-24

## 摘要

我同時進行多個專案，每個專案又可能有好幾個 AI agent session，注意力一直被切碎。現在我用 [Orca](https://github.com/stablyai/orca) 讓每個專案有一個 PM bot：我只跟 PM 溝通，由 PM 派工、管理 session、彙整結果。代價是 LLM 呼叫次數和 token 使用量會增加。

## 影片

[![影片縮圖：Orca 多專案 Agent 管理，一個專案一位 PM Bot](images/video-thumbnail.jpg)](https://youtu.be/u6vbeNXoUtc)

點縮圖到 YouTube 觀看。

## 遇到的問題

我原本的做法是一個 VS Code 或 terminal 對應一個 project/repo，也就是一個 AI agent 的聊天 session。但任務不同時，我也會在同一個 repo 裡開不同的 session，例如依 feature 或 branch 分開，或只是想詢問架構。

這樣就得一直切換 session。當 session 變多、時間拉長，我會忘記它們之間的關聯，以及當初開它們的目的。

同時進行多個 project 時，視窗也要不斷切換。我還得隨時注意哪個 session 已經完成、正在等我回應，而且要切過去才會知道。注意力變得很碎片化，一直在 context switch。

## 兩種用法

**平行跑，再挑一個。** 就我所知，過去有人用 Orca 平行串接 Claude Code、Codex、Grok 等 AI agent。例如要設計一個 UI 的 HTML，就讓 Orca 平行跑 3 個 worker，再由開發者選出最好的。

**一個專案，一個 PM。** 上面當然也是一種用法，但我比較希望有一個 bot 幫我管理一個 project/repo，也就是有一個 PM（負責人）幫我派工，派出去的工作都有自己的 session。下命令、取得資訊、彙整結果，我都透過 PM。

```mermaid
flowchart TD
    O[Owner] --> A[專案 A 的 PM bot]
    O --> B[專案 B 的 PM bot]
    A --> A1[Worker<br/>自己的 session / worktree]
    A --> A2[Worker<br/>自己的 session / worktree]
    B --> B1[Worker<br/>自己的 session / worktree]
```

## 兩個範例

這兩個專案近期的改版，都是我透過它們各自的 Orca PM bot 完成的。

### CryptoCurrencyDataAPI

在瀏覽器查看即時與歷史加密貨幣 K 線圖。

[Repo](https://github.com/MinKuanIsHere/CryptoCurrencyDataAPI) · [Demo](https://minkuanishere.github.io/CryptoCurrencyDataAPI/dashboard.html)

<img src="images/crypto-dashboard.png" alt="Dashboard 截圖：BTC/USD K 線圖與成交量" width="640">

### Prompt_for_portfolio

填寫風險問卷，得到風險等級與示意資產配置。數值為示意，不是投資建議。

[Repo](https://github.com/MinKuanIsHere/Prompt_for_portfolio) · [Demo](https://minkuanishere.github.io/Prompt_for_portfolio/?lang=zh-TW)

<img src="images/portfolio-allocation.zh-TW.png" alt="結果頁截圖：資產配置區間、示意值說明與免責聲明" width="480">

## 優點

- **不用自己管理 session。** 每件派出去的工作都有自己的 session，由 PM 管理。
- **每個專案只有一個窗口。** 我只需要跟 PM 溝通，就可以同時管理多個 project。
- **可以沿用已經訂閱的 agent 服務。** Orca 支援 Claude Code、Codex、Grok、Gemini 等 agent（[支援清單](https://orca.dev/docs/agents/supported)），並[沿用你既有的訂閱與 key](https://orca.dev/docs/migrate-from-conductor)。
- **也可以使用自己的 endpoint。** 前提是你用的 agent 支援，並在該 agent 裡設定。官方文件的例子是[在支援 OpenAI-compatible provider 的 agent 裡設定 base URL](https://orca.dev/docs/agents/glm-agent)，再從 Orca 啟動。

## 代價與限制

- **token 會用得更多。** 因為需要 PM 來管理 session，勢必會多幾次 AI agent/LLM 呼叫，token 使用量自然也會上升不少。我沒有實際量測增加了多少。
- **Orca 不是 agent，而是 agent 管理器。** agent framework 還是仰賴各家 agent provider。
- **PM 自己也可能累積太多 session。** 我想在長期任務下，PM 需要管理的 session 也會增加，或許也會變成一種 session slop，可能需要適時 compact 這些 session。

## 反思

作為軟體工程師，撰寫程式本身或許不再是主要任務了，當然還是要看得懂。

我們的優勢在於懂工程、懂邊界、懂驗收標準，這些都是軟體工程重要的一環。過去我們從教科書閱讀抽象的架構、理解程式如何運作；現在不用再手刻程式碼，而是要學會管理 agent，讓它知道怎麼驗證與驗收。

## 延伸資料

- [Orca 多專案 Agent 管理 playbook](https://minkuanishere.github.io/ai-field-notes/orca/playbook.html)：事前規劃筆記，不是實測紀錄；登入功能等案例為虛構。
- [Orca GitHub](https://github.com/stablyai/orca)
- Orca 官方文件：[首頁](https://orca.dev/docs)、[Bots](https://orca.dev/docs/bots)、[Orchestration](https://orca.dev/docs/cli/orchestration)、[平行 agent 範例](https://orca.dev/docs/recipes/parallel-agents)
