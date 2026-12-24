# Multi-Agent Orca: A User's Field Notes

English | [繁體中文](multi-agent-pm.zh-TW.md)

Min-Kuan Chen · 2026-12-24

## Summary

I work on several projects at once, each of which may have several AI agent sessions, and my attention kept getting split. I now use [Orca](https://github.com/stablyai/orca) to give each project one PM bot. I talk only to the PM, and the PM assigns work, manages the sessions and brings the results together. The cost is more LLM calls and more tokens.

## Video

[![Video thumbnail, in Chinese: managing agents across projects with Orca, one PM bot per project](images/video-thumbnail.jpg)](https://youtu.be/u6vbeNXoUtc)

Click the thumbnail to watch on YouTube.

## The problem

I used to keep one VS Code window or terminal per project/repo, which meant one chat session with an AI agent. But I also opened separate sessions in the same repo for different tasks: one per feature or branch, or one just to ask about the architecture.

That meant constantly switching between sessions. As they multiplied and time passed, I forgot how they were related and why I had opened them.

With several projects in progress, I was also constantly switching windows. I had to keep track of which session had finished and was waiting for my reply, and I could only find out by switching to it. My attention was fragmented, and I was always context switching.

## Two ways to use it

**Run in parallel, then pick one.** As far as I know, people have used Orca to run AI agents such as Claude Code, Codex and Grok in parallel. To design a UI in HTML, for example, Orca runs 3 workers in parallel and the developer picks the best result.

**One project, one PM.** That is a valid use, but what I wanted was a bot that manages one project/repo for me: a PM who assigns the work, with each assigned task getting its own session. I give instructions, get information and collect results through the PM.

```mermaid
flowchart TD
    O[Owner] --> A[PM bot for project A]
    O --> B[PM bot for project B]
    A --> A1[Worker<br/>own session / worktree]
    A --> A2[Worker<br/>own session / worktree]
    B --> B1[Worker<br/>own session / worktree]
```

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
- **You can also use your own endpoint.** This works if your agent supports it, and you set it up in that agent. The example in the official docs is [setting a base URL in an agent that supports OpenAI-compatible providers](https://orca.dev/docs/agents/glm-agent), then launching it from Orca.

## Costs and limits

- **It uses more tokens.** A PM that manages sessions inevitably adds some AI agent/LLM calls, so token usage goes up quite a bit. I have not measured by how much.
- **Orca is not an agent. It is an agent manager.** The agent framework still comes from the agent providers.
- **The PM may end up with too many sessions too.** On long-running work, I think the number of sessions a PM has to manage will also grow. That may become its own kind of session slop, and the sessions may need compacting from time to time.

## Reflections

For a software engineer, writing code may no longer be the main task, though we still need to be able to read it.

Our strength is that we understand engineering, boundaries and acceptance criteria, all important parts of software engineering. We used to read about abstract architectures in textbooks and learn how programs work. Now, instead of writing code by hand, we need to learn to manage agents, so that they know how to verify their work and check it against the acceptance criteria.

## Further reading

- [Orca multi-project agent playbook](https://minkuanishere.github.io/ai-field-notes/orca/playbook.html) (in Chinese): planning notes from beforehand, not a record of tested results. The login feature and other cases in it are fictional.
- [Orca on GitHub](https://github.com/stablyai/orca)
- Official Orca docs: [home](https://orca.dev/docs), [Bots](https://orca.dev/docs/bots), [Orchestration](https://orca.dev/docs/cli/orchestration), [parallel agents recipe](https://orca.dev/docs/recipes/parallel-agents)
