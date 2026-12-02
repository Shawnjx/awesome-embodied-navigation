# MLLM & Agents

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Multimodal large language models, vision-language models, and agentic systems that perceive, reason, and act in embodied settings.

**12 recent · 12 classic** · Data snapshot: 2026-12-02

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [HarnessVLN: Unifying Training-Free Embodied Navigation through an Agent Harness](https://arxiv.org/abs/2609.15195)

**arXiv preprint, 2026** · Yang Chen, Lirong Che, Zhenyu Huang et al. · [PDF](https://arxiv.org/pdf/2609.15195)

<details>
<summary>Research digest</summary>

Proposes a training-free, zero-shot Agent Harness framework that coordinates perception, grounding, navigation, recovery, and termination through a unified tool interface, and verifies MLLM navigation proposals with event memory and spatio-temporal graphs; it uniformly supports instruction following and ObjectNav, setting new training-free SOTA on four benchmarks.

</details>

### 2. [ASENA: Self-evolving Agents for Embodied Navigation](https://arxiv.org/abs/2609.39207)

**arXiv preprint, 2026** · An-Chieh Cheng, Isabella Liu, Edmund Bu et al. · [PDF](https://arxiv.org/pdf/2609.39207)

<details>
<summary>Research digest</summary>

ASENA connects a general-purpose coding agent to robot perception and execution. With weights frozen, it continuously self-evolves by writing programs, fixing errors, and reusing skills. Its 4B navigation policy, ASENA-VLN, achieves SOTA on R2R/RxR and is validated on a real G1 robot.

</details>

### 3. [ME-VLM:A Unified VLM for Embodied Cognition and Agent Coordination](https://arxiv.org/abs/2609.24526)

**arXiv preprint, 2026** · Foundation Model, Li Auto Inc · [PDF](https://arxiv.org/pdf/2609.24526) · [Code](https://github.com/MachEmbodied/ME-VLM)

<details>
<summary>Research digest</summary>

ME-VLM is a unified vision-language model (4B/35B-A3B) that integrates embodied cognition and multi-agent capabilities. Trained via capability injection, expert reinforcement learning, and multi-teacher distillation, it shows competitive performance on embodied, agent, navigation, and autonomous driving benchmarks, and supports edge deployment.

</details>

### 4. [OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory](https://arxiv.org/abs/2611.41580)

**arXiv preprint, 2026** · Junhan Shi, Qiyi Wang, Zhenning Shi et al. · [PDF](https://arxiv.org/pdf/2611.41580) · [Code](https://github.com/jshmshijh/OmniMemBench)

<details>
<summary>Research digest</summary>

OmniMemBench is a long-term memory benchmark for omni-modal agents, built from multi-session dialogues interleaving images, audio, and video, with 103 characters and 6,655 QAs, anti-leakage filtering, content-level retrieval metrics, and distractor injection scaling context to 1M tokens; it evaluates 13 pipelines and 7 full-context models.

</details>

### 5. [Cognitive-Horizon Action Chunking: Memory-Guided Adaptive Reasoning for Embodied Navigation](https://arxiv.org/abs/2611.25587)

**arXiv preprint, 2026** · Weile Gong, Zijian Lu, Jiahao Zheng et al. · [PDF](https://arxiv.org/pdf/2611.25587)

<details>
<summary>Research digest</summary>

Proposes the training-free framework CHAC: on a frozen navigation policy, it adaptively decides how many cached waypoints to execute at once (the cognitive horizon) based on retained visual context, completion cues, and controller feedback, greatly reducing VLM calls; validated on HM3D-OVON, R2R-CE, and real-robot navigation tasks.

</details>

### 6. [Compass 1: Towards Open-World and Persistent Embodied Navigation from Monocular RGB Videos](https://arxiv.org/abs/2611.12087)

**arXiv preprint, 2026** · Hai Zhang, Siqi Liang, Yanjun Guo et al. · [PDF](https://arxiv.org/pdf/2611.12087)

<details>
<summary>Research digest</summary>

Compass 1 is an embodied navigation foundation model that unifies language understanding and video generation. It retains nearly 2 minutes of visual history with sparse keyframes plus an explicit history representation map, combined with three types of structured VQA supervision and over 500 hours of real-robot plus 2000 hours of web video data, …

</details>

### 7. [ABot-ER: Unified Embodied Reasoning through Agentic Data-Model Co-Evolution](https://arxiv.org/abs/2610.18355)

**arXiv preprint, 2026** · Qiuyu Ding, Heng-Da Xu, Changda Xia et al. · [PDF](https://arxiv.org/pdf/2610.18355)

<details>
<summary>Research digest</summary>

ABot-ER is a unified embodied reasoning foundation model that, via an agentic data-model self-evolution engine and task-conditioned low-rank residual training, covers 12 benchmarks across perception, planning, and execution capabilities and achieves overall SOTA.

</details>

### 8. [Hybrid Reasoning Agents](https://arxiv.org/abs/2610.18861)

**arXiv preprint, 2026** · Jiaru Zou, Yunzhe Qi, Sirui Chen et al. · [PDF](https://arxiv.org/pdf/2610.18861) · [Code](https://github.com/togethercomputer/HybridAgent)

<details>
<summary>Research digest</summary>

This paper proposes HybridAgents, enabling agents to dynamically switch between latent-space reasoning and textual interaction during generation; after HybridSFT/HybridRL post-training, it achieves a 10.4% improvement across 11 benchmarks while substantially reducing token and inference costs.

</details>

### 9. [Review the Episodes, Refine the Lessons: Simple Memory Evolution for Embodied Agents](https://arxiv.org/abs/2611.11509)

**arXiv preprint, 2026** · Yifei Yao, Yude Zou, Xing Gao et al. · [PDF](https://arxiv.org/pdf/2611.11509)

<details>
<summary>Research digest</summary>

Proposes SimplEvo: an MLLM embodied agent retains execution experience via self-written text memory, generates coordinate-free task memory from a single demonstration, progressively refines a bounded working memory over training episodes, and freezes it at test time; requiring no weight updates, it substantially improves success rates on EBench and RoboDojo.

</details>

### 10. [OmniBrain-0: A Unified Agentic Model for Embodied Intelligence](https://arxiv.org/abs/2610.36013)

**arXiv preprint, 2026** · Xiaomi Embodied Intelligence Team, Yuechen Luo, Chong He et al. · [PDF](https://arxiv.org/pdf/2610.36013)

<details>
<summary>Research digest</summary>

OmniBrain-0 is a lightweight unified embodied agent that uses a shared high-level decision model to coordinate manipulation and navigation, integrating understanding, planning, progress tracking, and failure recovery. It is trained with MOPD multi-teacher online distillation and RSI self-improvement, and validated as efficient on multiple benchmarks and real robots.

</details>

### 11. [ReSight: Task-Driven Self-Improving Memory for Embodied Agents](https://arxiv.org/abs/2610.33487)

**arXiv preprint, 2026** · L Che, Yang Chen, Yimeng Su et al. · [PDF](https://arxiv.org/pdf/2610.33487)

<details>
<summary>Research digest</summary>

ReSight builds task-driven self-improving memory for embodied agents: it retains keyframes and spatiotemporal associations, execution and coding agents share the memory, and EDM discovers capability gaps from execution records, consolidating exploration plans into reusable query tools and skills.

</details>

### 12. [PIVOT: Pivot-Aware On Policy Self Distillation for Multi-Turn VLM Agents](https://arxiv.org/abs/2609.35303)

**arXiv preprint, 2026** · Jiazhou Zhou, Hu Zhou, Yucheng Chen et al. · [PDF](https://arxiv.org/pdf/2609.35303)

<details>
<summary>Research digest</summary>

The paper reveals that the gains of OPSD/OPD mainly come from physical state rollback at pivot steps, and proposes PIVOT, which internalizes pivot localization and state restoration into token-level parameter updates, significantly outperforming the SFT+GRPO baseline on five multi-turn VLM agent tasks.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [Improved Baselines with Visual Instruction Tuning](https://arxiv.org/abs/2310.03744)

**CVPR, 2024** · Haotian Liu, Chunyuan Li, Yuheng Li, Yong Jae Lee · [PDF](https://arxiv.org/pdf/2310.03744)

<details>
<summary>Research digest</summary>

A controlled, systematic study of multimodal model design choices within the LLaVA framework; by switching to CLIP-ViT-L-336px with MLP projection and adding academic VQA data, it achieves SOTA on 11 benchmarks using only 1.2 million public data samples, trained on a single machine with 8 GPUs in about one day.

</details>

### 2. [Eyes Wide Shut? Exploring the Visual Shortcomings of Multimodal LLMs](https://arxiv.org/abs/2401.06209)

**CVPR, 2024** · Shengbang Tong, Zhuang Liu, Yuexiang Zhai et al. · [PDF](https://arxiv.org/pdf/2401.06209)

<details>
<summary>Research digest</summary>

Reveals that the visual shortcomings of multimodal large models stem from deficiencies in CLIP representations: it constructs 'CLIP blind-spot image pairs' and the MMVP benchmark, exposing errors and hallucinations of GPT-4V and other models across nine visual patterns; MoF feature mixing can enhance visual grounding.

</details>

### 3. [InstructBLIP: Towards General-purpose Vision-Language Models with Instruction Tuning](https://arxiv.org/abs/2305.06500)

**arXiv, 2023** · Wenliang Dai, Junnan Li, Dongxu Li et al. · [PDF](https://arxiv.org/pdf/2305.06500) · [Code](https://github.com/salesforce/LAVIS/tree/main/projects/instructblip)

<details>
<summary>Research digest</summary>

Studies vision-language instruction tuning based on the BLIP-2 system, collects 26 public datasets converted into instruction format, and proposes an instruction-aware Query Transformer, comprehensively surpassing BLIP-2 and Flamingo in zero-shot performance on 13 held-out datasets.

</details>

### 4. [CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://arxiv.org/abs/2303.17760)

**NeurIPS, 2023** · Guohao Li, Hasan Abed Al Kader Hammoud, Hani Itani et al. · [PDF](https://arxiv.org/pdf/2303.17760) · [Code](https://github.com/camel-ai/camel)

<details>
<summary>Research digest</summary>

This paper proposes CAMEL, a role-playing framework that uses initial prompts to guide two chat agents to autonomously divide tasks and collaborate to complete them, replacing manual step-by-step guidance. It uses this to generate conversational data at scale and systematically study instruction following and cooperative behaviors in a multi-agent society, …

</details>

### 5. [3D-LLM: Injecting the 3D World into Large Language Models](https://arxiv.org/abs/2307.12981)

**NeurIPS, 2023** · Yining Hong, Haoyu Zhen, Peihao Chen et al. · [PDF](https://arxiv.org/pdf/2307.12981)

<details>
<summary>Research digest</summary>

Proposes the 3D-LLM model family, which injects 3D point clouds into a 2D VLM backbone via multi-view rendering features, aided by 3D grounding mechanisms and training on 300,000 3D-language data entries, unifying 3D question answering, captioning, grounding, task decomposition, and navigation tasks, substantially surpassing SOTA on ScanQA.

</details>

### 6. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)

**arXiv, 2022** · Shunyu Yao, Jeffrey W. Zhao, Dian Yu et al. · [PDF](https://arxiv.org/pdf/2210.03629)

<details>
<summary>Research digest</summary>

Proposes the ReAct paradigm, in which an LLM alternately generates reasoning traces and task actions: reasoning is used to formulate and track action plans and handle exceptions, while actions interact with the environment or knowledge base to obtain information, outperforming strong baselines on question answering, fact verification, and interactive decision-making benchmarks.

</details>

### 7. [Qwen2.5 Technical Report](https://arxiv.org/abs/2412.15115)

**arXiv, 2024** · Qwen, :, Yang An et al. · [PDF](https://arxiv.org/pdf/2412.15115)

<details>
<summary>Research digest</summary>

Alibaba's Qwen2.5 series large model technical report: pretraining data scaled to 18 trillion tokens, combined with million-scale SFT and multi-stage reinforcement learning post-training; open-sourced in multiple sizes, ranking among leading open-source models on benchmarks for understanding, reasoning, mathematics, and code.

</details>

### 8. [Flamingo: a Visual Language Model for Few-Shot Learning](https://arxiv.org/abs/2204.14198)

**arXiv, 2022** · Jean-Baptiste Alayrac, Jeff Donahue, Pauline Luc et al. · [PDF](https://arxiv.org/pdf/2204.14198)

<details>
<summary>Research digest</summary>

Flamingo trains a vision-language model that supports in-context few-shot learning on large-scale multimodal web corpora through architectural innovations such as bridging pretrained vision and language models and handling arbitrarily interleaved sequences of images, text, and video, setting new records with few-shot prompting across multiple image and video task benchmarks.

</details>

### 9. [Qwen-VL: A Versatile Vision-Language Model for Understanding, Localization, Text Reading, and Beyond](https://arxiv.org/abs/2308.12966)

**arXiv, 2023** · Jinze Bai, Shuai Bai, Shusheng Yang et al. · [PDF](https://arxiv.org/pdf/2308.12966) · [Code](https://github.com/QwenLM/Qwen-VL)

<details>
<summary>Research digest</summary>

This paper proposes the Qwen-VL series of large-scale vision-language models, endowing them with visual capabilities through a visual receptor, input-output interfaces, three-stage training, and multilingual multimodal corpora, setting new records among general-purpose models of the same scale on benchmarks such as image captioning, question answering, and visual grounding.

</details>

### 10. [PaLM-E: An Embodied Multimodal Language Model](https://arxiv.org/abs/2303.03378)

**arXiv, 2023** · Danny Driess, Fei Xia, Mehdi S. M. Sajjadi et al. · [PDF](https://arxiv.org/pdf/2303.03378)

<details>
<summary>Research digest</summary>

Proposes PaLM-E, an embodied multimodal large model that encodes sensor modalities such as vision and continuous state estimation as tokens embedded directly into a pretrained LLM and trained end-to-end, enabling a single model to perform multiple embodied tasks including robot planning, visual question answering, and captioning.

</details>

### 11. [MME: A Comprehensive Evaluation Benchmark for Multimodal Large Language Models](https://doi.org/10.52202/085713-4899)

**NeurIPS, 2025** · Chaoyou Fu, Peixian Chen, Yunhang Shen et al. · [Code](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models/tree/Evaluation)

<details>
<summary>Research digest</summary>

MME is the first comprehensive evaluation benchmark for multimodal large language models, measuring perception and cognition across 14 subtasks with manually designed instruction-answer pairs to avoid data leakage, and systematically evaluating 30 advanced MLLMs, revealing substantial room for improvement and potential optimization directions.

</details>

### 12. [LlaVA-CoT: Let Vision Language Models Reason Step-By-Step](https://arxiv.org/abs/2411.10440)

**ICCV, 2025** · Guowei Xu, Peng Jin, Ziang Wu et al. · [PDF](https://arxiv.org/pdf/2411.10440) · [Code](https://github.com/PKU-YuanGroup/LLaVA-CoT)

<details>
<summary>Research digest</summary>

LLaVA-CoT is a vision-language model with autonomous multi-stage reasoning, proceeding through four stages: summary, visual interpretation, logical reasoning, and conclusion generation. It is trained with 100,000 structured data samples and equipped with test-time backtrack search, …

</details>

[Back to the full list](../README.md)
