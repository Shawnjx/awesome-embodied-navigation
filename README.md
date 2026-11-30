# Awesome Embodied Navigation

A curated reading map for embodied navigation — aerial and ground robots that search, navigate, and act in the physical world. **Powered by [AeroNav Papers](https://aeronav-papers.pages.dev/)**, a daily research intelligence site for the field.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**[Website](https://aeronav-papers.pages.dev/)** · **[中文](https://aeronav-papers.pages.dev/?lang=zh)** · **[Contributing](CONTRIBUTING.md)** · **[License](LICENSE)**

> **Scope.** UAV target search, aerial and ground VLN, ObjectNav, spatial intelligence, world models, multimodal agents, planning, benchmarks, Sim2Real, active perception, and estimation/control.
>
> **Freshness.** Regenerated from the AeroNav Papers data snapshot dated **2026-11-30**. The companion site is updated automatically several times a day.
>
> **Bilingual.** The website provides English and Chinese research digests; this list is English-first.

## Contents

- [Why this list](#why-this-list)
- [Latest highlights](#latest-highlights)
- [Research directions](#research-directions)
- [How papers are selected](#how-papers-are-selected)
- [Data sources](#data-sources)
- [Contributing](#contributing)
- [AI disclosure](#ai-disclosure)
- [License](#license)

## Why this list

Embodied navigation sits at the intersection of robotics, computer vision, language, and foundation models. The literature is broad and moves quickly, so a flat list of links is rarely enough. AeroNav Papers maintains a focused, continuously refreshed map of the papers that matter for agents that move through the real world.

This repository is intentionally selective. It is a reading map, not a mirror of the full database: each direction has a small recent set and a small classic set, chosen with explainable rules and refreshed from the same pipeline that powers the website.

- **Daily updated** — the site ingests arXiv metadata on a schedule; this list is regenerated from that data.
- **Bilingual research digests** — English and Chinese summaries are available on the website.
- **Twelve directions** — from UAV search and aerial VLN to SLAM, control, and Sim2Real.
- **Whitelist-only export** — no private ratings, prompts, rejection logs, or internal scripts are published.

## Latest highlights

_Selected from the current snapshot. Focus areas (UAV Target Search, Aerial VLN, ObjectNav, Spatial Intelligence, World Models) are prioritised, then filled by relevance and recency. Showing 15 papers._

- **[Navigent: A Geometry-Grounded Agentic Framework for Vision Language Navigation](https://arxiv.org/abs/2611.34249)** — [Ground VLN](topics/ground-vln.md) · arXiv preprint, 2026
  Navigent attaches a geometric execution critic (GEC) on top of a frozen MLLM to verify the consistency of actions-displacements and landmark world coordinates; upon deviation it interrupts for re-observation or node recovery, reaching 84.0%/86.0% SR on the R2R-CE/RxR-CE validation sets.
  [PDF](https://arxiv.org/pdf/2611.34249) · [Code](https://github.com/MarsLab-Navigent/Navigent)
- **[A Simple Yet Effective Agent for Open-World Aerial Object Search](https://arxiv.org/abs/2611.34115)** — [UAV Target Search](topics/uav-target-search.md) · arXiv preprint, 2026
  SimpleUAV achieves training-free, open-world UAV target search using a frozen VLM, decoupling current-view assessment from history-conditioned action selection, and substantially outperforms existing baselines on benchmarks such as UAV-ON and TravelUAV.
  [PDF](https://arxiv.org/pdf/2611.34115)
- **[SkySearcher: High-Altitude Onboard VLM Reasoning for Aerial Semantic Search](https://arxiv.org/abs/2611.34485)** — [UAV Target Search](topics/uav-target-search.md) · arXiv preprint, 2026
  SkySearcher combines airborne VLM high-altitude semantic reasoning with a lightweight probabilistic map, using the camera frustum to project high-altitude cues and model a spatial belief over the target to drive information-seeking exploration, …
  [PDF](https://arxiv.org/pdf/2611.34485)
- **[AGE-Capture: Autonomous, General, and Efficient UAV Capture for High-Fidelity Scene Reconstruction](https://arxiv.org/abs/2611.26048)** — [Active Perception](topics/active-perception.md) · arXiv preprint, 2026
  AGE-Capture is an active acquisition framework for high-fidelity reconstruction on real-world UAVs. It evaluates viewpoint utility and progress with a lightweight online state based on renderability, uses reconstruction-frontier viewpoints to guide selection and autonomous termination, …
  [PDF](https://arxiv.org/pdf/2611.26048)
- **[AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation](https://arxiv.org/abs/2611.24077)** — [Aerial VLN](topics/aerial-vln.md) · arXiv preprint, 2026
  AeroRSI enables UAV vision-language navigation policies to recursively self-improve from their own failures: each round anchors the current failure state, validates repair actions via continued flight, and distills them back into the policy; …
  [PDF](https://arxiv.org/pdf/2611.24077) · [Code](https://github.com/starsholic/AeroRSI)
- **[CSG-Nav: Confidence-Aware Semantic-Geometric Fusion for Robust Exploration and Accurate Zero-Shot Object-Goal Navigation](https://arxiv.org/abs/2611.11978)** — [ObjectNav](topics/objectnav.md) · arXiv preprint, 2026
  CSG-Nav addresses zero-shot object navigation through confidence-aware semantic-geometric fusion: combining open-vocabulary detection, scene relation reasoning, and depth-based 3D localization to suppress directional hallucination and unreliable stopping, …
  [PDF](https://arxiv.org/pdf/2611.11978)
- **[ScanDreamer: A Map-Grounded World Model for Quadrotor Navigation](https://arxiv.org/abs/2611.11605)** — [World Models](topics/world-model.md) · arXiv preprint, 2026
  ScanDreamer addresses quadrotor navigation with a forward-facing depth camera, proposing a world model conditioned on an online 2D scan memory map: during imagination, poses are rolled out on a frozen map, and geodesic progress and collision signals are derived from geometry, …
  [PDF](https://arxiv.org/pdf/2611.11605) · [Code](https://github.com/WANGSHUAIzzzz/ScanDreamer)
- **[CPNav: Calibrated Vision-Language Navigation for Object-Goal Search in Unseen Environments](https://arxiv.org/abs/2611.10366)** — [ObjectNav](topics/objectnav.md) · arXiv preprint, 2026
  CPNav proposes a map-free object goal navigation framework that combines collision-aware planning with VLM action scoring calibrated via conformal prediction, significantly improving SR and SPL in AI Habitat simulation and real-robot deployment.
  [PDF](https://arxiv.org/pdf/2611.10366) · [Code](https://github.com/practice-lab-ucla/CPnav)
- **[OpenFlyV2: An onboard vision-language-action model for aerial perception and navigation](https://arxiv.org/abs/2610.39287)** — [UAV Target Search](topics/uav-target-search.md) · arXiv preprint, 2026
  Proposes OpenFlyV2, a unified onboard vision-language-action model that uses shared vision-language representations to simultaneously support UAV semantic understanding, language-referred perception, spatial reasoning, and closed-loop flight control, …
  [PDF](https://arxiv.org/pdf/2610.39287) · [Code](https://github.com/Ideal-ljl/AeroBrain)
- **[Anvil: Scaling Embodied Spatial Intelligence through Knowledge Recirculation](https://arxiv.org/abs/2610.21882)** — [Spatial Intelligence](topics/spatial-intelligence.md) · arXiv preprint, 2026
  Anvil proposes a unified framework for data generation, training, and evaluation for embodied spatial intelligence, using a knowledge-reflow data flywheel, scene-aligned supervision, and multi-teacher distillation to train a 9B model, …
  [PDF](https://arxiv.org/pdf/2610.21882)
- **[NavGPT-3: Harnessing Context in a Hierarchical Navigation Runtime](https://arxiv.org/abs/2610.10787)** — [Ground VLN](topics/ground-vln.md) · arXiv preprint, 2026
  NavGPT-3 proposes an OS-like hierarchical navigation runtime that threads reasoning, action, and monitoring to schedule an LLM and a VLA action policy, supporting interrupt-based switching and rapid reaction, setting new SOTA on R2R-CE/RxR-CE and matching human performance for the first time.
  [PDF](https://arxiv.org/pdf/2610.10787)
- **[SOR-Nav: Search or Relocate? Context-Gated Exploration and Cross-Region Relocation for Object Navigation](https://arxiv.org/abs/2609.34707)** — [ObjectNav](topics/objectnav.md) · arXiv preprint, 2026
  SOR-Nav is a hierarchical object-goal navigation system: a semantic exploration layer accumulates persistent 3D object clusters and organizes them into a cluster decision graph, …
  [PDF](https://arxiv.org/pdf/2609.34707)
- **[ForeFly: A Dual-Horizon World Action Model for Aerial Vision-Language Navigation](https://arxiv.org/abs/2609.33581)** — [Aerial VLN](topics/aerial-vln.md) · arXiv preprint, 2026
  ForeFly proposes a dual-horizon latent world action model for aerial vision-and-language navigation, providing multi-timescale future guidance for UAV long-trajectory instruction following through prospective queries on proximate futures and route-critical futures as well as an FGAR action …
  [PDF](https://arxiv.org/pdf/2609.33581) · [Code](https://github.com/kunhuiW/ForeFly)
- **[One MLLM, One Call: Efficient Zero-Shot Vision-and-Language Navigation via Spatial-Aware Waypoints](https://arxiv.org/abs/2609.06476)** — [Ground VLN](topics/ground-vln.md) · arXiv preprint, 2026
  Proposes O2C-Nav, a zero-shot VLN-CE framework that calls an MLLM only once per step, projects history-aware candidate waypoints as image markers for the MLLM to select, and generates collision-free paths with an FMM planner, outperforming existing zero-shot methods on R2R-CE and RxR-CE.
  [PDF](https://arxiv.org/pdf/2609.06476) · [Code](https://github.com/kkpsq/O2C-Nav-Code)
- **[LookStep: Efficient Vision-Language Navigation with Linguistic Foresight and Event Driven Memory](https://arxiv.org/abs/2609.02350)** — [Ground VLN](topics/ground-vln.md) · arXiv preprint, 2026
  LookStep combines language-centered future state modeling with event-driven rolling memory. It uses language labels to generate coarse-grained navigation progress and future states of candidate actions, autonomously decides which observations are written into limited memory, …
  [PDF](https://arxiv.org/pdf/2609.02350) · [Code](https://github.com/kunyang-YU/LookStep)

## Research directions

The list is organised into three groups. Each direction has its own page with recent and classic papers.

### Aerial Autonomy

- **[UAV Target Search](topics/uav-target-search.md)** — Aerial search, active search, search-and-rescue, coverage, and target acquisition with unmanned aerial vehicles. · **AeroNav focus**
  12 recent · 12 classic
- **[Aerial VLN](topics/aerial-vln.md)** — Language-guided navigation in 3D aerial environments, including instruction following, waypoint prediction, and closed-loop UAV flight. · **AeroNav focus**
  12 recent · 2 classic

### Ground Navigation

- **[ObjectNav](topics/objectnav.md)** — Object-goal navigation: finding a specified object or instance in indoor and outdoor environments from semantic or visual goals. · **AeroNav focus**
  12 recent · 12 classic
- **[Ground VLN](topics/ground-vln.md)** — Vision-and-language navigation for ground agents, including instruction following, route alignment, and embodied dialogue.
  12 recent · 12 classic

### Foundation Capabilities

- **[Spatial Intelligence](topics/spatial-intelligence.md)** — Spatial reasoning, 3D scene understanding, spatial memory, and geometry-grounded representations for embodied agents. · **AeroNav focus**
  12 recent · 12 classic
- **[World Models](topics/world-model.md)** — Predictive and generative world models used for navigation, planning, mental simulation, and embodied decision making. · **AeroNav focus**
  12 recent · 12 classic
- **[MLLM & Agents](topics/mllm-agent.md)** — Multimodal large language models, vision-language models, and agentic systems that perceive, reason, and act in embodied settings.
  12 recent · 12 classic
- **[Planning Agents](topics/planning-agent.md)** — LLM and foundation-model planners, language agents, task decomposition, and long-horizon planning for embodied systems.
  12 recent · 12 classic
- **[Embodied Benchmarks](topics/embodied-benchmark.md)** — Benchmarks, evaluation protocols, simulation suites, and systematic comparisons for embodied navigation and agents.
  12 recent · 12 classic
- **[Real-World & Sim2Real](topics/sim2real.md)** — Real-world deployment, sim-to-real transfer, domain adaptation, and hardware validation for embodied navigation systems.
  12 recent · 12 classic
- **[Active Perception](topics/active-perception.md)** — Active perception, next-best-view selection, active reconstruction, online mapping, and exploration.
  12 recent · 12 classic
- **[Estimation & Control](topics/estimation-control.md)** — SLAM, odometry, state estimation, localization, trajectory planning, motion planning, and control for aerial and ground robots.
  12 recent · 12 classic

## How papers are selected

The export is deterministic and rule-based. No LLM or paper-search API is called when this list is generated.

- **Reviewed records only.** A record must have both a relevance and a rigor review. Unreviewed fallback records are excluded.
- **Recent papers.** The highest-scoring recent records per direction, within a 180-day window of the data snapshot, capped at 12.
- **Classic papers.** The highest-scoring classic records per direction, with citation count as a tie-breaker, capped at 12. Citation count alone is never the criterion.
- **Deduplication.** A paper appears at most once per direction page. Recent entries take precedence when a daily and a classic record refer to the same paper.
- **No invented metadata.** Titles, authors, years, venues, and links come from the stored public metadata. Venue strings are normalised to common abbreviations when the indexed name matches, and a few mathematical titles use Unicode superscripts for readability. Unverified venue strings are shown as indexed; preprints are labelled as arXiv preprints.
- **Internal scores are not published.** Relevance and rigor ratings are used only for selection.

## Data sources

- **arXiv** — titles, authors, abstracts, identifiers, and links for daily records.
- **OpenAlex** — classic-paper discovery, venue metadata, and citation signals.
- **Semantic Scholar** — supplementary metadata where available.

The list links to papers on arXiv or the publisher's page. It does not host or redistribute PDFs.

## Contributing

Corrections, missing papers, and metadata fixes are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## Maintainers

Maintained by [@Shawnjx](https://github.com/Shawnjx). For corrections, open an issue in this repository.

## AI disclosure

AeroNav Papers uses LLM assistance to screen records and draft concise English research summaries from public titles and abstracts. Every exported entry has also passed a rule-based topic/action filter and a relevance/rigor review gate. LLM output can be wrong: summaries are not peer review, not author-approved, and not a substitute for reading the paper. Venue and publication status are reported only as indexed; a missing venue does not imply rejection.

## License

Original curation, structure, and annotations in this repository are licensed under [CC BY 4.0](LICENSE). Paper titles, abstracts, metadata, and linked PDFs remain subject to their original authors' and publishers' terms; this repository does not redistribute full texts.

## Acknowledgements

Thanks to arXiv, OpenAlex, and Semantic Scholar for public research metadata, and to the embodied navigation community whose work makes this list possible.

[Back to top](#awesome-embodied-navigation)
