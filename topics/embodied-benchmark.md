# Embodied Benchmarks

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Benchmarks, evaluation protocols, simulation suites, and systematic comparisons for embodied navigation and agents.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [NavArena: Automated Construction of Goal-Oriented Navigation Benchmarks from 3D Gaussian Splatting Reconstructions](https://arxiv.org/abs/2609.04602)

**Authors:** Junhui Wang, Wei Yang, Xinyao Li et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.04602)

NavArena automatically converts fixed 3DGS reconstructions into goal-oriented navigation benchmarks: frozen 3DGS renders RGB-D, occupancy cost maps are generated from Gaussian density and height statistics, semantic goals are extracted from open-vocabulary masks, …

### 2. [WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](https://arxiv.org/abs/2611.34130)

**Authors:** Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.34130) · [Code](https://github.com/chuziyuan139/)

WorldPhy evaluates the fine-grained physical plausibility of robot world models: it includes 300 tasks and 12,000 human annotations, trains WorldPhyReward to score along six physical dimensions and an instruction-following dimension, and systematically evaluates 13 frontier world models.

### 3. [JRDB-AVR: An Active Visual Reasoning Benchmark for Embodied Agents in Real-World Environments](https://arxiv.org/abs/2609.35032)

**Authors:** Zhixi Cai, Fucai Ke, Sukai Huang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.35032) · [Code](https://github.com/ControlNet/JRDB-AVR)

An active visual reasoning benchmark built from real JRDB robot data: the agent requests a limited number of observations by timestamp and viewpoint to answer questions, and evaluation examines both the final answer and grounded visual evidence; …

### 4. [OmniEcho: Audio-Visual Spatial Understanding for Omni-Modal Embodied Agents](https://arxiv.org/abs/2609.23407)

**Authors:** Ruixun Liu, Yuxuan Wang, Jiacheng Xie et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.23407) · [Code](https://github.com/PKU-VaLuE-Lab/OmniEcho/tree/main)

This paper proposes the unified benchmark OmniEchoBench, covering 197 real-world scenes and six audio-visual spatial perception and audio-visual-language navigation tasks, and builds the omni-modal model OmniEcho, which integrates FOA spatial audio encoding with a semantic audio pathway, achieving leading perception performance.

### 5. [RSLiveBench-UAV: A Continually Evolving Vision-Language Benchmark for Aerial Spatial Intelligence](https://arxiv.org/abs/2611.14953)

**Authors:** Yue Zhou, Jiawei Liu, Jue Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.14953)

This work builds a continuously evolving aerial spatial intelligence benchmark: real UAV imagery is collected periodically, entity-centric traceable questions are generated and scored with deterministic rules, and 30 general, remote sensing, and embodied models are evaluated on 17 2D/3D/cross-view and reasoning tasks.

### 6. [Beyond Infraction Scores: Failure-Boundary Profiles for Closed-Loop Evaluation of Driving and Robot Navigation Agents](https://arxiv.org/abs/2611.06453)

**Authors:** Milan Bulat, Gino Ardelean, Ellington Kirby
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.06453)

To address the problem that the CARLA driving score conflates conservative stopping with forcing through, this work proposes failure boundary profiling: scenario variants are constructed along a single factor and certified as should-go/should-stop, commitment and competence curves and decision accuracy are estimated, seven driving agents are evaluated, …

### 7. [SpaceAct: Benchmarking 3D Spatial and Temporal Reasoning via Closed-Loop Action and Active Perception](https://arxiv.org/abs/2610.38405)

**Authors:** Chenglong Shi, Zekai Yuan, Yue Song et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.38405)

SpaceAct is an interactive benchmark that evaluates 3D spatiotemporal reasoning of multimodal large models through closed-loop physical actions and active perception. It contains 108 tasks and multiple diagnostic modes, and finds that frontier models are still constrained by 3D visual grounding and action refinement even when given effective plans.

### 8. [Humans in Space: Can MLLMs Construct Human-Centric Spatial Understanding via Active Exocentric Exploration?](https://arxiv.org/abs/2610.34149)

**Authors:** Tianchen Guo, Tengyue Zhang, Chen Cecilia Liu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.34149)

SATE-Bench evaluates MLLMs' visual self-perception and active exocentric exploration using 316 real-world scenes and 2525 multi-round question-answer pairs, finding that mainstream models stop exploring prematurely and are overconfident, and that GRPO rewarding exploration instead reduces accuracy.

### 9. [AirPlayground: Benchmarking Aerial Navigation across Diverse Reconstructed Environments](https://arxiv.org/abs/2610.29699)

