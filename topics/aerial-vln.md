# Aerial VLN

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/) · ★ AeroNav focus area_

Language-guided navigation in 3D aerial environments, including instruction following, waypoint prediction, and closed-loop UAV flight.

**12 recent · 1 classic** · Data snapshot: 2026-12-10

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation](https://arxiv.org/abs/2611.24077)

**arXiv preprint, 2026** · Shiwei Wu, Yuwen Pan, Zhi Li et al. · [PDF](https://arxiv.org/pdf/2611.24077) · [Code](https://github.com/starsholic/AeroRSI)

<details>
<summary>Research digest</summary>

AeroRSI enables UAV vision-language navigation policies to recursively self-improve from their own failures: each round anchors the current failure state, validates repair actions via continued flight, and distills them back into the policy; on TravelUAV, three rounds raise the success rate of a 2B policy from 46.4% to 67.5%, halving collisions.

</details>

### 2. [ForeFly: A Dual-Horizon World Action Model for Aerial Vision-Language Navigation](https://arxiv.org/abs/2609.33581)

**arXiv preprint, 2026** · Kunhui Wang, Xintong Zhang, Junyu Gao, Changsheng Xu · [PDF](https://arxiv.org/pdf/2609.33581) · [Code](https://github.com/kunhuiW/ForeFly)

<details>
<summary>Research digest</summary>

ForeFly proposes a dual-horizon latent world action model for aerial vision-and-language navigation, providing multi-timescale future guidance for UAV long-trajectory instruction following through prospective queries on proximate futures and route-critical futures as well as an FGAR action refinement mechanism.

</details>

### 3. [AeroWAM: Progress-Aware World Action Model for Long-Horizon Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.12981)

**arXiv preprint, 2026** · Yucong Wang, Zichen Yan, Yichao Gao et al. · [PDF](https://arxiv.org/pdf/2612.12981)

<details>
<summary>Research digest</summary>

AeroWAM is a progress-aware world action model for long-horizon aerial vision-language navigation that conditions a diffusion transformer on compressed temporal visual memory and jointly predicts actions, termination, and future states, improving long-horizon success by 26.27 points on IndoorUAV and enabling onboard real-time flight on a Jetson Orin NX.

</details>

### 4. [STEMFly: Enhancing UAV Vision-Language Navigation via Sensor Grounding, Temporal Diversity and Episodic Memory](https://arxiv.org/abs/2612.11683)

**arXiv preprint, 2026** · Guangdao Zhu, Xu Chen, Shuhong Hou et al. · [PDF](https://arxiv.org/pdf/2612.11683)

<details>
<summary>Research digest</summary>

STEMFly is a unified UAV vision-language navigation framework that grounds multimodal sensor cues into language representations, selects temporally diverse observations, and retrieves episodic memory to verify termination, surpassing TravelUAV on OpenUAV with 7.89% SR and 6.32% SPL gains, plus 9.25 m lower error.

</details>

### 5. [AeroPilot: Unifying Aerial Vision-Language Navigation through Skill Composition](https://arxiv.org/abs/2612.09613)

**arXiv preprint, 2026** · Shizhou Zhang, Zequan Wang, Yinghui Xing et al. · [PDF](https://arxiv.org/pdf/2612.09613)

<details>
<summary>Research digest</summary>

AeroPilot is a unified agent framework for aerial vision-language navigation that organizes knowledge, perception, physical operations, and progress control into a reusable skill library, where an MLLM selects and composes tools while a shared runtime supports long-horizon navigation through history compression and visual evidence selection.

</details>

### 6. [PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation](https://arxiv.org/abs/2611.38696)

**arXiv preprint, 2026** · Hengxing Cai, Jinhan Dong, Changhao Nai et al. · [PDF](https://arxiv.org/pdf/2611.38696)

<details>
<summary>Research digest</summary>

PAWN couples a policy head and a world model head on a shared vision-language backbone: the policy head proposes candidate action sequences, the world model head predicts subsequent task progress and future visual latents, and the candidate with the highest predicted progress is executed, …

</details>

### 7. [A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments](https://arxiv.org/abs/2611.23930)

**arXiv preprint, 2026** · Yuze Wu, Mo Zhu, Xingxing Li et al. · [PDF](https://arxiv.org/pdf/2611.23930)

<details>
<summary>Research digest</summary>

VLN-AR is a hierarchical onboard VLN framework for UAVs: it decouples multimodal reasoning from control and outputs 3D poses and navigation intentions; it uses 3DGS to automatically generate training data, applies three-stage progressive training, and employs a lightweight agent for memory-based task decomposition, …

</details>

### 8. [Allocentric Memory, Egocentric Acting: A Dual-Frame VLA for Urban Aerial Navigation](https://arxiv.org/abs/2611.24247)

**arXiv preprint, 2026** · Haotian Xu, Yue Hu, Zhengqiu Zhu et al. · [PDF](https://arxiv.org/pdf/2611.24247)

<details>
<summary>Research digest</summary>

Proposes the dual-frame vision-language-action model CityNav-VLA, which combines UAV first-person-view dynamic perception with persistent spatial memory on a fixed north-up map; dynamic queries retrieve evidence to predict map-frame goals, which a deterministic controller converts into body-frame commands to accomplish urban language-goal navigation.

</details>

### 9. [Reaching Is Not Finding: Map-Anchored Visual Prompting for the Last Mile of Aerial Vision-Language Navigation](https://arxiv.org/abs/2611.11510)

**arXiv preprint, 2026** · Ningbo Li, Kebin Liu, Jingcan Chen et al. · [PDF](https://arxiv.org/pdf/2611.11510)

<details>
<summary>Research digest</summary>

Finds that aerial-domain VLN navigators generally reach the landmark but stop at the wrong position, i.e., 'arrived but not found', and proposes the plug-and-play module MAP-VP: after stopping, it draws the landmark outlines from the instruction onto the current view, and a fine-tuned 4B VLM locates the target accordingly; all six navigators improve substantially on CityNav.

</details>

### 10. [Beyond Trial-and-Error: A Geospatial-Guided Active Reasoning Framework for Robust Aerial Vision-and-Language Navigation](https://arxiv.org/abs/2610.41446)

**arXiv preprint, 2026** · Jiawei Ge, Wenkang Gong, Jiuxin Cao et al. · [PDF](https://arxiv.org/pdf/2610.41446)

<details>
<summary>Research digest</summary>

GeoReasoner shifts aerial VLN from passive trial-and-error to geospatially guided active reasoning. Through pre-search geographic prior constraints, hypothesis-driven exploration, and consistency-based goal verification, it sets a new zero-shot SOTA on the real-world CityNav benchmark and rivals supervised methods.

</details>

### 11. [X-Fly: Learning to Reach and Stop in Full-Chunk Aerial Vision-Language Navigation](https://arxiv.org/abs/2610.21450)

**arXiv preprint, 2026** · Ruibin Ju, Ruifeng Cai, Min Xu, Lin Wang · [PDF](https://arxiv.org/pdf/2610.21450)

<details>
<summary>Research digest</summary>

X-Fly targets full-chunk-execution aerial vision-language navigation: it first uses Recovery DAgger to annotate the decision states visited by the learner with smoothly connected action chunks and STOP, then jointly fine-tunes the flow controller and a Bernoulli stopping policy from closed-loop outcomes via Flow-GRPO, achieving a 74.18% success rate on OpenFly test-seen.

</details>

### 12. [BGC-Nav: Cross-Altitude Multi-UAV Collaborative Navigation via Belief-Guided Coupling](https://arxiv.org/abs/2610.14702)

**arXiv preprint, 2026** · Jiuwu Hao, Yueyang Wu, Liguo Sun et al. · [PDF](https://arxiv.org/pdf/2610.14702) · [Code](https://github.com/uestchjw/BGC-Nav)

<details>
<summary>Research digest</summary>

BGC-Nav proposes a training-free cross-altitude multi-UAV collaborative navigation framework: a high-altitude UAV maintains a global belief memory and, via local exhaustive memory, local attraction augmentation, and directional belief priors, guides low-altitude UAVs' autonomous decision-making as suggestive biases, …

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [AerialVLN: Vision-and-Language Navigation for UAVs](https://arxiv.org/abs/2308.06735)

**ICCV, 2023** · Shubo Liu, Hongsheng Zhang, Yuankai Qi et al. · [PDF](https://arxiv.org/pdf/2308.06735) · [Code](https://github.com/AirVLN/AirVLN)

<details>
<summary>Research digest</summary>

Proposes AerialVLN, an outdoor vision-and-language navigation task for UAVs, and builds a near-photorealistic 3D simulator containing 25 city-level scenes, supporting continuous navigation and scene extension configurations; it also provides a baseline model based on cross-modal alignment (CMA), which shows a significant gap from human performance.

</details>

[Back to the full list](../README.md)
