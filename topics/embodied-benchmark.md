# Embodied Benchmarks

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Benchmarks, evaluation protocols, simulation suites, and systematic comparisons for embodied navigation and agents.

**12 recent · 12 classic** · Data snapshot: 2026-12-10

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [DisasterWorld: A Benchmark for Survivor Search in Immediate Post-Disaster Response](https://arxiv.org/abs/2612.06219)

**arXiv preprint, 2026** · Krrish Jain, Muyang Yan, Steven Brewer et al. · [PDF](https://arxiv.org/pdf/2612.06219)

<details>
<summary>Research digest</summary>

DisasterWorld is a benchmark for multi-robot, multi-target survivor search during immediate post-disaster response, providing 120 procedurally generated environments across two localities, four disaster types, and three damage levels, with physics-settled debris, exact ground truth, and time-sensitive evaluation under a fixed mission budget.

</details>

### 2. [WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130)

**arXiv preprint, 2026** · Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang et al. · [PDF](https://arxiv.org/pdf/2611.34130) · [Code](https://github.com/chuziyuan139/)

<details>
<summary>Research digest</summary>

WorldPhy evaluates the fine-grained physical plausibility of robot world models: it includes 300 tasks and 12,000 human annotations, trains WorldPhyReward to score along six physical dimensions and an instruction-following dimension, and systematically evaluates 13 frontier world models.

</details>

### 3. [JRDB-AVR: An Active Visual Reasoning Benchmark for Embodied Agents in Real-World Environments](https://arxiv.org/abs/2609.35032)

**arXiv preprint, 2026** · Zhixi Cai, Fucai Ke, Sukai Huang et al. · [PDF](https://arxiv.org/pdf/2609.35032) · [Code](https://github.com/ControlNet/JRDB-AVR)

<details>
<summary>Research digest</summary>

An active visual reasoning benchmark built from real JRDB robot data: the agent requests a limited number of observations by timestamp and viewpoint to answer questions, and evaluation examines both the final answer and grounded visual evidence; …

</details>

### 4. [OmniEcho: Audio-Visual Spatial Understanding for Omni-Modal Embodied Agents](https://arxiv.org/abs/2609.23407)

**arXiv preprint, 2026** · Ruixun Liu, Yuxuan Wang, Jiacheng Xie et al. · [PDF](https://arxiv.org/pdf/2609.23407) · [Code](https://github.com/PKU-VaLuE-Lab/OmniEcho/tree/main)

<details>
<summary>Research digest</summary>

This paper proposes the unified benchmark OmniEchoBench, covering 197 real-world scenes and six audio-visual spatial perception and audio-visual-language navigation tasks, and builds the omni-modal model OmniEcho, which integrates FOA spatial audio encoding with a semantic audio pathway, achieving leading perception performance.

</details>

### 5. [FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments](https://arxiv.org/abs/2612.12106)

**arXiv preprint, 2026** · Shengding Liu, Bangguo Yu, Jie Ma et al. · [PDF](https://arxiv.org/pdf/2612.12106)

<details>
<summary>Research digest</summary>

FireNav is the first physics-grounded benchmark for cooperative multi-agent navigation in dynamic indoor fires: FireWorld converts static 3D scenes into reproducible, hazard-coupled fire environments, yielding 1,623 ObjectNav/PersonNav episodes over 36 scenes, a hazard-aware cooperative navigation framework with standardized evaluation protocols, and quadruped deployments.

</details>

### 6. [Do Navigation VLA Models Ground What They Are Told? An Empirical Audit of Landmark-Vision Alignment in VLN](https://arxiv.org/abs/2611.36423)

**arXiv preprint, 2026** · Josh Qixuan Sun, Xiaoying Xing, Yurun Chen et al. · [PDF](https://arxiv.org/pdf/2611.36423)

<details>
<summary>Research digest</summary>

LandMarkVLN is a 7,228-sample evaluation dataset built from VLN benchmarks, pairing instructions, landmark phrases, same-instance masks, and reference actions. Using it, the authors audit eight navigation VLA models via attribution-based vision-action analysis and matched visual interventions, …

</details>

### 7. [Seeking in Space: Benchmarking Purposeful Active Exploration of Vision-Language Models for Spatial Reasoning](https://arxiv.org/abs/2611.31215)

**arXiv preprint, 2026** · Xiwei Liu, Yulong Li, Xuhui Li et al. · [PDF](https://arxiv.org/pdf/2611.31215)

<details>
<summary>Research digest</summary>

ActSpace-Bench evaluates purposeful active exploration of vision-language models across 994 questions in 72 real-scanned indoor scenes, where models navigate from a single view to gather evidence before answering spatial questions, compared against same-budget random walks and oracle routes over 23 VLMs.

</details>

### 8. [RSLiveBench-UAV: A Continually Evolving Vision-Language Benchmark for Aerial Spatial Intelligence](https://arxiv.org/abs/2611.14953)

**arXiv preprint, 2026** · Yue Zhou, Jiawei Liu, Jue Chen et al. · [PDF](https://arxiv.org/pdf/2611.14953)

<details>
<summary>Research digest</summary>

This work builds a continuously evolving aerial spatial intelligence benchmark: real UAV imagery is collected periodically, entity-centric traceable questions are generated and scored with deterministic rules, and 30 general, remote sensing, and embodied models are evaluated on 17 2D/3D/cross-view and reasoning tasks.

</details>

### 9. [Beyond Infraction Scores: Failure-Boundary Profiles for Closed-Loop Evaluation of Driving and Robot Navigation Agents](https://arxiv.org/abs/2611.06453)

**arXiv preprint, 2026** · Milan Bulat, Gino Ardelean, Ellington Kirby · [PDF](https://arxiv.org/pdf/2611.06453)

<details>
<summary>Research digest</summary>

To address the problem that the CARLA driving score conflates conservative stopping with forcing through, this work proposes failure boundary profiling: scenario variants are constructed along a single factor and certified as should-go/should-stop, commitment and competence curves and decision accuracy are estimated, seven driving agents are evaluated, …

</details>

### 10. [SpaceAct: Benchmarking 3D Spatial and Temporal Reasoning via Closed-Loop Action and Active Perception](https://arxiv.org/abs/2610.38405)

**arXiv preprint, 2026** · Chenglong Shi, Zekai Yuan, Yue Song et al. · [PDF](https://arxiv.org/pdf/2610.38405)

<details>
<summary>Research digest</summary>

SpaceAct is an interactive benchmark that evaluates 3D spatiotemporal reasoning of multimodal large models through closed-loop physical actions and active perception. It contains 108 tasks and multiple diagnostic modes, and finds that frontier models are still constrained by 3D visual grounding and action refinement even when given effective plans.

</details>

### 11. [Humans in Space: Can MLLMs Construct Human-Centric Spatial Understanding via Active Exocentric Exploration?](https://arxiv.org/abs/2610.34149)

**arXiv preprint, 2026** · Tianchen Guo, Tengyue Zhang, Chen Cecilia Liu et al. · [PDF](https://arxiv.org/pdf/2610.34149)

<details>
<summary>Research digest</summary>

SATE-Bench evaluates MLLMs' visual self-perception and active exocentric exploration using 316 real-world scenes and 2525 multi-round question-answer pairs, finding that mainstream models stop exploring prematurely and are overconfident, and that GRPO rewarding exploration instead reduces accuracy.

</details>

### 12. [AirPlayground: Benchmarking Aerial Navigation across Diverse Reconstructed Environments](https://arxiv.org/abs/2610.29699)

**arXiv preprint, 2026** · Rangya Zhang, Yujing Shang, Zhuoyuan Yu et al. · [PDF](https://arxiv.org/pdf/2610.29699)

<details>
<summary>Research digest</summary>

Constructs 94 photorealistic 3DGS environments with aligned collision geometry, automatically collects 94K expert flight demonstrations and 46.5M samples, provides a unified API for training multiple policy paradigms, and evaluates seven baselines in closed loop on seen/unseen environments.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [Habitat: A Platform for Embodied AI Research](https://arxiv.org/abs/1904.01201)

**ICCV, 2019** · Manolis Savva, Abhishek Kadian, Oleksandr Maksymets et al. · [PDF](https://arxiv.org/pdf/1904.01201)

<details>
<summary>Research digest</summary>

This paper proposes the Habitat platform: a high-performance photorealistic simulator plus a modular algorithm library, supporting training and evaluation of navigation tasks; built on it, the paper re-examines the learning vs. SLAM debate in point-goal navigation and, for the first time, conducts cross-dataset generalization experiments.

</details>

### 2. [ProcTHOR: Large-Scale Embodied AI Using Procedural Generation](https://arxiv.org/abs/2206.06994)

**NeurIPS, 2022** · Matt Deitke, Eli VanderBilt, Alvaro Herrasti et al. · [PDF](https://arxiv.org/pdf/2206.06994)

<details>
<summary>Research digest</summary>

ProcTHOR proposes a procedural generation framework for embodied AI environments that can sample virtual houses of arbitrary scale that are diverse and interactive; simple models trained with RGB alone achieve SOTA on 6 navigation, rearrangement, and manipulation benchmarks, with strong zero-shot transfer.

</details>

### 3. [Where are we in the search for an Artificial Visual Cortex for Embodied Intelligence?](https://doi.org/10.52202/075280-0031)

**NeurIPS, 2023** · Arjun Majumdar, Karmesh Yadav, Sergio Arnaud et al.

<details>
<summary>Research digest</summary>

This paper builds CortexBench covering 17 embodied tasks across locomotion, navigation, and manipulation, and systematically evaluates various pretrained visual representations, finding that no model is universally dominant; …

</details>

### 4. [OpenEQA: Embodied Question Answering in the Era of Foundation Models](https://doi.org/10.1109/cvpr52733.2024.01560)

**CVPR, 2024** · Arjun Majumdar, Anurag Ajay, Xiaohan Zhang et al.

<details>
<summary>Research digest</summary>

This paper proposes OpenEQA, the first open-vocabulary embodied question answering benchmark, comprising over 1,600 human-written questions across more than 180 real-world environments. It is the first to unify two settings—episodic memory from smart glasses and active robot exploration—and is paired with an LLM-based automatic evaluation protocol that correlates highly with …

</details>

### 5. [Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making](https://doi.org/10.52202/079017-3188)

**NeurIPS, 2024** · Feifei Li, Shiyu Zhao, Qineng Wang et al.

<details>
<summary>Research digest</summary>

Proposes an embodied agent interface benchmark that uniformly formalizes diverse embodied decision-making tasks involving state and temporal goals, brings four types of LLM modules—goal interpretation, subgoal decomposition, action sequencing, and transition modeling—into a unified interface, …

</details>

### 6. [BEHAVIOR: Benchmark for Everyday Household Activities in Virtual, Interactive, and Ecological Environments](https://arxiv.org/abs/2108.03332)

**CoRL, 2022** · Sanjana Srivastava, Chengshu Li, Michael Lingelbach et al. · [PDF](https://proceedings.mlr.press/v164/srivastava22a/srivastava22a.pdf)

<details>
<summary>Research digest</summary>

BEHAVIOR is an embodied AI benchmark comprising 100 daily household activities: it uses a predicate logic language to uniformly describe task initial and goal conditions, and provides progress and efficiency metrics plus 500 real human VR demonstrations; experiments show that existing embodied AI methods struggle with its complexity and realism.

</details>

### 7. [RoboTHOR: An Open Simulation-to-Real Embodied AI Platform](https://arxiv.org/abs/2004.06799)

**CVPR, 2020** · Matt Deitke, Winson Han, Alvaro Herrasti et al. · [PDF](https://arxiv.org/pdf/2004.06799)

<details>
<summary>Research digest</summary>

RoboTHOR builds a platform of one-to-one paired simulated and real apartment environments, supports researchers in testing embodied models on real robots remotely, and, for the first time, systematically reveals the significant performance gap of simulation-trained models in real environments through navigation benchmark experiments.

</details>

### 8. [Habitat 2.0: Training Home Assistants to Rearrange their Habitat](https://arxiv.org/abs/2106.14405)

**arXiv, 2021** · Andrew Szot, Alexander Clegg, Eric Undersander et al. · [PDF](https://arxiv.org/pdf/2106.14405)

<details>
<summary>Research digest</summary>

Proposes the Habitat 2.0 embodied AI platform: the ReplicaCAD dataset of reconfigurable apartments with articulated objects, a physics simulator running at 850× real-time on 8 GPUs, the home assistant benchmark HAB (tidying, restocking, table setting), and a systematic comparison of large-scale RL versus classical sense-plan-act pipelines on long-horizon household tasks.

</details>

### 9. [TEACh: Task-Driven Embodied Agents That Chat](https://doi.org/10.1609/aaai.v36i2.20097)

**AAAI, 2022** · Aishwarya Padmakumar, Jesse Thomason, Ayush Shrivastava et al.

<details>
<summary>Research digest</summary>

TEACh builds a dataset of more than 3,000 human–human interactive dialogues: a commander with full task knowledge uses natural language to guide a follower to navigate and act in a simulated household environment to complete tasks such as making coffee and preparing breakfast, and based on this it proposes three benchmarks to evaluate initial models' dialogue understanding, …

</details>

### 10. [ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks](https://arxiv.org/abs/1912.01734)

**CVPR, 2020** · Mohit Shridhar, Jesse Thomason, Daniel Gordon et al. · [PDF](https://arxiv.org/pdf/1912.01734)

<details>
<summary>Research digest</summary>

ALFRED is an embodied instruction-following benchmark that provides 25,000 natural language instructions and expert demonstrations in an interactive visual environment, requiring agents to combine first-person vision to map high-level goals and low-level instructions into action sequences for completing household tasks.

</details>

### 11. [EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents](https://arxiv.org/abs/2502.09560)

**arXiv, 2025** · Rui Yang, Hanyang Chen, Junyu Zhang et al. · [PDF](https://arxiv.org/pdf/2502.09560)

<details>
<summary>Research digest</summary>

Proposes EmbodiedBench, a comprehensive benchmark for vision-driven embodied agents, comprising four environments, 1128 tasks, and six capability subsets; it systematically evaluates 24 mainstream MLLMs, with the best model GPT-4o averaging only 28.9% on low-level tasks.

</details>

### 12. [PhysBench: Benchmarking and Enhancing Vision-Language Models for Physical World Understanding](https://arxiv.org/abs/2501.16411)

**ICLR, 2025** · Wei Chow, Jiageng Mao, Boyi Li et al. · [PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/f38cb4cf9a5eaa92b3cfa481832719c6-Paper-Conference.pdf)

<details>
<summary>Research digest</summary>

PhysBench constructs a benchmark with 10,002 video-image-text data items, evaluating the physical world understanding of 75 VLMs across four domains (object attributes, relations, scene understanding, and physical dynamics), 19 subcategories, and 8 capability dimensions, finding that they generally lack physical knowledge and priors; …

</details>

[Back to the full list](../README.md)
