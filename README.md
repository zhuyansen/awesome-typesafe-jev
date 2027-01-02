# Awesome TypeSafe Jev

[中文](README.zh-CN.md)

Open-source projects built on **TypeSafe Jev**, the decision model: agents and computer use, developer tools, SDKs and MCP servers, classification apps, and open replicas. 367 repos, each one read and security-graded by [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top).

Live page with filters: **[https://agentskillshub.top/best/typesafe-jev/](https://agentskillshub.top/best/typesafe-jev/)** · refreshed every 8 hours

## Which one to try first

We ran the quick start of 12 of these projects with a Jev key. This is what we would try first; the [full results](#tested) are below.

- 🥇 **To search code by what it does: [jevgrep](https://github.com/dzhng/jevgrep)**  
  One npm install, one command to save the key, a doctor check that confirmed the connection, and a search that returned a result. No other key or account needed.
- 🥈 **To cut what Claude Code spends on compaction: [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)**  
  It ran in one Jev request (under half a second) and returned keep-or-drop decisions for each tool call. The README's example is cut short, so expect to write a few more messages before Jev is asked anything.
- 🥉 **To use Jev from any agent, as MCP tools: [jev-mcp](https://github.com/jkudish/jev-mcp)**  
  Registered with one claude mcp add and answered its first call: one claim verified, one contradicted. There is no command-line example; you call it from an agent.

**A Jev key alone is not enough for these:** jev-ultrafast (the most-starred project here also needs a paid text-model key); foreman (needs the Codex CLI signed in); jev-search (needs a Cloudflare account).

Whichever you pick: every project that ran did so on a few Jev calls costing a fraction of a cent, so trying one is cheap. Read what else a project needs before you start.

*Listed by GitHub stars. These projects do different jobs, so this is not a ranking of quality: it is whether a new user with only a Jev key gets through the README's first example. One run each, a handful of Jev calls.*


## What these projects look like

<table>
<tr>
<td align="center" valign="top" width="33%"><b>🧱 Jev frameworks</b><br><sub>76 repos</sub><br><br><a href="https://github.com/dante01yoon/ComfyUI-SystemOne"><img src="assets/previews/dante01yoon__ComfyUI-SystemOne.gif" width="260" alt="dante01yoon/ComfyUI-SystemOne"></a><br><sub>Platforms and harnesses that cover many uses of Jev.</sub><br><a href="#type-general"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔁 Open Jev replicas</b><br><sub>74 repos</sub><br><br><a href="https://github.com/slavabars/decision-cascade"><img src="assets/previews/slavabars__decision-cascade.gif" width="260" alt="slavabars/decision-cascade"></a><br><sub>Open models and servers that reproduce or replace Jev, to self-host.</sub><br><a href="#type-replica"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🤖 Jev agents & computer use</b><br><sub>35 repos</sub><br><br><a href="https://github.com/0x7067/jev-browse"><img src="assets/previews/0x7067__jev-browse.gif" width="260" alt="0x7067/jev-browse"></a><br><sub>Agents that act: browser and computer use, games, task runners.</sub><br><a href="#type-agent"><b>View the list →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🧩 Jev developer tools</b><br><sub>99 repos</sub><br><br><a href="https://github.com/adityajha2005/decisionkit"><img src="assets/previews/adityajha2005__decisionkit.gif" width="260" alt="adityajha2005/decisionkit"></a><br><sub>Coding-agent plugins, code search and review, routing, context compaction.</sub><br><a href="#type-devtool"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔌 Jev SDKs, MCP & APIs</b><br><sub>47 repos</sub><br><br><a href="https://github.com/dongxinsuperman/jev-phone"><img src="assets/previews/dongxinsuperman__jev-phone.gif" width="260" alt="dongxinsuperman/jev-phone"></a><br><sub>Client libraries, MCP servers and local endpoints for calling Jev.</sub><br><a href="#type-sdk"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🏷 Classification & business</b><br><sub>18 repos</sub><br><br><a href="https://github.com/zzsong1023/jev-market-reflex"><img src="assets/previews/zzsong1023__jev-market-reflex.gif" width="260" alt="zzsong1023/jev-market-reflex"></a><br><sub>Document classification, finance, trading, support triage.</sub><br><a href="#type-business"><b>View the list →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>💬 Chat & personal apps</b><br><sub>18 repos</sub><br><br><sub>Chat assistants, smart input, personal memory.</sub><br><a href="#type-consumer"><b>View the list →</b></a></td>
</tr>
</table>

## Contents

- [🧪 Tested end to end](#tested)
- [🧱 Jev frameworks](#type-general) (76)
- [🔁 Open Jev replicas](#type-replica) (74)
- [🤖 Jev agents & computer use](#type-agent) (35)
- [🧩 Jev developer tools](#type-devtool) (99)
- [🔌 Jev SDKs, MCP & APIs](#type-sdk) (47)
- [🏷 Classification & business](#type-business) (18)
- [💬 Chat & personal apps](#type-consumer) (18)

## How a repo gets on the list

1. It uses Jev: it calls the model, wraps it, or reproduces or replaces it. A project that only mentions Jev, or a different project that happens to be named Jev, does not count.
2. It is software someone can install or run, not a list of links or a placeholder.
3. It has a README. Without one it cannot be graded.
4. At 50 stars or more it is listed on topic alone. Under 50 it must also reach the top tier of a README quality bar (shows it working, one-command start, a concrete outcome, complete docs), and have 5 stars.

The questions are answered by Jev itself reading each README, not by hand. A repo near a cut-off can land on either side; open an issue if one is misfiled.

<a id="tested"></a>
## 🧪 First-run test

On 2026-10-11 we took 12 of these projects that call the hosted Jev API and gave each the same test in a throwaway sandbox, driven by Claude Code (Claude Opus 5.5): install it the way its README says, then run the README's first example once, with a Jev API key in the environment and nothing else (no GPU, no desktop, no other paid keys, no accounts). The projects do different jobs, so this does not compare how good they are. It answers one thing: can a new user get it running.

**What we found:** 8 of the 11 we could judge ran their quick start on a Jev key alone, each in about a minute and on a handful of Jev calls. The 3 that did not each need something more: a second paid key, a signed-in Codex CLI, or a Cloudflare account. The most-starred project on the page is one of them.

| # | Project | ★ | Quick start | What it needs | Steps beyond the README | Jev calls | Install and run |  |
|---|---|---|---|---|---|---|---|---|
| 1 | [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) | 22,555 | Did not run | Needs a second paid key: Jev picked the first action, then the agent stopped for want of a text-model key (TEXT_MODEL_API_KEY). | 3 | 1 | 86 s | [evidence](https://agentskillshub.top/best-runs/jev/browser-use__jev-ultrafast.html) |
| 2 | [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) | 7,570 | Ran | A Jev key only | 4 | 1 | 52 s | [evidence](https://agentskillshub.top/best-runs/jev/tamaratran__fast-jev-compaction.html) |
| 3 | [jevgrep](https://github.com/dzhng/jevgrep) | 2,544 | Ran | A Jev key only | 5 | 11 | 60 s | [evidence](https://agentskillshub.top/best-runs/jev/dzhng__jevgrep.html) |
| 4 | [hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills) | 1,074 | Ran | A Jev key only | 3 | 1 | 39 s | [evidence](https://agentskillshub.top/best-runs/jev/kerpopule__hermes-jev-skills.html) |
| 5 | [foreman](https://github.com/thruwire/foreman) | 732 | Did not run | Jev's routing and assessments came back, but its default workers need the Codex CLI installed and signed in. | 3 | 4 | 71 s | [evidence](https://agentskillshub.top/best-runs/jev/thruwire__foreman.html) |
| 6 | [jev-review](https://github.com/devagrawal09/jev-review) | 680 | Ran | A Jev key only | 3 | 12 | 56 s | [evidence](https://agentskillshub.top/best-runs/jev/devagrawal09__jev-review.html) |
| 7 | [jev-seo](https://github.com/AgriciDaniel/jev-seo) | 547 | Ran | A Jev key only | 2 | 2 | 53 s | [evidence](https://agentskillshub.top/best-runs/jev/AgriciDaniel__jev-seo.html) |
| 8 | [jev-search](https://github.com/superagents-lab/jev-search) | 529 | Did not run | Needs a Cloudflare account: its dev server opens a remote Workers AI session and would not start without one. | 3 | 0 | 103 s | [evidence](https://agentskillshub.top/best-runs/jev/superagents-lab__jev-search.html) |
| 9 | [docjev](https://github.com/jerryjliu/docjev) | 523 | Ran | A Jev key only | 2 | 1 | 55 s | [evidence](https://agentskillshub.top/best-runs/jev/jerryjliu__docjev.html) |
| 10 | [jev-mcp](https://github.com/jkudish/jev-mcp) | 516 | Ran | A Jev key only | 3 | 1 | 44 s | [evidence](https://agentskillshub.top/best-runs/jev/jkudish__jev-mcp.html) |
| 11 | [JevRouter](https://github.com/BillionsBobby/JevRouter) | 457 | Ran | A Jev key only | 3 | 1 | 46 s | [evidence](https://agentskillshub.top/best-runs/jev/BillionsBobby__JevRouter.html) |

**Could not be judged in a sandbox:** jev-router (It routes inside a signed-in Claude Code or Codex; our sandbox runs Claude Code on a token, which it does not accept, so the test could not reach its first step.)

[All results, prompts and scripts](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/jev-runs/RESULTS.md) · [https://agentskillshub.top/best/typesafe-jev/#test-results](https://agentskillshub.top/best/typesafe-jev/#test-results)

<a id="type-general"></a>
## 🧱 Jev frameworks

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/typesafe-jev/#type-general)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Sheltercosmo/jev4pg"><img src="assets/previews/Sheltercosmo__jev4pg.gif" width="260" alt="Sheltercosmo/jev4pg"></a><br><sub><a href="https://github.com/Sheltercosmo/jev4pg">Sheltercosmo/jev4pg</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/jmagly/aiwg"><img src="assets/previews/jmagly__aiwg.jpg" width="260" alt="jmagly/aiwg"></a><br><sub><a href="https://github.com/jmagly/aiwg">jmagly/aiwg</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/disler/pi-durable-news-agent"><img src="assets/previews/disler__pi-durable-news-agent.jpg" width="260" alt="disler/pi-durable-news-agent"></a><br><sub><a href="https://github.com/disler/pi-durable-news-agent">disler/pi-durable-news-agent</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [nokia-applied-research/AnyJev](https://github.com/nokia-applied-research/AnyJev) | 1.8k | Turn any LLM into a Jev-style decision model: typed decisions, real probabilities, no training. (continue updating, welcome any issue and PR request) | [SAFE](https://agentskillshub.top/skill/nokia-applied-research/AnyJev/) |
| [kerpopule/hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills) | 1.4k | Jev-powered model routing, memory, compaction, skill selection, computer and browser use for Hermes agents (also Claude Code and Codex) | [SAFE](https://agentskillshub.top/skill/kerpopule/hermes-jev-skills/) |
| [datawhalechina/jev-cookbook](https://github.com/datawhalechina/jev-cookbook) | 747 | 面向 System One 决策模型的开源中文教程与评测库：实测 Jev 1.16、Gemini Decision 2 与 GPT-6 Luna（文本 + 视觉），含多模态实验室与 Laya RLCD 微调。 | [SAFE](https://agentskillshub.top/skill/datawhalechina/jev-cookbook/) |
| [anteloc/ldraw-nova](https://github.com/anteloc/ldraw-nova) | 632 | Agent tooling for generative LEGO models building, built with Astra and Opus 5.5, powered by Jev | [SAFE](https://agentskillshub.top/skill/anteloc/ldraw-nova/) |
| [jkudish/jev-mcp](https://github.com/jkudish/jev-mcp) | 615 | Fast, cheap, typed judgments from TypeSafe's Jev model, as MCP tools. | [SAFE](https://agentskillshub.top/skill/jkudish/jev-mcp/) |
| [superagents-lab/jev-search](https://github.com/superagents-lab/jev-search) | 574 | Search the web with TypeSafe's Jev: source selection, query understanding and relevance ranking. Built with Search1API. | [SAFE](https://agentskillshub.top/skill/superagents-lab/jev-search/) |
| [TianyuCodings/JevHarness](https://github.com/TianyuCodings/JevHarness) | 538 | LLM-authored task-specific Jev harnesses with optional full-trajectory reward reflection and GEPA evolution. | [SAFE](https://agentskillshub.top/skill/TianyuCodings/JevHarness/) |
| [dabit3/jev-experiments](https://github.com/dabit3/jev-experiments) | 418 |  | [SAFE](https://agentskillshub.top/skill/dabit3/jev-experiments/) |
| [kitze/unclutter](https://github.com/kitze/unclutter) | 399 | WXT browser extension: Jev-powered page clutter removal with reusable template rules. | [SAFE](https://agentskillshub.top/skill/kitze/unclutter/) |
| [sutro-sh/jev-align](https://github.com/sutro-sh/jev-align) | 324 | Build calibrated AI Functions from human feedback using Jev and GEPA. | [SAFE](https://agentskillshub.top/skill/sutro-sh/jev-align/) |
| [RomanSlack/jev-drone](https://github.com/RomanSlack/jev-drone) | 309 | Camera-only autonomous drone in MuJoCo with a small judgment model (TypeSafe Jev) in the loop at 2.5Hz | [SAFE](https://agentskillshub.top/skill/RomanSlack/jev-drone/) |
| [libingzheren/Jev-Mem](https://github.com/libingzheren/Jev-Mem) | 303 | Jev-Mem: System-One Controlled Agentic Memory | [SAFE](https://agentskillshub.top/skill/libingzheren/Jev-Mem/) |
| [monteduro/killmyidea](https://github.com/monteduro/killmyidea) | 284 | Describe your startup idea. Jev decides: kill it, fix it or ship it. | [SAFE](https://agentskillshub.top/skill/monteduro/killmyidea/) |
| [disler/ten-levels-of-jev](https://github.com/disler/ten-levels-of-jev) | 283 | Ten levels of Jev, from one smart if statement to a coding agent that reaches for Jev on its own | [SAFE](https://agentskillshub.top/skill/disler/ten-levels-of-jev/) |
| [Sheltercosmo/jev4pg](https://github.com/Sheltercosmo/jev4pg) | 245 | Established strong JEV based natural language to SQL performance and well-covered semantic operators for PostgreSQL with optimized cost and latency.… | [SAFE](https://agentskillshub.top/skill/Sheltercosmo/jev4pg/) |
| [jmagly/aiwg](https://github.com/jmagly/aiwg) | 240 | Reusable project context and specialist workflows for the AI tools you already use. Agents, skills, rules and MCP tools for Claude Code, Codex, Copil… | [SAFE](https://agentskillshub.top/skill/jmagly/aiwg/) |
| [disler/pi-durable-news-agent](https://github.com/disler/pi-durable-news-agent) | 203 | A proactive pi-durable news agent that sweeps on a cron tick and ranks every story as Hype, Facts and Signal with jev. Runs on your Mac, an always-on… | [SAFE](https://agentskillshub.top/skill/disler/pi-durable-news-agent/) |
| [HarnessRouter/SystemOneHarness](https://github.com/HarnessRouter/SystemOneHarness) | 201 | The System One harness for System One models. Run Jev and other System One models locally or directly on HarnessRouter.ai. | [SAFE](https://agentskillshub.top/skill/HarnessRouter/SystemOneHarness/) |
| [jexp/neo4jev](https://github.com/jexp/neo4jev) | 198 | Typesafe.ai System One Model Jev navigating a Neo4j graph by using a classifier over neighbouring relationships | [SAFE](https://agentskillshub.top/skill/jexp/neo4jev/) |
| [artemnovitckii/creator-lab](https://github.com/artemnovitckii/creator-lab) | 192 | Research Instagram Reel scripts with Apify, Jev, and Fireworks or Groq. Bring your own keys, compare hooks, and record the patterns. | [SAFE](https://agentskillshub.top/skill/artemnovitckii/creator-lab/) |
| [ThinkFlowLab/system1-agents](https://github.com/ThinkFlowLab/system1-agents) | 189 | System 1 decision models (Jev, Laya, Cua-S1) as brain for agents: Browser use, computer use, games and robotics | [SAFE](https://agentskillshub.top/skill/ThinkFlowLab/system1-agents/) |
| [uehaj/sys1grep](https://github.com/uehaj/sys1grep) | 158 | grep by meaning, across languages. TypeSafe Jev scores every line against a meaning; combine meanings with AND/OR/NOT. 意味で探す grep。日本語で英語を、英語で日本語を検索できる | [SAFE](https://agentskillshub.top/skill/uehaj/sys1grep/) |
| [CTNicholas/jev-workflow-builder](https://github.com/CTNicholas/jev-workflow-builder) | 152 |  | [SAFE](https://agentskillshub.top/skill/CTNicholas/jev-workflow-builder/) |
| [wquguru/dasheng](https://github.com/wquguru/dasheng) | 148 | 大声读 — R2T2 流式 ASR 听，Jev 逐词判，英文朗读评分 | [SAFE](https://agentskillshub.top/skill/wquguru/dasheng/) |
| [cobusgreyling/Jev](https://github.com/cobusgreyling/Jev) | 144 | Unofficial TypeSafe Jev showcase — System One decisions, not chat. | [SAFE](https://agentskillshub.top/skill/cobusgreyling/Jev/) |
| [keltokhy/jgrep](https://github.com/keltokhy/jgrep) | 144 | grep, but the pattern is a description. Filters lines by meaning with TypeSafe's Jev decision model: ~200 ms and a thousandth of a cent per line. | [SAFE](https://agentskillshub.top/skill/keltokhy/jgrep/) |
| [sdras/jev-webmcp-extension](https://github.com/sdras/jev-webmcp-extension) | 141 | A small extension that demos the combination of Jev x WebMCP | [SAFE](https://agentskillshub.top/skill/sdras/jev-webmcp-extension/) |
| [NanmiCoder/jev-arena](https://github.com/NanmiCoder/jev-arena) | 127 | Jev 模型介绍与实测：通过 Choice / Score / Noul 将自然语言转为带类型的判断与概率，用于分类、评分和路由；支持与 DeepSeek 等模型对比评论打标、速度与结果，含 CSV/Excel 导入、原速回放与离线报告。 | [SAFE](https://agentskillshub.top/skill/NanmiCoder/jev-arena/) |
| [ChetasLua/jevmeter](https://github.com/ChetasLua/jevmeter) | 120 | Put a live Jev (TypeSafe) meter on any video: every sentence scored, rendered as a 16:9 edit | [SAFE](https://agentskillshub.top/skill/ChetasLua/jevmeter/) |
| [deepanwadhwa/OpenDecision](https://github.com/deepanwadhwa/OpenDecision) | 118 | Free open source alternative for Jev that supports text, documents and images and runs at ~2GB of ram on a CPU. | [SAFE](https://agentskillshub.top/skill/deepanwadhwa/OpenDecision/) |
| [trungdq88/youtube-sponsor-detection](https://github.com/trungdq88/youtube-sponsor-detection) | 118 | Detect youtube sponsor segment with live audio and transcript powered by Jev | [SAFE](https://agentskillshub.top/skill/trungdq88/youtube-sponsor-detection/) |
| [vinilana/jev-eval-agent](https://github.com/vinilana/jev-eval-agent) | 114 |  | [SAFE](https://agentskillshub.top/skill/vinilana/jev-eval-agent/) |
| [fazlerocks/jevmail](https://github.com/fazlerocks/jevmail) | 111 | Open-source AI email triage for Gmail. Sorts your inbox into Needs reply, Updates, Promos, Sales and Spam with Jev, TypeSafe AI's decision model, via… | [SAFE](https://agentskillshub.top/skill/fazlerocks/jevmail/) |
| [kyle-pena-nlp/jevchat](https://github.com/kyle-pena-nlp/jevchat) | 105 | Turns Jev into a chatbot | [SAFE](https://agentskillshub.top/skill/kyle-pena-nlp/jevchat/) |
| [realZachi/typesafe-adblock](https://github.com/realZachi/typesafe-adblock) | 96 | 🧹 Fun project: a Chrome extension that asks a tiny AI decision model (TypeSafe Jev) "is this DOM element an ad?" and pops it off the page. BYOK, no b… | [SAFE](https://agentskillshub.top/skill/realZachi/typesafe-adblock/) |
| [jonathanavis96/jev-kit](https://github.com/jonathanavis96/jev-kit) | 95 | Everything you need to run TypeSafe's Jev with Claude Code: a tool-call guard, tier guard, file search, browser agent, review, belay, compaction and… | [CAUTION](https://agentskillshub.top/skill/jonathanavis96/jev-kit/) |
| [AboveColin/HA-Jev](https://github.com/AboveColin/HA-Jev) | 93 | Ask your house a question, get a number back. Home Assistant integration for TypeSafe Jev: typed answers as sensors, four actions for automations, an… | [SAFE](https://agentskillshub.top/skill/AboveColin/HA-Jev/) |
| [AustinAWay/Working-Memory-Jev](https://github.com/AustinAWay/Working-Memory-Jev) | 86 |  | [SAFE](https://agentskillshub.top/skill/AustinAWay/Working-Memory-Jev/) |
| [HITsz-TMG/JevEmbed](https://github.com/HITsz-TMG/JevEmbed) | 84 | Meet JevEmbed — turn embeddings into decisions. Choose, score, and judge with your choice of embedding model. | [SAFE](https://agentskillshub.top/skill/HITsz-TMG/JevEmbed/) |
| [mizchi/jev-playground](https://github.com/mizchi/jev-playground) | 75 |  | [SAFE](https://agentskillshub.top/skill/mizchi/jev-playground/) |
| [RenaGao/jev-dataops](https://github.com/RenaGao/jev-dataops) | 74 | An open-source JEV-powered workbench for streaming data selection, quality evaluation, automatic LoRA training and held-out model evaluation. | [SAFE](https://agentskillshub.top/skill/RenaGao/jev-dataops/) |
| [achimala/jev-paint](https://github.com/achimala/jev-paint) | 70 | Use Jev to make art! | [SAFE](https://agentskillshub.top/skill/achimala/jev-paint/) |
| [bilune/jev-design](https://github.com/bilune/jev-design) | 67 | Can a model design a dashboard? A console whose whole design system is generated at runtime by Jev from a one-sentence brief. | [SAFE](https://agentskillshub.top/skill/bilune/jev-design/) |
| [bodepudimuneendra-netizen/ConsciousDB](https://github.com/bodepudimuneendra-netizen/ConsciousDB) | 59 | A database-agnostic Agentic GraphRAG framework using swappable System One models (local Laya / cloud Jev). A plug-and-play intelligence layer featuri… | [SAFE](https://agentskillshub.top/skill/bodepudimuneendra-netizen/ConsciousDB/) |
| [kieranklaassen/truffler](https://github.com/kieranklaassen/truffler) | 53 | Sniff out the right record: Jev-powered search for Rails with index-time labels, query understanding, and streamed reranking on top of your own keywo… | [SAFE](https://agentskillshub.top/skill/kieranklaassen/truffler/) |
| [tacticodotsi/Jevbridge](https://github.com/tacticodotsi/Jevbridge) | 53 | ACP and MCP adapter that bridges TypeSafe Jev with any LLM — computer use and typed decisions alongside Codex, Claude, Grok, and OpenCode. | [SAFE](https://agentskillshub.top/skill/tacticodotsi/Jevbridge/) |
| [yzfly/edgejev](https://github.com/yzfly/edgejev) | 51 | 离线可用的本地类型化决策：4 核 CPU 单题 15.6ms。Local & offline Jev / System One inference on CPU — ONNX + INT8, no torch at runtime. 支持 laya / kev / PlayJev | [SAFE](https://agentskillshub.top/skill/yzfly/edgejev/) |
| [PyModel/jev-judge-mcp](https://github.com/PyModel/jev-judge-mcp) | 50 | Typed judgment tools for MCP agents. TypeSafe's Jev model as verify, screen, find, classify, rerank, decide, compare, extract, review, gate, and scor… | [SAFE](https://agentskillshub.top/skill/PyModel/jev-judge-mcp/) |
| [nexibeo/jev-cookbook](https://github.com/nexibeo/jev-cookbook) | 40 | Practical, tested recipes for TypeSafe's Jev decision model on OpenRouter: support triage, database indexing, file organizing, tagging, taxonomies, d… | [SAFE](https://agentskillshub.top/skill/nexibeo/jev-cookbook/) |
| [keltokhy/jsort](https://github.com/keltokhy/jsort) | 32 | sort by meaning: order lines along a plain-English dimension, from pairwise comparisons judged by TypeSafe's Jev model | [SAFE](https://agentskillshub.top/skill/keltokhy/jsort/) |
| [yijunyu/jev-rs](https://github.com/yijunyu/jev-rs) | 28 | System One judgments (noul/choice/score) from any LLM in one prefill — a Rust, Jev-compatible /v1/systemone engine | [SAFE](https://agentskillshub.top/skill/yijunyu/jev-rs/) |
| [zjunlp/JevLoop](https://github.com/zjunlp/JevLoop) | 26 | Acta: A Decision-Centric Runtime for Agents | [SAFE](https://agentskillshub.top/skill/zjunlp/JevLoop/) |
| [thusinh1969/BrighTO_Router](https://github.com/thusinh1969/BrighTO_Router) | 23 | BrighTO LLM Router: free open-source, ultra-fast Rust LLM gateway/router and LiteLLM/Bifrost alternative with OpenAI + Anthropic APIs, Claude CLI bri… | [CAUTION](https://agentskillshub.top/skill/thusinh1969/BrighTO_Router/) |
| [Nasrallah-AL/jev-cli](https://github.com/Nasrallah-AL/jev-cli) | 22 | Command-line tool for TypeSafe's Jev AI model: typed judgments, agent tool-call gating, local models | [SAFE](https://agentskillshub.top/skill/Nasrallah-AL/jev-cli/) |
| [Seheta/netizen](https://github.com/Seheta/netizen) | 17 | Simulate how Indonesian netizens react to a post before it goes live (TypeSafe/Jev) | [SAFE](https://agentskillshub.top/skill/Seheta/netizen/) |
| [syumai/jevyoumean](https://github.com/syumai/jevyoumean) | 16 | Semantic "Did you mean?" for any CLI — wraps commands and uses TypeSafe's Jev to match subcommand typos by intent, not edit distance. | [SAFE](https://agentskillshub.top/skill/syumai/jevyoumean/) |
| [AntonioCoppe/jev-harness](https://github.com/AntonioCoppe/jev-harness) | 15 | Decision harness for TypeSafe Jev — confidence gates, shadow mode, recipes, and evals. Claude CLI 48.9s → Jev 1.3s on the same row-filter job. | [SAFE](https://agentskillshub.top/skill/AntonioCoppe/jev-harness/) |
| [emirbartu/jev-for-all](https://github.com/emirbartu/jev-for-all) | 15 | Jev for every agentic development workflow — the System One decision model wired into whatever harness an agent codes in: OpenCode today, Claude Code… | [SAFE](https://agentskillshub.top/skill/emirbartu/jev-for-all/) |
| [goodrahstar/pdf-race](https://github.com/goodrahstar/pdf-race) | 14 | Docling → Jev vs Docling → Gemini 3.8 Flash vs Gemini reading the PDF: same documents, one clock, scored against arXiv's own metadata | [SAFE](https://agentskillshub.top/skill/goodrahstar/pdf-race/) |
| [ai4curation/jevotron](https://github.com/ai4curation/jevotron) | 13 | CLI-first field-level anomaly detection for structured files and text, powered by Jev | [SAFE](https://agentskillshub.top/skill/ai4curation/jevotron/) |
| [backant-io/jevelry](https://github.com/backant-io/jevelry) | 13 | Use Jev everywhere to make & track decisions | [SAFE](https://agentskillshub.top/skill/backant-io/jevelry/) |
| [scale-venture-partners/riff](https://github.com/scale-venture-partners/riff) | 12 | A small, fast prose linter: ruff-style rule codes for writing, backed by TypeSafe's Jev model | [SAFE](https://agentskillshub.top/skill/scale-venture-partners/riff/) |
| [usail-hkust/JevLight](https://github.com/usail-hkust/JevLight) | 12 | Jev-powered traffic signal control on CityFlow with structured phase and green-time decisions. | [SAFE](https://agentskillshub.top/skill/usail-hkust/JevLight/) |
| [Jalil-g/Immune-Harness](https://github.com/Jalil-g/Immune-Harness) | 10 | Can we stop AI agents from going rogue before they take over the world? Immune Harness is a security layer for AI agents. It checks every tool call b… | [SAFE](https://agentskillshub.top/skill/Jalil-g/Immune-Harness/) |
| [uspraveen/Jevify](https://github.com/uspraveen/Jevify) | 9 | Turn Any Open-LLM into a System-one Jev model | [SAFE](https://agentskillshub.top/skill/uspraveen/Jevify/) |
| [lookski/openjev](https://github.com/lookski/openjev) | 8 | Open decision engine: type-safe answers with raw softmax probabilities from a local LLM or any OpenAI-compatible API. Crush radar for WeChat/QQ/Teleg… | [SAFE](https://agentskillshub.top/skill/lookski/openjev/) |
| [Code-Forge-AU/jev-llm](https://github.com/Code-Forge-AU/jev-llm) | 7 |  | [SAFE](https://agentskillshub.top/skill/Code-Forge-AU/jev-llm/) |
| [Parthkomalwad/jevbrief](https://github.com/Parthkomalwad/jevbrief) | 7 | Clean, traceable state briefings for TypeSafe's Jev model | [SAFE](https://agentskillshub.top/skill/Parthkomalwad/jevbrief/) |
| [claudfuen/jev-genui](https://github.com/claudfuen/jev-genui) | 7 | Generative UI sandbox: Jev composes the interface as you type, one typed decision at a time | [SAFE](https://agentskillshub.top/skill/claudfuen/jev-genui/) |
| [dani1005/book-aurora](https://github.com/dani1005/book-aurora) | 6 | Jev reads a whole novel in seconds. Every passage becomes a row of colour. | [SAFE](https://agentskillshub.top/skill/dani1005/book-aurora/) |
| [AIAnytime/snapcall](https://github.com/AIAnytime/snapcall) | 5 | Build better decision models. Open-source toolkit to train, evaluate and deploy calibrated System One (Jev-style) decision models. CLI + dashboard. | [SAFE](https://agentskillshub.top/skill/AIAnytime/snapcall/) |
| [Nuu-maan/pastewise](https://github.com/Nuu-maan/pastewise) | 5 | Paste anything, get the right tool. JSON, JWTs, cron, stack traces and more. Powered by Jev. | [SAFE](https://agentskillshub.top/skill/Nuu-maan/pastewise/) |
| [RevocGG/typesafe-jev-bridge](https://github.com/RevocGG/typesafe-jev-bridge) | 5 | Use the TypeSafe Jev decision model (System One) anywhere: zero-dependency OpenAI-compatible bridge for 9Router, Claude Code, Cursor, Cline & any Ope… | [SAFE](https://agentskillshub.top/skill/RevocGG/typesafe-jev-bridge/) |
| [buluoray/JevOnly](https://github.com/buluoray/JevOnly) | 5 | Pure Jev that can "type" and drive towards task completion. | [SAFE](https://agentskillshub.top/skill/buluoray/JevOnly/) |
| [dante01yoon/ComfyUI-SystemOne](https://github.com/dante01yoon/ComfyUI-SystemOne) | 5 | ComfyUI nodes that branch workflows on natural-language judgments from System One models (local Laya or hosted Jev) | [SAFE](https://agentskillshub.top/skill/dante01yoon/ComfyUI-SystemOne/) |
| [strangeloopcanon/dynajev](https://github.com/strangeloopcanon/dynajev) | 5 | Dynamic Jev: a Jev-style typed decision API on any stock open-weight LLM. Each question compiles its own readout head at request time; no training, n… | [SAFE](https://agentskillshub.top/skill/strangeloopcanon/dynajev/) |

<a id="type-replica"></a>
## 🔁 Open Jev replicas

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/typesafe-jev/#type-replica)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/Valen-Team/Valen"><img src="assets/previews/Valen-Team__Valen.gif" width="260" alt="Valen-Team/Valen"></a><br><sub><a href="https://github.com/Valen-Team/Valen">Valen-Team/Valen</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/OmniJev/Flide"><img src="assets/previews/OmniJev__Flide.gif" width="260" alt="OmniJev/Flide"></a><br><sub><a href="https://github.com/OmniJev/Flide">OmniJev/Flide</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/taeold/djev-run"><img src="assets/previews/taeold__djev-run.gif" width="260" alt="taeold/djev-run"></a><br><sub><a href="https://github.com/taeold/djev-run">taeold/djev-run</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [jaredpalmer/kev](https://github.com/jaredpalmer/kev) | 11.0k | Jev-like family of decision models built on top of Qwen3.5/3.8 you can train and run on your own | [SAFE](https://agentskillshub.top/skill/jaredpalmer/kev/) |
| [TheoLeeCJ/SemIf-OpenJev](https://github.com/TheoLeeCJ/SemIf-OpenJev) | 5.1k | Semantic ifs from open models, on a 3090 at home. Independent; not affiliated with Jev or TypeSafe. | [SAFE](https://agentskillshub.top/skill/TheoLeeCJ/SemIf-OpenJev/) |
| [TianyuCodings/NanoJev](https://github.com/TianyuCodings/NanoJev) | 2.6k | A nano replica of Jev: parallel decisions, dynamic candidates, and an end-to-end training pipeline. | [SAFE](https://agentskillshub.top/skill/TianyuCodings/NanoJev/) |
| [ollaya-dev/ollaya](https://github.com/ollaya-dev/ollaya) | 1.5k | Jev-compatible API server for open decision models. Ollama for decision models: pull and serve 29 model families (Laya, pplx-decider, Clef, Winnow, c… | [SAFE](https://agentskillshub.top/skill/ollaya-dev/ollaya/) |
| [vinnylarouge/jevlike](https://github.com/vinnylarouge/jevlike) | 1.4k |  | [SAFE](https://agentskillshub.top/skill/vinnylarouge/jevlike/) |
| [receptron/laya](https://github.com/receptron/laya) | 1.1k | Run Laya, the open-source Jev-compatible System-1 decision model, from Node.js / TypeScript via ONNX Runtime | [SAFE](https://agentskillshub.top/skill/receptron/laya/) |
| [mode-io/vllm-jev](https://github.com/mode-io/vllm-jev) | 1.0k | Native vLLM serving for Jev decision models | [SAFE](https://agentskillshub.top/skill/mode-io/vllm-jev/) |
| [Rizzo-AI-Academy/rizzo-flow](https://github.com/Rizzo-AI-Academy/rizzo-flow) | 995 | The open, local take on Jev: typed decisions from an LLM, without generating a single token | [SAFE](https://agentskillshub.top/skill/Rizzo-AI-Academy/rizzo-flow/) |
| [Valen-Team/Valen](https://github.com/Valen-Team/Valen) | 970 | Open multimodal decision models, 0.8B to 27B, for text, images and video. Decide with probabilities over your own candidates and locate with bounding… | [SAFE](https://agentskillshub.top/skill/Valen-Team/Valen/) |
| [wfzyx/von](https://github.com/wfzyx/von) | 921 | The open-source System One decision model. Sub-15ms, non-autoregressive, local drop-in alternative to TypeSafe Jev. | [SAFE](https://agentskillshub.top/skill/wfzyx/von/) |
| [razorback16/openjev](https://github.com/razorback16/openjev) | 825 | Open, Jev-compatible System One decision server on DiffusionGemma | [SAFE](https://agentskillshub.top/skill/razorback16/openjev/) |
| [featherless-ai/simple-jev](https://github.com/featherless-ai/simple-jev) | 670 | Turn any open model into a classifier/jev endpoint | [SAFE](https://agentskillshub.top/skill/featherless-ai/simple-jev/) |
| [OmniJev/Flide](https://github.com/OmniJev/Flide) | 644 | 🔥🔥 The extremely fast inference engine for Jev-style decision models, up to 9.5x faster than vLLM and SGLang | [SAFE](https://agentskillshub.top/skill/OmniJev/Flide/) |
| [taeold/djev-run](https://github.com/taeold/djev-run) | 590 | Serve the experimental DiffusionGemma-Jev diffusion model on Cloud Run GPUs (vLLM, RTX PRO 6000), with demo apps and published benchmarks. | [SAFE](https://agentskillshub.top/skill/taeold/djev-run/) |
| [Yinsongxu/LLM2Jev](https://github.com/Yinsongxu/LLM2Jev) | 505 | Turn local language models into Jev-style structured decision models. Get results from text and images with prefill alone—no token-by-token decoding… | [SAFE](https://agentskillshub.top/skill/Yinsongxu/LLM2Jev/) |
| [PostHog/jeeves](https://github.com/PostHog/jeeves) | 482 | Jeeves – Reasoning improves Jev-like decision models | [SAFE](https://agentskillshub.top/skill/PostHog/jeeves/) |
| [Zefan-Cai/Open-Jev](https://github.com/Zefan-Cai/Open-Jev) | 464 |  | [SAFE](https://agentskillshub.top/skill/Zefan-Cai/Open-Jev/) |
| [mohit67890/imajev](https://github.com/mohit67890/imajev) | 451 | Open Jev-style typed-decision model that also takes images: photo + app state + typed questions in, calibrated probabilities out, locally. | [SAFE](https://agentskillshub.top/skill/mohit67890/imajev/) |
| [jiwidi/jiwo](https://github.com/jiwidi/jiwo) | 356 | Small decision models (jev style) for latency critical scenarios | [SAFE](https://agentskillshub.top/skill/jiwidi/jiwo/) |
| [ekzhang/openjev-sglang](https://github.com/ekzhang/openjev-sglang) | 333 | Jev-compatible API endpoint based on open models (prefill-only) | [SAFE](https://agentskillshub.top/skill/ekzhang/openjev-sglang/) |
| [logan-markewich/jeff](https://github.com/logan-markewich/jeff) | 323 | A self-hosted drop-in replacement for TypeSafe's jev, powered by GliFormer. | [SAFE](https://agentskillshub.top/skill/logan-markewich/jeff/) |
| [togethercomputer/tev1](https://github.com/togethercomputer/tev1) | 286 | Open-weight, Jev-inspired decision model finetuned on top of Qwen3.5 4B | [SAFE](https://agentskillshub.top/skill/togethercomputer/tev1/) |
| [SiliconLabAI/OpenJev](https://github.com/SiliconLabAI/OpenJev) | 189 | OpenSource Jev | [SAFE](https://agentskillshub.top/skill/SiliconLabAI/OpenJev/) |
| [tinnel123666888/OmniJev](https://github.com/tinnel123666888/OmniJev) | 181 |  | [SAFE](https://agentskillshub.top/skill/tinnel123666888/OmniJev/) |
| [allebee/jevk5](https://github.com/allebee/jevk5) | 179 | JevK5: open-weight alternative to TypeSafe Jev. Typed decisions with probabilities in one forward pass; Apache-2.0 weights and code. | [SAFE](https://agentskillshub.top/skill/allebee/jevk5/) |
| [kshetrajna12/reflex](https://github.com/kshetrajna12/reflex) | 179 | A small open decision model: state + typed questions -> calibrated probabilities. A Jev / System One re-creation on Qwen3.5. | [SAFE](https://agentskillshub.top/skill/kshetrajna12/reflex/) |
| [kyegomez/open-jev](https://github.com/kyegomez/open-jev) | 169 | an open-source, from-first-principles reconstruction of the ideas behind TypeSafe AI's Jev, written in pytorch | [SAFE](https://agentskillshub.top/skill/kyegomez/open-jev/) |
| [zwliJay/jev-forge](https://github.com/zwliJay/jev-forge) | 165 | An open training and inference stack for Jev-style decision models. Train models to score dynamic candidate branches from a shared prefix, with suppo… | [SAFE](https://agentskillshub.top/skill/zwliJay/jev-forge/) |
| [daseinlabs/open-jev](https://github.com/daseinlabs/open-jev) | 136 | Open Jev implementation with custom finetuning | [SAFE](https://agentskillshub.top/skill/daseinlabs/open-jev/) |
| [JunMa11/MedJev](https://github.com/JunMa11/MedJev) | 130 |  | [SAFE](https://agentskillshub.top/skill/JunMa11/MedJev/) |
| [slavabars/decision-cascade](https://github.com/slavabars/decision-cascade) | 123 | Local, open-source decision engine with typed, calibrated outputs (Noul/Choice/Score), a cheap→strong cascade, and the SystemOne /v1/systemone protoc… | [SAFE](https://agentskillshub.top/skill/slavabars/decision-cascade/) |
| [Heman10x-NGU/Verdict-open-jev](https://github.com/Heman10x-NGU/Verdict-open-jev) | 122 | Non-autoregressive decision engine on ModernBERT (151M) with calibrated uncertainty (RLCD), TypeSafe AI Jev benchmark audit, and in-browser WebGPU pl… | [SAFE](https://agentskillshub.top/skill/Heman10x-NGU/Verdict-open-jev/) |
| [mmastrac/djev](https://github.com/mmastrac/djev) | 119 | Jev-style structured decisions on DiffusionGemma: the example server from vLLM PR 57250 | [SAFE](https://agentskillshub.top/skill/mmastrac/djev/) |
| [1Panel-dev/laya-server](https://github.com/1Panel-dev/laya-server) | 114 | A self-hosted API and web interface for Laya’s structured decision models, compatible with the TypeSafe Jev API format. | [SAFE](https://agentskillshub.top/skill/1Panel-dev/laya-server/) |
| [tomerglick57/Jevstiller](https://github.com/tomerglick57/Jevstiller) | 95 | Distill a repeated Jev classification task into a local model, on the fly — same answers, your hardware. | [SAFE](https://agentskillshub.top/skill/tomerglick57/Jevstiller/) |
| [lyuyiqi/open-jev-fast](https://github.com/lyuyiqi/open-jev-fast) | 94 | Faster inference backend for Open-Jev-27B: fused CUDA kernels, prefix tree, CUDA Graphs (B300, bf16) | [SAFE](https://agentskillshub.top/skill/lyuyiqi/open-jev-fast/) |
| [bnsd55/jevmlx](https://github.com/bnsd55/jevmlx) | 79 | Jev-style parallel constrained decisions for any MLX model on Apple Silicon. Typed, schema-valid JSON in one forward pass. | [SAFE](https://agentskillshub.top/skill/bnsd55/jevmlx/) |
| [alanhuangyoo/OpenJev](https://github.com/alanhuangyoo/OpenJev) | 78 | OpenJev: open-source, local alternative to Jev. System-One decision models: typed questions in, calibrated probabilities out; general decisions and b… | [SAFE](https://agentskillshub.top/skill/alanhuangyoo/OpenJev/) |
| [bladedevoff/stuntd](https://github.com/bladedevoff/stuntd) | 78 | Local proxy that learns your app's typed LLM decisions and answers them with a Laya head. Jev and OpenAI compatible. | [CAUTION](https://agentskillshub.top/skill/bladedevoff/stuntd/) |
| [kikoncuo/jevfire](https://github.com/kikoncuo/jevfire) | 78 | JEV-inspired parallel decisions for CUDA LLMs. One context, many decisions. vLLM API, game-agent examples, and reproducible benchmarks. | [SAFE](https://agentskillshub.top/skill/kikoncuo/jevfire/) |
| [SAGAR-TAMANG/sarvam-jev](https://github.com/SAGAR-TAMANG/sarvam-jev) | 66 | Generation-free typed decisions on Indic LLMs. An open Jev-style inference engine on sarvam-1: constrained logit readout instead of autoregressive JS… | [SAFE](https://agentskillshub.top/skill/SAGAR-TAMANG/sarvam-jev/) |
| [fidecastro/jevify](https://github.com/fidecastro/jevify) | 60 | Supersimple way to serve LLMs as a Jev-like endpoint | [SAFE](https://agentskillshub.top/skill/fidecastro/jevify/) |
| [Mushroom-Systems/lichen-v1](https://github.com/Mushroom-Systems/lichen-v1) | 58 | A local, API-compatible replacement for Jev, TypeSafe's System One model | [SAFE](https://agentskillshub.top/skill/Mushroom-Systems/lichen-v1/) |
| [nico-martin/open-jev](https://github.com/nico-martin/open-jev) | 52 | open-jev is a browser-focused TypeScript library for typed decisions: one piece of text (the state) plus any number of typed questions go in, and one… | [SAFE](https://agentskillshub.top/skill/nico-martin/open-jev/) |
| [hunkim/solar-mini4-jev](https://github.com/hunkim/solar-mini4-jev) | 44 |  | [SAFE](https://agentskillshub.top/skill/hunkim/solar-mini4-jev/) |
| [0xBakeer/arbiter](https://github.com/0xBakeer/arbiter) | 37 | Serve typed-decision (System 1) models — Laya or your own — on NVIDIA GPUs or Apple Silicon, with a Jev-compatible API and coding-agent integrations | [SAFE](https://agentskillshub.top/skill/0xBakeer/arbiter/) |
| [Xiaooolong/vev](https://github.com/Xiaooolong/vev) | 36 | Jev-like decision models that can also see images — open weights on Qwen3.5, run on your own GPU | [SAFE](https://agentskillshub.top/skill/Xiaooolong/vev/) |
| [amithgc/local-jev](https://github.com/amithgc/local-jev) | 34 | A local, offline System One server compatible with TypeSafe's Jev API. It answers typed yes/no, category and score questions with small open models. | [SAFE](https://agentskillshub.top/skill/amithgc/local-jev/) |
| [GPT-AGI/OpenJev](https://github.com/GPT-AGI/OpenJev) | 33 | Opensource Jev | [SAFE](https://agentskillshub.top/skill/GPT-AGI/OpenJev/) |
| [ankit-aglawe/tinyjev](https://github.com/ankit-aglawe/tinyjev) | 29 | A tiny jev-like model that answers Choice, Score and Noul questions in one forward pass and returns calibrated probabilities. MLX or PyTorch, fully o… | [SAFE](https://agentskillshub.top/skill/ankit-aglawe/tinyjev/) |
| [afshinm/laya-mps](https://github.com/afshinm/laya-mps) | 28 | Run Jev-style typed decisions locally on your Mac with low RAM usage and fast responses | [SAFE](https://agentskillshub.top/skill/afshinm/laya-mps/) |
| [shibing624/train-jev](https://github.com/shibing624/train-jev) | 28 | Train JEV-style System 1 decision models on Qwen3.5 and Qwen3.8-27B: 24-slot decision head, KL distillation, calibration and serving. 在 Qwen 上训练 JEV… | [SAFE](https://agentskillshub.top/skill/shibing624/train-jev/) |
| [Enntity/sparkscore](https://github.com/Enntity/sparkscore) | 25 | Local typed decisions on DGX Spark with Glitter (D3-Ultra 27B for text/images, Nemotron 3.5 Decision 8B for text) | [SAFE](https://agentskillshub.top/skill/Enntity/sparkscore/) |
| [rorshopping/jev-on-a-laptop](https://github.com/rorshopping/jev-on-a-laptop) | 25 | Unofficial study: Jev-style parallel typed decisions on stock 1.5B-8B models on an Apple Silicon laptop. Benchmarks, research notes, and a Hugging Fa… | [SAFE](https://agentskillshub.top/skill/rorshopping/jev-on-a-laptop/) |
| [Endgame-Labs/understudy](https://github.com/Endgame-Labs/understudy) | 20 | A drop-in, CPU-only proxy for System One models (Jev, Rune, Clef). It learns each repeated question from the lead, then answers it itself. | [SAFE](https://agentskillshub.top/skill/Endgame-Labs/understudy/) |
| [genai-craft/openvons](https://github.com/genai-craft/openvons) | 16 | openvons (open-Jev): 有限選択肢に確率で答える判断層 — テキスト / 画像 / 日本語音声コマンド | [SAFE](https://agentskillshub.top/skill/genai-craft/openvons/) |
| [olanotolu/jevbetter](https://github.com/olanotolu/jevbetter) | 15 | A stronger one-pass scorer over a variable list of text options. Hashed n-gram encoder, rival-aware attention, gated head, temperature scaling — with… | [SAFE](https://agentskillshub.top/skill/olanotolu/jevbetter/) |
| [arnabgho/rlcd-lite](https://github.com/arnabgho/rlcd-lite) | 14 | Simplified RL for Calibrated Decisions: parallel constrained JSON decoding + GRPO with proper-scoring-rule rewards + calibration eval (Jev/RLCD recon… | [SAFE](https://agentskillshub.top/skill/arnabgho/rlcd-lite/) |
| [franckverrot/lev](https://github.com/franckverrot/lev) | 13 | Jev-style decision model based on LFM2.5-350M | [SAFE](https://agentskillshub.top/skill/franckverrot/lev/) |
| [us/jev-local](https://github.com/us/jev-local) | 13 | Local Jev-compatible evaluation server: POST /v1/systemone with typed noul/choice/score, open weights, no waitlist | [SAFE](https://agentskillshub.top/skill/us/jev-local/) |
| [Algorythm-Canada/OpenJevSwift](https://github.com/Algorythm-Canada/OpenJevSwift) | 11 | Native Swift implementation of OpenJev, the Jev-compatible typed-decision server: yes/no, choice and score answers read from model probabilities, on… | [SAFE](https://agentskillshub.top/skill/Algorythm-Canada/OpenJevSwift/) |
| [rupeshpoojary9/poorjev](https://github.com/rupeshpoojary9/poorjev) | 11 | Open-source, local Jev alternative: a System One decision layer with provably calibrated confidence (ECE 0.170→0.071). Typed decisions, runs offline,… | [SAFE](https://agentskillshub.top/skill/rupeshpoojary9/poorjev/) |
| [hiroki-abe-58/sokudan](https://github.com/hiroki-abe-58/sokudan) | 10 | Japanese System One decision model (Jev-style): typed answers and probabilities in one forward pass, no text generation. Includes bench_ja/bench_en a… | [SAFE](https://agentskillshub.top/skill/hiroki-abe-58/sokudan/) |
| [Gestalt-Lab/jeff](https://github.com/Gestalt-Lab/jeff) | 9 | Jeff 1 — local open-weight typed decision / fact-checking model (Jev-compatible) | [SAFE](https://agentskillshub.top/skill/Gestalt-Lab/jeff/) |
| [jiangxiluning/Visual-Jev](https://github.com/jiangxiluning/Visual-Jev) | 9 |  | [SAFE](https://agentskillshub.top/skill/jiangxiluning/Visual-Jev/) |
| [idiap/optio-audio-jev](https://github.com/idiap/optio-audio-jev) | 8 | Optio-Audio-Jev is an open family of audio decision models that answer choice, yes/no and rating questions about audio with a calibrated probability… | [SAFE](https://agentskillshub.top/skill/idiap/optio-audio-jev/) |
| [hwfengcs/any2jev](https://github.com/hwfengcs/any2jev) | 7 |  | [SAFE](https://agentskillshub.top/skill/hwfengcs/any2jev/) |
| [italoalmeida0/laya-system-one](https://github.com/italoalmeida0/laya-system-one) | 6 | Self-contained, ultra-fast System 1 decision engine with WebGPU/WASM acceleration, 100% wire-compatible with TypeSafe Jev (/v1/systemone). | [SAFE](https://agentskillshub.top/skill/italoalmeida0/laya-system-one/) |
| [mpuig/system-one](https://github.com/mpuig/system-one) | 6 | An open-source System One decision model — Kahneman's term for the fast, automatic judgment faculty. Calibrated choice/score/noul probabilities in on… | [SAFE](https://agentskillshub.top/skill/mpuig/system-one/) |
| [tomek7667/cbjev](https://github.com/tomek7667/cbjev) | 6 | Typed decisions (choice/score/noul) from one encoder pass - faster, better-calibrated successor to Laya, Jev wire compatible | [SAFE](https://agentskillshub.top/skill/tomek7667/cbjev/) |
| [dtunai/cu-Jev](https://github.com/dtunai/cu-Jev) | 5 | cuda-Jev — a CUDA-native Jev System One decision inference engine. Jev compatible API, examples, and reproducible benchmarks. | [CAUTION](https://agentskillshub.top/skill/dtunai/cu-Jev/) |
| [newfull5/malkuth](https://github.com/newfull5/malkuth) | 5 | Jev like System One decision models for multilingual | [SAFE](https://agentskillshub.top/skill/newfull5/malkuth/) |
| [rreinold/jev-serve](https://github.com/rreinold/jev-serve) | 5 | Single logit inference runtime for all LLM models | [SAFE](https://agentskillshub.top/skill/rreinold/jev-serve/) |
| [tamkimd/tamev](https://github.com/tamkimd/tamev) | 5 | Open-source multi-device Jev-like decision models you can train and run yourself: 5.33 ms on one CPU thread. Apache-2.0. | [SAFE](https://agentskillshub.top/skill/tamkimd/tamev/) |

<a id="type-agent"></a>
## 🤖 Jev agents & computer use

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/typesafe-jev/#type-agent)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/sedum-dev/sedum"><img src="assets/previews/sedum-dev__sedum.gif" width="260" alt="sedum-dev/sedum"></a><br><sub><a href="https://github.com/sedum-dev/sedum">sedum-dev/sedum</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Todmy/jevqa"><img src="assets/previews/Todmy__jevqa.gif" width="260" alt="Todmy/jevqa"></a><br><sub><a href="https://github.com/Todmy/jevqa">Todmy/jevqa</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast) | 25.2k | Fastest and cheapest web agent | [SAFE](https://agentskillshub.top/skill/browser-use/jev-ultrafast/) |
| [awlevin/typesafe-computer-use](https://github.com/awlevin/typesafe-computer-use) | 1.3k | Computer use for about $0.0002 a step: OCR the screen, classify the next action with TypeSafe, click. macOS. | [SAFE](https://agentskillshub.top/skill/awlevin/typesafe-computer-use/) |
| [Sac-Y/Jev-cu](https://github.com/Sac-Y/Jev-cu) | 639 |  | [SAFE](https://agentskillshub.top/skill/Sac-Y/Jev-cu/) |
| [rmalde/minecraft-agent](https://github.com/rmalde/minecraft-agent) | 615 | Astra planner and JEV controller for Minecraft, with native recording, tested routes, and run verification. | [SAFE](https://agentskillshub.top/skill/rmalde/minecraft-agent/) |
| [droidrun/mobile-jev](https://github.com/droidrun/mobile-jev) | 494 | Local agent runtime for Mobilerun. Turn plain-language goals into actions on Android and iOS phones: run a fast decision model, a planner/executor, o… | [SAFE](https://agentskillshub.top/skill/droidrun/mobile-jev/) |
| [fhshaik/typesafe-mario](https://github.com/fhshaik/typesafe-mario) | 470 | A TypeSafe/Jev agent that plays Super Mario Bros. from structured emulator state. | [SAFE](https://agentskillshub.top/skill/fhshaik/typesafe-mario/) |
| [moritzkremb/jev-voice-browser](https://github.com/moritzkremb/jev-voice-browser) | 437 | Control a real browser by voice. Jev (TypeSafe System One) decides intent + target in ~300 ms per spoken word; Playwright acts — often before you fin… | [SAFE](https://agentskillshub.top/skill/moritzkremb/jev-voice-browser/) |
| [jkudish/jev-browser](https://github.com/jkudish/jev-browser) | 387 | Browser use using Typesafe's Jev model | [SAFE](https://agentskillshub.top/skill/jkudish/jev-browser/) |
| [FBddcz/embodied-jev](https://github.com/FBddcz/embodied-jev) | 346 | EmbodiedJev: MuJoCo robot decision workbench with MiniCPM5-2B, Jev and compatible model APIs | [SAFE](https://agentskillshub.top/skill/FBddcz/embodied-jev/) |
| [OmniJev/OneJev](https://github.com/OmniJev/OneJev) | 342 | 🚀🚀 A multimodal System One decision model that gives calibrated answers to typed questions about screens, photos, video and text in one forward pass. | [SAFE](https://agentskillshub.top/skill/OmniJev/OneJev/) |
| [socai-io/jev-social](https://github.com/socai-io/jev-social) | 265 | Open-source, local-first social media research agent for Instagram, TikTok, and LinkedIn. Jev routes read-only steps; socai CLI captures cited browse… | [SAFE](https://agentskillshub.top/skill/socai-io/jev-social/) |
| [standardagents/jevpilot](https://github.com/standardagents/jevpilot) | 245 | A playable Three.js driving simulator with Jev-powered autopilot | [SAFE](https://agentskillshub.top/skill/standardagents/jevpilot/) |
| [agent-labs-dev/fastbrowse](https://github.com/agent-labs-dev/fastbrowse) | 239 | A fast browser agent: Jev picks each action from what is on the page, an LLM reads and plans, and every claim in an answer cites a quote from the pag… | [SAFE](https://agentskillshub.top/skill/agent-labs-dev/fastbrowse/) |
| [kevinbadi/jev-voice](https://github.com/kevinbadi/jev-voice) | 143 | Talk to your Mac. Local whisper.cpp + one Jev (TypeSafe) call per command + macOS automation. | [SAFE](https://agentskillshub.top/skill/kevinbadi/jev-voice/) |
| [Ying-Kai-Liao/jev-browser](https://github.com/Ying-Kai-Liao/jev-browser) | 141 | Browser automation where an LLM plans and Jev (Typesafe System One) decides. Library, CLI and MCP server. | [SAFE](https://agentskillshub.top/skill/Ying-Kai-Liao/jev-browser/) |
| [christianmat/jev-pokemon](https://github.com/christianmat/jev-pokemon) | 141 | Jev, an AI decision model, plays Pokémon Red. It beat the game in 37h 40m. | [SAFE](https://agentskillshub.top/skill/christianmat/jev-pokemon/) |
| [savka777/jev-use](https://github.com/savka777/jev-use) | 135 | Say it, and your Mac does it. A computer-use harness on Jev that reads the screen through Accessibility. Fast, no vision model | [SAFE](https://agentskillshub.top/skill/savka777/jev-use/) |
| [virajbhartiya/laya-vs-jev](https://github.com/virajbhartiya/laya-vs-jev) | 119 | Laya vs Jev: local MLX and hosted AI decisions playing T-Rex side by side, with live metrics and replay recording | [SAFE](https://agentskillshub.top/skill/virajbhartiya/laya-vs-jev/) |
| [Dimweaker/jev-libero](https://github.com/Dimweaker/jev-libero) | 88 | Fine-grained robot control with Jev, physics previews, and configurable LIBERO tasks. | [SAFE](https://agentskillshub.top/skill/Dimweaker/jev-libero/) |
| [yikangy873-gif/jev-desktop](https://github.com/yikangy873-gif/jev-desktop) | 79 | TypeSafe Jev action selection inside Codex Computer Use | [SAFE](https://agentskillshub.top/skill/yikangy873-gif/jev-desktop/) |
| [OmniJev/PlayJev](https://github.com/OmniJev/PlayJev) | 78 | 🚀🚀 A 0.8B JEV-like multimodal model playing GUI games directly from raw pixels. | [SAFE](https://agentskillshub.top/skill/OmniJev/PlayJev/) |
| [michaelswissa/jevry](https://github.com/michaelswissa/jevry) | 74 | Your browser. Ready to act. An MIT-licensed desktop browser agent for website tasks, cited research, and supported games. | [SAFE](https://agentskillshub.top/skill/michaelswissa/jevry/) |
| [openroboto-ai/jev-robot-control](https://github.com/openroboto-ai/jev-robot-control) | 71 |  | [SAFE](https://agentskillshub.top/skill/openroboto-ai/jev-robot-control/) |
| [lykycy123/RoboJEV](https://github.com/lykycy123/RoboJEV) | 64 | Two-stage JEV control of a Franka Panda in MuJoCo | [SAFE](https://agentskillshub.top/skill/lykycy123/RoboJEV/) |
| [skeptrunedev/jev-recruiter](https://github.com/skeptrunedev/jev-recruiter) | 55 | A Jev powered LinkedIn recruiting agent. Watch it browse relevant profiles, save links, and review evidence against your hiring brief. | [SAFE](https://agentskillshub.top/skill/skeptrunedev/jev-recruiter/) |
| [jiangkoumo/ego-decision-layer](https://github.com/jiangkoumo/ego-decision-layer) | 38 | Pluggable decision layer for the ego lite browser: one System One (Jev) call per step replaces the per-step LLM turn, and the backend can be swapped… | [SAFE](https://agentskillshub.top/skill/jiangkoumo/ego-decision-layer/) |
| [jiawei686/jev-ultrafast-mcp](https://github.com/jiawei686/jev-ultrafast-mcp) | 25 | Hand a whole browser task off in one call: a decision model drives the page server-side, so a flow costs one call, not a turn per click. Ref-based el… | [SAFE](https://agentskillshub.top/skill/jiawei686/jev-ultrafast-mcp/) |
| [sedum-dev/sedum](https://github.com/sedum-dev/sedum) | 16 | Plain-English browser e2e tests cheap enough to run on every PR. Built on Jev and Playwright, open source, bring your own key. | [SAFE](https://agentskillshub.top/skill/sedum-dev/sedum/) |
| [teknium1/hermes-and-jev-play-minecraft](https://github.com/teknium1/hermes-and-jev-play-minecraft) | 12 | Hermes Agent plans, Jev (TypeSafe) picks bounded actions, Mineflayer executes: Minecraft with no screenshots or keypresses from a model. Includes the… | [SAFE](https://agentskillshub.top/skill/teknium1/hermes-and-jev-play-minecraft/) |
| [Ayushmaniar/jev-voice-computer-use](https://github.com/Ayushmaniar/jev-voice-computer-use) | 10 | Jev voice-controlled computer use: hold a key, speak, and Jev operates your apps. Windows today; macOS, Linux and Android ports welcome. | [SAFE](https://agentskillshub.top/skill/Ayushmaniar/jev-voice-computer-use/) |
| [openqa-cn/jev-browser](https://github.com/openqa-cn/jev-browser) | 10 | Jev Browser — indexed browser automation. Jev chooses the control, Playwright acts. A CodexQA skill. | [SAFE](https://agentskillshub.top/skill/openqa-cn/jev-browser/) |
| [leftspace89/JevBird](https://github.com/leftspace89/JevBird) | 8 |  | [SAFE](https://agentskillshub.top/skill/leftspace89/JevBird/) |
| [0x7067/jev-browse](https://github.com/0x7067/jev-browse) | 6 | Browser automation with Jev (TypeSafe) as decision model | [SAFE](https://agentskillshub.top/skill/0x7067/jev-browse/) |
| [Todmy/jevqa](https://github.com/Todmy/jevqa) | 5 | Jev-guided monkey tester: $0.35 and 5 minutes to find missing features, validation gaps and dead controls before QA | [SAFE](https://agentskillshub.top/skill/Todmy/jevqa/) |
| [nexibeo/jev-browser-control](https://github.com/nexibeo/jev-browser-control) | 4 | Let Claude code, chatgpt codex or control your own Chrome. Chrome extension + MCP server: Jev, TypeSafe's decision model, picks each click in ~0.5 s… | [SAFE](https://agentskillshub.top/skill/nexibeo/jev-browser-control/) |

<a id="type-devtool"></a>
## 🧩 Jev developer tools

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/typesafe-jev/#type-devtool)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/AgriciDaniel/jev-seo"><img src="assets/previews/AgriciDaniel__jev-seo.jpg" width="260" alt="AgriciDaniel/jev-seo"></a><br><sub><a href="https://github.com/AgriciDaniel/jev-seo">AgriciDaniel/jev-seo</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/devagrawal09/jev-review"><img src="assets/previews/devagrawal09__jev-review.jpg" width="260" alt="devagrawal09/jev-review"></a><br><sub><a href="https://github.com/devagrawal09/jev-review">devagrawal09/jev-review</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/flaviomartil/herdr-jev"><img src="assets/previews/flaviomartil__herdr-jev.jpg" width="260" alt="flaviomartil/herdr-jev"></a><br><sub><a href="https://github.com/flaviomartil/herdr-jev">flaviomartil/herdr-jev</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) | 8.1k | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are… | [SAFE](https://agentskillshub.top/skill/tamaratran/fast-jev-compaction/) |
| [dzhng/jevgrep](https://github.com/dzhng/jevgrep) | 3.4k | Find code by asking what it does. A CLI for coding agents that uses Jev to discover relevant files and source context. | [SAFE](https://agentskillshub.top/skill/dzhng/jevgrep/) |
| [reticlehq/reticle](https://github.com/reticlehq/reticle) | 1.4k | Proof for what your AI agent does. Reticle drives the real app, in the browser or on the desktop, and returns pass, fail or cannot tell, with the evi… | [SAFE](https://agentskillshub.top/skill/reticlehq/reticle/) |
| [AgriciDaniel/jev-seo](https://github.com/AgriciDaniel/jev-seo) | 1.1k | Live SEO audit for any website from one homepage URL, judged by Jev. PDF, XLSX and Markdown reports. | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/jev-seo/) |
| [wy-coliney/jev-browser-use](https://github.com/wy-coliney/jev-browser-use) | 1.1k | 5–10x faster browser operations: Jev clicks, Codex thinks and verifies. Built at EZCollegeApp. | [SAFE](https://agentskillshub.top/skill/wy-coliney/jev-browser-use/) |
| [momozi1996/momo-code](https://github.com/momozi1996/momo-code) | 1.0k | MOMO CODE — RSI *JEV*Pi --AI coding agent that evolves with you | [SAFE](https://agentskillshub.top/skill/momozi1996/momo-code/) |
| [thruwire/foreman](https://github.com/thruwire/foreman) | 875 | An agent supervisor and software factory foreman powered by decision models | [SAFE](https://agentskillshub.top/skill/thruwire/foreman/) |
| [devagrawal09/jev-review](https://github.com/devagrawal09/jev-review) | 714 | A staged code-review workflow and local dashboard built with TypeSafe Jev. | [SAFE](https://agentskillshub.top/skill/devagrawal09/jev-review/) |
| [gargpratyush/jev-router](https://github.com/gargpratyush/jev-router) | 689 | Route to the cheapest model in claude code for your task using jev-router | [SAFE](https://agentskillshub.top/skill/gargpratyush/jev-router/) |
| [BillionsBobby/JevRouter](https://github.com/BillionsBobby/JevRouter) | 480 | A lightweight Jev-powered router for models, tools, and subagents | [SAFE](https://agentskillshub.top/skill/BillionsBobby/JevRouter/) |
| [notque/vexjoy-agent](https://github.com/notque/vexjoy-agent) | 460 | VexJoy AI Agent with Jev Intelligent Routing - /do routes plain-English requests to the right specialist agent and gates the work with reviews, tests… | [SAFE](https://agentskillshub.top/skill/notque/vexjoy-agent/) |
| [codejunkie99/keel](https://github.com/codejunkie99/keel) | 393 | Local-first macOS coding workspace with local Laya and optional Jev decision selection | [SAFE](https://agentskillshub.top/skill/codejunkie99/keel/) |
| [malevrigns/agent-jev](https://github.com/malevrigns/agent-jev) | 377 | AgentJev-0.6B - a fast 'System One' decision model for AI Agents: feed it any unstructured state (diffs, traces, logs) and structured questions, get… | [SAFE](https://agentskillshub.top/skill/malevrigns/agent-jev/) |
| [itsmostafa/system-one-connector](https://github.com/itsmostafa/system-one-connector) | 370 | System One MCP connector to evaluate anything fast and cheap. Give your AI agent direct access to models like: Jev, D1, CLM and Laya | [SAFE](https://agentskillshub.top/skill/itsmostafa/system-one-connector/) |
| [vinilana/jev-gateway](https://github.com/vinilana/jev-gateway) | 327 | An easy way to use jev with your coding agent for tool calling reasoning | [SAFE](https://agentskillshub.top/skill/vinilana/jev-gateway/) |
| [miuuyy/Astra-Ares](https://github.com/miuuyy/Astra-Ares) | 315 | Adaptive reasoning effort for GPT-6 during Codex tasks, powered by Jev to reduce token usage. | [SAFE](https://agentskillshub.top/skill/miuuyy/Astra-Ares/) |
| [lakeday-org/perch](https://github.com/lakeday-org/perch) | 308 | Semantic code and security scanner | [SAFE](https://agentskillshub.top/skill/lakeday-org/perch/) |
| [flaviomartil/herdr-jev](https://github.com/flaviomartil/herdr-jev) | 284 | Jev-driven multi-model triage and Triad orchestration plugin for Herdr and AI-Harness | [SAFE](https://agentskillshub.top/skill/flaviomartil/herdr-jev/) |
| [Devin-AXIS/jev-dsh-decision](https://github.com/Devin-AXIS/jev-dsh-decision) | 275 | Jev DSH 决策引擎｜面向 Agent Harness 的结构化决策插件。原生支持 DeepSeek Harness，通过 iPolloWork 支持 OpenCode、Codex Harness。 | [SAFE](https://agentskillshub.top/skill/Devin-AXIS/jev-dsh-decision/) |
| [0xNatoshi/jev-codex-router](https://github.com/0xNatoshi/jev-codex-router) | 274 | Per-turn model & reasoning routing for Codex, driven by Jev (TypeSafe System One): picks the model, thinking depth and speed mode for every turn. | [SAFE](https://agentskillshub.top/skill/0xNatoshi/jev-codex-router/) |
| [NiazMorshed2007/jev-review](https://github.com/NiazMorshed2007/jev-review) | 265 | Local-first MCP plugin for continuous software-quality review by AI coding agents, powered by Jev. | [SAFE](https://agentskillshub.top/skill/NiazMorshed2007/jev-review/) |
| [luobosibing2/dsh-jev-plugin](https://github.com/luobosibing2/dsh-jev-plugin) | 196 | Native DeepSeek Harness (DSH) plugin integrating TypeSafe Jev or Decision api like luna as a System One decision layer for agent selection, supervisi… | [SAFE](https://agentskillshub.top/skill/luobosibing2/dsh-jev-plugin/) |
| [dealerdefi/Jevmind](https://github.com/dealerdefi/Jevmind) | 175 |  | [SAFE](https://agentskillshub.top/skill/dealerdefi/Jevmind/) |
| [tamaratran/jev-pruner](https://github.com/tamaratran/jev-pruner) | 173 | Claude Code plugin: trim long Bash output with TypeSafe Jev before the model sees it | [SAFE](https://agentskillshub.top/skill/tamaratran/jev-pruner/) |
| [Avinash-jetwani/jevmem](https://github.com/Avinash-jetwani/jevmem) | 172 | Shared project memory and guardrails for Claude Code, Cursor and Codex. Saves decisions, rules and failed approaches to JEVMEM.md in your repo, share… | [SAFE](https://agentskillshub.top/skill/Avinash-jetwani/jevmem/) |
| [y0usaf/pi-jev](https://github.com/y0usaf/pi-jev) | 171 | TypeSafe Jev as a decision layer for the Pi coding agent: a measured tool-call gate plus jev_ask for typed, calibrated answers | [SAFE](https://agentskillshub.top/skill/y0usaf/pi-jev/) |
| [dbreunig/building-with-jev-skill](https://github.com/dbreunig/building-with-jev-skill) | 170 | A skill for writing and improving programs that call Jev, TypeSafe's System One model | [SAFE](https://agentskillshub.top/skill/dbreunig/building-with-jev-skill/) |
| [dorkitude/webctl](https://github.com/dorkitude/webctl) | 169 | Smart web search CLI for agents, backed by Jev. Saves a lot of tokens. | [SAFE](https://agentskillshub.top/skill/dorkitude/webctl/) |
| [YUTA-fywoo/jev-gui-delegate](https://github.com/YUTA-fywoo/jev-gui-delegate) | 166 | AI-assisted Windows and Chrome GUI delegation for Codex: task contracts, local execution, Jev semantic decisions, recovery and outcome verification. | [SAFE](https://agentskillshub.top/skill/YUTA-fywoo/jev-gui-delegate/) |
| [leepokai/jev-guard](https://github.com/leepokai/jev-guard) | 164 | Auto mode for every coding agent, built on Jev: risk-scores every tool call with session context (deny / ask / allow), flags prompt injection in resu… | [SAFE](https://agentskillshub.top/skill/leepokai/jev-guard/) |
| [Dicklesworthstone/skillranker](https://github.com/Dicklesworthstone/skillranker) | 155 | Rust CLI powered by Jev from TypeSafe.ai that ranks agent skills for the next step using live session context. Includes Claude Code hooks, structured… | [SAFE](https://agentskillshub.top/skill/Dicklesworthstone/skillranker/) |
| [egma-ai/jev-code-reviewer](https://github.com/egma-ai/jev-code-reviewer) | 152 | Review behavior, not just diffs. Jev prioritizes human attention; OpenAI explains the changes. Local CLI + agent skill + GitHub extension. | [SAFE](https://agentskillshub.top/skill/egma-ai/jev-code-reviewer/) |
| [mizchi/jev-lint](https://github.com/mizchi/jev-lint) | 148 | lint text in code by jev scorerer | [SAFE](https://agentskillshub.top/skill/mizchi/jev-lint/) |
| [UditAkhourii/quicksilver](https://github.com/UditAkhourii/quicksilver) | 145 | Claude Code skill: hand bulk judgment calls to Jev. 86% fewer Claude tokens on a 12-task benchmark, up to 20x faster. One-line npx install. | [SAFE](https://agentskillshub.top/skill/UditAkhourii/quicksilver/) |
| [can1357/jegrep](https://github.com/can1357/jegrep) | 132 | Semantic grep: find code by describing what you're looking for, powered by Jev. | [SAFE](https://agentskillshub.top/skill/can1357/jegrep/) |
| [codegirl-007/jevlint](https://github.com/codegirl-007/jevlint) | 129 | A linter to codify code taste using Jev | [SAFE](https://agentskillshub.top/skill/codegirl-007/jevlint/) |
| [nidhi-singh02/agent-router](https://github.com/nidhi-singh02/agent-router) | 126 | CLI that picks Cursor, Claude Code, Codex, or OpenCode + model/effort for a task, then launches it. Powered by Jev and Herdr | [SAFE](https://agentskillshub.top/skill/nidhi-singh02/agent-router/) |
| [nassim-arifette/jevgrep](https://github.com/nassim-arifette/jevgrep) | 121 | Jev-powered semantic code search for coding agents — find behavior across repositories via CLI or MCP, with exact source excerpts and line numbers. | [SAFE](https://agentskillshub.top/skill/nassim-arifette/jevgrep/) |
| [devagrawal09/stanley-code](https://github.com/devagrawal09/stanley-code) | 120 | Bounded TypeSafe Jev workflows for coding agents. | [SAFE](https://agentskillshub.top/skill/devagrawal09/stanley-code/) |
| [thinkany-ai/autojev](https://github.com/thinkany-ai/autojev) | 116 | The model router for AI agents. | [SAFE](https://agentskillshub.top/skill/thinkany-ai/autojev/) |
| [ellipsis-dev/blink](https://github.com/ellipsis-dev/blink) | 109 | Codebase search powered by Jev from @typesafe-ai | [SAFE](https://agentskillshub.top/skill/ellipsis-dev/blink/) |
| [wobsoriano/oxlint-plugin-jev](https://github.com/wobsoriano/oxlint-plugin-jev) | 101 |  | [SAFE](https://agentskillshub.top/skill/wobsoriano/oxlint-plugin-jev/) |
| [shitianfang/jev-use](https://github.com/shitianfang/jev-use) | 92 | Claude Code / Codex / pi plugin that hands agent steps needing no text output to Jev (TypeSafe's judgment model) — measured p50 ~230 ms and ~$0.02 pe… | [SAFE](https://agentskillshub.top/skill/shitianfang/jev-use/) |
| [IAmUnbounded/save-token-jev-clean](https://github.com/IAmUnbounded/save-token-jev-clean) | 83 |  | [SAFE](https://agentskillshub.top/skill/IAmUnbounded/save-token-jev-clean/) |
| [hyperspaceai/jevcache](https://github.com/hyperspaceai/jevcache) | 79 | A decision cache for TypeSafe Jev-class models — memoize decisions so repeats are free, deterministic, and shareable. One 2 MB binary. | [SAFE](https://agentskillshub.top/skill/hyperspaceai/jevcache/) |
| [TheoOliveira/pi-jev](https://github.com/TheoOliveira/pi-jev) | 75 | Semantic tool routing and typed System One decisions for the Pi coding agent using TypeSafe Jev | [SAFE](https://agentskillshub.top/skill/TheoOliveira/pi-jev/) |
| [andududu/jeview](https://github.com/andududu/jeview) | 69 | An unofficial local visualizer for Jev (TypeSafe): a live view of every call your code makes. Not affiliated with TypeSafe AI. | [SAFE](https://agentskillshub.top/skill/andududu/jeview/) |
| [burnigtm/jev-mcp](https://github.com/burnigtm/jev-mcp) | 69 | MCP server that puts TypeSafe Jev on the coding loop in Cursor, Codex, and any MCP client | [SAFE](https://agentskillshub.top/skill/burnigtm/jev-mcp/) |
| [EliaAlberti/jev-rules](https://github.com/EliaAlberti/jev-rules) | 68 | Jev picks which of your rules apply to each prompt, so Claude only sees the ones that matter. | [SAFE](https://agentskillshub.top/skill/EliaAlberti/jev-rules/) |
| [FrancoisChastel/jev-code](https://github.com/FrancoisChastel/jev-code) | 66 | Jev, TypeSafe's System One classifier, as a tool inside Claude Code, Codex, Pi, and OpenCode: typed classify, check, score, rank, and ask, plus one-c… | [SAFE](https://agentskillshub.top/skill/FrancoisChastel/jev-code/) |
| [kyu1204/jgrep](https://github.com/kyu1204/jgrep) | 64 | grep for what code does, not what it's called. Semantic code search powered by TypeSafe Jev. | [SAFE](https://agentskillshub.top/skill/kyu1204/jgrep/) |
| [Eliot5566/paper-radar](https://github.com/Eliot5566/paper-radar) | 51 | A daily paper radar for you and your coding agent: reads every new arXiv paper, keeps the few that match your plain-English interests, and says why.… | [SAFE](https://agentskillshub.top/skill/Eliot5566/paper-radar/) |
| [BorisLeMeec/jev](https://github.com/BorisLeMeec/jev) | 45 | A claude code plugin for jev | [SAFE](https://agentskillshub.top/skill/BorisLeMeec/jev/) |
| [valentynkit/jev-belay](https://github.com/valentynkit/jev-belay) | 45 | Claude Code Stop hook that blocks an unverified done: reads the transcript for evidence, asks Jev once, fails open on everything else | [SAFE](https://agentskillshub.top/skill/valentynkit/jev-belay/) |
| [dorkitude/skimmer](https://github.com/dorkitude/skimmer) | 42 | Skim pages, files, and lists with Jev: keep only what helps with your goal. Saves agent tokens. Built with go/cobra. | [CAUTION](https://agentskillshub.top/skill/dorkitude/skimmer/) |
| [safzanpirani/pi-jev-skill-picker](https://github.com/safzanpirani/pi-jev-skill-picker) | 39 | Rank Pi Agent Skills for the current task with TypeSafe Jev | [SAFE](https://agentskillshub.top/skill/safzanpirani/pi-jev-skill-picker/) |
| [cth9191/jev-compaction-plus](https://github.com/cth9191/jev-compaction-plus) | 38 | Claude Code compaction in ~0.5 s instead of ~35 s: Jev keeps what's still needed word for word and moves the rest to a drawer file. Fork of fast-jev-… | [SAFE](https://agentskillshub.top/skill/cth9191/jev-compaction-plus/) |
| [mizchi/jev-test-filter](https://github.com/mizchi/jev-test-filter) | 38 | Score every test against a git diff with Jev, and emit the filter arguments vitest, node:test, Playwright, cargo test and go test already understand | [SAFE](https://agentskillshub.top/skill/mizchi/jev-test-filter/) |
| [win4r/jev-skill-suggester](https://github.com/win4r/jev-skill-suggester) | 35 | 用 TypeSafe Jev 推荐已安装 Skill / Bounded installed-skill recommendations with TypeSafe Jev. Python CLI, Codex skill, bilingual docs and live examples. | [SAFE](https://agentskillshub.top/skill/win4r/jev-skill-suggester/) |
| [erkamyaman/jev-enforce](https://github.com/erkamyaman/jev-enforce) | 30 | 📏 Claude Code plugin that makes Claude follow your AGENTS.md: every reply and edit checked by TypeSafe Jev ✅ | [SAFE](https://agentskillshub.top/skill/erkamyaman/jev-enforce/) |
| [yinhong-zhou/jevdo](https://github.com/yinhong-zhou/jevdo) | 29 | Just Jev it. A Jev-first agent loop with reusable actions for DeepSeek Harness. | [SAFE](https://agentskillshub.top/skill/yinhong-zhou/jevdo/) |
| [kushals256/jevcache](https://github.com/kushals256/jevcache) | 26 | MorrowCache: open-source semantic cache for OpenAI-compatible LLM APIs. Local proxy that reuses answers for paraphrased prompts and AI agent retries.… | [SAFE](https://agentskillshub.top/skill/kushals256/jevcache/) |
| [CommandCodeAI/cmd-mod-jev-nudge](https://github.com/CommandCodeAI/cmd-mod-jev-nudge) | 23 | Command Code mod: nudges the agent to keep going when it stops with work left, judged by Jev | [SAFE](https://agentskillshub.top/skill/CommandCodeAI/cmd-mod-jev-nudge/) |
| [eugeniughelbur/jev-engineering](https://github.com/eugeniughelbur/jev-engineering) | 20 | Coding-agent tools on TypeSafe's Jev, measured in public. review-router: caught 13 of 13 CVE fixes a filename rule sent to a quick review. jev-gate:… | [CAUTION](https://agentskillshub.top/skill/eugeniughelbur/jev-engineering/) |
| [ysu7120-lab/Jev-Agent-auto-Orchestration](https://github.com/ysu7120-lab/Jev-Agent-auto-Orchestration) | 20 | JAO - Jev Agent Auto-Orchestration: Korean-first intent routing standard and Claude Code plugin that decides where each request runs, on which model… | [SAFE](https://agentskillshub.top/skill/ysu7120-lab/Jev-Agent-auto-Orchestration/) |
| [Das-rebel/a3m-router](https://github.com/Das-rebel/a3m-router) | 19 | ⚡ Adaptive multi-model LLM router — 80+ providers, pheromone-trail failover, parallel ensemble, semantic cache. Drop-in OpenAI proxy. Self-hosted. Ev… | [SAFE](https://agentskillshub.top/skill/Das-rebel/a3m-router/) |
| [valentynkit/jev-commit](https://github.com/valentynkit/jev-commit) | 17 | pre-commit hook: one Jev call judges whether your commit message matches the diff, plus debug leftovers, scope creep, and a secret belt | [SAFE](https://agentskillshub.top/skill/valentynkit/jev-commit/) |
| [harshwasan/jev-sentinel](https://github.com/harshwasan/jev-sentinel) | 15 | Pi coding-agent extension: TypeSafe Jev checks for tool calls, tool outputs and replies (prompt injection, approvals, secret scrubbing, task pinning) | [SAFE](https://agentskillshub.top/skill/harshwasan/jev-sentinel/) |
| [stefafafan/jev](https://github.com/stefafafan/jev) | 15 | An unofficial, provider-neutral Unix client for Jev from TypeSafe AI. Written in Go. | [SAFE](https://agentskillshub.top/skill/stefafafan/jev/) |
| [HyunjunJeon/pi-quiet-ask](https://github.com/HyunjunJeon/pi-quiet-ask) | 13 | TypeSafe Jev as the pi coding agent's quiet decision layer | [SAFE](https://agentskillshub.top/skill/HyunjunJeon/pi-quiet-ask/) |
| [romiluz13/jevmory](https://github.com/romiluz13/jevmory) | 13 | Coding-agent memory where every fact is a verbatim quote graded by TypeSafe Jev's calibrated confidence. Local-first, SQLite receipts, zero dependenc… | [SAFE](https://agentskillshub.top/skill/romiluz13/jevmory/) |
| [mikekelly/s1m](https://github.com/mikekelly/s1m) | 12 | High efficiency knowledge recall from an LLM Wiki powered by Jev | [CAUTION](https://agentskillshub.top/skill/mikekelly/s1m/) |
| [okooo5km/jev](https://github.com/okooo5km/jev) | 11 | Typed decisions from the shell: an unofficial stdlib-Python CLI and Agent Skill for TypeSafe's Jev model, via the TypeSafe API (default) or OpenRoute… | [CAUTION](https://agentskillshub.top/skill/okooo5km/jev/) |
| [win4r/jev-security-scan](https://github.com/win4r/jev-security-scan) | 11 | 使用 TypeSafe Jev 审查 Skill 与 MCP 可疑行为 \| Review Agent Skills and MCP code with Jev, static evidence, and explicit coverage gaps | [SAFE](https://agentskillshub.top/skill/win4r/jev-security-scan/) |
| [AIGNLAI/ReflexRoute](https://github.com/AIGNLAI/ReflexRoute) | 10 | Fast zero-shot and few-shot LLM routing powered by Jev. | [SAFE](https://agentskillshub.top/skill/AIGNLAI/ReflexRoute/) |
| [doronp/jevc](https://github.com/doronp/jevc) | 10 | Compile agent policy prose into deterministic verdict programs: narrow evidence questions for the model, the verdict computed in code. Install: npm i… | [SAFE](https://agentskillshub.top/skill/doronp/jevc/) |
| [sufianetaouil/every](https://github.com/sufianetaouil/every) | 10 | Ask a yes/no question of every function in a codebase. Ranked answers in seconds, for cents. Grep whose pattern is a question, powered by TypeSafe Je… | [SAFE](https://agentskillshub.top/skill/sufianetaouil/every/) |
| [Tech-Byte-Frontier/jevgate](https://github.com/Tech-Byte-Frontier/jevgate) | 9 | Code-review gate for CI and coding agents: asks TypeSafe Jev small typed questions about functions, files, tests and docs, and reports findings with… | [SAFE](https://agentskillshub.top/skill/Tech-Byte-Frontier/jevgate/) |
| [adityajha2005/decisionkit](https://github.com/adityajha2005/decisionkit) | 9 | Fast, cheap, probability-scored decisions for coding agents, scripts and CI. CLI + MCP server + Claude Code plugin for the OpenAI Decisions API and J… | [SAFE](https://agentskillshub.top/skill/adityajha2005/decisionkit/) |
| [noplan-inc/limpet](https://github.com/noplan-inc/limpet) | 9 | A Stop hook that stops your coding agent from stopping too early. Plain-language rules, judged by jev. | [SAFE](https://agentskillshub.top/skill/noplan-inc/limpet/) |
| [okjpg/jev-hermes-router](https://github.com/okjpg/jev-hermes-router) | 9 | Escolhe o modelo certo pra cada mensagem no Hermes, usando o Jev da TypeSafe. Codex e Claude via assinatura. | [SAFE](https://agentskillshub.top/skill/okjpg/jev-hermes-router/) |
| [raydocs/egolite-jev](https://github.com/raydocs/egolite-jev) | 9 | npx skills add raydocs/ego-verified-actions — bounded ego-lite clicks with checkable SUCCESS_MATCH | [SAFE](https://agentskillshub.top/skill/raydocs/egolite-jev/) |
| [fabianboth/jevpipe](https://github.com/fabianboth/jevpipe) | 8 | Pipe anything into Jev, get typed decisions out. A Unix filter that lets agents offload bulk judgments to a System One model. | [SAFE](https://agentskillshub.top/skill/fabianboth/jevpipe/) |
| [Bentlybro/siftr](https://github.com/Bentlybro/siftr) | 7 | Fast, cheap judgment for AI coding agents: semantic search, focused reads and list picking in ~2s. CLI + MCP server on TypeSafe Jev. Benchmarked on S… | [SAFE](https://agentskillshub.top/skill/Bentlybro/siftr/) |
| [Peu77/JevFind](https://github.com/Peu77/JevFind) | 6 | Fast semantic code search powered by Jev. Find the relevant files, line ranges, and snippets | [SAFE](https://agentskillshub.top/skill/Peu77/JevFind/) |
| [daniel-farina/nitro](https://github.com/daniel-farina/nitro) | 6 | Grok Build with TypeSafe Jev routing tool selection once per turn: 22 to 40% cheaper on the same tasks | [SAFE](https://agentskillshub.top/skill/daniel-farina/nitro/) |
| [mmornati/system-one-router](https://github.com/mmornati/system-one-router) | 6 | A fast System One decision model (Jev or local Laya) picks which LLM answers each prompt: OpenAI-compatible Go gateway + decision benchmark | [SAFE](https://agentskillshub.top/skill/mmornati/system-one-router/) |
| [savka777/jev-search](https://github.com/savka777/jev-search) | 6 | Fast deep research for the pi coding agent: reads up to 100 pages in full per round, Jev keeps only the passages that answer your questions. | [SAFE](https://agentskillshub.top/skill/savka777/jev-search/) |
| [Arindam200/fr](https://github.com/Arindam200/fr) | 5 | Ask a question about a codebase, get the files that matter. Live, parallel file relevance with TypeSafe's Jev. | [SAFE](https://agentskillshub.top/skill/Arindam200/fr/) |
| [Kushwho/jev-codes](https://github.com/Kushwho/jev-codes) | 5 | Audit your git diff against YAML coding-standards packs using TypeSafe's Jev model, from a CLI or your AI agent's command/skill. | [SAFE](https://agentskillshub.top/skill/Kushwho/jev-codes/) |
| [Saik0s/diffusiongemma-jev-macos](https://github.com/Saik0s/diffusiongemma-jev-macos) | 5 | Local JEV-style decisions with DiffusionGemma on Apple Silicon, with benchmarks and coding-agent examples. | [SAFE](https://agentskillshub.top/skill/Saik0s/diffusiongemma-jev-macos/) |
| [ariel-frischer/jevkit](https://github.com/ariel-frischer/jevkit) | 5 | Fast Rust CLI for TypeSafe Jev: typed decisions, offline linting before you pay | [SAFE](https://agentskillshub.top/skill/ariel-frischer/jevkit/) |
| [caiovicentino/jev-shield](https://github.com/caiovicentino/jev-shield) | 5 | Semantic MCP firewall powered by Jev — screens every tool call, tool result, and tool description with calibrated System One verification. 94% block… | [SAFE](https://agentskillshub.top/skill/caiovicentino/jev-shield/) |
| [ddfeyes/jev-mode](https://github.com/ddfeyes/jev-mode) | 5 | I kept watching coding agents burn context on decisions that aren't hard - triage 400 tickets, tag 600 files, route to one of six teams. jev-mode mov… | [SAFE](https://agentskillshub.top/skill/ddfeyes/jev-mode/) |
| [glud123/jev-assist](https://github.com/glud123/jev-assist) | 5 | Don't burn your model's context on a search flood — pipe it in and read above the cut line: one calibrated number per candidate, ~30 rows whether the… | [SAFE](https://agentskillshub.top/skill/glud123/jev-assist/) |
| [t4zxxx1/colibri-mcp](https://github.com/t4zxxx1/colibri-mcp) | 5 | 🐦 Colibri — the hummingbird browser for AI agents (Claude, Copilot, Cursor, Codex…): pages as compact text, not screenshots. 83x fewer tokens, local… | [SAFE](https://agentskillshub.top/skill/t4zxxx1/colibri-mcp/) |
| [tupe12334/holstered](https://github.com/tupe12334/holstered) | 5 | Hands your coding agent the right skill for each prompt: BM25 recall + Jev, one hook binary for Claude Code, Codex, Gemini CLI, Hermes, Cline | [SAFE](https://agentskillshub.top/skill/tupe12334/holstered/) |
| [ShuhanSun/jev-oas-sentinel](https://github.com/ShuhanSun/jev-oas-sentinel) | 4 | Catch breaking API behavior hidden in OpenAPI prose with deterministic checks and TypeSafe JEV System One semantic review. | [SAFE](https://agentskillshub.top/skill/ShuhanSun/jev-oas-sentinel/) |
| [eyaltoledano/tokencrunch](https://github.com/eyaltoledano/tokencrunch) | 4 | Ultra-fast 2.3 MB Rust context optimizer, Code Mode MCP, and Jev verbatim compactor for Antigravity (agy) & Claude Code | [SAFE](https://agentskillshub.top/skill/eyaltoledano/tokencrunch/) |

<a id="type-sdk"></a>
## 🔌 Jev SDKs, MCP & APIs

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/typesafe-jev/#type-sdk)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/allebee/pytest-jev"><img src="assets/previews/allebee__pytest-jev.gif" width="260" alt="allebee/pytest-jev"></a><br><sub><a href="https://github.com/allebee/pytest-jev">allebee/pytest-jev</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/gabazureus/jevextract"><img src="assets/previews/gabazureus__jevextract.jpg" width="260" alt="gabazureus/jevextract"></a><br><sub><a href="https://github.com/gabazureus/jevextract">gabazureus/jevextract</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [realZachi/pg-jev](https://github.com/realZachi/pg-jev) | 1.4k | Ask your Postgres tables questions in plain language. A PostgreSQL extension powered by TypeSafe's Jev. | [SAFE](https://agentskillshub.top/skill/realZachi/pg-jev/) |
| [juspay/neurolink](https://github.com/juspay/neurolink) | 186 | The pipe layer of an AI nervous system — one interface connecting provider neurons to your application, across three inference types: generate, strea… | [SAFE](https://agentskillshub.top/skill/juspay/neurolink/) |
| [peterfriese/system-one-foundation-models](https://github.com/peterfriese/system-one-foundation-models) | 137 | A lightweight, native Swift 6 bridge integrating TypeSafe AI's Jev System One decision model into Apple's Foundation Models framework. | [SAFE](https://agentskillshub.top/skill/peterfriese/system-one-foundation-models/) |
| [pithings/advocaat](https://github.com/pithings/advocaat) | 107 | A small, type-safe client for asking AI questions about your data, powered by TypeSafe Jev. | [SAFE](https://agentskillshub.top/skill/pithings/advocaat/) |
| [PerryLink/jevcore](https://github.com/PerryLink/jevcore) | 94 | TypeSafe Jev for DeepSeek Harness, the Model Context Protocol, and plain Node: typed judgments instead of prose, offline by default. | [SAFE](https://agentskillshub.top/skill/PerryLink/jevcore/) |
| [RayenMlayeh/jevcrawl](https://github.com/RayenMlayeh/jevcrawl) | 89 | MCP server and CLI that crawls websites for AI agents: finds the answer page 2x more often than Crawl4AI, 10x cheaper per answer than letting Claude… | [SAFE](https://agentskillshub.top/skill/RayenMlayeh/jevcrawl/) |
| [f/jev-leftpad](https://github.com/f/jev-leftpad) | 84 | Left-pad strings with TypeSafe AI's Jev. For reasons. | [SAFE](https://agentskillshub.top/skill/f/jev-leftpad/) |
| [obie/ruby_decision_model](https://github.com/obie/ruby_decision_model) | 62 | Ruby client for decision models such as Typesafe Jev | [SAFE](https://agentskillshub.top/skill/obie/ruby_decision_model/) |
| [hotchpotch/jev-reranker](https://github.com/hotchpotch/jev-reranker) | 61 | Jev-powered relevance filtering and reranking for RAG in Python. | [SAFE](https://agentskillshub.top/skill/hotchpotch/jev-reranker/) |
| [giuliosmall/pg_typesafe](https://github.com/giuliosmall/pg_typesafe) | 53 | Pre-alpha PostgreSQL extension for TypeSafe AI (Jev) categorical classification | [CAUTION](https://agentskillshub.top/skill/giuliosmall/pg_typesafe/) |
| [yusukebe/hono-jev-router](https://github.com/yusukebe/hono-jev-router) | 53 | Route HTTP requests by meaning. A semantic router for Hono powered by Jev. | [SAFE](https://agentskillshub.top/skill/yusukebe/hono-jev-router/) |
| [jkrup/jeveryword](https://github.com/jkrup/jeveryword) | 51 | Text extraction with Jev: field extraction, PII detection and exact quotes, built on TypeSafe's Jev. | [SAFE](https://agentskillshub.top/skill/jkrup/jeveryword/) |
| [mattn/go-jev](https://github.com/mattn/go-jev) | 49 | Go SDK and CLI for TypeSafe Jev: typed decisions (yes/no, choice, score) from a model | [SAFE](https://agentskillshub.top/skill/mattn/go-jev/) |
| [zhangcy122/OpenJev](https://github.com/zhangcy122/OpenJev) | 46 | Self-evolving cognitive decision engine & TypeSafe Jev alternative. Deliberative decision flywheel ('explore first, crystallize later' System 2→1) wi… | [SAFE](https://agentskillshub.top/skill/zhangcy122/OpenJev/) |
| [Chuf-H/jev-tree](https://github.com/Chuf-H/jev-tree) | 45 | Jev-native probability tree and graph runtime for verifiable multi-step decision making. | [SAFE](https://agentskillshub.top/skill/Chuf-H/jev-tree/) |
| [TypeLLM/pijev](https://github.com/TypeLLM/pijev) | 33 | Permutation Invariant Jev | [SAFE](https://agentskillshub.top/skill/TypeLLM/pijev/) |
| [simonw/llm-typesafe](https://github.com/simonw/llm-typesafe) | 27 | LLM plugin for accessing Jev and other TypeSafe AI models | [SAFE](https://agentskillshub.top/skill/simonw/llm-typesafe/) |
| [9pings/notjev](https://github.com/9pings/notjev) | 25 | Super fast Jev like server in JS, model agnostic, working with any OpenAI compatible endpoint, support images | [SAFE](https://agentskillshub.top/skill/9pings/notjev/) |
| [blakestone-x/jev-mcp](https://github.com/blakestone-x/jev-mcp) | 25 | MCP server for TypeSafe Jev: typed classify, score, check, match and screen for any agent, with confidence on every answer | [SAFE](https://agentskillshub.top/skill/blakestone-x/jev-mcp/) |
| [hev/reranker](https://github.com/hev/reranker) | 21 | Use Jev (TypeSafe's System One model) as a calibrated reranker: one call, up to 30 documents, a probability per document. Apache-2.0. | [SAFE](https://agentskillshub.top/skill/hev/reranker/) |
| [zhulinchng/jevper](https://github.com/zhulinchng/jevper) | 19 | Jev-shaped (TypeSafe System One) classification wrapper over OpenAI-like clients | [SAFE](https://agentskillshub.top/skill/zhulinchng/jevper/) |
| [kiwi0719/jev-edge](https://github.com/kiwi0719/jev-edge) | 17 | Typed-judgment admission control at the traffic edge: three-layer prompt-injection and abuse filter for nginx/OpenResty, powered by TypeSafe Jev. Fai… | [CAUTION](https://agentskillshub.top/skill/kiwi0719/jev-edge/) |
| [CharlesFeng0314/JEV_sees](https://github.com/CharlesFeng0314/JEV_sees) | 14 | Eyes are All JEV Needs - real time visual devisions from RGB, video and RGB-D cameras. | [SAFE](https://agentskillshub.top/skill/CharlesFeng0314/JEV_sees/) |
| [0814wdwd/solo_jev](https://github.com/0814wdwd/solo_jev) | 13 | Per-row semantic judgements over large relational tables on a decision model (Jev) | [SAFE](https://agentskillshub.top/skill/0814wdwd/solo_jev/) |
| [atharvamhaske/typesafe-sdk-go](https://github.com/atharvamhaske/typesafe-sdk-go) | 13 | unofficial go sdk for typesafe ai. not affiliated with or endorsed by typesafe ai. a side project built to fill the missing go sdk gap, for the commu… | [SAFE](https://agentskillshub.top/skill/atharvamhaske/typesafe-sdk-go/) |
| [ronitgupta138/Local-Jev](https://github.com/ronitgupta138/Local-Jev) | 13 | ⚡ 100% offline, zero-cost drop-in alternative to TypeSafe Jev System One decision models in Rust (<18ms on CPU) | [SAFE](https://agentskillshub.top/skill/ronitgupta138/Local-Jev/) |
| [dongxinsuperman/jev-phone](https://github.com/dongxinsuperman/jev-phone) | 12 | Jev 多模态手机自动化：面向 Android、iOS、HarmonyOS 的独立 Python 点击 SDK，毫秒级本地处理。 Jev-powered multimodal mobile automation: a standalone Python tap SDK for Android, i… | [SAFE](https://agentskillshub.top/skill/dongxinsuperman/jev-phone/) |
| [schainks/system_one_client](https://github.com/schainks/system_one_client) | 11 | Elixir client for System One decision models: TypeSafe Jev, Cloudflare Clef, OpenRouter, self-hosted (CLM). Full probability distributions, behaviour… | [SAFE](https://agentskillshub.top/skill/schainks/system_one_client/) |
| [reachjalil/jev-tree](https://github.com/reachjalil/jev-tree) | 10 | Recursive Jev choice over a taxonomy. Select from more than 255 options without breaking TypeSafe Jev's choice cap. | [SAFE](https://agentskillshub.top/skill/reachjalil/jev-tree/) |
| [arunav25/jev-mcp](https://github.com/arunav25/jev-mcp) | 9 | Connect JEV to MCP clients and compare its judgments against general-purpose LLMs using shared datasets and measurable accuracy. | [SAFE](https://agentskillshub.top/skill/arunav25/jev-mcp/) |
| [brainstormity/Jev-For-Dummies](https://github.com/brainstormity/Jev-For-Dummies) | 9 |  | [SAFE](https://agentskillshub.top/skill/brainstormity/Jev-For-Dummies/) |
| [captain-corgi/typesafe-sdk-go](https://github.com/captain-corgi/typesafe-sdk-go) | 9 | Community TypeSafe SDK in Golang | [SAFE](https://agentskillshub.top/skill/captain-corgi/typesafe-sdk-go/) |
| [Kiln-AI/jev_jsonschema](https://github.com/Kiln-AI/jev_jsonschema) | 8 | Run a JSON Schema through TypeSafe's Jev API, and get JSON back. | [SAFE](https://agentskillshub.top/skill/Kiln-AI/jev_jsonschema/) |
| [WiktorB2004/llama-index-jev](https://github.com/WiktorB2004/llama-index-jev) | 8 | LlamaIndex reranker + router powered by TypeSafe Jev - typed scores/choices, cheaper than LLM-as-judge. | [SAFE](https://agentskillshub.top/skill/WiktorB2004/llama-index-jev/) |
| [allebee/pytest-jev](https://github.com/allebee/pytest-jev) | 8 | Pytest plugin for semantic assertions on LLM output using Jev's calibrated probabilities. | [SAFE](https://agentskillshub.top/skill/allebee/pytest-jev/) |
| [EmreKaplaner/rag-jev](https://github.com/EmreKaplaner/rag-jev) | 7 | Make room for useful evidence. Inspectable context selection for RAG, with Jev reranking and open benchmark studies. | [SAFE](https://agentskillshub.top/skill/EmreKaplaner/rag-jev/) |
| [mountainMath/JevR](https://github.com/mountainMath/JevR) | 7 | R client for the TypeSafe Jev System One API | [SAFE](https://agentskillshub.top/skill/mountainMath/JevR/) |
| [y0usaf/jev-lm](https://github.com/y0usaf/jev-lm) | 7 | A word-level language model whose output layer is Jev: n-gram drafter, Noul chunk verification, bits-per-token eval | [SAFE](https://agentskillshub.top/skill/y0usaf/jev-lm/) |
| [LabGuy94/jevtok](https://github.com/LabGuy94/jevtok) | 6 | Exact token counting and request-cost prediction for TypeSafe's Jev (tiktoken-style) | [SAFE](https://agentskillshub.top/skill/LabGuy94/jevtok/) |
| [Olti1947/jev-java](https://github.com/Olti1947/jev-java) | 6 | Idiomatic Java SDK for TypeSafe AI Jev System One decision engine | [SAFE](https://agentskillshub.top/skill/Olti1947/jev-java/) |
| [caiovicentino/jev-align](https://github.com/caiovicentino/jev-align) | 6 | Calibrated alignment verifier for LLM responses and agent plans — powered by Jev | [SAFE](https://agentskillshub.top/skill/caiovicentino/jev-align/) |
| [gabazureus/jevextract](https://github.com/gabazureus/jevextract) | 6 | Grounded information extraction that cannot hallucinate: code proposes spans, Jev decides. An open-source alternative to LangExtract, with a bilingua… | [SAFE](https://agentskillshub.top/skill/gabazureus/jevextract/) |
| [shitianfang/wakegate](https://github.com/shitianfang/wakegate) | 6 | Ask Jev whether a sleeping agent's wakeup is worth a full LLM turn before you resume it. A fail-open wake gate for long-running agents on Workers, Du… | [SAFE](https://agentskillshub.top/skill/shitianfang/wakegate/) |
| [Gaurav-Gosain/jev-go](https://github.com/Gaurav-Gosain/jev-go) | 5 | Go client for TypeSafe's System One API and its model Jev: typed judgments and calibrated probabilities instead of generated text | [SAFE](https://agentskillshub.top/skill/Gaurav-Gosain/jev-go/) |
| [JoasASantos/Raze](https://github.com/JoasASantos/Raze) | 5 | Offensive-security agent built on Raze, a System One model in the Jev family — turns target state into typed, calibrated judgments (exploitability, i… | [SAFE](https://agentskillshub.top/skill/JoasASantos/Raze/) |
| [sumanmichael/jevlang](https://github.com/sumanmichael/jevlang) | 5 | The simplest way to write decision workflows in Python. Python with a smart if. | [SAFE](https://agentskillshub.top/skill/sumanmichael/jevlang/) |
| [virolea/jev](https://github.com/virolea/jev) | 5 | Ruby client for the typesafe AI Jev model | [SAFE](https://agentskillshub.top/skill/virolea/jev/) |

<a id="type-business"></a>
## 🏷 Classification & business

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/typesafe-jev/#type-business)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/logicore-code/TraceCell"><img src="assets/previews/logicore-code__TraceCell.jpg" width="260" alt="logicore-code/TraceCell"></a><br><sub><a href="https://github.com/logicore-code/TraceCell">logicore-code/TraceCell</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/shashikantdev3/decision-models-lab"><img src="assets/previews/shashikantdev3__decision-models-lab.jpg" width="260" alt="shashikantdev3/decision-models-lab"></a><br><sub><a href="https://github.com/shashikantdev3/decision-models-lab">shashikantdev3/decision-models-lab</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14.8k | The most complete open-source, self-hosted Agentic Trading OS—AI research, Python strategies, factor discovery, backtesting, optimization, paper/live… | [SAFE](https://agentskillshub.top/skill/OpenByteInc/QuantDinger/) |
| [jerryjliu/docjev](https://github.com/jerryjliu/docjev) | 570 | A very fast document classifier/splitter using Jev | [SAFE](https://agentskillshub.top/skill/jerryjliu/docjev/) |
| [kyotofin/tax-doc-classifier](https://github.com/kyotofin/tax-doc-classifier) | 524 | Tax document page classifier built on Jev decisions. 100% strict accuracy across 261 IRS forms, ~$0.001 per page. | [SAFE](https://agentskillshub.top/skill/kyotofin/tax-doc-classifier/) |
| [imikerussell/beebots](https://github.com/imikerussell/beebots) | 343 | Three AI trading bees on OKX, every decision by Jev. Paper trading by default. Not financial advice. | [SAFE](https://agentskillshub.top/skill/imikerussell/beebots/) |
| [brainstormity/Jev-X-Sentiment-Analysis](https://github.com/brainstormity/Jev-X-Sentiment-Analysis) | 246 | An on-demand crypto market intelligence and decision-support terminal powered by TypeSafe AI's System One model | [SAFE](https://agentskillshub.top/skill/brainstormity/Jev-X-Sentiment-Analysis/) |
| [aowang-ai/jev-trade](https://github.com/aowang-ai/jev-trade) | 235 | Live Jev trader on Hyperliquid | [SAFE](https://agentskillshub.top/skill/aowang-ai/jev-trade/) |
| [arimanyus/warrenduffer](https://github.com/arimanyus/warrenduffer) | 108 | AI-driven intraday trading bot for Indian stocks. Jev ranks the Nifty 50 every 15s; code sizes each trade and places the stop; orders go live through… | [SAFE](https://agentskillshub.top/skill/arimanyus/warrenduffer/) |
| [sharziki/semdecide](https://github.com/sharziki/semdecide) | 90 | Typed semantic decisions for Unix pipelines and CI, powered by TypeSafe AI Jev. | [SAFE](https://agentskillshub.top/skill/sharziki/semdecide/) |
| [patchy631/jev-as-judge](https://github.com/patchy631/jev-as-judge) | 73 |  | [SAFE](https://agentskillshub.top/skill/patchy631/jev-as-judge/) |
| [shaharia-lab/jev-cli](https://github.com/shaharia-lab/jev-cli) | 49 | Command-line tool for TypeSafe AI's Jev model. Ask yes/no, multiple-choice and rubric questions about any text and get calibrated probabilities back.… | [CAUTION](https://agentskillshub.top/skill/shaharia-lab/jev-cli/) |
| [smkrv/jev-calibrate](https://github.com/smkrv/jev-calibrate) | 34 | Calibrate Jev questions against your own labels: tune criteria on labelled examples, confirm on a held-out set, get a verdict per question. Unofficia… | [SAFE](https://agentskillshub.top/skill/smkrv/jev-calibrate/) |
| [bl888m/jev-bot](https://github.com/bl888m/jev-bot) | 22 | JEV-powered market decision bot for stocks, crypto and memes. State in, BUY/SELL/HOLD/AVOID out, paper by default | [SAFE](https://agentskillshub.top/skill/bl888m/jev-bot/) |
| [abhixhek/jevcal](https://github.com/abhixhek/jevcal) | 13 | Stop guessing confidence thresholds: calibrate, threshold, and drift-check typed decision models (TypeSafe Jev) against an LLM teacher. | [SAFE](https://agentskillshub.top/skill/abhixhek/jevcal/) |
| [logicore-code/TraceCell](https://github.com/logicore-code/TraceCell) | 10 | 可追责的文档解析 Agent：用 MiniCPM-OCR 1.0 + Jev + MiniCPM-V 4.7 把 OCR 结果变成带坐标、置信度与判定状态的证据账本 | [SAFE](https://agentskillshub.top/skill/logicore-code/TraceCell/) |
| [eminetto/typesafe-poc](https://github.com/eminetto/typesafe-poc) | 7 | Prova de Conceito do Jev, modelo da typesafe.ai | [SAFE](https://agentskillshub.top/skill/eminetto/typesafe-poc/) |
| [zzsong1023/jev-market-reflex](https://github.com/zzsong1023/jev-market-reflex) | 7 | Fast typed AI decisions on live crypto markets using TypeSafe AI Jev. | [SAFE](https://agentskillshub.top/skill/zzsong1023/jev-market-reflex/) |
| [shashikantdev3/decision-models-lab](https://github.com/shashikantdev3/decision-models-lab) | 6 | Learn decision models by building with them. TypeSafe Jev and Microsoft Decision-1 route support tickets in under a second for about $0.02 per 1,000… | [SAFE](https://agentskillshub.top/skill/shashikantdev3/decision-models-lab/) |
| [klauswg/jev-guard](https://github.com/klauswg/jev-guard) | 3 | Real-time risk triage gateway for exchange deposits and withdrawals — Jev (TypeSafe System One) handles triage only; adjudication stays in determinis… | [SAFE](https://agentskillshub.top/skill/klauswg/jev-guard/) |

<a id="type-consumer"></a>
## 💬 Chat & personal apps

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/typesafe-jev/#type-consumer)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [anishfn/shapeshift](https://github.com/anishfn/shapeshift) | 1.1k | An input that becomes what you mean: one text box that morphs into the right UI as you type. Powered by TypeSafe Jev, works offline. | [SAFE](https://agentskillshub.top/skill/anishfn/shapeshift/) |
| [jev-chat/jev-chat-windows](https://github.com/jev-chat/jev-chat-windows) | 924 | JevChat-Windows：聊天窗口旁挂的回复辅助。窗口截图 + 本地离线 OCR 读对方消息 → Jev 判断意图 → 3 条候选一键填入，发送永远手动 | [SAFE](https://agentskillshub.top/skill/jev-chat/jev-chat-windows/) |
| [shengjidaguai-china/goutoujunshi-chat](https://github.com/shengjidaguai-china/goutoujunshi-chat) | 835 | 狗头军师 Chat：Mac 微信读屏、关系分析与回复草稿悬浮窗 | [SAFE](https://agentskillshub.top/skill/shengjidaguai-china/goutoujunshi-chat/) |
| [FerryCorleone/crush-monitor](https://github.com/FerryCorleone/crush-monitor) | 342 | Crush 好感监控器：用 Jev 分析微信聊天的情绪、意图和回复表现。本机部署，使用自己的 API Key。 | [SAFE](https://agentskillshub.top/skill/FerryCorleone/crush-monitor/) |
| [MiaoWuNYA/rikkahub-sillytavern-android](https://github.com/MiaoWuNYA/rikkahub-sillytavern-android) | 320 | 安卓AI聊天端:开箱即聊，无损导入酒馆卡，专属RP模式，高定制主题，创造模式，RAG记忆，缓存强省用量，防空回，主动信息，前端卡支持，QQbot，AI群聊，插件系统，强兼容中转站。手机移动端原生支持，求 Star 收藏⭐Android AI Chatbox: lossless SillyTaver… | [SAFE](https://agentskillshub.top/skill/MiaoWuNYA/rikkahub-sillytavern-android/) |
| [Liyucheng1997/332_lab-jev-chat](https://github.com/Liyucheng1997/332_lab-jev-chat) | 176 | Jev Chat Assistant for Windows - 电脑版微信意图判断与 DeepSeek 建议回复 | [SAFE](https://agentskillshub.top/skill/Liyucheng1997/332_lab-jev-chat/) |
| [henryklunaris/hey-jev](https://github.com/henryklunaris/hey-jev) | 135 |  | [SAFE](https://agentskillshub.top/skill/henryklunaris/hey-jev/) |
| [w3cj/jev-chat](https://github.com/w3cj/jev-chat) | 127 | A tool calling chat bot built with Jev and no LLM. | [SAFE](https://agentskillshub.top/skill/w3cj/jev-chat/) |
| [mrnugget/jev-shell-history](https://github.com/mrnugget/jev-shell-history) | 122 | Fish-style zsh history autosuggestions ranked by Jev (TypeSafe) | [SAFE](https://agentskillshub.top/skill/mrnugget/jev-shell-history/) |
| [Nisaka520/JevIntent](https://github.com/Nisaka520/JevIntent) | 73 | 微信（FkWeChat 插件）：长按消息分析意图 / 情绪 / 回复姿态，只在本机弹提示，对方无感知 | [SAFE](https://agentskillshub.top/skill/Nisaka520/JevIntent/) |
| [Bewinxed/jevgpt](https://github.com/Bewinxed/jevgpt) | 33 | A chatbot built on a model that cannot generate text (TypeSafe AI's Jev, driven autoregressively) | [SAFE](https://agentskillshub.top/skill/Bewinxed/jevgpt/) |
| [tostechbr/partway](https://github.com/tostechbr/partway) | 32 | Voice control for macOS that acts partway through your sentence, built on Jev (TypeSafe) | [SAFE](https://agentskillshub.top/skill/tostechbr/partway/) |
| [chopratejas/invalidate](https://github.com/chopratejas/invalidate) | 27 | The invalidation layer for AI memory. Every fact gets a lease; new evidence ends it. Built on TypeSafe Jev. | [SAFE](https://agentskillshub.top/skill/chopratejas/invalidate/) |
| [Nisaka520/JevBystander](https://github.com/Nisaka520/JevBystander) | 17 | 安卓无障碍版微信判读：只读屏、只弹 3 条 Toast（意图 / 情绪 / 着急 / 建议），不生成回复文案、不发送 · 零第三方依赖，APK 861 KB | [SAFE](https://agentskillshub.top/skill/Nisaka520/JevBystander/) |
| [Emlembow/jev-graph-search](https://github.com/Emlembow/jev-graph-search) | 15 | Jev-assisted retrieval and evidence-preserving inspection for local Markdown, Obsidian vaults, and Logseq Markdown graphs. | [SAFE](https://agentskillshub.top/skill/Emlembow/jev-graph-search/) |
| [kraayenjon/jev-linkedin-saved-classifier](https://github.com/kraayenjon/jev-linkedin-saved-classifier) | 9 | Read your LinkedIn saved posts into a filterable board, classified by Jev. | [SAFE](https://agentskillshub.top/skill/kraayenjon/jev-linkedin-saved-classifier/) |
| [Nuu-maan/undertone](https://github.com/Nuu-maan/undertone) | 8 | A text box that tells you how your message sounds before you send it. Powered by Jev. | [SAFE](https://agentskillshub.top/skill/Nuu-maan/undertone/) |
| [huanxueshengmou/panpan-jd-lens](https://github.com/huanxueshengmou/panpan-jd-lens) | 6 | JEV结构化判断与本地规则的 Android 端助手，在 BOSS 直聘职位页梳理薪资、福利与隐形风险条款，提供原文依据和可复制的HR追问。 | [SAFE](https://agentskillshub.top/skill/huanxueshengmou/panpan-jd-lens/) |

**Security** is the grade of the repo's README and install steps on AgentSkillsHub. *pending* means the catalog has not graded it yet.

Preview images are reduced copies of pictures from each project's own README, included only for projects under a permissive license. Sources and licenses: [assets/previews/NOTICE.md](assets/previews/NOTICE.md). Open an issue to have one removed.

## Related collections

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) and [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) — lists built the same way, for skills that make video and slides.

## Add a repo

Open an issue with the GitHub URL. It goes through the same review as every entry; the rules above decide, stars do not.

---

Machine-readable copy: [`data/skills.json`](data/skills.json). Generated 2027-01-02.
