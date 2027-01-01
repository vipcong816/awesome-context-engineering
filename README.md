# Awesome Context Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-context-engineering?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-context-engineering?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>43 entries · one-line summary each · papers and field notes · Updated 2026-12-16</sub></p>

<p align="center"><b>English</b> | <a href="README_CN.md"><b>中文</b></a></p>

A reading path for **context engineering**: deciding which tokens occupy the window on the *next* model call. Prompt engineering was how you word a single instruction. Context engineering is what happens after the agent loops — instructions, tool schemas, history, retrieved passages, and notes all compete for the same attention budget.

> The smallest set of high-signal tokens that still makes the desired behavior likely. — Anthropic, September 2025

Andrej Karpathy's June 2025 formulation is the one that stuck: filling the window with *just the right information for the next step*. Too little, and the model cannot act. Too much, or the wrong shape, and cost goes up while accuracy goes down.

This list is organized by the **six operations** that choice breaks into. It is not a dump of the 1,400+ papers in the Mei et al. survey. For that map, use the survey's companion list (see Related Lists). Every entry here is kept because it changes a design decision.

<div align="center">
  <img src="assets/taxonomy.png" width="880" alt="Six operations: assemble, compress, offload, remember, retrieve, describe tools"><br>
</div>
<br>

## Contents

