---
type: notes
title: "LLM model lineup (current)"
status: active
summary: "On-demand reference for model selection (not auto-loaded): which model for which job in Claude Code and in automations, with IDs, limits, prices and retirement dates for Anthropic, OpenAI and Google, each sourced and dated 2026-12-07. How to prompt them lives in model-reference-prompting.md."
created: 2026-06-16
updated: 2026-12-07
created_by: claude-starter-pack
client: ~
path: _CONTEXT/llms/model-lineup.md
tags: [note]
version: "1.0.0"
---

<llm_lineup>

# LLM model lineup (current)

> On-demand reference for picking a model. NOT auto-loaded into every session; read it when you choose a model for a Claude Code subagent, a skill or an automation step. Every fact below was read on the vendor's own pages on **2026-12-07** unless marked otherwise (sources at the end of each section). Lineups change monthly: re-check the linked pages before a production choice, and pin full model IDs in production, because aliases (`opus`, `gemini-flash-latest`, `chat-latest`) move to new models, sometimes with little notice.
>
> Labels: a plain fact is from the cited vendor page. **[UNVERIFIED]** means no primary page confirmed it. **[Judgment]** marks a recommendation that is this document's opinion, built on the cited facts, not a vendor statement.

## Quick picks

### Claude Code: main session, subagents and skills

| Job | Pick (alias) | Why |
|---|---|---|
| Main session, everyday engineering | `opus` = Claude Opus 5.5, default effort `medium` | Claude Code's default model on every plan and provider except Microsoft Foundry, where the default is Sonnet 5.5 [C1]. Anthropic: "If you're unsure which model to use, start with Claude Opus 5.5 for most workloads." [A1] |
| Hardest long-horizon work: root-cause investigations, architecture, multi-hour autonomous runs | `fable` = Claude Fable 5.2 | Anthropic: "Use Claude Fable 5.2 for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.5 at higher effort still fall short." [A1] Never the default; costs 2x Opus 5.5 per token [A2]; on some plans it bills usage credits [C1]; not available under legacy zero data retention [A5]. |
| Implementation, code review and research subagents | `sonnet` = Claude Sonnet 5.5 | "The best combination of speed and intelligence" [A1] at half the Opus 5.5 token price [A2]. |
| Read-only lookups: search, grep-and-summarize, file inventories | `haiku` (Claude Haiku 5.5 on the Anthropic API, Haiku 4.5 on the other providers), or `sonnet` with `effort: low` | Anthropic lists `low` effort for "simpler tasks that need the best speed and lowest costs, such as subagents" [A4]. Haiku 5.5 is the fastest and cheapest current Claude, built "for high-volume, latency-sensitive tasks such as classification, extraction, and routing" [A1]. |
| Plan with a strong model, execute with a cheaper one | `opusplan` | Opus in plan mode, Sonnet for execution [C1]. |

How to set it [C1, C2, C3]:
- Subagent file frontmatter: `model: sonnet | opus | haiku | fable | inherit`, or a full ID such as `claude-sonnet-5-5`. Without a `model:` line the subagent runs on `CLAUDE_CODE_SUBAGENT_MODEL` if set, otherwise on the main session's model, which is expensive when the main session runs Fable. Set `model:` on every cheap subagent. [Judgment for the advice]
- `CLAUDE_CODE_SUBAGENT_MODEL` is only a default: a subagent's own `model:` wins, and it does not change the built-in Explore and Plan subagents unless you also set `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` [C3].
- Skills accept `model:` and `effort:` in frontmatter. `model:` applies only to the turn in which you run the skill as `/name`; when Claude invokes the skill itself, the session keeps its model. `effort:` lasts for the rest of the current turn [C2].
- Session effort: `/effort` (saves a level per model), `--effort`, or `CLAUDE_CODE_EFFORT_LEVEL`. A top-level `effortLevel` in your user settings file does not apply to Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2 or newer models; use `/effort` for them. In Claude Code, Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 default to `medium`, Opus 4.7 to `xhigh`, every other model that supports effort to `high` [C1].
- Alias targets depend on the provider [C1]. `opus` is Opus 5.5 everywhere. `sonnet` is Sonnet 5.5 on the Anthropic API, Claude Models on Google Cloud (Anthropic managed), Google Cloud's Agent Platform and Microsoft Foundry; Sonnet 4.6 on Claude Platform on AWS; Sonnet 4.5 on Amazon Bedrock; Sonnet 5 on Mantle alone. `haiku` is Haiku 5.5 only on the Anthropic API and Haiku 4.5 everywhere else. `fable` is Fable 5.2, except in Claude apps gateway sessions (Fable 5). Pin with `ANTHROPIC_DEFAULT_SONNET_MODEL` / `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_HAIKU_MODEL` / `ANTHROPIC_DEFAULT_FABLE_MODEL`.
- Minimum Claude Code versions: v2.1.321 for Fable 5.2, v2.1.293 for Haiku 5.5, v2.1.284 for Sonnet 5.5, v2.1.280 for Opus 5.5 (`claude update`) [C1].

