# Planning Agents

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

LLM and foundation-model planners, language agents, task decomposition, and long-horizon planning for embodied systems.

**12 recent · 12 classic** · Data snapshot: 2026-12-13

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [EmbodiedWorld-200K: Toward Embodied World Agents via Embodied-Planning Dataset and Interactive World Models](https://arxiv.org/abs/2610.25959)

**arXiv preprint, 2026** · X. Feng, J. J. Tang, Z. Lin et al. · [PDF](https://arxiv.org/pdf/2610.25959)

<details>
<summary>Research digest</summary>

Releases EmbodiedWorld-200K, an embodied navigation planning dataset of 200,000 samples with multi-level annotations (from low-level camera trajectories to high-level semantic instructions) and a unified evaluation protocol, and uses a video world model as a low-cost environment proxy to perform interactive RL post-training on the Embodied World Agent (EWA), …

</details>

### 2. [CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires](https://arxiv.org/abs/2612.16773)

**arXiv preprint, 2026** · Zhicong Sun, Jacqueline T. Y. Lo, Jinxing Hu · [PDF](https://arxiv.org/pdf/2612.16773)

<details>
<summary>Research digest</summary>

CogScheduler couples an LLM-in-the-loop agent with a mathematical scheduler for multi-UAV wildfire suppression, encoding fleet observations into a Semantic-Topo-Metric Representation so the LLM prioritizes events and assigns UAVs, with outputs converted into bounded utility modulation for constraint-aware path planning; experiments span 14 LLM backbones.

</details>

### 3. [SLoSa: Small, Low-Power, and Safe Foundation Models for Robotic Task Planning](https://arxiv.org/abs/2610.28955)

**arXiv preprint, 2026** · Weizhe Xu, Jialiang Fan, Essien Taylor et al. · [PDF](https://arxiv.org/pdf/2610.28955)

<details>
<summary>Research digest</summary>

SLoSa proposes a neuro-symbolic compression and fine-tuning framework: it first constructs a safe dataset using a classical planner, a teacher LLM, and a formal verifier, then applies SFT and verifier-guided RL fine-tuning, yielding a small, low-power, safety-aligned foundation model for robotic task planning.

</details>

### 4. [BT-Agent: Deploying Onboard Robot Agents with Behavior Trees and Multi-Fidelity Evaluation](https://arxiv.org/abs/2610.13862)

**arXiv preprint, 2026** · Fabio Hübel, Adam Lilja, Yue Yin et al. · [PDF](https://arxiv.org/pdf/2610.13862)

<details>
<summary>Research digest</summary>

Proposes the BT-Agent onboard architecture, in which an LLM handles task decision-making while behavior tree skills perform execution and return structured failure feedback, running fully onboard on a quadruped robot with a 9B model; …

</details>

### 5. [OntoPlan: An Ontology-Grounded Scene Representation and Agentic Framework for Scalable Robot Task Planning](https://arxiv.org/abs/2610.07649)

**arXiv preprint, 2026** · Hyeongwoo Nam, Woongje Cho, Juwon Kim, Jongeun Choi · [PDF](https://arxiv.org/pdf/2610.07649) · [Code](https://github.com/namhyeongwoo/OntoPlan)

<details>
<summary>Research digest</summary>

OntoPlan uses an ontology to unify a symbolic vocabulary for objects, spaces, relations, and states, and an agent framework to interpret instructions, retrieve information on demand, and generate executable plans, achieving a success rate of 0.89 on 150 tasks across five indoor environments with token cost far below baselines.

</details>

### 6. [CIRRA: Dual-Level Continual Instruction Reconciliation with Ongoing Execution for Embodied Robot Agents in Interactive Household Tasks](https://arxiv.org/abs/2610.08862)

**arXiv preprint, 2026** · Zhang Ci, Enfu Nan, Arman Akbari et al. · [PDF](https://arxiv.org/pdf/2610.08862)

<details>
<summary>Research digest</summary>

CIRRA proposes a two-level continual instruction reconciliation framework that combines LLM semantic reasoning with rule-based structural integration, locally inserting new subtasks into position-matched segments of the execution backbone to reduce ambiguity and redundant execution, validated on the CHIRP benchmark and a Unitree G1 real robot.

</details>

### 7. [Verifier-Mediated Multi-LLM Coordination for Multi-Robot Path Planning](https://arxiv.org/abs/2610.12761)

**arXiv preprint, 2026** · Vivek Khatana, Zijian Song, Naira Hovakimyan, Petros Voulgaris · [PDF](https://arxiv.org/pdf/2610.12761)

<details>
<summary>Research digest</summary>

Proposes verifier-mediated multi-LLM collaboration: each robot's LLM independently proposes task plans, and a geometric verifier grounds them into trajectories, detects inter-robot conflicts, and converts them into structured feedback to guide replanning; centralized and distributed architectures are compared on CARLA and real Crazyflie hardware.

</details>

### 8. [PreAct-Nav: Agentic Reasoning Before Action for Urban Navigation](https://arxiv.org/abs/2610.04916)

**arXiv preprint, 2026** · Jing Xie, Shouwei Ruan, Yubin Wang et al. · [PDF](https://arxiv.org/pdf/2610.04916)

<details>
<summary>Research digest</summary>

Proposes PreAct-Nav, a city navigation agent framework that adds anticipatory reasoning on top of a frozen policy: a memory module maintains mid-term subgoals, an action-conditioned world model predicts the consequences of candidate actions, VLM reasoning decides whether to keep or modify the action, and memory is updated with real observations.

</details>

### 9. [Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.30997)

**arXiv preprint, 2026** · Xinxin Liu, Anh Dao, Wenrui Bao et al. · [PDF](https://arxiv.org/pdf/2611.30997)

<details>
<summary>Research digest</summary>

The paper introduces Robo-MOPD, which trains a single 9B generalist planner for agentic robotics via multi-teacher on-policy distillation on closed-loop simulation rollouts, with frozen domain specialists providing token-level supervision; it outperforms weight merging, off-policy specialist SFT, and multi-domain online RL on LIBERO-PRO and RoboCasa365 (58.9% average success).

</details>

### 10. [GridDriver: On-Board BEV-Based Language Planning and Reasoning](https://arxiv.org/abs/2611.21924)

**arXiv preprint, 2026** · Katharina Winter, William Engel, Zain Alabedin Alishammat, Fabian B. Flohr · [PDF](https://arxiv.org/pdf/2611.21924)

<details>
<summary>Research digest</summary>

GridDriver feeds lightweight spatiotemporal BEV perception and spatially structured tokens into a shared LLM, schedules interleaved trajectory prediction and asynchronous language generation frame by frame, unifies planning, navigation language, and scene question answering, and achieves a 32.7ms on-vehicle planning latency.

</details>

### 11. [Recover, Don't Just Continue: Learning from Feedback for Physical Failure Understanding and Correction](https://arxiv.org/abs/2611.15651)

**arXiv preprint, 2026** · Miao Pan, Kaixiang Yao, Xiaohe Zhou et al. · [PDF](https://arxiv.org/pdf/2611.15651)

<details>
<summary>Research digest</summary>

Proposes Embodied-Corrector: perturbations are injected at subtask boundaries of successful trajectories to construct recoverable failure data, and evaluation-first SFT plus OPD contrastive distillation trains embodied large models to localize failure causes and correct plans, improving success rates on VLA, navigation, and manipulation tasks.

</details>

### 12. [AtomTree: A Hierarchical Framework for State-Aware Embodied Instruction Following with LLMs](https://arxiv.org/abs/2610.38744)

**arXiv preprint, 2026** · Haotian Zhai, Tianming Sha, Junnan Li · [PDF](https://arxiv.org/pdf/2610.38744)

<details>
<summary>Research digest</summary>

AtomTree uses an LLM to hierarchically plan embodied instructions: it incrementally builds a subgoal-action tree, deciding based on the current symbolic state whether to decompose further or output low-level actions, equipped with memory and hierarchical backtracking replanning, outperforming existing LLM planners in zero-shot evaluation on ALFRED.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change](https://doi.org/10.52202/075280-1693)

**NeurIPS, 2023** · Karthik Valmeekam, Matthew Marquez, Alberto Olmo et al.

<details>
<summary>Research digest</summary>

PlanBench is an extensible benchmark suite built on automated-planning domains drawn from the International Planning Competition, systematically evaluating LLMs on plan generation and reasoning about action and change; studies show that even SOTA models fall quite short on many critical planning capabilities.

</details>

### 2. [Describe, Explain, Plan and Select: Interactive Planning with LLMs Enables Open-World Multi-Task Agents](https://doi.org/10.52202/075280-1480)

**NeurIPS, 2023** · Zihao Wang, Shaofei Cai, Guanzhou Chen et al. · [Code](https://github.com/CraftJarvis/MC-Planner)

<details>
<summary>Research digest</summary>

DEPS is an interactive LLM-based planning framework for open-world multi-task embodied agents: it generates plans, describes execution, self-explains failures to correct errors, and uses a trainable goal selector to rank parallel sub-goals, achieving the first robust zero-shot agent on 70+ Minecraft tasks and generalizing to ALFWorld and tabletop manipulation.

</details>

### 3. [AutoTAMP: Autoregressive Task and Motion Planning with LLMs as Translators and Checkers](https://arxiv.org/abs/2306.06531)

**ICRA, 2024** · Yongchao Chen, Jacob Arkin, Charles Dawson et al. · [PDF](https://arxiv.org/pdf/2306.06531)

<details>
<summary>Research digest</summary>

AutoTAMP uses a large language model to few-shot translate natural-language tasks into an intermediate task representation, which TAMP then jointly solves for task and motion planning, and it applies autoregressive re-prompting to detect and correct syntactic and semantic errors, outperforming LLM direct-planning baselines on complex tasks.

</details>

### 4. [LLM-Planner: Few-Shot Grounded Planning for Embodied Agents with Large Language Models](https://arxiv.org/abs/2212.04088)

**ICCV, 2023** · Chan Hee Song, Brian M. Sadler, Jiaman Wu et al. · [PDF](https://arxiv.org/pdf/2212.04088)

<details>
<summary>Research digest</summary>

Proposes LLM-Planner, which uses large language models for few-shot task planning for embodied agents, and enhances the LLM with physical grounding to generate and update plans that fit the current environment; on ALFRED, it uses less than 0.5% of the paired data to achieve performance close to fully trained baselines.

</details>

### 5. [SMART-LLM: Smart Multi-Agent Robot Task Planning using Large Language Models](https://arxiv.org/abs/2309.10062)

**IROS, 2024** · Shyam Sundar Kannan, Vishnunandan L. N. Venkatesh, Byung‐Cheol Min · [PDF](https://arxiv.org/pdf/2309.10062)

<details>
<summary>Research digest</summary>

SMART-LLM drives LLMs with programmatic few-shot prompting, generating multi-robot task plans from high-level instructions through three stages: task decomposition, coalition formation, and task allocation. It also builds a benchmark of instructions in four complexity classes and validates the approach in simulation and real-robot settings.

</details>

### 6. [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://arxiv.org/abs/2204.01691)

**arXiv, 2022** · Michael Ahn, Anthony Brohan, Noah Brown et al. · [PDF](https://arxiv.org/pdf/2204.01691)

<details>
<summary>Research digest</summary>

SayCan uses value functions of pretrained skills to provide real-world affordance grounding for large language models: the LLM contributes task semantic knowledge, while the value functions guarantee physical feasibility of actions; combining the two enables mobile manipulation robots to complete long-horizon abstract natural language instructions in a real kitchen environment.

</details>

### 7. [TravelPlanner: A Benchmark for Real-World Planning with Language Agents](https://arxiv.org/abs/2402.01622)

**arXiv, 2024** · Jian Xie, Kai Zhang, Jiangjie Chen et al. · [PDF](https://arxiv.org/pdf/2402.01622)

<details>
<summary>Research digest</summary>

This paper proposes TravelPlanner, a planning benchmark for language agents, providing a sandbox environment, tools backed by nearly 4 million data records, 1225 curated intents, and reference plans; in evaluation, GPT-4 achieved a success rate of only 0.6%.

</details>

### 8. [Code as Policies: Language Model Programs for Embodied Control](https://arxiv.org/abs/2209.07753)

**ICRA, 2023** · Jacky Liang, Wenlong Huang, Fei Xia et al. · [PDF](https://arxiv.org/pdf/2209.07753)

<details>
<summary>Research digest</summary>

This paper proposes Code as Policies, in which code-generating LLMs, through few-shot prompting, synthesize natural language instructions into robot policy code that calls perception and control APIs to implement reactive and waypoint-trajectory-style policies, demonstrated on multiple real-robot platforms.

</details>

### 9. [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://arxiv.org/abs/2207.05608)

**arXiv, 2022** · Wenlong Huang, Fei Xia, Ted Xiao et al. · [PDF](https://arxiv.org/pdf/2207.05608)

<details>
<summary>Research digest</summary>

This paper studies whether LLMs requiring no additional training can leverage natural language feedback such as success detection, scene descriptions, and human interaction to form an "inner monologue" for closed-loop high-level planning, significantly improving instruction completion rates across three settings: simulated and real tabletop rearrangement, …

</details>

### 10. [Language Models as Zero-Shot Planners: Extracting Actionable Knowledge for Embodied Agents](https://arxiv.org/abs/2201.07207)

**arXiv, 2022** · Wenlong Huang, Pieter Abbeel, Deepak Pathak, Igor Mordatch · [PDF](https://arxiv.org/pdf/2201.07207)

<details>
<summary>Research digest</summary>

This paper explores using a pretrained large language model to zero-shot decompose high-level natural language tasks into executable mid-level plans, and proposes a method for translating plan semantics into environment-acceptable actions given existing demonstrations, significantly improving the executability rate in VirtualHome.

</details>

### 11. [RoCo: Dialectic Multi-Robot Collaboration with Large Language Models](https://arxiv.org/abs/2307.04738)

**ICRA, 2024** · Zhao Mandi, Shreeya Jain, Shuran Song · [PDF](https://arxiv.org/pdf/2307.04738)

<details>
<summary>Research digest</summary>

RoCo equips multiple robots with LLM agents that dialectically discuss task strategies, generate sub-task plans and task-space waypoints for a multi-arm motion planner, and refine them in-context using environment feedback; it introduces RoCoBench, a 6-task benchmark, plus a text-only agent reasoning dataset and real-world human-in-the-loop experiments.

</details>

### 12. [Plan-and-Act: Improving Planning of Agents for Long-Horizon Tasks](https://arxiv.org/abs/2503.09572)

**arXiv, 2025** · Lutfi Eren Erdogan, Nicholas Lee, Sehoon Kim et al. · [PDF](https://arxiv.org/pdf/2503.09572)

<details>
<summary>Research digest</summary>

Proposes the Plan-and-Act framework, which splits an LLM agent into two modules—a planner that generates structured high-level plans and an executor—and trains the planner with a synthetic data method that annotates ground-truth trajectories with feasible plans, achieving SOTA success rates on the WebArena-Lite and WebVoyager web navigation benchmarks.

</details>

[Back to the full list](../README.md)