**Authors:** Rangya Zhang, Yujing Shang, Zhuoyuan Yu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.29699)

Constructs 94 photorealistic 3DGS environments with aligned collision geometry, automatically collects 94K expert flight demonstrations and 46.5M samples, provides a unified API for training multiple policy paradigms, and evaluates seven baselines in closed loop on seen/unseen environments.

### 10. [HM3D-M3: A Benchmark for Multi-Agent, Multi-Modal, Multi-Object Goal Navigation](https://arxiv.org/abs/2610.20121)

**Authors:** Hongyu Ding, Kanyu Xu, Mingjia Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.20121)

Proposes the HM3D-M3 benchmark, which combines multi-agent, multi-modal, and multi-goal navigation into a single episode: K robots search from dispersed starting points for M open-vocabulary goals specified by category, image, or description, with 1,000 validation episodes, training samples, team-level metrics, and two baselines, plus real-robot deployment.

### 11. [I2O2I-Nav: A Benchmark with a Modular Agent for Long-Horizon Indoor-to-Outdoor-to-Indoor Navigation](https://arxiv.org/abs/2610.18307)

**Authors:** Zhengjie Shu, Wanyu Li, Di Xiao et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.18307)

I2O2I-Nav is a physics simulation benchmark for indoor-outdoor-indoor long-range navigation, covering 20 real composite scenes spanning over 115,000 square meters, with three-level evaluation and stage-conditional metrics, and it proposes MODULAR-Agent, which coordinates frozen policies through completion verification, stage handover, and constrained recovery.

### 12. [LynxScenes: A Large-Scale Real-World Benchmark for Outdoor Wheel-Legged Robot Perception, Navigation, Imagination and Reconstruction](https://arxiv.org/abs/2610.18093)

**Authors:** Jun Tian, Hao Wu, Ruo Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.18093)