### Automations and API calls

Prices are USD per 1M input / output tokens, standard tier, as of 2026-12-07. Detail and sources in the provider sections.

| Job | Cheapest sensible start | Step up when evals demand it |
|---|---|---|
| Classify, route, tag, extract (high volume) | GPT-6 Luna $0.10 / $0.50; Claude Haiku 5.5 $0.10 / $0.50 (prompts up to 100K tokens); Gemini 3.1 Flash-Lite $0.25 / $1.50; Gemini 3.5 Flash-Lite $0.30 / $2.50 | Gemini 3.8 Flash (intro price until 2026-12-31) or Gemini 4 Hydrogen $1.50 / $7.50; Claude Sonnet 5.5 |
| Messy documents, multi-step extraction, agents with tools | Gemini 3.8 Flash $0.75 / $3.75 (intro, until 2026-12-31; from 2027-01-01 $1.50 / $7.50, the same as Gemini 4 Hydrogen, so start new work on Hydrogen [Judgment]) | Claude Sonnet 5.5 $2 / $10; GPT-6.2 Sol $2 / $10; Gemini 4 Neon $3 / $15 |
| Hardest reasoning, long agentic coding | Claude Opus 5.5 $4 / $20; Gemini 4 Carbon $4 / $20 | Claude Fable 5.2 $8 / $40; GPT-6.2 Astra $8 / $40 |
| Audio and video input | Gemini 3.5 Flash-Lite (one flat rate covers audio) | Gemini 4 Hydrogen or Gemini 3.8 Flash. Claude reads PDFs (up to 600 pages per request) but takes no audio or video [A6]. |
| Answers grounded in live web search, with citations | A web-search tool on the model you already use: Claude and OpenAI $10 per 1,000 searches; Gemini 3 and newer on the paid tier 5,000 free searches per month, then $14 per 1,000 | Perplexity Agent API (see `model-reference-prompting.md`) |
| Self-hosted, data stays on your hardware | Qwen3.8-27B (Apache 2.0), or the newer Qwen4-35B-A3B (Apache 2.0, released 2026-12-04) | See `model-reference-prompting.md` |

The table is a starting point [Judgment]: cheapest-first ordering, not a quality ranking. Token prices are not directly comparable across vendors, because each family tokenizes differently (Claude 4.7 and later produce about 30 % more tokens for the same text than earlier Claude models [A2]). Compare cost per finished task on your own data.

## Selection principle

Bottom-up: start with the cheapest tier that could plausibly do the job, run it on 20-50 real samples (accuracy plus cost per task), and escalate only when the measured gap justifies it, never preventively. Use the Batch API (50 % off at all three providers) for anything nobody is waiting for. Cascading (cheap call, then a confidence check, then escalate only the low-confidence cases) usually beats a routing classifier unless sub-second latency matters. Effort or reasoning level is the second cost lever after the model itself: lower it first when a model is too slow or too expensive. [Judgment]

## Anthropic (Claude)

As of 2026-12-07. Current lineup [A1]:

