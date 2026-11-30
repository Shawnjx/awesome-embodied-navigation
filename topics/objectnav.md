# ObjectNav

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Object-goal navigation: finding a specified object or instance in indoor and outdoor environments from semantic or visual goals.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [CSG-Nav: Confidence-Aware Semantic-Geometric Fusion for Robust Exploration and Accurate Zero-Shot Object-Goal Navigation](https://arxiv.org/abs/2611.11978)

**Authors:** Shoubin Chen, Rui Xu, Zehao Wu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.11978)

CSG-Nav addresses zero-shot object navigation through confidence-aware semantic-geometric fusion: combining open-vocabulary detection, scene relation reasoning, and depth-based 3D localization to suppress directional hallucination and unreliable stopping, achieving up to 71.6% success rate on HM3D/MP3D with real-robot deployment.

### 2. [CPNav: Calibrated Vision-Language Navigation for Object-Goal Search in Unseen Environments](https://arxiv.org/abs/2611.10366)

**Authors:** Qizhao Chen, Yuanhong Zeng, Shoh Nishino, Anushri Dixit
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.10366) · [Code](https://github.com/practice-lab-ucla/CPnav)

CPNav proposes a map-free object goal navigation framework that combines collision-aware planning with VLM action scoring calibrated via conformal prediction, significantly improving SR and SPL in AI Habitat simulation and real-robot deployment.

### 3. [SOR-Nav: Search or Relocate? Context-Gated Exploration and Cross-Region Relocation for Object Navigation](https://arxiv.org/abs/2609.34707)

**Authors:** Yuan Ji, Zirui Li, Yuxin Cai et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.34707)

SOR-Nav is a hierarchical object-goal navigation system: a semantic exploration layer accumulates persistent 3D object clusters and organizes them into a cluster decision graph, while a context-gated LLM supervisor decides whether to continue the current contextual search or relocate across regions. …

### 4. [ERA: Error-Resistant Autonomous Object Navigation with Predicted Depth](https://arxiv.org/abs/2611.17730)

**Authors:** Shunyang Huang, Shuo Wang, Wenyuan Xie et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.17730)

ERA is a training-free goal navigation system that replaces depth sensors with depth predicted from RGB images and poses, resists error accumulation through a revisable occupancy map and reachable-viewpoint exploration, ranks first among training-free, depth-sensor-free methods on three benchmarks, and has been deployed on a real robot.

### 5. [HGWM: Hierarchical Graph-Guided World Model for Zero-Shot Object Navigation via Graph Matching](https://arxiv.org/abs/2610.32554)

**Authors:** I-tak Ieong, Hao Tang
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.32554)

HGWM is a hierarchical graph-guided world model for zero-shot object navigation combining a category-conditioned room-anchor prior with persistent spatial-semantic memory: a coarse VLM stage scores candidate headings, a fine stage matches observed objects and relations to the goal prior, and phase-dependent fusion with an LLM recommendation guides navigation, …

### 6. [Have You Seen It Clearly? Uncertainty-Guided Belief Refinement for Zero-Shot Object Navigation](https://arxiv.org/abs/2610.15375)

**Authors:** Jingzhi Huang, Junkai Huang, Yuhang Peng et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.15375)

For zero-shot object navigation, proposes an uncertainty-guided belief map, RefBeliefMap, which distinguishes target-location belief from uncertainty in spatial-semantic evidence, and jointly evaluates frontiers and historical points by combining target potential, information gain, and navigation cost to coordinate exploration and revisiting.

### 7. [LERR-Nav: Learning to Coordinate Exploration, Recovery, and Reminiscing for Object Navigation](https://arxiv.org/abs/2610.15362)

**Authors:** Jingzhi Huang, Junkai Huang, Yuhang Peng et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.15362)

LERR-Nav targets object navigation in unknown environments, using a learned high-level VLM policy to coordinate four types of strategies—value-guided and LLM-guided exploration, stagnation recovery, and memory recall—supported by an execution memory and two-stage curriculum fine-tuning, achieving SOTA on HM3D and MP3D.

### 8. [MarvisNav: Making Memory Visible on Route Choices for Zero-Shot Object Navigation](https://arxiv.org/abs/2610.06510)

**Authors:** Jincheng Wang, Chi Pui Chan, Wei Zeng et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.06510)

MarvisNav visualizes exploration memory as route choice: it projects topological-map candidate nodes and exploration states onto a first-person view, allowing the VLM to jointly evaluate goal relevance and exploration history without post-hoc fusion, achieving SOTA on HM3D and validated on real robots.

### 9. [OmniNav: Robust Long-Horizon Target Navigation in Dynamic Environments](https://arxiv.org/abs/2609.08159)

