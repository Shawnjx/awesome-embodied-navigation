# Ground VLN

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Vision-and-language navigation for ground agents, including instruction following, route alignment, and embodied dialogue.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [Navigent: A Geometry-Grounded Agentic Framework for Vision Language Navigation](https://arxiv.org/abs/2611.34249)

**Authors:** Xinyu Zhou, 蔡维仁, Yitong Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.34249) · [Code](https://github.com/MarsLab-Navigent/Navigent)

Navigent attaches a geometric execution critic (GEC) on top of a frozen MLLM to verify the consistency of actions-displacements and landmark world coordinates; upon deviation it interrupts for re-observation or node recovery, reaching 84.0%/86.0% SR on the R2R-CE/RxR-CE validation sets.

### 2. [NavGPT-3: Harnessing Context in a Hierarchical Navigation Runtime](https://arxiv.org/abs/2610.10787)

**Authors:** Gengze Zhou, Yicong Hong, Jiazhao Zhang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.10787)

NavGPT-3 proposes an OS-like hierarchical navigation runtime that threads reasoning, action, and monitoring to schedule an LLM and a VLA action policy, supporting interrupt-based switching and rapid reaction, setting new SOTA on R2R-CE/RxR-CE and matching human performance for the first time.

### 3. [One MLLM, One Call: Efficient Zero-Shot Vision-and-Language Navigation via Spatial-Aware Waypoints](https://arxiv.org/abs/2609.06476)

**Authors:** Shiqi Pan, Qi Zheng, Hanqin Sun et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.06476) · [Code](https://github.com/kkpsq/O2C-Nav-Code)

Proposes O2C-Nav, a zero-shot VLN-CE framework that calls an MLLM only once per step, projects history-aware candidate waypoints as image markers for the MLLM to select, and generates collision-free paths with an FMM planner, outperforming existing zero-shot methods on R2R-CE and RxR-CE.

### 4. [LookStep: Efficient Vision-Language Navigation with Linguistic Foresight and Event Driven Memory](https://arxiv.org/abs/2609.02350)

**Authors:** Kun-Yang Yu, Yingzhe Li, Hongyu Xu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.02350) · [Code](https://github.com/kunyang-YU/LookStep)

LookStep combines language-centered future state modeling with event-driven rolling memory. It uses language labels to generate coarse-grained navigation progress and future states of candidate actions, autonomously decides which observations are written into limited memory, and achieves a 49.7% success rate on R2R-CE Val-Unseen while saving data and memory.

### 5. [GlanceNav: Efficient Vision-and-Language Navigation with Streaming Memory and Counterfactual Rewind](https://arxiv.org/abs/2611.30900)

**Authors:** Anh Dao, Quan-Dung Pham, Danh Vinh Le et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.30900)

GlanceNav, a streaming VLN navigator on a hybrid MLLM, encodes each frame once with a Gated DeltaNet recurrent state plus keyframe bank for constant per-step cost, and uses Counterfactual Rewind RL to credit decisions by outcome changes, reaching 71.9% and 73.6% SR on R2R-CE and RxR-CE val-unseen.

### 6. [NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation](https://arxiv.org/abs/2611.27499)

**Authors:** Guangzhao Dai, Guoxin Lian, Shuo Wang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.27499)

NavRSI is a harness-centric recursive self-improvement framework for VLN with frozen LLMs: a designer agent iteratively rewrites the navigation harness from closed-loop trajectories and failure diagnostics while co-evolving accumulated experience, reaching 85.64% SR on R2R-CE val-unseen with GPT-6-Astra and generalizing to RxR-CE, NavRAG-CE, and a real humanoid robot.

### 7. [Remember, Replay, Adapt: Learning from Past Experience in Online Vision-and-Language Navigation](https://arxiv.org/abs/2611.19901)

**Authors:** Chenhao Ding, Jizhou Han, Lixin Xiu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.19901)

Proposes R2A, an online VLN adaptation framework that uses episodic memory to retain success/failure experiences and retrieves historical feedback by instruction, anchoring to a frozen pretrained policy to reinforce successes, suppress failures, and constrain drift, with gains on three benchmarks and five backbones.

### 8. [See What I Need, Dream What I Want: A Navigation Foundation Model on a Self-Constructed Representation Space](https://arxiv.org/abs/2610.31762)

**Authors:** Jiawei Chen, Yinxi Wang, Zihan Yang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.31762)

RepresentNav is a navigation foundation model that learns a self-constructed representation space over full-depth features of multiple vision foundation models and, via a JEPA-style latent 'dream' predicting the scene a moment ahead, sets new state of the art on VLNVerse, VLN-CE R2R, EVT-Bench, and point-goal benchmarks, and transfers to a physical robot.

### 9. [ReInsVLN: Revisiting Historical Evidence for Training-Free Vision-and-Language Navigation](https://arxiv.org/abs/2610.26545)