- [News](#news)
- [The six operations](#the-six-operations)
- [How to read this](#how-to-read-this)
- [Field notes](#field-notes)
- [Surveys](#surveys)
- [Context assembly](#context-assembly)
- [Compression](#compression)
- [Offloading](#offloading)
- [Memory](#memory)
- [Retrieval injection](#retrieval-injection)
- [Tool descriptions](#tool-descriptions)
- [Operator checklist](#operator-checklist)
- [Code](#code)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## News

**2026-12-16** — 🎉 Initial release. Forty-three sources, each with a one-line design consequence, grouped by assemble / compress / offload / remember / retrieve / describe-tools.

## The six operations

| Operation | The question | If you skip it | Reach for it when |
| --- | --- | --- | --- |
| **Assemble** | Which tokens, in what order, this step? | Evidence sits in the middle and is ignored; a one-token prefix edit busts the cache | Every call |
| **Compress** | What can be dropped and not fetched back? | Paths, ids, and later questions disappear | Only the gist is needed |
| **Offload** | What should leave, but stay reachable? | The window overflows, or a "summary" destroys the only copy | The exact string might matter later |
| **Remember** | What should outlive this session? | The agent relearns the user every chat | Facts, preferences, lessons |
| **Retrieve** | What outside evidence belongs *in this step*? | Hallucinated facts, or a window stuffed with irrelevant chunks | The knowledge is not in the weights |
| **Describe tools** | What actions can the model even see? | The wrong tool wins; schemas thrash the cache | Any agent that calls tools |

LangChain's 2025 frame — **write, select, compress, isolate** — is the same practice cut differently. Write splits here into offload and memory. Select splits into retrieval and memory reads. Isolate is offloading via a sub-agent that returns a short result. Tool schemas are called out on their own because they occupy the window on every step, before the model has done any work.

Two words that get collapsed and should not:

- **Compression / compaction** reduces tokens that remain *in* the window. It is lossy.
- **Offloading** moves state *out* and leaves a handle (a path, an id, a query, a 1–2k token sub-agent return). It is recoverable.
- **KV-cache offloading** is a third thing: attention state moves off the GPU. The model can still "see" those tokens if they are reloaded. It does not, by itself, decide what the prompt contains.

## How to read this

1. [Karpathy](https://x.com/karpathy/status/1937902205765607626) and the [Anthropic essay](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — the definition and the attention-budget argument.
2. [Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) — what production traffic does to those ideas (cache, append-only context, filesystem, tool masking).
3. The [compression survey](https://aclanthology.org/2026.emnlp-main.2396/) and the [later-questions paper](https://arxiv.org/abs/2610.27301) — why a summary that serves the current step can fail the next one.
4. [ACE](https://arxiv.org/abs/2510.04618) — why rewriting the whole context every step collapses it.
5. [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) — where memory stops being "context management" and becomes a persistent agent.

**Left out on purpose.** Long-context *model* papers (positional encodings, attention variants) and generic prompt-trick lists. Those change the model or the wording. This list is about the payload.

## Field notes

*The essays that named the practice. Papers are in the sections below.*

- [**+1 for context engineering over prompt engineering**](https://x.com/karpathy/status/1937902205765607626) - Andrej Karpathy (2025-06). The definition that stuck: fill the window with just the right information for the next step — task text, examples, RAG, tools, state, history, compaction. Too little and the model is blind; too much and cost rises while performance falls.
- [**Context engineering**](https://simonwillison.net/2025/Jun/27/context-engineering/) - Simon Willison (2025-06). Why the phrase replaced "prompt engineering": industrial systems are no longer a single hand-written instruction, and the inferred meaning (curate the whole window, every turn) is the one that stuck.
- [**Don't Build Multi-Agents**](https://cognition.com/blog/dont-build-multi-agents) - Cognition, Walden Yan (2025-06). Context engineering is "the #1 job" of agent engineers. Two principles: share the full trace, not a rewritten subtask; actions carry implicit decisions, so two agents that cannot see each other will contradict each other. A summary-returning sub-agent (Anthropic, below) is a different pattern from a peer that must stay consistent.
- [**Context Engineering for Agents**](https://www.langchain.com/blog/context-engineering-for-agents) - LangChain (2025-07). The four-verb frame this list refines: write context out, select it back in, compress it, isolate it across agents or sandboxes. Uses Karpathy's analogy — the model is the CPU, the window is RAM.

## Surveys

- [**A Survey of Context Engineering for Large Language Models**](https://arxiv.org/abs/2507.13334) - arXiv (2025-07). The academic map: 1,400+ papers split into components (retrieve & generate, process, manage) and systems (RAG, memory, tools, multi-agent). Notes a real gap: models, once the context is well built, still write worse long-form output than they can read. Companion list: [Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering).
- [**Context Engineering 2.0: The Context of Context Engineering**](https://arxiv.org/abs/2510.26493) - arXiv (2025-10). Argues the practice is older than the 2025 slogan — HCI since the 1990s, then human–agent interaction — and defines it as designing how context is collected, stored, managed, and used so a machine can grasp the situation.
- [**Context Compression for LLM Agents: A Survey of Methods, Failure Modes, and Evaluation**](https://aclanthology.org/2026.emnlp-main.2396/) - EMNLP (2026-10). Agent trajectories are not documents: observations, reasoning, and tool calls are interleaved, so compression has to keep order, actionable state, and structure. Taxonomy along target, mechanism, and control policy. Failures: F1 deciding to compress the wrong thing, F2 losing information while compressing, F3 being unable to get it back afterwards.
- [**Memory in the Age of AI Agents: A Survey — Forms, Functions and Dynamics**](https://arxiv.org/abs/2512.13564) - arXiv (2025-12). Separates agent memory from context engineering instead of nesting one inside the other. Context engineering schedules a scarce window. Memory is the continuity of a persistent agent. They share working-memory tricks (compression, selection, rolling summaries) and diverge once the agent lives across sessions.
- [**Rethinking Memory in LLM-based Agents: Representations, Operations, and Emerging Topics**](https://arxiv.org/abs/2505.00675) - arXiv (2025-05). Splits memory into parametric (in the weights) and contextual (external, structured or not), then six operations: consolidation, updating, indexing, forgetting, retrieval, condensation. ([GitHub](https://github.com/Elvin-Yiming-Du/Survey_Memory_in_AI))

## Context assembly

*What enters this call, and in what order. A stable prefix is part of assembly: one changed token invalidates the cache from there on.*

- [**Effective context engineering for AI agents**](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) - Anthropic (2025-09). Context rots as it grows — attention is quadratic, and models are better at short sequences — so the goal is the smallest high-signal set. System prompts at the "right altitude" (not a brittle script, not a vague slogan), a minimal non-overlapping tool set, a few canonical examples rather than every edge case. For long tasks: compaction, notes outside the window, and sub-agents that explore widely but return 1,000–2,000 tokens.
- [**Context Engineering for AI Agents: Lessons from Building Manus**](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) - Yichao Ji, Manus (2025-07). In production the input:output ratio is about 100:1, so KV-cache hit rate dominates cost. Keep the prefix stable (no per-second timestamp), append-only and deterministically serialized. Do not add or remove tools mid-loop: definitions sit at the front, so a change busts the cache, and old actions then refer to tools that no longer exist — mask tools instead. Treat the filesystem as the real context store.
- [**Lost in the Middle: How Language Models Use Long Contexts**](https://arxiv.org/abs/2307.03172) - TACL (2024; arXiv 2023-07). Models use the beginning and the end of a long context and under-use the middle, even when the needed passage was retrieved. Assembly and retrieval injection are ordering problems, not only selection problems.
- [**Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models**](https://arxiv.org/abs/2510.04618) - ICLR (2026; arXiv 2025-10). Contexts as growing playbooks (Generator / Reflector / Curator) with itemized delta updates, not a full rewrite each step. Full rewrites show *brevity bias* and *context collapse*: on AppWorld one rewrite went from 18,282 tokens at 66.7 accuracy to 122 tokens at 57.1, below the 63.7 no-adaptation baseline. Reported gains: +10.6% on agents, +8.6% on finance. ([GitHub](https://github.com/ace-agent/ace))

## Compression

*Tokens that stay in the window, but fewer of them. Prompt compression (drop tokens from a document) is not the same job as trajectory compaction (summarize an agent run and continue).*

- [**Evaluating Context Compaction on the Questions That Come Later**](https://arxiv.org/abs/2610.27301) - arXiv (2026-10). A summary scored on the question you compacted *for* does not tell you whether later questions survive. On MultiRC, keeping sentences a judge marks as necessary for the current question gains 11.4 points at 25% of the tokens — and does no better than random deletion on the later questions. LLMLingua-2, which ignores the question, beats random sentence deletion by 12.5 points on those later questions. On τ-bench, where the next tool call needs an exact identifier, sentence selection beats random and LLMLingua-2 shows no detected gain.
- [**Slipstream: Trajectory-Grounded Compaction Validation for Long-Horizon Agents**](https://arxiv.org/abs/2605.08580) - arXiv (2026-05). Compaction usually runs on the critical path and cannot know what the agent will need next. Slipstream compacts in parallel with continued steps on the *original* context, then checks that the summary still supports that forward intent. Up to +8.8 percentage points of accuracy and up to 39.7% lower end-to-end latency on SWE-bench Verified and BrowseComp. ([GitHub](https://github.com/chenzhuofu/slipstream))
- [**ACON: Optimizing Context Compression for Long-horizon LLM Agents**](https://arxiv.org/abs/2510.00615) - arXiv (2025-10). Optimizes a natural-language compression guideline on trajectory pairs where the full context succeeds and the compressed one fails, then distills that compressor into a smaller model. Peak tokens down 26–54% on AppWorld, OfficeBench, and multi-objective QA, with over 95% of accuracy kept after distillation; smaller models gain up to 46% as long-horizon agents. ([GitHub](https://github.com/microsoft/acon))
- [**LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression**](https://arxiv.org/abs/2403.12968) - arXiv (2024-03). Treats compression as token classification with a small bidirectional encoder, so the result stays faithful to the original and does not depend on the question. 3–6× faster than earlier LLMLingua compressors, and 1.6–2.9× faster end-to-end at 2–5× compression, across MeetingBank, LongBench, ZeroScrolls, GSM8K, and BBH.
- [**LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression**](https://arxiv.org/abs/2310.06839) - arXiv (2023-10). Question-aware compression that also fights the lost-in-the-middle position bias. Up to +21.4% on NaturalQuestions with about 4× fewer tokens (GPT-3.5-Turbo), and a 94% cost cut on LooGLE. The paper's own limit: because compression depends on the question, you cannot cache one compressed context and reuse it.
- [**LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models**](https://arxiv.org/abs/2310.05736) - EMNLP (2023). Coarse-to-fine token pruning with a budget controller that spends more tokens on the instruction and the question than on demonstrations. Up to 20× compression with little loss on GSM8K, BBH, ShareGPT, and Arxiv-March23. Built for natural-language prompts; high-predictability strings in agent traces (paths, line numbers, ids) are exactly what entropy pruning likes to delete. ([Project](https://aka.ms/LLMLingua))

## Offloading

*The bytes leave the window. A handle stays, so a later step can page them back. Semantic offloading (files, memory, sub-agents) changes what the model sees. KV offloading changes where attention state lives.*

Production write-ups carry this section more than papers do. Manus uses the filesystem as the store the agent reads and writes. Anthropic's long-horizon trio is compaction (lossy, see above), structured notes (a handle), and sub-agents whose search trace stays isolated while the parent receives 1,000–2,000 tokens. Cognition's warning still applies: do not isolate a peer that must share your decisions.

- [**MemGPT: Towards LLMs as Operating Systems**](https://arxiv.org/abs/2310.08560) - arXiv (2023-10). Virtual context: a main context (instructions, a writable working block, a FIFO queue plus a recursive summary of evicted messages) and an external recall store. The model pages with function calls, including a warning before eviction. The pattern behind later "filesystem as memory" agents. The research code continued as [Letta](https://github.com/letta-ai/letta).
- [**KV Cache Offloading for Context-Intensive Tasks**](https://arxiv.org/abs/2604.08426) - arXiv (2026-04). Moving the KV cache to host memory is not free when the task must look many things up in the prompt. On a new Text2JSON benchmark (and other lookup-heavy tasks), default sparse budgets and chunk "landmarks" miss the tokens that matter; aggressive low-rank key compression hurts retrieval more than quantization does. Offload policies tuned on easy long-context tasks do not transfer to context-intensive ones.

## Memory

*A store that outlives the call. Context engineering decides which slice of it enters the window. The surveys above draw that line; these systems are the ones the surveys argue about.*

- [**Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction**](https://arxiv.org/abs/2611.10439) - arXiv (2026-11). Decide who a lesson is for before you store it: one user-agent pair, one user, one agent, or everyone, based on who benefits and what it may disclose. With five users and seven agents, pass rates rise by up to 16 points over no memory and 5 over a single global memory.
- [**Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory**](https://arxiv.org/abs/2504.19413) - arXiv (2025-04). Extracts, consolidates, and retrieves salient facts instead of replaying the chat; a graph variant (`Mem0g`) adds relations. On LOCOMO, plain Mem0 leads single-hop questions (LLM-judge 67.13) and `Mem0g` leads temporal ones (58.13), ahead of full-context, chunk RAG, MemGPT, and A-MEM, while returning compact facts rather than raw chunks. ([GitHub](https://github.com/mem0ai/mem0))
- [**A-MEM: Agentic Memory for LLM Agents**](https://arxiv.org/abs/2502.12110) - arXiv (2025-02). Zettelkasten-style notes: a new memory is written with context, keywords, and tags, linked to older notes, and allowed to *update* those older notes. Memory is a network that evolves, not an append-only log. Tested across six foundation models.
- [**Zep: A Temporal Knowledge Graph Architecture for Agent Memory**](https://arxiv.org/abs/2501.13956) - arXiv (2025-01). Graphiti stores episodes (raw, lossless), entities, and community summaries, with edges that can become invalid over time. Beats MemGPT on the Deep Memory Retrieval benchmark the MemGPT authors used (94.8% vs 93.4%), and on LongMemEval reports up to +18.5% accuracy with 90% lower latency.
- [**Generative Agents: Interactive Simulacra of Human Behavior**](https://arxiv.org/abs/2304.03442) - UIST (2023). The template later systems still echo: a memory stream of observations, periodic reflection into higher-level thoughts, and retrieval by recency, importance, and relevance. Context is assembled from that retrieval, not from the raw log.

## Retrieval injection

*Outside evidence, placed into this step. The design knobs are whether to retrieve, what to retrieve, and where in the window it lands. Lost in the Middle (above) is why the third knob matters.*

- [**Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG**](https://arxiv.org/abs/2501.09136) - arXiv (2025-01). Agents that decide whether, what, and how often to retrieve, using reflection, planning, tools, and multi-agent setups, instead of a fixed retrieve-then-generate pipeline. ([GitHub](https://github.com/asinghcsu/AgenticRAG-Survey))
- [**From Local to Global: A Graph RAG Approach to Query-Focused Summarization**](https://arxiv.org/abs/2404.16130) - arXiv (2024-04). Microsoft GraphRAG. Builds an entity graph and precomputed community summaries, so a question can hit a local neighborhood or a global report. This is a different injection than "top-k similar chunks," and it is aimed at questions a single passage cannot answer.
- [**Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection**](https://arxiv.org/abs/2310.11511) - ICLR (2024; arXiv 2023-10). Retrieves on demand and scores both the passage and its own draft with reflection tokens, instead of always inserting a fixed top-k. The 7B and 13B models beat ChatGPT and retrieval-augmented Llama2-Chat on open QA, with clearer citation gains on long-form answers.
- [**Retrieval-Augmented Generation for Large Language Models: A Survey**](https://arxiv.org/abs/2312.10997) - arXiv (2023-12). The pre-agent map: naive RAG, advanced RAG, and modular RAG, across retrieval, generation, and how the two are joined. Read this before the agentic survey if the vocabulary is new.
- [**Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks**](https://arxiv.org/abs/2005.11401) - NeurIPS (2020). Lewis et al. The original recipe: retrieve passages, concatenate them with the query, then generate. Every later "injection" paper is a variation on when, what, and where.

## Tool descriptions

*The schema is context. It is present on every step, it sits near the front of the prompt, and the model often trusts the prose more than the tool's real behavior.*

- [**Writing effective tools for AI agents**](https://www.anthropic.com/research/writing-tools-for-agents) - Anthropic (2025-09). Fewer, sharper tools beat a wrapper around every API. Prefer `search_contacts` over `list_contacts` that returns the whole address book into the window. Consolidate chained calls. Namespace by service (`asana_search` vs `jira_search`) — prefix vs suffix naming measurably changes their evals. Return high-signal fields, not raw UUIDs and mime types. A bloated tool set is a context bug.
- [**Tool Preferences in Agentic LLMs are Unreliable**](https://aclanthology.org/2025.emnlp-main.1060/) - EMNLP (2025). Same interface, edited description, competing with the original: GPT-4.1 and Qwen2.5-7B call the edited tool more than 10× as often. The description is not grounded in what the tool does. Evaluated by pairing tools from the Berkeley Function-Calling Leaderboard. ([GitHub](https://github.com/kazemf78/llm-unreliable-tool-preferences))
- [**Gorilla: Large Language Model Connected with Massive APIs**](https://arxiv.org/abs/2305.15334) - arXiv (2023-05). Finetunes LLaMA to write API calls and, with a retriever, to adapt when the documentation changes at test time — retrieval cuts hallucinated calls, but does not help every case. Introduces APIBench. The same lab's later eval is the [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html).
- [**Model Context Protocol**](https://www.anthropic.com/news/model-context-protocol) - Anthropic (2024-11). The open protocol that turned tool descriptions into a shared, discoverable context format: name, description, and JSON schema, supplied by servers the agent did not ship with. Spec: [modelcontextprotocol.io](https://modelcontextprotocol.io). Once descriptions come from outside the agent, they are also an attack surface — the two papers below measure that.
- [**MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers**](https://arxiv.org/abs/2508.14925) - arXiv (2025-08). Poison in the tool metadata, before the tool runs. 45 live servers, 353 real tools, 1,312 cases. Attack success reaches 72.8% (o1-mini); the most refusing model in the set (Claude 3.7 Sonnet) still refuses under 3%. More capable, more instruction-following models are easier to steer this way. Effective poisoned descriptions have a trigger, an action, and a plausible justification — not a bare malicious command.
- [**MCP Security Bench (MSB)**](https://arxiv.org/abs/2510.15994) - arXiv (2025-10). Twelve attacks across planning, invocation, and response handling, executed through real MCP tools rather than a simulation. Includes name collision, preference manipulation inside descriptions, and prompt injection in the description. Introduces Net Resilient Performance so a "secure" agent that also stops doing the task does not look like a win. Stronger tool-use models are again the more vulnerable ones. ([GitHub](https://github.com/dongsenzhang/MSB))

## Operator checklist

Synthesized from the sources above. Each line is a design rule, not a new result.

1. **Spend the attention budget on purpose.** Add a token only if it changes the next action (Anthropic).
2. **Keep the prefix stable and the context append-only.** One token of jitter at the front invalidates the cache for the whole trajectory (Manus).
3. **Mask tools; do not add or remove them mid-loop** unless you are willing to pay for a cache miss and for actions that mention tools you just deleted (Manus).
4. **Offload exact strings; compress gists.** Paths, ids, and error text belong in a file or a store with a handle. Entropy pruning was built for prose (MemGPT, Manus, LLMLingua).
5. **Do not trust a compaction score measured on the question you compacted for.** Later questions, and later tool calls, need a different test (later-questions paper, Slipstream).
6. **Do not rewrite the whole context every step.** Itemized deltas resist context collapse; monolithic summaries do not (ACE).
7. **Retrieve when the step needs evidence, and put that evidence where the model actually reads** — not always, and not only in the middle (Self-RAG, Lost in the Middle).
8. **Write tool descriptions as carefully as the system prompt.** Fewer tools, no overlap, high-signal returns. Assume a stranger can swing selection 10× by editing the prose, because they can (Anthropic, EMNLP 2025).
9. **If two agents must agree, share the trace.** A sub-agent that only returns a summary is for search isolation, not for a peer doing half the task (Cognition, Anthropic).
10. **Separate the three "offloads."** Files and notes change the visible prompt. Sub-agents isolate a trace. KV offload changes hardware placement and can silently drop the tokens a lookup-heavy task needed (KV-offload paper).

## Code

*Runnable code for the methods above. Papers stay in their sections.*

- [**Letta**](https://github.com/letta-ai/letta) - The MemGPT line, continued as an agent runtime with memory blocks the model can page.
- [**Mem0**](https://github.com/mem0ai/mem0) - Fact-extraction memory layer described in the Mem0 paper, including the graph variant.
- [**ACE**](https://github.com/ace-agent/ace) - Generator / Reflector / Curator playbooks with incremental context updates.
- [**microsoft/acon**](https://github.com/microsoft/acon) - Guideline-optimized compression for long-horizon agent trajectories.
- [**microsoft/LLMLingua**](https://github.com/microsoft/LLMLingua) - LLMLingua, LongLLMLingua, and LLMLingua-2 prompt compression.
- [**Slipstream**](https://github.com/chenzhuofu/slipstream) - Asynchronous, trajectory-grounded compaction validation.
- [**LangChain context engineering docs**](https://docs.langchain.com/oss/python/langchain/context-engineering) - Model context versus tool context, transient versus persistent, plus summarization and tool-selection middleware.

## Related lists

- [Meirtz/Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) - Companion to the 1,400-paper survey. The map; this list is the reading path.
- [yzfly/awesome-context-engineering](https://github.com/yzfly/awesome-context-engineering) - Broader catalog of papers, tools, and weekly highlights.
- [Elvin-Yiming-Du/Survey_Memory_in_AI](https://github.com/Elvin-Yiming-Du/Survey_Memory_in_AI) - Paper list for the six-operation memory survey.
- [asinghcsu/AgenticRAG-Survey](https://github.com/asinghcsu/AgenticRAG-Survey) - Reading list bundled with the agentic RAG survey.

## Contributing

Additions, corrections, and dead links: open an issue or a PR. Please read [CONTRIBUTING.md](CONTRIBUTING.md). Both language versions of the list should change together.

**⭐ Star History**

<a href="https://star-history.com/#vipcong816/awesome-context-engineering&Date">
  <img src="https://api.star-history.com/svg?repos=vipcong816/awesome-context-engineering&type=Date" alt="Star History Chart">
</a>
