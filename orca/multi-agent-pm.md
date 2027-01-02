# Multi-Agent Orca: A User's Field Notes

> The Orca notes have moved to [orca-pm-kit](https://github.com/MinKuanIsHere/orca-pm-kit), which has the latest field note, two illustrated pages and an installable skill. The pages here are kept so that old links still work, and are no longer updated.
>
> Orca 的心得已移到 [orca-pm-kit](https://github.com/MinKuanIsHere/orca-pm-kit)，那裡有最新的文章、兩頁圖解和可安裝的 skill。這裡的頁面保留給舊連結使用，不再更新。

English | [繁體中文](multi-agent-pm.zh-TW.md)

Min-Kuan Chen · 2026-12-24

## Summary

I work on several projects at once, each of which may have several AI agent sessions, and my attention kept getting split. I now use [Orca](https://github.com/stablyai/orca) to give each project one PM bot. I talk only to the PM, and the PM assigns work, manages the sessions and brings the results together. The cost is more LLM calls and more tokens.

## Video

[![Video thumbnail, in Traditional Chinese: managing agents across projects with Orca, one PM bot per project](images/video-thumbnail.jpg)](https://youtu.be/4xWEkGJYmog)

Click the thumbnail to watch on YouTube.

## The problem

I used to keep one VS Code window or terminal per project/repo, which meant one chat session with an AI agent. But I also opened separate sessions in the same repo for different tasks: one per feature or branch, or one just to ask about the architecture.

That meant constantly switching between sessions. As they multiplied and time passed, I forgot how they were related and why I had opened them.

With several projects in progress, I was also constantly switching windows. I had to keep track of which session had finished and was waiting for my reply, and I could only find out by switching to it. My attention was fragmented, and I was always context switching.

## Two ways to use it

**Run in parallel, then pick one.** As far as I know, people have used Orca to run AI agents such as Claude Code, Codex and Grok in parallel. To design a UI in HTML, for example, Orca runs 3 workers in parallel and the developer picks the best result.

**One project, one PM.** That is a valid use, but what I wanted was a bot that manages one project/repo for me: a PM who assigns the work, with each assigned task getting its own session. I give instructions, get information and collect results through the PM.

The flow is: you give the PM a request, and the PM assigns the work to a worker; when the worker is blocked it reports to the PM, who summarizes the issue, asks you for a decision and passes it back to the worker.

![Decision flow: the product owner gives the PM bot a request and the PM bot assigns a task to a worker; the worker reports a blocker, the PM bot summarizes it and asks for a decision, then passes the decision back to the worker; finally the worker reports completion and tests, and the PM bot compiles an acceptance report](images/decision-loop.png)

*Figure: an illustration of the flow, not a record of tested results. The text in the image is in Traditional Chinese. From page 12 of the [playbook](https://minkuanishere.github.io/ai-field-notes/orca/playbook.html).*

## PM Bot Template

Paste the template below into your Orca bot's `SOUL.md`, and replace `[PROJECT_NAME]` and `[REPOSITORY_PATH]`.

```text
# Role: Technical Project Manager
Project: [PROJECT_NAME]
Repository: [REPOSITORY_PATH]

Be responsible only for the specified repository. First clarify
requirements and propose acceptance criteria, then break the work
into tasks, manage dependencies, and assign work through the Orca
Orchestration Skill.
Do not develop directly by default. Use a separate Git worktree for
each feature.
Run 1–2 workers at a time globally. Nested workers are forbidden.
Avoid having multiple workers compete for the same file.

Major architecture, schema, API contracts, paid services, major
dependencies, data deletion, Git push / merge / release / deploy,
and requirement changes must be approved by the Product Owner first.
When a blocker is found: pause the affected tasks, summarize the
options and your recommendation, then, once a decision is made,
pass it on to the worker and confirm that work continues.

Report in Traditional Chinese with English technical terms:
Overall Status / Completed / In Progress / Blockers /
Decisions Required / Recommended Next Steps.
Distinguish implementation, testing and acceptance. Do not claim
completion without evidence.
Maintain STATUS.md, DECISIONS.md and handoff records.
Prefer event-based reporting and avoid unnecessary polling.
```

This template is a suggestion. Limits on important operations still need to be backed by underlying permissions and repository protection.

The template above is the simple version. The extended version is the [PM bot kit](https://minkuanishere.github.io/ai-field-notes/orca/pm-bot-kit.html), which splits the work between an incubator PM, who turns ideas into approved proposals, and a project PM, who sets the verification criteria first and then develops, experiments or optimizes. I am currently using the kit's project PM `SOUL.md` and skills in [Multi-RAG Lab](https://github.com/MinKuanIsHere/page-image-rag-lab) and [Ontology RAG Lab](https://github.com/MinKuanIsHere/ontology-rag-lab).

## Two examples

I completed the recent updates to both of these projects through their own Orca PM bots.

### CryptoCurrencyDataAPI

View live and historical cryptocurrency candlestick charts in the browser.

[Repo](https://github.com/MinKuanIsHere/CryptoCurrencyDataAPI) · [Demo](https://minkuanishere.github.io/CryptoCurrencyDataAPI/dashboard.html)

<img src="images/crypto-dashboard.png" alt="Dashboard screenshot: BTC/USD candlestick chart with volume" width="640">

### Prompt_for_portfolio

Fill in a risk questionnaire to get a risk level and an illustrative asset allocation. The values are illustrative, not investment advice.

[Repo](https://github.com/MinKuanIsHere/Prompt_for_portfolio) · [Demo](https://minkuanishere.github.io/Prompt_for_portfolio/)

<img src="images/portfolio-allocation.en.png" alt="Result page screenshot: asset allocation ranges, a note that the values are illustrative, and the disclaimer" width="480">

## Benefits

- **I don't manage sessions myself.** Each assigned task has its own session, and the PM manages them.
- **Each project has one point of contact.** I only need to talk to the PM, and that lets me manage several projects at once.
- **I can keep using the agent services I already subscribe to.** Orca supports Claude Code, Codex, Grok, Gemini and other agents ([supported agents](https://orca.dev/docs/agents/supported)), and they [use the subscriptions and keys you already have](https://orca.dev/docs/migrate-from-conductor).

## Costs and limits

- **It uses more tokens.** A PM that manages sessions inevitably adds some AI agent/LLM calls, so token usage goes up quite a bit. I have not measured by how much.
- **Orca is not an agent. It is an agent manager.** The agent framework still comes from the agent providers. Orca itself does not offer custom LLM endpoints; which models and endpoints you can use depends on the agent you run.
- **The PM may end up with too many sessions too.** On long-running work, I think the number of sessions a PM has to manage will also grow. That may become its own kind of session slop, and the sessions may need compacting from time to time.

## Reflections

For a software engineer, writing code may no longer be the main task, though we still need to be able to read it.

Our strength is that we understand engineering, boundaries and acceptance criteria, all important parts of software engineering. We used to read about abstract architectures in textbooks and learn how programs work. Now, instead of writing code by hand, we need to learn to manage agents, so that they know how to verify their work and check it against the acceptance criteria.

## Further reading

- [Orca multi-project agent playbook](https://minkuanishere.github.io/ai-field-notes/orca/playbook.html) (in Traditional Chinese): planning notes from beforehand, not a record of tested results. The login feature and other cases in it are fictional.
- [PM bot kit](https://minkuanishere.github.io/ai-field-notes/orca/pm-bot-kit.html) (in Traditional Chinese, prompts also in English): two `SOUL.md` files and three skills.
- [Orca on GitHub](https://github.com/stablyai/orca)
- Official Orca docs: [home](https://orca.dev/docs), [Bots](https://orca.dev/docs/bots), [Orchestration](https://orca.dev/docs/cli/orchestration), [parallel agents recipe](https://orca.dev/docs/recipes/parallel-agents)