**Authors:** Siwei Cheng, Hao Wu, Zitong Qi et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.26545)

The paper introduces ReInsBench, a diagnostic benchmark for history utilization in VLN, and ReInsVLN, a training-free framework that equips frozen navigators with coverage- and instruction-aware visual compression and forgetting-inspired history reminders, improving R2R Val-Unseen success rates while reducing prefill latency and KV cache memory, …

### 10. [SimpleVLN: Towards Simple and Frontier Vision-Language Navigation](https://arxiv.org/abs/2610.23203)

**Authors:** Lingyi Hong, Weiren Cai, Jiayu Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.23203)

SimpleVLN does not modify the MLLM architecture, modeling navigation with single-turn decision-making, fixed-budget memory, and action chunking, and combines demonstration and DAgger data with progressive imitation-to-reinforcement training, substantially surpassing existing methods on R2R-CE and RxR-CE.

### 11. [Data-Centric Recursive Self-Improvement for Navigation via Policy-Synchronized Language-Action Dual Bootstrapping](https://arxiv.org/abs/2610.15782)

**Authors:** Songze Li, Haoming Gu, Ziyang Gong et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.15782)

RSI-Nav unifies instruction following and instruction generation in a single model, processing unlabeled trajectories in segments: it generates instructions, verifies them through execution, filters samples, and self-updates in real time, so that supervision evolves along with the policy, achieving success rates of 68.6% and 72.4% on R2R-CE/RxR-CE respectively.

### 12. [GuidedNav: Shaping Vision-Language Navigation Representations through Pre-action Attention and Spatial Guidance](https://arxiv.org/abs/2610.13122)

**Authors:** Jingyu Guo, Jiaxin Huang, Chengxing Lin et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.13122)

