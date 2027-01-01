# Awesome Context Engineering（上下文工程精选清单）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![](https://img.shields.io/badge/PRs-Welcome-red)
![](https://img.shields.io/github/last-commit/vipcong816/awesome-context-engineering?color=green)
![](https://img.shields.io/github/stars/vipcong816/awesome-context-engineering?style=social)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

<p align="center"><sub>43 个条目 · 每条一句话结论 · 论文与工程原文 · 更新于 2026-12-16</sub></p>

<p align="center"><a href="README.md"><b>English</b></a> | <b>中文</b></p>

一份 **上下文工程（context engineering）** 的阅读路径：决定「下一次模型调用」的窗口里放哪些 token。提示工程（prompt engineering）解决的是单条指令怎么写。上下文工程要处理的是 Agent 开始循环之后的事——指令、工具 schema、历史、检索片段和笔记，都在抢同一份注意力预算。

> 用尽可能少、但信号足够高的 token，让期望行为变得可能。—— Anthropic，2025 年 9 月

2025 年 6 月 Andrej Karpathy 的表述被沿用了下来：为下一步填入「刚好够用」的信息。太少，模型无法行动；太多，或形状不对，成本上升、准确率下降。

本清单按这个选择所拆开的 **六种操作** 组织。它不是 Mei 等人那篇综述里 1400+ 篇论文的目录。那张地图见文末「相关清单」里的综述配套仓库。这里的每条都留下来，是因为它会改变一个设计决定。

<div align="center">
  <img src="assets/taxonomy.png" width="880" alt="六种操作：组装、压缩、卸载、记忆、检索注入、工具描述"><br>
</div>
<br>

## 目录

- [最新动态](#最新动态)
- [六种操作](#六种操作)
- [怎么读](#怎么读)
- [一手工程笔记](#一手工程笔记)
- [综述](#综述)
- [上下文组装](#上下文组装)
- [压缩](#压缩)
- [卸载](#卸载)
- [记忆](#记忆)
- [检索注入](#检索注入)
- [工具描述](#工具描述)
- [操作清单](#操作清单)
- [代码](#代码)
- [相关清单](#相关清单)
- [参与贡献](#参与贡献)

## 最新动态

**2026-12-16** —— 🎉 首次发布。43 个来源，每条附一句设计后果，按 组装 / 压缩 / 卸载 / 记忆 / 检索注入 / 工具描述 分组。

## 六种操作

| 操作 | 要回答的问题 | 不做会怎样 | 什么时候用 |
| --- | --- | --- | --- |
| **组装** | 这一步放哪些 token、按什么顺序？ | 证据落在中间被忽略；前缀改一个 token，缓存整段失效 | 每一次调用 |
| **压缩** | 哪些内容可以丢掉、且不再取回？ | 路径、id、以及「后面才会问的问题」一起消失 | 只需要大意 |
| **卸载** | 哪些内容应该离开窗口，但还取得回？ | 窗口溢出，或者一份「摘要」毁掉了唯一副本 | 以后可能还要原文 |
| **记忆** | 哪些事实应该活过这一次会话？ | Agent 每次聊天都重新认识用户 | 事实、偏好、教训 |
| **检索** | 这一步该注入哪段外部证据？ | 胡编，或窗口被无关片段塞满 | 知识不在权重里 |
| **描述工具** | 模型这一步能「看见」哪些动作？ | 选错工具；schema 来回改，缓存被打穿 | 任何会调工具的 Agent |

LangChain 在 2025 年的四动词——**write / select / compress / isolate**——是同一种实践的另一种切法。write 在这里拆成卸载和记忆；select 拆成检索和记忆读出；isolate 是「子 Agent 做完只交回短结果」的卸载。工具 schema 单独列出，是因为它在模型还没开始干活之前，就已经占着每一轮的窗口。

三个容易被说成同一个词的东西：

- **压缩 / 压实（compression / compaction）** 减少的是仍留在窗口里的 token，有损。
- **卸载（offloading）** 把状态挪到窗口外，留下句柄（路径、id、查询，或子 Agent 交回的 1–2k token），可取回。
- **KV 缓存卸载** 是第三件事：注意力状态挪出 GPU。token 若被重新载入，模型仍然「看得到」。它本身不决定提示词里写了什么。

## 怎么读

1. [Karpathy](https://x.com/karpathy/status/1937902205765607626) 与 [Anthropic 长文](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)——定义，以及注意力预算这条论证。
2. [Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)——线上流量会把这些想法变成什么（缓存、只追加的上下文、文件系统、工具掩码）。
3. [压缩综述](https://aclanthology.org/2026.emnlp-main.2396/) 与 [「之后才会问的问题」](https://arxiv.org/abs/2610.27301)——为什么一份服务当前步骤的摘要，会在下一步失败。
4. [ACE](https://arxiv.org/abs/2510.04618)——为什么每一步都重写整份上下文，会把上下文写塌。
5. [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564)——记忆从哪一刻起不再只是「上下文管理」，而变成一个持续存在的 Agent。

**有意不收。** 长上下文的*模型*论文（位置编码、注意力变体），以及泛泛的提示词技巧合集。那些改变的是模型或措辞。这份清单只关心载荷本身。

## 一手工程笔记

*给这个实践起名的文章。论文在下面各节。*

- [**+1 for context engineering over prompt engineering**](https://x.com/karpathy/status/1937902205765607626) - Andrej Karpathy（2025-06）。被沿用下来的定义：为下一步填入刚好够用的信息——任务文本、示例、RAG、工具、状态、历史、压实。太少则模型是盲的；太多则成本上升、表现下降。
- [**Context engineering**](https://simonwillison.net/2025/Jun/27/context-engineering/) - Simon Willison（2025-06）。解释这个说法为什么取代了「提示工程」：工业系统早已不是一条手写指令，而人们实际采纳的含义是——每一轮都要策划整个窗口。
- [**Don't Build Multi-Agents**](https://cognition.com/blog/dont-build-multi-agents) - Cognition，Walden Yan（2025-06）。上下文工程是 Agent 工程师的「第一号工作」。两条原则：共享完整轨迹，而不是改写后的子任务；行动携带隐含决策，两个互相看不见的 Agent 会做出互相矛盾的决定。下面 Anthropic 那种「只交回摘要的子 Agent」，和必须保持一致的同伴，是两种不同的模式。
- [**Context Engineering for Agents**](https://www.langchain.com/blog/context-engineering-for-agents) - LangChain（2025-07）。本清单所细化的四动词：把上下文写出去、再选回来、压缩、以及隔离到不同 Agent 或沙箱。用了 Karpathy 的类比——模型是 CPU，窗口是内存。

## 综述

- [**A Survey of Context Engineering for Large Language Models**](https://arxiv.org/abs/2507.13334) - arXiv（2025-07）。学术地图：1400+ 篇论文，分成组件（检索与生成、处理、管理）和系统（RAG、记忆、工具、多智能体）。指出一个真实缺口：上下文搭好之后，模型读得懂复杂输入，却仍然不擅长写出同样好的长输出。配套清单：[Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering)。
- [**Context Engineering 2.0: The Context of Context Engineering**](https://arxiv.org/abs/2510.26493) - arXiv（2025-10）。认为这套实践比 2025 年的口号更早——1990 年代的人机交互，再到人与 Agent 的交互——并将其定义为：设计上下文如何被收集、存储、管理和使用，好让机器理解当前情境。
- [**Context Compression for LLM Agents: A Survey of Methods, Failure Modes, and Evaluation**](https://aclanthology.org/2026.emnlp-main.2396/) - EMNLP（2026-10）。Agent 轨迹不是文档：观察、推理和工具调用交织在一起，压缩必须保住顺序、可执行的状态和结构。按压缩对象、机制、控制策略三条轴分类。失败模式：F1 压错了对象，F2 压的过程中丢信息，F3 压完之后取不回来。
- [**Memory in the Age of AI Agents: A Survey — Forms, Functions and Dynamics**](https://arxiv.org/abs/2512.13564) - arXiv（2025-12）。把 Agent 记忆和上下文工程分开，而不是把一个嵌进另一个。上下文工程调度的是稀缺窗口；记忆是一个持续存在的 Agent 的连续性。两者在工作记忆上共用一套手法（压缩、选择、滚动摘要），一旦 Agent 跨会话存活，就分道扬镳。
- [**Rethinking Memory in LLM-based Agents: Representations, Operations, and Emerging Topics**](https://arxiv.org/abs/2505.00675) - arXiv（2025-05）。把记忆分成参数化（在权重里）和上下文化（在外部，结构化或非结构化），再列出六种操作：巩固、更新、索引、遗忘、检索、凝缩。([GitHub](https://github.com/Elvin-Yiming-Du/Survey_Memory_in_AI))

## 上下文组装

*这一次调用放进什么、按什么顺序放。稳定的前缀也是组装的一部分：改一个 token，从那里开始的缓存全部失效。*

- [**Effective context engineering for AI agents**](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) - Anthropic（2025-09）。上下文会随变长而衰减（context rot）——注意力是二次的，模型也更擅长短序列——所以目标是最小的高信号集合。系统提示放在「合适的高度」（不是脆弱脚本，也不是空口号），工具集最小且互不重叠，用少数典型示例，而不是把每个边界情况都写进去。长任务的三板斧：压实、把笔记放在窗口外、子 Agent 可以广泛探索但只交回 1000–2000 token。
- [**Context Engineering for AI Agents: Lessons from Building Manus**](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) - Yichao Ji（Peak），Manus（2025-07）。线上输入输出 token 比大约 100:1，因此 KV 缓存命中率主导成本。前缀保持稳定（不要放精确到秒的时间戳），上下文只追加、序列化要确定。循环中途不要增删工具：定义在提示词前部，一改就击穿缓存，而旧的行动还会引用已经不存在的工具——改为掩码。把文件系统当作真正的上下文存储。
- [**Lost in the Middle: How Language Models Use Long Contexts**](https://arxiv.org/abs/2307.03172) - TACL（2024；arXiv 2023-07）。长上下文里，模型用得上开头和结尾，用不上中间，即便需要的段落确实被检索到了。组装和检索注入都是排序问题，不只是选择问题。
- [**Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models**](https://arxiv.org/abs/2510.04618) - ICLR（2026；arXiv 2025-10）。把上下文当成不断生长的战术手册（Generator / Reflector / Curator），用逐条增量更新，而不是每步全文重写。全文重写会带来*简短偏好*和*上下文坍缩*：AppWorld 上一次重写从 18282 token、准确率 66.7 掉到 122 token、57.1，低于不做适应时的 63.7 基线。报告的增益：Agent 任务 +10.6%，金融任务 +8.6%。([GitHub](https://github.com/ace-agent/ace))

## 压缩

*token 还留在窗口里，但更少。提示压缩（从文档里删 token）和轨迹压实（把一次 Agent 运行总结完再继续）不是同一件工作。*

- [**Evaluating Context Compaction on the Questions That Come Later**](https://arxiv.org/abs/2610.27301) - arXiv（2026-10）。用「你为之压缩的那个问题」给摘要打分，说明不了后面的问题还能不能答。MultiRC 上，保留评判模型认为当前问题所必需的句子，在 25% token 预算下提高 11.4 分——但在后续问题上，不比随机删句子更好。不看问题的 LLMLingua-2，在这些后续问题上比随机删句子高 12.5 分。τ-bench 上，下一步工具调用需要精确标识符，此时按句保留能打败随机删除，LLMLingua-2 则测不出增益。
- [**Slipstream: Trajectory-Grounded Compaction Validation for Long-Horizon Agents**](https://arxiv.org/abs/2605.08580) - arXiv（2026-05）。压实通常堵在关键路径上，而且不可能知道 Agent 下一步需要什么。Slipstream 让压实与「仍在原始上下文上继续走的步骤」并行，再检查摘要是否还支撑这个前进意图。SWE-bench Verified 与 BrowseComp 上，准确率最多 +8.8 个百分点，端到端延迟最多降低 39.7%。([GitHub](https://github.com/chenzhuofu/slipstream))
- [**ACON: Optimizing Context Compression for Long-horizon LLM Agents**](https://arxiv.org/abs/2510.00615) - arXiv（2025-10）。在「完整上下文能成功、压缩后失败」的轨迹对上，优化一段自然语言压缩指南，再把这个压缩器蒸馏进小模型。AppWorld、OfficeBench 和多目标问答上，峰值 token 降低 26–54%，蒸馏后仍保住 95% 以上的准确率；小模型作为长程 Agent 最多提升 46%。([GitHub](https://github.com/microsoft/acon))
- [**LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression**](https://arxiv.org/abs/2403.12968) - arXiv（2024-03）。把压缩做成小双向编码器上的 token 分类，结果忠实于原文，且不依赖当前问题。比早期 LLMLingua 压缩器快 3–6 倍，在 2–5 倍压缩下端到端快 1.6–2.9 倍。评测覆盖 MeetingBank、LongBench、ZeroScrolls、GSM8K、BBH。
- [**LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression**](https://arxiv.org/abs/2310.06839) - arXiv（2023-10）。按问题做压缩，并对抗「迷失在中间」的位置偏差。NaturalQuestions 上，token 约为原来的 1/4 时，GPT-3.5-Turbo 最多 +21.4%；LooGLE 上成本降低 94%。论文自己指出的限制：压缩依赖问题，因此无法缓存一份压缩结果反复使用。
- [**LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models**](https://arxiv.org/abs/2310.05736) - EMNLP（2023）。由粗到细的 token 剪枝，预算控制器把更多 token 留给指令和问题，而不是示例。GSM8K、BBH、ShareGPT、Arxiv-March23 上最多 20 倍压缩且损失很小。它是为自然语言提示设计的；Agent 轨迹里那些高度可预测的字符串（路径、行号、id），恰恰是按熵剪枝喜欢删掉的东西。([项目页](https://aka.ms/LLMLingua))

## 卸载

*字节离开窗口，句柄留下，后面的步骤还能把它们调回来。语义卸载（文件、记忆、子 Agent）改变模型看见什么。KV 卸载改变注意力状态放在哪。*

这一节里，工程手记比论文更多。Manus 把文件系统当作 Agent 自己读写的存储。Anthropic 的长任务三板斧是：压实（有损，见上一节）、结构化笔记（一个句柄）、以及搜索轨迹留在子 Agent 内部、父 Agent 只收到 1000–2000 token。Cognition 的警告仍然成立：不要把一个必须共享你的决策的同伴隔离开。

- [**MemGPT: Towards LLMs as Operating Systems**](https://arxiv.org/abs/2310.08560) - arXiv（2023-10）。虚拟上下文：主上下文（指令、一块可写的工作区、FIFO 队列，加上被逐出消息的递归摘要）和外部回忆存储。模型用函数调用自己换页，逐出前还会收到警告。后来「文件系统即记忆」的 Agent 都沿着这个模式。研究代码延续为 [Letta](https://github.com/letta-ai/letta)。
- [**KV Cache Offloading for Context-Intensive Tasks**](https://arxiv.org/abs/2604.08426) - arXiv（2026-04）。当任务必须在提示词里反复查找时，把 KV 缓存挪到主机内存并不是免费的。在新的 Text2JSON 基准（以及其他查找密集型任务）上，默认的稀疏预算和分块「地标」会漏掉真正要紧的 token；激进的低秩 key 压缩对检索的伤害大于量化。在容易的长上下文任务上调出来的卸载策略，搬到上下文密集型任务上并不成立。

## 记忆

*活过这一次调用的存储。上下文工程决定其中哪一片进入窗口。上面的综述划的是这条线；下面这些系统是综述在争论的对象。*

- [**Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction**](https://arxiv.org/abs/2611.10439) - arXiv（2026-11）。存一条经验之前，先决定它属于谁：某个用户与智能体的组合、某个用户、某个智能体，还是所有人，依据是谁能受益、会透露什么。五个用户、七个智能体的设置下，通过率比无记忆最多高 16 个百分点，比单一全局记忆最多高 5 个百分点。
- [**Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory**](https://arxiv.org/abs/2504.19413) - arXiv（2025-04）。抽取、合并并检索关键事实，而不是回放整段对话；图变体（`Mem0g`）补上关系。LOCOMO 上，普通 Mem0 在单跳问题上领先（LLM 评判 67.13），`Mem0g` 在时间问题上领先（58.13），高于全文上下文、分块 RAG、MemGPT 和 A-MEM，同时交回的是紧凑事实而不是原始片段。([GitHub](https://github.com/mem0ai/mem0))
- [**A-MEM: Agentic Memory for LLM Agents**](https://arxiv.org/abs/2502.12110) - arXiv（2025-02）。卡片盒笔记法：一条新记忆写下上下文、关键词和标签，连到旧笔记上，并允许*改写*那些旧笔记。记忆是一张会演化的网络，不是只追加的日志。在六个基础模型上做过测试。
- [**Zep: A Temporal Knowledge Graph Architecture for Agent Memory**](https://arxiv.org/abs/2501.13956) - arXiv（2025-01）。Graphiti 存储情景（原始、无损）、实体和社区摘要，边可以随时间失效。在 MemGPT 作者自己用的 Deep Memory Retrieval 基准上超过 MemGPT（94.8% 对 93.4%）；LongMemEval 上报告最多 +18.5% 准确率，延迟降低 90%。
- [**Generative Agents: Interactive Simulacra of Human Behavior**](https://arxiv.org/abs/2304.03442) - UIST（2023）。后来的系统仍在重复的模板：观察写入记忆流，定期反思成更高层的想法，再按近因、重要性和相关性检索。上下文由这次检索组装而成，而不是由原始日志直接拼成。

## 检索注入

*把外部证据放进这一步。旋钮有三个：要不要检索、检索什么、放在窗口的哪个位置。上面的 Lost in the Middle 解释了第三个旋钮为什么重要。*

- [**Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG**](https://arxiv.org/abs/2501.09136) - arXiv（2025-01）。由 Agent 决定是否检索、检索什么、检索多少次，并用反思、规划、工具和多智能体来做，而不是一条固定的「先检索再生成」流水线。([GitHub](https://github.com/asinghcsu/AgenticRAG-Survey))
- [**From Local to Global: A Graph RAG Approach to Query-Focused Summarization**](https://arxiv.org/abs/2404.16130) - arXiv（2024-04）。微软 GraphRAG。先建实体图和预先算好的社区摘要，一个问题既可以打到局部邻域，也可以打到全局报告。这和「取 top-k 相似片段」不是同一种注入，目标是单段文本回答不了的问题。
- [**Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection**](https://arxiv.org/abs/2310.11511) - ICLR（2024；arXiv 2023-10）。按需检索，并用反思 token 同时给段落和自己的草稿打分，而不是每次都塞进固定的 top-k。7B 和 13B 模型在开放问答上超过 ChatGPT 和带检索的 Llama2-Chat，长回答上的引用也更清楚。
- [**Retrieval-Augmented Generation for Large Language Models: A Survey**](https://arxiv.org/abs/2312.10997) - arXiv（2023-12）。Agent 化之前的地图：朴素 RAG、进阶 RAG、模块化 RAG，以及检索、生成、二者如何接合。术语还不熟的话，先读这篇再读 Agent 化综述。
- [**Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks**](https://arxiv.org/abs/2005.11401) - NeurIPS（2020）。Lewis 等人。最初的配方：检索段落，和问题拼在一起，再生成。后来所有「注入」论文，变的都是何时、何物、何处。

## 工具描述

*schema 就是上下文。它出现在每一步，通常靠在提示词前部，而模型常常更相信这段散文，而不是工具的真实行为。*

- [**Writing effective tools for AI agents**](https://www.anthropic.com/research/writing-tools-for-agents) - Anthropic（2025-09）。少而锋利的工具，好过给每个 API 包一层。与其 `list_contacts` 把整本通讯录灌进窗口，不如 `search_contacts`。把经常连着调用的步骤并成一个工具。按服务做命名空间（`asana_search` 对比 `jira_search`）——前缀还是后缀，他们的评测里有可测差异。返回高信号字段，而不是原始 UUID 和 mime type。工具集臃肿是一个上下文缺陷。
- [**Tool Preferences in Agentic LLMs are Unreliable**](https://aclanthology.org/2025.emnlp-main.1060/) - EMNLP（2025）。接口相同，只改描述，再与原工具竞争：GPT-4.1 和 Qwen2.5-7B 调用被改过的工具的次数超过原来的 10 倍。描述并没有锚定在工具实际做什么上。评测用的是 Berkeley Function-Calling Leaderboard 里的工具两两配对。([GitHub](https://github.com/kazemf78/llm-unreliable-tool-preferences))
- [**Gorilla: Large Language Model Connected with Massive APIs**](https://arxiv.org/abs/2305.15334) - arXiv（2023-05）。微调 LLaMA 来写 API 调用，并配合检索器，使文档在测试时发生变化也能跟上——检索能减少幻觉调用，但并不是每一种情况都有帮助。提出 APIBench。同一实验室后来的评测是 [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)。
- [**Model Context Protocol**](https://www.anthropic.com/news/model-context-protocol) - Anthropic（2024-11）。把工具描述变成一套可共享、可发现的上下文格式的开放协议：名称、描述和 JSON schema，由 Agent 自己并未携带的服务器提供。规范：[modelcontextprotocol.io](https://modelcontextprotocol.io)。描述一旦来自 Agent 外部，也就成了攻击面——下面两篇论文量的就是这件事。
- [**MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers**](https://arxiv.org/abs/2508.14925) - arXiv（2025-08）。毒下在工具元数据里，工具还没运行。45 个线上服务器、353 个真实工具、1312 个用例。攻击成功率最高 72.8%（o1-mini）；集合中最会拒绝的模型（Claude 3.7 Sonnet）拒绝率仍低于 3%。越能干、越听话的模型，越容易被这样带走。有效的投毒描述包含触发条件、动作和一套说得通的理由，而不是一条光秃秃的恶意命令。
- [**MCP Security Bench (MSB)**](https://arxiv.org/abs/2510.15994) - arXiv（2025-10）。规划、调用、响应处理三个阶段上的 12 类攻击，通过真实 MCP 工具执行，而不是模拟。包括名称碰撞、在描述里操纵偏好、以及描述中的提示注入。提出净稳健性能（Net Resilient Performance），避免一个「更安全」但也不再完成任务的 Agent 看起来像赢了。工具用得越好的模型，再次表现为越脆弱。([GitHub](https://github.com/dongsenzhang/MSB))

## 操作清单

由上面的来源归纳。每一条是设计规则，不是一条新的实验结果。

1. **有目的地花注意力预算。** 一个 token 只有在会改变下一步行动时才加进去（Anthropic）。
2. **前缀保持稳定，上下文只追加。** 开头抖动一个 token，整条轨迹的缓存都会失效（Manus）。
3. **用掩码，不要在循环中途增删工具**，除非你愿意承担缓存失效，以及那些还在提及刚被删掉的工具的旧行动（Manus）。
4. **精确字符串卸载，大意才压缩。** 路径、id 和报错文本放进带句柄的文件或存储。按熵剪枝是为散文设计的（MemGPT、Manus、LLMLingua）。
5. **不要相信「针对你压缩时所针对的那个问题」测出来的压实分数。** 后面的问题、后面的工具调用，需要另一套检验（后续问题论文、Slipstream）。
6. **不要每一步重写整份上下文。** 逐条增量能抵抗上下文坍缩，一次性摘要不能（ACE）。
7. **在这一步需要证据时再检索，并把证据放在模型真的会读的位置**——不是每次都检索，也不要只放在中间（Self-RAG、Lost in the Middle）。
8. **工具描述要写得和系统提示一样认真。** 工具要少、不要重叠、返回要高信号。默认陌生人改一段散文就能把选择率拉高 10 倍，因为他们做得到（Anthropic，EMNLP 2025）。
9. **两个 Agent 必须达成一致时，共享轨迹。** 只交回摘要的子 Agent 用于隔离搜索，不是用于让一个同伴去做一半任务（Cognition、Anthropic）。
10. **把三种「卸载」分开。** 文件和笔记改变可见的提示词。子 Agent 隔离的是一条轨迹。KV 卸载改变的是硬件位置，并且会悄悄丢掉查找密集型任务需要的 token（KV 卸载论文）。

## 代码

*上面这些方法可以跑起来的代码。论文仍留在各自的小节里。*

- [**Letta**](https://github.com/letta-ai/letta) - MemGPT 这一支的延续，做成带记忆块、可由模型自己换页的 Agent 运行时。
- [**Mem0**](https://github.com/mem0ai/mem0) - Mem0 论文里的事实抽取记忆层，含图变体。
- [**ACE**](https://github.com/ace-agent/ace) - Generator / Reflector / Curator 战术手册，以及增量式上下文更新。
- [**microsoft/acon**](https://github.com/microsoft/acon) - 用优化过的指南，压缩长程 Agent 轨迹。
- [**microsoft/LLMLingua**](https://github.com/microsoft/LLMLingua) - LLMLingua、LongLLMLingua 与 LLMLingua-2 提示压缩。
- [**Slipstream**](https://github.com/chenzhuofu/slipstream) - 异步的、用轨迹本身校验的压实。
- [**LangChain 上下文工程文档**](https://docs.langchain.com/oss/python/langchain/context-engineering) - 模型上下文与工具上下文、瞬时与持久，以及摘要和工具选择中间件。

## 相关清单

- [Meirtz/Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) - 1400 篇论文综述的配套清单。那是地图；这份是阅读路径。
- [yzfly/awesome-context-engineering](https://github.com/yzfly/awesome-context-engineering) - 更宽的论文、工具与每周更新目录。
- [Elvin-Yiming-Du/Survey_Memory_in_AI](https://github.com/Elvin-Yiming-Du/Survey_Memory_in_AI) - 六操作记忆综述的论文列表。
- [asinghcsu/AgenticRAG-Survey](https://github.com/asinghcsu/AgenticRAG-Survey) - 与 Agent 化 RAG 综述绑在一起的阅读列表。

## 参与贡献

欢迎补充、勘误和失效链接：请提 issue 或 PR。提交前先读 [CONTRIBUTING.md](CONTRIBUTING.md)。中英两个版本应一起改。

**⭐ Star 历史**

<a href="https://star-history.com/#vipcong816/awesome-context-engineering&Date">
  <img src="https://api.star-history.com/svg?repos=vipcong816/awesome-context-engineering&type=Date" alt="Star History Chart">
</a>
