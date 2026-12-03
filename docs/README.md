# Research documentation

Start here. Detailed notes live in this folder; the course deliverables are the report and the notebook.

## Primary entry points

| Resource | Purpose |
| --- | --- |
| [`../report/report.pdf`](../report/report.pdf) | Final course report |
| [`../notebooks/analysis.ipynb`](../notebooks/analysis.ipynb) | Executable walkthrough and portable result tables |
| [`reproducibility.md`](reproducibility.md) | Seeds, hashes, and how to rerun checks |
| [`data_sources.md`](data_sources.md) | OSM / BBBike extract and Trafiktal provenance |

## Study design

| Document | Topic |
| --- | --- |
| [`research_plan.md`](research_plan.md) | Hypotheses, assumptions, and evaluation design |
| [`research_proposal.pdf`](research_proposal.pdf) | Original project proposal |
| [`m1_assumptions.md`](m1_assumptions.md) | Graph extraction and pilot boundary |
| [`integrated_study.md`](integrated_study.md) | End-to-end study narrative |

## Methods and experiments

| Document | Topic |
| --- | --- |
| [`m2_baselines.md`](m2_baselines.md) | Placement baselines |
| [`m3_communities.md`](m3_communities.md) | Exact Jaccard, verified LSH, and Louvain |
| [`m4_optimization.md`](m4_optimization.md) | Greedy placement and related choices |
| [`exact_optimization.md`](exact_optimization.md) | Certified greedy–MILP benchmark |
| [`scalability_study.md`](scalability_study.md) | Timing and tracked-memory experiment |
| [`m5_final_validation.md`](m5_final_validation.md) | Held-out and final checks |

## Robustness and external comparison

| Document | Topic |
| --- | --- |
| [`placement_stability.md`](placement_stability.md) | Repeated calibration draws |
| [`route_choice_robustness.md`](route_choice_robustness.md) | Detour / alternative-path scoring |
| [`robust_placement.md`](robust_placement.md) | Route-choice-aware training |
| [`infrastructure_constraints.md`](infrastructure_constraints.md) | OSM facility-tag filters |
| [`standout_extension.md`](standout_extension.md) | Municipal matching and complementary sites |
| [`municipal_redundancy.md`](municipal_redundancy.md) | Leave-one-out and Shapley attribution |

## Optional local tools

| Document | Topic |
| --- | --- |
| [`planner.md`](planner.md) | Interactive what-if planner (needs local `data/` and `outputs/`) |

Coverage figures throughout these notes are shares of **simulated routes**, not measured cyclist capture.