GuidedNav proposes a training-time guidance framework that uses subtask and landmark guidance to direct pre-action attention to the current instruction segment and relevant visual regions, and uses spatial guidance to align internal representations with geometric features, setting new state-of-the-art results for monocular RGB policies on R2R-CE and RxR-CE.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments](https://arxiv.org/abs/1904.10151)

**Authors:** Yuankai Qi, Qi Wu, Peter Anderson et al.
**Venue / year:** CVPR, 2020
**Links:** [PDF](https://arxiv.org/pdf/1904.10151) · [Code](https://github.com/YuankaiQi/REVERIE)

Proposes the REVERIE dataset, which requires an agent to navigate in unseen real-world indoor environments based on natural language instructions and locate a specified object; existing VLN and referring-expression models perform poorly, and an interactive Navigator-Pointer strong baseline is also proposed.

### 2. [NavGPT: Explicit Reasoning in Vision-and-Language Navigation with Large Language Models](https://doi.org/10.1609/aaai.v38i7.28597)

**Authors:** Gengze Zhou, Yicong Hong, Qi Wu
**Venue / year:** AAAI, 2024
**Links:** [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/28597/29161) · [Code](https://github.com/GengzeZhou/NavGPT)

NavGPT is a purely LLM-driven zero-shot vision-language navigation agent. At each step it takes as input descriptions of the visual observation, navigation history, and feasible directions, and GPT explicitly reasons about the state and decides the action, demonstrating capabilities in subgoal decomposition, landmark recognition, and progress tracking.

### 3. [GridMM: Grid Memory Map for Vision-and-Language Navigation](https://arxiv.org/abs/2307.12907)

**Authors:** Zihan Wang, Xiangyang Li, Jiahao Yang et al.
**Venue / year:** ICCV, 2023
**Links:** [PDF](https://arxiv.org/pdf/2307.12907) · [Code](https://github.com/MrZihan/GridMM)

GridMM builds an egocentric, dynamically growing top-down grid memory map for VLN, uniformly projecting historical observations to represent environmental spatial relations, and uses instruction-relevance aggregation to capture fine-grained visual cues within grids, with effectiveness validated on multiple discrete and continuous datasets.

### 4. [Reinforced Cross-Modal Matching and Self-Supervised Imitation Learning for Vision-Language Navigation](https://arxiv.org/abs/1811.10092)

**Authors:** Xin Eric Wang, Qiuyuan Huang, Aslı Çelikyılmaz et al.
**Venue / year:** CVPR, 2019
**Links:** [PDF](https://arxiv.org/pdf/1811.10092)

To address the challenges of cross-modal grounding, ill-posed feedback, and generalization in ground VLN, RCM is proposed: a matching critic provides intrinsic rewards to achieve global instruction-trajectory alignment, improving SPL by 10%; self-supervised imitation learning (SIL) self-imitates good decisions, narrowing the performance gap in unseen environments.

### 5. [Towards Learning a Generic Agent for Vision-and-Language Navigation via Pre-Training](https://arxiv.org/abs/2002.10638)

**Authors:** Weituo Hao, Chunyuan Li, Xiujun Li et al.
**Venue / year:** CVPR, 2020
**Links:** [PDF](https://arxiv.org/pdf/2002.10638)

This paper proposes PREVALENT, the first pretraining-fine-tuning paradigm in the VLN field: it performs self-supervised learning on massive image-text-action triplets to obtain general environment and instruction representations, which can be plugged into existing VLN frameworks, achieving significant improvements on three tasks including R2R and setting a new SOTA.

### 6. [Think Global, Act Local: Dual-scale Graph Transformer for Vision-and-Language Navigation](https://arxiv.org/abs/2202.11742)

**Authors:** Shizhe Chen, Pierre-Louis Guhur, Makarand Tapaswi et al.
**Venue / year:** CVPR, 2022
**Links:** [PDF](https://arxiv.org/pdf/2202.11742)

Proposes a dual-scale graph Transformer (DUET) that builds a topological map online to support efficient exploration of the global action space, dynamically fusing fine-grained encoding of local observations with coarse-grained encoding of the global graph, balancing long-horizon action planning and fine-grained cross-modal understanding, …

### 7. [ETPNav: Evolving Topological Planning for Vision-Language Navigation in Continuous Environments](https://doi.org/10.1109/tpami.2024.3386695)

**Authors:** Dong An, Hanqing Wang, Wenguan Wang et al.
**Venue / year:** T-PAMI, 2024

ETPNav addresses Vision-and-Language Navigation in Continuous Environments (VLN-CE) by self-organizing waypoints online to build a topological map, and decouples navigation into transformer-based cross-modal high-level planning and trial-and-error heuristic obstacle-avoidance control, achieving improvements of over 10% and 20% on R2R-CE and RxR-CE respectively.

### 8. [VLN↻BERT: A Recurrent Vision-and-Language BERT for Navigation](https://arxiv.org/abs/2011.13922)

**Authors:** Yicong Hong, Qi Wu, Yuankai Qi et al.
**Venue / year:** CVPR, 2021
**Links:** [PDF](https://arxiv.org/pdf/2011.13922)

Proposes a time-aware recurrent BERT that uses a recurrent function to maintain cross-modal agent states, adapting the V&L BERT architecture to the partially observable VLN decision process, achieving state-of-the-art results on R2R and REVERIE with a simpler structure.

### 9. [Vision-Language Navigation With Self-Supervised Auxiliary Reasoning Tasks](https://arxiv.org/abs/1911.07883)

**Authors:** Fengda Zhu, Yi Zhu, Xiaojun Chang, Xiaodan Liang
**Venue / year:** CVPR, 2020
**Links:** [PDF](https://arxiv.org/pdf/1911.07883)

Proposes the AuxRN framework, which introduces four self-supervised auxiliary reasoning tasks for vision-language navigation: explaining historical actions, assessing trajectory consistency, estimating progress, and predicting the next direction. …

### 10. [Airbert: In-domain Pretraining for Vision-and-Language Navigation](https://arxiv.org/abs/2108.09105)

**Authors:** Pierre-Louis Guhur, Makarand Tapaswi, Shizhe Chen et al.
**Venue / year:** ICCV, 2021
**Links:** [PDF](https://arxiv.org/pdf/2108.09105)

Proposes a large-scale in-domain dataset, BnB, that automatically generates millions of path-instruction pairs from image-text pairs on an online rental housing platform, and uses a shuffling loss to pretrain Airbert, surpassing SOTA on R2R and REVERIE and substantially improving few-shot generalization.

### 11. [Scaling Data Generation in Vision-and-Language Navigation](https://arxiv.org/abs/2307.15644)

**Authors:** Zun Wang, Jialu Li, Yicong Hong et al.
**Venue / year:** ICCV, 2023
**Links:** [PDF](https://arxiv.org/pdf/2307.15644)

To address the data scarcity problem in vision-language navigation, this work proposes a large-scale data generation paradigm: using more than 1200 HM3D/Gibson environments to synthesize 4.9 million instruction-trajectory pairs, achieving a single-run success rate of 80% on the R2R test set through pretraining and fine-tuning.

### 12. [NavCoT: Boosting LLM-Based Vision-and-Language Navigation via Learning Disentangled Reasoning](https://arxiv.org/abs/2403.07376)

**Authors:** Bingqian Lin, Yunshuang Nie, Ziming Wei et al.
**Venue / year:** T-PAMI, 2025
**Links:** [PDF](https://arxiv.org/pdf/2403.07376)

NavCoT decouples LLM navigation decision-making into a chain of thought: first imagining the next observation as a world model, then selecting the best-matching candidate, and finally deciding the action. It learns formalized labels through parameter-efficient in-domain fine-tuning, …

[Back to the full list](../README.md)