LynxScenes is a large-scale real-world dataset collected with the LYNX M20 wheeled-legged robot, containing about 100,000 navigation clips and 3.3 million annotated frames, covering four tasks: instruction-conditioned trajectory prediction, BEV perception, future scene prediction, and multi-view reconstruction.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [Habitat: A Platform for Embodied AI Research](https://arxiv.org/abs/1904.01201)

**Authors:** Manolis Savva, Abhishek Kadian, Oleksandr Maksymets et al.
**Venue / year:** ICCV, 2019
**Links:** [PDF](https://arxiv.org/pdf/1904.01201)

This paper proposes the Habitat platform: a high-performance photorealistic simulator plus a modular algorithm library, supporting training and evaluation of navigation tasks; built on it, the paper re-examines the learning vs. SLAM debate in point-goal navigation and, for the first time, conducts cross-dataset generalization experiments.

### 2. [ProcTHOR: Large-Scale Embodied AI Using Procedural Generation](https://arxiv.org/abs/2206.06994)

**Authors:** Matt Deitke, Eli VanderBilt, Alvaro Herrasti et al.
**Venue / year:** NeurIPS, 2022
**Links:** [PDF](https://arxiv.org/pdf/2206.06994)

ProcTHOR proposes a procedural generation framework for embodied AI environments that can sample virtual houses of arbitrary scale that are diverse and interactive; simple models trained with RGB alone achieve SOTA on 6 navigation, rearrangement, and manipulation benchmarks, with strong zero-shot transfer.

### 3. [Where are we in the search for an Artificial Visual Cortex for Embodied Intelligence?](https://doi.org/10.52202/075280-0031)

**Authors:** Arjun Majumdar, Karmesh Yadav, Sergio Arnaud et al.
**Venue / year:** NeurIPS, 2023

This paper builds CortexBench covering 17 embodied tasks across locomotion, navigation, and manipulation, and systematically evaluates various pretrained visual representations, finding that no model is universally dominant; …

### 4. [OpenEQA: Embodied Question Answering in the Era of Foundation Models](https://doi.org/10.1109/cvpr52733.2024.01560)

**Authors:** Arjun Majumdar, Anurag Ajay, Xiaohan Zhang et al.
**Venue / year:** CVPR, 2024

This paper proposes OpenEQA, the first open-vocabulary embodied question answering benchmark, comprising over 1,600 human-written questions across more than 180 real-world environments. It is the first to unify two settings—episodic memory from smart glasses and active robot exploration—and is paired with an LLM-based automatic evaluation protocol that correlates highly with …

### 5. [Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making](https://doi.org/10.52202/079017-3188)

**Authors:** Feifei Li, Shiyu Zhao, Qineng Wang et al.
**Venue / year:** NeurIPS, 2024

Proposes an embodied agent interface benchmark that uniformly formalizes diverse embodied decision-making tasks involving state and temporal goals, brings four types of LLM modules—goal interpretation, subgoal decomposition, action sequencing, and transition modeling—into a unified interface, …

### 6. [BEHAVIOR: Benchmark for Everyday Household Activities in Virtual, Interactive, and Ecological Environments](https://arxiv.org/abs/2108.03332)

**Authors:** Sanjana Srivastava, Chengshu Li, Michael Lingelbach et al.
**Venue / year:** CoRL, 2022
**Links:** [PDF](https://proceedings.mlr.press/v164/srivastava22a/srivastava22a.pdf)

BEHAVIOR is an embodied AI benchmark comprising 100 daily household activities: it uses a predicate logic language to uniformly describe task initial and goal conditions, and provides progress and efficiency metrics plus 500 real human VR demonstrations; experiments show that existing embodied AI methods struggle with its complexity and realism.

### 7. [RoboTHOR: An Open Simulation-to-Real Embodied AI Platform](https://arxiv.org/abs/2004.06799)

**Authors:** Matt Deitke, Winson Han, Alvaro Herrasti et al.
**Venue / year:** CVPR, 2020
**Links:** [PDF](https://arxiv.org/pdf/2004.06799)

RoboTHOR builds a platform of one-to-one paired simulated and real apartment environments, supports researchers in testing embodied models on real robots remotely, and, for the first time, systematically reveals the significant performance gap of simulation-trained models in real environments through navigation benchmark experiments.

### 8. [Habitat 2.0: Training Home Assistants to Rearrange their Habitat](https://arxiv.org/abs/2106.14405)

**Authors:** Andrew Szot, Alexander Clegg, Eric Undersander et al.
**Venue / year:** arXiv, 2021
**Links:** [PDF](https://arxiv.org/pdf/2106.14405)

Proposes the Habitat 2.0 embodied AI platform: the ReplicaCAD dataset of reconfigurable apartments with articulated objects, a physics simulator running at 850× real-time on 8 GPUs, the home assistant benchmark HAB (tidying, restocking, table setting), and a systematic comparison of large-scale RL versus classical sense-plan-act pipelines on long-horizon household tasks.

### 9. [TEACh: Task-Driven Embodied Agents That Chat](https://doi.org/10.1609/aaai.v36i2.20097)

**Authors:** Aishwarya Padmakumar, Jesse Thomason, Ayush Shrivastava et al.
**Venue / year:** AAAI, 2022

TEACh builds a dataset of more than 3,000 human–human interactive dialogues: a commander with full task knowledge uses natural language to guide a follower to navigate and act in a simulated household environment to complete tasks such as making coffee and preparing breakfast, and based on this it proposes three benchmarks to evaluate initial models' dialogue understanding, …

### 10. [ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks](https://arxiv.org/abs/1912.01734)

**Authors:** Mohit Shridhar, Jesse Thomason, Daniel Gordon et al.
**Venue / year:** CVPR, 2020
**Links:** [PDF](https://arxiv.org/pdf/1912.01734)

ALFRED is an embodied instruction-following benchmark that provides 25,000 natural language instructions and expert demonstrations in an interactive visual environment, requiring agents to combine first-person vision to map high-level goals and low-level instructions into action sequences for completing household tasks.

### 11. [EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents](https://arxiv.org/abs/2502.09560)

**Authors:** Rui Yang, Hanyang Chen, Junyu Zhang et al.
**Venue / year:** arXiv, 2025
**Links:** [PDF](https://arxiv.org/pdf/2502.09560)

Proposes EmbodiedBench, a comprehensive benchmark for vision-driven embodied agents, comprising four environments, 1128 tasks, and six capability subsets; it systematically evaluates 24 mainstream MLLMs, with the best model GPT-4o averaging only 28.9% on low-level tasks.

### 12. [PhysBench: Benchmarking and Enhancing Vision-Language Models for Physical World Understanding](https://arxiv.org/abs/2501.16411)

**Authors:** Wei Chow, Jiageng Mao, Boyi Li et al.
**Venue / year:** ICLR, 2025
**Links:** [PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/f38cb4cf9a5eaa92b3cfa481832719c6-Paper-Conference.pdf)

PhysBench constructs a benchmark with 10,002 video-image-text data items, evaluating the physical world understanding of 75 VLMs across four domains (object attributes, relations, scene understanding, and physical dynamics), 19 subcategories, and 8 capability dimensions, finding that they generally lack physical knowledge and priors; …

[Back to the full list](../README.md)
