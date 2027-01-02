# 一個專案，一個 PM：我如何用 Orca 管理多個 AI agent

> The Orca notes have moved to [orca-pm-kit](https://github.com/MinKuanIsHere/orca-pm-kit), which has the latest field note, two illustrated pages and an installable skill. The pages here are kept so that old links still work, and are no longer updated.
>
> Orca 的心得已移到 [orca-pm-kit](https://github.com/MinKuanIsHere/orca-pm-kit)，那裡有最新的文章、兩頁圖解和可安裝的 skill。這裡的頁面保留給舊連結使用，不再更新。

[English](multi-agent-pm.md) | 繁體中文

Min-Kuan Chen · 2026-12-24

## 摘要

我同時進行多個專案，每個專案又可能有好幾個 AI agent session，注意力一直被切碎。現在我用 [Orca](https://github.com/stablyai/orca) 讓每個專案有一個 PM bot：我只跟 PM 溝通，由 PM 派工、管理 session、彙整結果。代價是 LLM 呼叫次數和 token 使用量會增加。

## 影片

[![影片縮圖：Orca 多專案 Agent 管理，一個專案一位 PM Bot](images/video-thumbnail.jpg)](https://youtu.be/4xWEkGJYmog)

點縮圖到 YouTube 觀看。

## 遇到的問題

我原本的做法是一個 VS Code 或 terminal 對應一個 project/repo，也就是一個 AI agent 的聊天 session。但任務不同時，我也會在同一個 repo 裡開不同的 session，例如依 feature 或 branch 分開，或只是想詢問架構。

這樣就得一直切換 session。當 session 變多、時間拉長，我會忘記它們之間的關聯，以及當初開它們的目的。

同時進行多個 project 時，視窗也要不斷切換。我還得隨時注意哪個 session 已經完成、正在等我回應，而且要切過去才會知道。注意力變得很碎片化，一直在 context switch。

## 兩種用法

**平行跑，再挑一個。** 就我所知，過去有人用 Orca 平行串接 Claude Code、Codex、Grok 等 AI agent。例如要設計一個 UI 的 HTML，就讓 Orca 平行跑 3 個 worker，再由開發者選出最好的。

**一個專案，一個 PM。** 上面當然也是一種用法，但我比較希望有一個 bot 幫我管理一個 project/repo，也就是有一個 PM（負責人）幫我派工，派出去的工作都有自己的 session。下命令、取得資訊、彙整結果，我都透過 PM。

流程是：你把需求交給 PM，PM 派工給 worker；worker 遇到阻塞時回報 PM，PM 彙整後請你決策，再把決策傳回 worker。

![決策流程圖：Product Owner 向 PM Bot 提出需求，PM Bot 分派任務給 Worker；Worker 回報阻塞，PM Bot 彙整並請求決策，再把決策傳回 Worker；最後 Worker 回報完成與測試，PM Bot 統整驗收報告](images/decision-loop.png)

*圖：流程示意，不是實測紀錄。取自 [playbook](https://minkuanishere.github.io/ai-field-notes/orca/playbook.html) 第 12 頁。*

## PM Bot Template

把下面的 template 貼到 Orca bot 的 `SOUL.md`，並替換 `[PROJECT_NAME]` 與 `[REPOSITORY_PATH]`。

```text
# Role: Technical Project Manager
Project: [PROJECT_NAME]
Repository: [REPOSITORY_PATH]

只負責指定 Repository；先釐清需求、提出驗收標準，
拆解 Task、管理依賴、透過 Orca Orchestration Skill 派工。
預設不直接開發；每個 Feature 使用獨立 Git Worktree；
全域同時 1–2 個 Worker，禁止巢狀 Worker。
避免多 Worker 競爭同一檔案。

重大架構、Schema、API Contract、付費服務、主要依賴、
刪除資料、Git Push / Merge / Release / Deploy 與需求變更
必須先取得 Product Owner 同意。
發現阻塞：暫停受影響 Task，彙整選項與建議，
取得決策後傳達給 Worker 並確認繼續。

以繁體中文與英文術語回報：
Overall Status / Completed / In Progress / Blockers /
Decisions Required / Recommended Next Steps。
區分實作、測試與驗收；無證據不得宣稱完成。
維護 STATUS.md、DECISIONS.md 與交接紀錄。
優先事件回報，避免不必要輪詢。
```

這是建議用的 template；重要操作的限制仍需要底層權限與 repository 保護配合。

上面是簡單版。延伸版是 [PM bot kit](https://minkuanishere.github.io/ai-field-notes/orca/pm-bot-kit.html)，把工作分給孵化 PM 與專案 PM：孵化 PM 把點子變成經核准的提案；專案 PM 先訂驗證標準，再開發、實驗或優化。我目前在 [Multi-RAG Lab](https://github.com/MinKuanIsHere/page-image-rag-lab) 和 [Ontology RAG Lab](https://github.com/MinKuanIsHere/ontology-rag-lab) 使用其中的專案 PM `SOUL.md` 和 skill。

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

## 代價與限制

- **token 會用得更多。** 因為需要 PM 來管理 session，勢必會多幾次 AI agent/LLM 呼叫，token 使用量自然也會上升不少。我沒有實際量測增加了多少。
- **Orca 不是 agent，而是 agent 管理器。** agent framework 還是仰賴各家 agent provider。Orca 本身不提供自訂 LLM endpoint；可用的模型與 endpoint 取決於你使用的 agent。
- **PM 自己也可能累積太多 session。** 我想在長期任務下，PM 需要管理的 session 也會增加，或許也會變成一種 session slop，可能需要適時 compact 這些 session。

## 反思

作為軟體工程師，撰寫程式本身或許不再是主要任務了，當然還是要看得懂。

我們的優勢在於懂工程、懂邊界、懂驗收標準，這些都是軟體工程重要的一環。過去我們從教科書閱讀抽象的架構、理解程式如何運作；現在不用再手刻程式碼，而是要學會管理 agent，讓它知道怎麼驗證與驗收。

## 延伸資料

- [Orca 多專案 Agent 管理 playbook](https://minkuanishere.github.io/ai-field-notes/orca/playbook.html)：事前規劃筆記，不是實測紀錄；登入功能等案例為虛構。
- [PM bot kit](https://minkuanishere.github.io/ai-field-notes/orca/pm-bot-kit.html)（網頁為繁體中文，prompt 另有英文版）：兩份 `SOUL.md` 與三個 skill。
- [Orca GitHub](https://github.com/stablyai/orca)
- Orca 官方文件：[首頁](https://orca.dev/docs)、[Bots](https://orca.dev/docs/bots)、[Orchestration](https://orca.dev/docs/cli/orchestration)、[平行 agent 範例](https://orca.dev/docs/recipes/parallel-agents)