**Authors:** Yujie Tang, Meiling Wang, Jinhao Jiang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.08159)

OmniNav formulates long-horizon target navigation as continual inference over a factorized task-state posterior, combining updatable 3D scene memory, Bayesian belief revision, and interaction-feasible endpoint selection, achieving the best success rates on ObjectNav and instance navigation benchmarks and on real robots.

### 10. [Improve How You Improve: Recursive Policy Self-Improvement for Zero-Shot Open-Vocabulary Multi-Object Navigation](https://arxiv.org/abs/2611.23774)

**Authors:** Yang Li, Ziju Han, Aming WU et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.23774)

Proposes RPSI-Nav, a recursive policy self-improvement framework for zero-shot open-vocabulary multi-object navigation: it simultaneously revises the navigation program and its rewriting mechanism, actively acquires diagnostic viewpoints, inherits programs and spatial memory across goals, and is validated by benchmark and real-robot experiments.

### 11. [Decide Before You Move: Diffusion-Generated Search Reference for Zero-Shot Open-Vocabulary Object Navigation in Semi-Static Environments](https://arxiv.org/abs/2611.15093)

**Authors:** Yuxuan Feng, Fujing Xie, Sören Schwertfeger, Hermann Blum
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.15093)

PreNav targets zero-shot open-vocabulary object navigation in semi-static environments, generating a global search reference once before movement: an LLM converts object–furniture co-occurrence into a spatial prior, a diffusion model combines persistent structures to generate banded centerlines, and the robot detects and approaches the target along the lines.

### 12. [CLOSER: Evidence-Aware Active Visual Verification for Embodied Object-Goal Navigation](https://arxiv.org/abs/2610.28476)

**Authors:** Pengying Wu, Mingye Jiang, Yunze Hu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.28476)