| Model | API ID | Context / max output | In / Out per 1M (cache read) | Thinking, default effort | Knowledge cutoff | Retirement not before | Use for |
|---|---|---|---|---|---|---|---|
| Claude Fable 5.2 | `claude-fable-5-2` | 1M / 128K | $8 / $40 ($0.20) | Adaptive, always on; `high` on the API (`medium` in Claude Code) | Jun 2026 | 2027-11-09 | Hardest reasoning and long-horizon agentic work. Requires 30-day data retention, so not available under legacy ZDR unless Anthropic authorizes it [A5, A8]. |
| Claude Opus 5.5 | `claude-opus-5-5` | 1M / 128K | $4 / $20 ($0.20) | Adaptive, always on; `medium` | Jun 2026 | 2027-09-22 | Default for most work: long-running agentic coding and knowledge work. Cheaper per token than every earlier Opus [A2]. |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 1M / 128K | $2 / $10 ($0.10) | Adaptive, on by default; `high` on the API (`medium` in Claude Code) | Jun 2026 | 2027-09-28 | Speed plus intelligence: coding, agents, production workloads. |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 1M / 128K | $0.10 / $0.50 ($0.01) for prompts up to 100K tokens; $0.50 / $2.50 ($0.05) above | Adaptive, on by default; `medium` | Jun 2026 | 2027-10-07 | Fastest and cheapest: classification, extraction, routing, subagents [A7]. |

Notes [A1-A8]:
- **Haiku 5.5 is priced by prompt length:** a request whose prompt (cache reads and writes included) exceeds 100,000 tokens pays the higher rates for the whole request [A2]. Its predecessor Haiku 4.5 (`claude-haiku-4-5-20251001`, 200K / 64K, $1 / $5) is still listed as Active; its "not sooner than" retirement date of 2026-10-15 has passed with no deprecation announced, and Anthropic promises at least 60 days' notice before retiring a publicly released model [A3]. Build new work on Haiku 5.5 [Judgment].
- Every current model takes text and image input and returns text [A1].
- Batch API: 50 % off input and output. Cache writes cost 1.25x input (5-minute) or 2x (1-hour); cache reads cost 0.1x input, except 0.05x on Opus 5.5 and Sonnet 5.5 and 0.025x on Fable 5.2 and Fable 5.1 [A2].
- 1M context is billed at the standard per-token rate on Claude 4.6 and later, with no long-context premium, except Haiku 5.5 (see above) [A2].
- Fast mode (not with Batch): Fable 5.2 $16 / $80; Opus 5.5 $8 / $40; Opus 5 $10 / $50 (research preview). Available on the Claude API; for Fable 5.2 and Opus 5.5 also on some Google Cloud and Microsoft Foundry deployments [A2].
- US-only inference (`inference_geo: "us"`) multiplies every token price by 1.1 on Claude 4.6 and later [A2].
- Server tools: web search $10 per 1,000 searches plus the result tokens; web fetch has no fee beyond tokens [A2].
- Claude Mythos 5.2, 5.1 and 5 share the specs and price of the matching Fable model but are available only to organizations verified through Anthropic's verification programs, such as the Cyber Verification Program [A1, A2].

Older models still available (legacy) [A1, A2, A3]: Fable 5.1 and Fable 5 ($10 / $50), Opus 5, 4.8, 4.7 and 4.6 ($5 / $25 each), Sonnet 5 ($2 / $10), Sonnet 4.6 ($3 / $15), Haiku 4.5 ($1 / $5). **Deprecated:** Opus 4.5 (`claude-opus-4-5-20251101`) retires **2027-01-22**, replacement `claude-opus-5-5`. **Retired** (requests fail on the Claude API): Sonnet 4.5 (2026-11-30; still served as deprecated on Amazon Bedrock `bedrock-runtime`), Opus 4.1 (2026-08-05), Opus 4 and Sonnet 4 (2026-06-15), Haiku 3 (2026-04-20), Haiku 3.5 and Sonnet 3.7 (2026-02-19). Bedrock and Google Cloud (Google managed) set their own retirement dates.

Sources, read 2026-12-07:
- [A1] Models overview: https://platform.claude.com/docs/en/models/overview
- [A2] Pricing: https://platform.claude.com/docs/en/about-claude/pricing
- [A3] Model deprecations: https://platform.claude.com/docs/en/about-claude/model-deprecations
- [A4] Effort: https://platform.claude.com/docs/en/build-with-claude/effort
- [A5] API and data retention: https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- [A6] PDF support: https://platform.claude.com/docs/en/build-with-claude/pdf-support
- [A7] Claude Haiku 5.5 overview: https://platform.claude.com/docs/en/models/haiku-5-5/overview
- [A8] What's new in Claude Fable 5.2: https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2
- [C1] Claude Code model configuration: https://code.claude.com/docs/en/model-config
- [C2] Claude Code skills: https://code.claude.com/docs/en/skills
- [C3] Claude Code subagents: https://code.claude.com/docs/en/sub-agents

## OpenAI (GPT)

As of 2026-12-07. OpenAI's own starting advice: "If you're not sure where to start, use GPT-6.2 Astra, our flagship model for complex reasoning and coding." [O3] The rest of that paragraph names GPT-6.2 Sol for a balance of intelligence and cost and GPT-6 Luna for cost-sensitive, high-volume work (paraphrased; its exact wording is [UNVERIFIED]).

| Model | API ID | Context / max output | In / Out per 1M (cached input) | Reasoning effort (default) | Knowledge cutoff | Status | Use for |
|---|---|---|---|---|---|---|---|
| GPT-6.2 Astra | `gpt-6.2-astra` | 1.05M (922K max input) / 128K | $8 / $40 ($0.40, i.e. 5 % of input) | `none` is rejected; other levels and the default are not stated [UNVERIFIED]; OpenAI's guide: "Start with `medium` for a new integration." | 2026-05-18 | Current, released 2026-11-17 | "Our most capable model for your hardest projects, from start to finish." Tool calling needs the Responses API; no Flex. |
| GPT-6.2 Sol | `gpt-6.2-sol` | 1.05M (922K) / 128K | $2 / $10 ($0.10) | As 6.2 Astra: `none` rejected, default not stated [UNVERIFIED] | 2026-06-01 | Current, released 2026-11-17 | "Our go-to model for everyday work, from coding to powering agents at scale." Tool calling needs the Responses API; no Flex. |
| GPT-6.1 Terra | `gpt-6.1-terra` | 1.05M (922K) / 128K | $1 / $5 ($0.05) | none, low, medium (default), high, xhigh, max | 2026-06-01 | Current, released 2026-10-26 | "A fast, efficient model for visual reasoning, precise computer use, and clear, natural writing." Tool calling needs the Responses API. |
| GPT-6 Luna | `gpt-6-luna` | 1.05M (922K) / 128K | $0.10 / $0.50 ($0.01) | none, low, medium (default), high, xhigh, max | 2026-05-18 | Current, released 2026-09-22 | "Our most efficient model for focused, high-volume tasks." |
| GPT-6 Astra | `gpt-6-astra` | 1.05M (922K max input) / 128K | $10 / $50 ($1.00) | low, medium, high, xhigh, max; `none` returns 400; default not stated [UNVERIFIED] | 2026-04-30 | Available, previous generation, released 2026-09-03 | "A reasoning model for complex coding and professional work." Tool calling needs the Responses API. |
| GPT-6.1 Sol | `gpt-6.1-sol` | 1.05M (922K) / 128K | $2 / $10 ($0.10, i.e. 5 % of input) | low, medium (default), high, xhigh, max; no `none` or `minimal` | 2026-04-30 | Available, previous generation, released 2026-09-29 | "Near-Astra performance for complex work at a lower cost." Tool calling needs the Responses API. |
| GPT-5.6 Sol / Terra / Luna | `gpt-5.6-sol` (alias `gpt-5.6`), `gpt-5.6-terra`, `gpt-5.6-luna` | 1.05M (922K) / 128K | Sol $5 / $30 ($0.50); Terra $2 / $12 ($0.20); Luna $0.20 / $1.20 ($0.02). The promotional Sol price of $4 / $20 is no longer shown; OpenAI announced no end date, so when it ended is an inference, not a vendor fact | none, low, medium (default), high, xhigh, max | 2026-02-16 | Previous generation, available | Existing pipelines. |
| GPT-5.5 | `gpt-5.5` | 1.05M / 128K | $5 / $30 ($0.50) | none, low, medium (default), high, xhigh | 2025-12-01 | Available on the API, no shutdown listed (it left ChatGPT sign-ins in Codex on 2026-10-14; API-key use unaffected) | Existing pipelines only. |
| GPT-5.4 mini | `gpt-5.4-mini` | 400K (272K max input) / 128K | $0.75 / $4.50 ($0.075) | none (default), low, medium, high, xhigh | 2025-08-31 | Available; EU data residency together with the fast or priority tier ends 2027-01-11 | Older cheap tier; GPT-6 Luna is cheaper. |
| GPT-4.1 / GPT-4.1 mini | `gpt-4.1`, `gpt-4.1-mini` | ~1.05M / 32K | $2 / $8 ($0.50); $0.40 / $1.60 ($0.10) | None (non-reasoning) | 2024-06-01 | **Deprecated**, shuts down **2027-01-14** (replacement `gpt-6-luna`) | Do not start new work on it. |