CLOSER treats ObjectNav stopping as closed-loop evidence acquisition: a fine-tuned VLM labels each tracked view of a candidate as target, non-target, or uncertain, a diversity gate selects and fuses complementary views, and a diffusion policy actively approaches ambiguous candidates until the decision is decisive, lifting SR and SPL on Gibson and HM3D.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [VLFM: Vision-Language Frontier Maps for Zero-Shot Semantic Navigation](https://arxiv.org/abs/2312.03275)

**Authors:** Naoki Yokoyama, Sehoon Ha, Dhruv Batra et al.
**Venue / year:** ICRA, 2024
**Links:** [PDF](https://arxiv.org/pdf/2312.03275)

Zero-shot semantic navigation method: frontiers are identified from a depth occupancy map, a pretrained vision-language model generates a language-aligned value map from RGB, and the frontier most likely to yield the target is selected; it achieves SOTA on ObjectNav across three datasets and is deployed on a real Spot robot.

### 2. [L3MVN: Leveraging Large Language Models for Visual Target Navigation](https://doi.org/10.1109/iros55552.2023.10342512)

**Authors:** Bangguo Yu, Hamidreza Kasaei, Ming Cao
**Venue / year:** IROS, 2023

L3MVN leverages the object and layout commonsense of large language models to select, from a semantic map, the frontier most relevant to the target as a long-term goal, and proposes zero-shot and feed-forward paradigms to guide exploration; it significantly outperforms existing map-based methods on Gibson and HM3D and is validated on a real robot.

### 3. [ZSON: Zero-Shot Object-Goal Navigation Using Multimodal Goal Embeddings](https://doi.org/10.52202/068431-2343)

**Authors:** Arjun Majumdar, Gunjan Aggarwal, Bhavika Devnani et al.
**Venue / year:** NeurIPS, 2022

Proposes a zero-shot ObjectNav method: first train a semantic navigation agent via image-goal navigation (ImageNav) in unlabeled 3D environments, then project language goals into a multimodal semantic embedding space shared with image goals, enabling open-world targets to be found from free-form text, improving over existing zero-shot methods by 4.2%–20.0% on Gibson/HM3D/MP3D.

### 4. [SG-Nav: Online 3D Scene Graph Prompting for LLM-based Zero-shot Object Navigation](https://doi.org/10.52202/079017-0171)

**Authors:** Hang Yin, Xiuwei Xu, Zhenyu Wu et al.
**Venue / year:** NeurIPS, 2024

SG-Nav represents the observed environment with an online 3D scene graph, prompts an LLM with hierarchical chain-of-thought to reason about the target location along graph nodes and edges, and corrects errors with a re-perception mechanism, surpassing zero-shot SOTA in SR by over 10% on MP3D, HM3D, and RoboTHOR.

### 5. [Object Goal Navigation using Goal-Oriented Semantic Exploration](https://arxiv.org/abs/2007.00643)

**Authors:** Devendra Singh Chaplot, Dhiraj Gandhi, Abhinav Gupta, Ruslan Salakhutdinov
**Venue / year:** arXiv, 2020
**Links:** [PDF](https://arxiv.org/pdf/2007.00643)

Proposes a modular goal-oriented semantic exploration system: it builds an episodic semantic map and, conditioned on the target category, exploits semantic priors on the relative layout of objects to efficiently explore unknown environments, outperforming end-to-end and map-based baselines, winning the CVPR-2020 Habitat ObjectNav Challenge, …

### 6. [Visual Representations for Semantic Target Driven Navigation](https://arxiv.org/abs/1805.06066)

**Authors:** Arsalan Mousavian, Alexander Toshev, Marek Fišer et al.
**Venue / year:** ICRA, 2019
**Links:** [PDF](https://arxiv.org/pdf/1805.06066)

The paper studies visual representations for semantic goal navigation: it uses semantic segmentation and detection masks as observation inputs and learns navigation policies with deep networks, requiring no metric semantic maps or explicit planning; it supports joint training on simulated and real data and achieves a 54% success rate on a real dataset.

### 7. [Navigating to objects in the real world](https://doi.org/10.1126/scirobotics.adf6991)

**Authors:** Théophile Gervet, Soumith Chintala, Dhruv Batra et al.
**Venue / year:** Science Robotics, 2023

Systematically compares the real-robot performance of classical, modular, and end-to-end object navigation methods in six real homes: the modular approach reaches about 90% success rate, end-to-end drops from 77% in simulation to 23% in the real world due to the image domain gap, and the paper identifies key shortcomings of simulators as evaluation benchmarks.

### 8. [Visual Language Maps for Robot Navigation](https://arxiv.org/abs/2210.05714)

**Authors:** Chenguang Huang, Oier Mees, Andy Zeng, Wolfram Burgard
**Venue / year:** ICRA, 2023
**Links:** [PDF](https://arxiv.org/pdf/2210.05714)

Proposes VLMaps: pretrained vision-language features are fused directly into a 3D reconstruction of the environment, forming a spatial map indexable by natural language; the robot builds it autonomously through standard exploration without additional annotation, …

### 9. [NoMaD: Goal Masked Diffusion Policies for Navigation and Exploration](https://arxiv.org/abs/2310.07896)

**Authors:** Ajay Sridhar, Dhruv Shah, Catherine Glossop, Sergey Levine
**Venue / year:** ICRA, 2024
**Links:** [PDF](https://arxiv.org/pdf/2310.07896)

NoMaD proposes a single Transformer diffusion policy that uses goal masking to unify goal-directed navigation and goal-agnostic exploration, achieving better navigation performance and a lower collision rate with a smaller model on real-world mobile robots.

### 10. [ESC: Exploration with Soft Commonsense Constraints for Zero-shot Object Navigation](https://arxiv.org/abs/2301.13166)

**Authors:** Kaiwen Zhou, Kaizhi Zheng, Connor Pryor et al.
**Venue / year:** arXiv, 2023
**Links:** [PDF](https://arxiv.org/pdf/2301.13166)

ESC is a zero-shot object navigation method: it uses a pretrained vision-language model for open-world prompt grounding, uses a commonsense language model to reason about rooms and objects, and converts commonsense into soft logic predicates to guide exploration, substantially outperforming baselines on MP3D, HM3D, and RoboTHOR.

### 11. [Habitat Synthetic Scenes Dataset (HSSD-200): An Analysis of 3D Scene Scale and Realism Tradeoffs for ObjectGoal Navigation](https://arxiv.org/abs/2306.11290)

**Authors:** Mukul Khanna, Yongsen Mao, Hanxiao Jiang et al.
**Venue / year:** CVPR, 2024
**Links:** [PDF](https://arxiv.org/pdf/2306.11290)

Proposes the HSSD-200 dataset, containing 211 highly realistic indoor scenes and 18,656 real object models, for ObjectGoal navigation; finds that returns from scale saturate rapidly, realism is more critical, and a small dataset surpasses ten-thousand-scale data in zero-shot generalization.

### 12. [SOON: Scenario Oriented Object Navigation with Graph-based Exploration](https://arxiv.org/abs/2103.17138)

**Authors:** Fengda Zhu, Xiwen Liang, Yi Zhu et al.
**Venue / year:** CVPR, 2021
**Links:** [PDF](https://arxiv.org/pdf/2103.17138)

Proposes the SOON task: an agent locates a target object in a 3D environment from an arbitrary starting point based on a language scene description; proposes GBE, a graph-based exploration method that models navigation states as graphs, and constructs the large-scale benchmark FAO; experiments on FAO and R2R outperform multiple SOTA methods.

[Back to the full list](../README.md)