Notes [O1-O5]:
- GPT-6 Sol (`gpt-6-sol`, $2 / $10, cached $0.20) is still available; its page points to GPT-6.1 Sol as "the newer Sol model", at the same list price with half the cached-input price. It is not a drop-in swap: 6.1 Sol drops effort `none` and Chat Completions tool calling. The deprecation notices now name `gpt-6.2-sol`, no longer `gpt-6-sol`, as replacement.
- Pro tiers (`gpt-5.5-pro`, `gpt-5.4-pro`, $30 / $180, Responses API only) still exist; on GPT-5.6 and GPT-6, `reasoning.mode: "pro"` gives the same idea at the model's standard token rates [O4].
- Batch: 50 % of standard. Flex: 50 % of standard on existing models only; it is in a beta wind-down with no retirement date published, and new models (GPT-6.2) do not support it [O1, O5]. On the models with a long-context price tier (the full-size models from GPT-5.4 on, not GPT-4.1 or the 400K-context minis), prompts over 272K input tokens bill the **whole request** at 2x input and cache rates and 1.5x output. Cached input is 10 % of input on most current models and 5 % on GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol and GPT-6.1 Terra. GPT-5.6 and all GPT-6 models add a cache-write charge: 1.25x input for the default 30-minute lifetime, 2.5x for the 12-hour option (`prompt_cache_options.ttl: "12h"`, Responses API only); earlier models have none [O1, O5].
- Background requests in the Responses API (public beta on GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna) cost 30 % below standard with a 2-hour completion window or 40 % below with an 8-hour window [O1, O5].
- Fast mode (`service_tier: "fast"`, formerly Priority): 2x standard on GPT-6 and GPT-5.6; other models use other multipliers (GPT-5.5 is 2.5x). Ultrafast (`service_tier: "ultrafast"`) supports GPT-6.2 Astra, GPT-6.2 Sol, GPT-6 Astra and GPT-6.1 Sol at a 6x list price (GPT-6 Astra $60 / $300); on the two GPT-6.2 models a promotion charges 3x through 2027-02-28, and their Ultrafast is US data residency only [O1, O6].
- Regional data-residency processing adds 10 % on models released on or after 2026-03-05 [O1].

Deprecations a model picker can trip on [O2]:
- Shut down **2026-10-23**: `gpt-4.1-nano` (replacement `gpt-5.6-luna`), `o4-mini` (`gpt-5.6-terra`), `o3-mini`, `o1`, `gpt-4`, `gpt-4-turbo`, `gpt-4o-2024-05-13` (`gpt-5.6-sol`), `gpt-3.5-turbo` (`gpt-5.6-terra`).
- Shuts down **2026-12-11**: the `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3` and `o3-pro` snapshots (replacements `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna`, or `gpt-6.2-sol` in pro mode).
- Ends **2027-01-11** (announced 2026-11-18): EU data residency combined with `service_tier` `fast` or `priority` for GPT-5.2, GPT-5.4 and GPT-5.4 mini.
- Shuts down **2027-01-14** (announced 2026-10-14): `gpt-4o` (`gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`), `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14`, `gpt-4.1-mini-2025-04-14` (replacement `gpt-6-luna`).
- Shuts down **2027-04-01** (announced 2026-10-01): `gpt-5.4-nano` (`gpt-6-luna`), `gpt-5.3-codex` and `gpt-5.1` (`gpt-6.2-sol`).
- No shutdown is listed for GPT-5.5, GPT-5.6, `gpt-6-sol`, `gpt-6-astra` or `gpt-6.1-sol`.
- Already shut down on 2026-07-23: the `gpt-5.1-codex` / `gpt-5.2-codex` family, `o3-deep-research`, `o4-mini-deep-research`, `computer-use-preview`. `gpt-5.3-codex-spark` was retired from the Codex apps on 2026-09-14 [O3].

Sources, read 2026-12-07:
- [O1] Pricing: https://developers.openai.com/api/docs/pricing
- [O2] Deprecations: https://developers.openai.com/api/docs/deprecations
- [O3] Models catalog and model pages: https://developers.openai.com/api/docs/models (per model: https://developers.openai.com/api/docs/models/gpt-6.2-astra and siblings; full list with Deprecated / Shut down labels: https://developers.openai.com/api/docs/models/all); Codex models: https://learn.chatgpt.com/docs/models
- [O4] Reasoning guide: https://developers.openai.com/api/docs/guides/reasoning
- [O5] Prompt caching: https://developers.openai.com/api/docs/guides/prompt-caching ; changelog: https://developers.openai.com/api/docs/changelog
- [O6] Ultrafast mode: https://developers.openai.com/api/docs/guides/ultrafast-mode

## Google (Gemini)

As of 2026-12-07. Every model below takes text, image, video, audio and PDF input (Gemini 4 also Office and OpenDocument files) and returns text. Gemini 3.x: 1,048,576 input and 65,536 output tokens. Gemini 4: one 1,048,576-token window shared by input, thinking and output; 65,536 output tokens per synchronous request, more only with background long decode [G1, G11].

| Model | API ID | Status | In / Out per 1M | Thinking levels (default) | Use for |
|---|---|---|---|---|---|
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | GA 2026-11-12; free tier available | $1.50 / $7.50 | low, medium, high (default), xhigh; `minimal` not supported | Google: "fast and cost-efficient for everyday coding and agentic workflows"; Google's upgrade target for 3.8 Flash, 3.6 Flash and 3 Flash Preview [G9]. |
| Gemini 4 Neon | `gemini-4-neon` | GA 2026-11-18; paid only | $3 / $15 | low, medium, high (default), xhigh; `minimal` not supported | Complex interactive software engineering, dense knowledge work; Google's upgrade target for 3.1 Pro Preview [G9]. |
| Gemini 4 Carbon | `gemini-4-carbon` | GA 2026-11-10; paid only | $4 / $20 (introductory $2 / $10 ended 2026-11-30) | low, medium (default), high | Long-horizon asynchronous work, deep verification; Google's strongest reasoning model, for the hardest problems [G9]. |
| Gemini 4 Argon | `gemini-4-argon` | GA 2026-10-13; **deprecated**: not selectable in AI Studio from 2026-12-15, API requests then route to `gemini-4-carbon` | $4 / $20 | low, medium (default), high | Do not start new work; use Carbon. |
| Gemini 3.8 Flash | `gemini-3.8-flash` | GA 2026-09-02; Google now calls it its "previous-generation" Flash model, upgrade target Gemini 4 Hydrogen | $0.75 / $3.75 until 2026-12-31, then $1.50 / $7.50 | low, medium (default), high; `minimal` returns an error | Agents, coding, enterprise workflows while the intro price lasts. Uses more tokens on long tasks by design; lower the thinking level for everyday work [G3]. |
| Gemini 3.7 Flash | `gemini-3.7-flash` | **Deprecated 2026-10-08**; requests are routed to `gemini-3.8-flash` | Billed as 3.8 Flash | low, medium, high; `minimal` returns an error | Do not build on it. |
| Gemini 3.6 Flash | `gemini-3.6-flash` | GA 2026-07-21; previous generation, "remains available for production use" | Same schedule as 3.8 Flash | minimal, low, medium (default), high | Existing pipelines; fallback if 3.8 Flash's token use is too high. |
| Gemini 3.5 Flash | `gemini-3.5-flash` | **Deprecated 2026-10-08**; requests are routed to `gemini-3.6-flash` | $1.50 / $9.00 (as listed on 2026-10-05; no longer on the pricing page) | minimal, low, medium (default), high (as documented on 2026-10-05) | Do not use. |
| Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | GA 2026-07-21 | $0.30 / $2.50, one flat input rate including audio | minimal (default), low, medium, high | Cheapest audio input; high-volume multimodal. (3.1 Flash-Lite is cheaper for text, image and video.) |
| Gemini 3.1 Flash-Lite | `gemini-3.1-flash-lite` | GA 2026-05-07; earliest shutdown **2027-05-07** (replacement 3.5 Flash-Lite) | $0.25 / $1.50 (audio input $0.50) | minimal (default), low, medium, high | Cheapest text tier, until its shutdown. |
| Gemini 3.1 Pro | `gemini-3.1-pro-preview` | **Preview** (since 2026-02-19), no GA date; paid only | $2 / $12 up to 200K input; $4 / $18 above | low, medium, high (default) | Preview: IDs and prices can change. Google's upgrade table points it to Gemini 4 Neon, or Carbon for the hardest problems [G9]. |
| Gemini 3 Flash | `gemini-3-flash-preview` | Preview; Google names 3.6 Flash as its replacement | $0.50 / $3.00 (audio input $1.00) | minimal, low, medium, high (default) | Avoid for new work. |

Notes [G1-G11]:
- Thinking levels and defaults per model, including 3.1 Flash-Lite (`minimal`), are on the thinking page; `minimal` is "Not supported on Gemini 4 models or gemini-3.8-flash" [G3].
- Knowledge cutoff: March 2026 for the four Gemini 4 models, 3.8, 3.7 and 3.6 Flash and 3.5 Flash-Lite (model cards, which add that some domains may be less up to date) [G10].
- No Gemini model branded "Pro" is newer than 3.1 Pro (still Preview); the earlier "3.5 Pro coming soon" text is gone from Google's pages [G1, G6].
- **Gemini 4** request rules differ from 3.x: no explicit caching, `minimal` thinking rejected, custom `temperature` / `top_p` / `top_k` ignored (see `model-reference-prompting.md`) [G11]. Argon was announced on 2026-09-30 for trusted cyber defenders [G6] and reached the API on 2026-10-13 before its deprecation.
- Older generations: 2.0 Flash and Flash-Lite shut down on 2026-06-01. `gemini-2.5-pro` and `gemini-2.5-flash` shut down on 2026-12-01; their requests now route to `gemini-3.8-flash` and `gemini-3.5-flash-lite`, billed at the target model's rates. `gemini-2.5-flash-lite` is still served, limited to users who have used 2.5 models before [G2]. New projects should start on Gemini 4 or 3.5 Flash-Lite [Judgment].
- `gemini-flash-latest`: the changelog documents one alias change in 2026, on 2026-01-21 to `gemini-3-flash-preview`; the earlier statement here that it pointed at `gemini-3.5-flash` (2026-05-19) has no primary source. Its current target is [UNVERIFIED]. Pin explicit IDs [G4].
- Batch: 50 % of standard. Flex: 50 % off, latency of minutes, best-effort, preview. Priority: 75-100 % above standard, preview [G5].
- Context caching: reads cost 10 % of input on Gemini 3.x and 5 % on Gemini 4. Explicit caching, where storage is billed ($1.00 per 1M tokens per hour on 3.5 Flash-Lite, 3.1 Flash-Lite and 3 Flash Preview; $0.50 on 3.8 and 3.6 Flash until 2026-12-31, then $1.00; $4.50 on 3.1 Pro), exists only on Gemini 3 and 2.5 through the generateContent API; "The Interactions API and all Gemini 4 models support implicit caching only" (no storage fee). Minimum cacheable prompt: 4,096 tokens on Gemini 4, 3.8 Flash, 3.6 Flash and 3.1 Pro [G5]. On a long-lived explicit cache that is read rarely, storage rather than reads dominates the bill [Judgment].
- Grounding with Google Search on Gemini 3 and newer (paid tier only): 5,000 free search queries per month shared across those models, then $14 per 1,000 queries, default limit 1,500 per day per project; billed per query the model runs, not per prompt [G5].
- Thinking tokens bill as output [G5].

Sources, read 2026-12-07 (the old `ai.google.dev/gemini-api/docs/...` URLs now redirect to `aistudio.google.com/docs/...`):
- [G1] Models: https://aistudio.google.com/docs/models (per model: https://aistudio.google.com/docs/models/gemini-4-hydrogen and siblings)
- [G2] Deprecations: https://aistudio.google.com/docs/deprecations
- [G3] What's new in Gemini 3.8 Flash: https://aistudio.google.com/docs/whats-new-gemini-3.8 ; thinking: https://aistudio.google.com/docs/thinking
- [G4] Changelog: https://aistudio.google.com/docs/changelog
- [G5] Pricing: https://aistudio.google.com/docs/pricing ; caching: https://aistudio.google.com/docs/caching ; Google Search grounding: https://aistudio.google.com/docs/google-search ; Flex: https://aistudio.google.com/docs/flex-inference ; Priority: https://aistudio.google.com/docs/priority-inference
- [G6] Gemini 4 Argon announcement: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/ ; Gemini Pro page: https://deepmind.google/models/gemini/pro/
- [G7] What's new in Gemini 3.5 (baseline guide for 3.x): https://aistudio.google.com/docs/whats-new-gemini-3.5
- [G8] Gemini 3 developer guide (marked deprecated by Google, the only page stating the 3.1 models' cutoff; not re-read on 2026-12-07): https://ai.google.dev/gemini-api/docs/gemini-3
- [G9] Choosing a model (upgrade table): https://aistudio.google.com/docs/choosing-a-model
- [G10] Model cards: https://deepmind.google/models/model-cards/
- [G11] What's new in Gemini 4 (latest-model page): https://aistudio.google.com/docs/latest-model ; Gemini 4 Neon guide: https://aistudio.google.com/docs/whats-new-gemini-4-neon

## Other providers

Perplexity (search-grounded answers) and Qwen (open weights you host yourself) are covered, with status and sources, in `model-reference-prompting.md`. In short: Perplexity moved Sonar Chat Completions onto its Agent API in July 2026 and ended Sonar support on 2026-09-27, so new work goes to the Agent API; the newest open-weight Qwen release is Qwen4-35B-A3B (Apache 2.0, 2026-12-04); Qwen3.8 is the August 2026 generation.

## Not verified on a primary page (as of 2026-12-07)

- Default `reasoning.effort` of `gpt-6-astra`, `gpt-6.2-astra` and `gpt-6.2-sol`, and the full effort list of the GPT-6.2 models (no OpenAI page states them; the GPT-6.2 guide says only to start at `medium` and that `none` is rejected).
- Exact wording of the second sentence of OpenAI's "where to start" paragraph.
- When the promotional `gpt-5.6-sol` price ended (no announcement; only the current $5 / $30 price is on the page).
- Current target of the `gemini-flash-latest` alias (last documented change: 2026-01-21, to `gemini-3-flash-preview`).
- Knowledge cutoffs of 3.5 Flash, 3.1 Flash-Lite and 3.1 Pro: their model cards state none. (3.5 Flash: January 2025 [G7]; the 3.1 models: January 2025, stated only on Google's deprecated Gemini 3 guide [G8].)
- The quality ordering implied by the quick-pick tables: those are [Judgment] from vendor positioning and prices, not from a benchmark run for this document.

---
Last verified: 2026-12-07 (Anthropic, OpenAI, Google).
</llm_lineup>
