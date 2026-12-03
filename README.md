# GPRAN
Geometry-aware Pairwise Residual Attention Network for cooperative close-enough task assignment of heterogeneous UAVs.
# GPRAN

## Geometry-aware Pairwise Residual Attention Network for Cooperative Close-Enough Task Assignment of Heterogeneous UAVs

This repository accompanies our study of cooperative task assignment for heterogeneous fixed-wing UAVs. The problem jointly considers vehicle capabilities, consumable payloads, ordered task chains, service neighborhoods, curvature-constrained transfers, and mission completion including return to the depot.

The repository is organized for a **staged release**:

| Component | Release plan |
| --- | --- |
| Test scenarios and development/validation sets (`data/`) | Initial dataset release |
| Original experimental outputs (`result/`) | After the paper becomes publicly available |
| Training, evaluation, solver, and visualization code (`code/`) | After the paper becomes publicly available |

The initial public snapshot contains the datasets and their documentation. The `result/` and `code/` directories are planned additions; commands requiring these directories apply to the later release. Paper links and final bibliographic information will be added when available.

## Research overview

A target may require reconnaissance, delivery, confirmation, or an ordered subset of these operations. UAVs differ in sensing capabilities, payload capacity, flight range, turning radius, and service geometry. A task can be performed at an admissible position and heading in its service neighborhood rather than exactly at the target center.

GPRAN constructs a solution through the following decisions:

1. Encode UAVs, subtasks, capability/resource relations, precedence relations, and geometric features.
2. Score UAV–subtask pairs using a shared residual branch combining their embeddings, multiplicative interactions, and geometric descriptors.
3. Use the same pairwise correction to obtain a consistent UAV marginal distribution and conditional subtask distribution.
4. Decode the service position and heading; update the route, resources, and precedence-aware timing.

The joint assignment distribution is reweighted as

$$
\pi(k,v\mid S)=\frac{\pi_0(k,v\mid S)\exp(\delta_{kv})}{\sum_{(k',v')\in\mathcal A(S)}\pi_0(k',v'\mid S)\exp(\delta_{k'v'})},
$$

where $S$ is the current state, $k$ is a UAV, $v$ is a subtask, $\mathcal A(S)$ is the admissible assignment set, $\pi_0$ is the base hierarchical policy, and $\delta_{kv}$ is the geometry-aware pairwise residual. Normalized task evidence feeds this correction back into UAV selection. The policy is trained with PPO in an Actor–Critic framework.

## Benchmark datasets

Here, **KU NT** denotes **K UAVs and N targets**, not N subtasks. Each static dataset below contains 128 instances generated with dataset seed 24613.

| Evaluation group | Scales | Instances |
| --- | --- | --- |
| Training-scale evaluation | 3U15T, 5U20T, 6U25T, 7U30T | 4 × 128 |
| Untrained-scale evaluation | 4U18T, 8U40T, 8U60T, 10U70T, 10U80T, 12U90T, 12U100T | 7 × 128 |
| Event-driven dynamic assignment | 3U15T, 5U20T, 6U25T, 7U30T | 10 per scale; 40 total |
| Geographic simulation | Mentougou static and dynamic cases | 2 cases |

Development and validation datasets are provided separately. They must not be mixed with the held-out test sets when selecting checkpoints or hyperparameters.

### Static instances

The experiments use three task types: reconnaissance (1), delivery (2), and confirmation (3), with task chains of up to three subtasks. Reconnaissance and confirmation require a sensing capability that is retained after execution. Delivery consumes the corresponding payload. Feasibility also depends on task precedence, service geometry, and flight range.

The objective is to minimize the maximum UAV completion time including return to the depot. Synthetic coordinates and times use the original normalized units. The implemented scheduling abstraction represents precedence waiting through timing slack without adding a separate waiting-flight distance.

### Dynamic scenarios

Each of the 40 scenarios contains one to four events: new targets, UAV failures, and UAV reinforcements. The suite contains 29 target-arrival events, 26 failure events, and 39 reinforcement events. Event definitions and times are frozen and shared by all compared algorithms.

The released version preserves the training flight-range settings for 39 generated cases and the frozen configuration of one historical demonstration case. The scenario definitions do not guarantee that every failure is recoverable or that every algorithm will find a complete solution.

### Mentougou geographic simulation

These cases simulate disaster-response tasks using real geographic locations in Mentougou, Beijing. Task requirements, UAVs, and events are experimental settings, **not records of an actual rescue operation**.

* Static: 5 UAVs, 20 targets, and 43 subtasks.
* Dynamic: one additional three-subtask target, followed by the failure of UAV U2 and reinforcement by multi-role UAV U6; 46 subtasks in total.

The supplied normalization metadata converts normalized completion time to physical units:

$$C_{\max}^{\mathrm{min}}=C_{\max}^{\mathrm{norm}}\,\frac{\texttt{time\_unit\_s}}{60}.$$

Satellite imagery is not included in this release package. The geographic coordinates and normalization metadata are sufficient to define the numerical cases.

## Repository layout

    README.md
    data/
      README.md
      catalog.csv
      manifest.json
      SHA256SUMS
      static/
        trained_scales/
        untrained_scales/
      validation/
        PAIR_Ablation/
        PAIR_Stable/
      dynamic/
        manifest.json
        cases/
      mentougou/
        static_5u20t.json
        dynamic_scenario.json
      scip/
        protocol.json
    result/                          # later release
    code/                            # later release

See [the dataset documentation](data/README.md) for field definitions and loading examples. Original PKL and scenario JSON files are preserved byte for byte; the catalog and SHA256 records identify the exact files.

## Evaluation scope

The study includes component ablation, hyperparameter and learning-rate analysis, training-scale comparisons, cross-scale transfer, untrained-scale evaluation, dynamic replanning, and geographic simulation.

Learning-based comparisons include AM, HGAT, HGNN, PointNet, and LEHD. Heuristic comparisons include AMTLBO, DASWOA, MGA, IPSO, TLBO, PSO, and WOA. The implementations are adapted to a shared task and service-geometry environment.

The finite-candidate SCIP comparison uses the first ten test instances at each training scale and 16 service-pose candidates per compatible UAV–subtask pair. The reported cold-start experiments use cumulative 1800 s and 3600 s solver budgets without an external initial solution. This comparison concerns the declared finite candidate model and is not a certificate of global optimality for the continuous service-geometry problem.

Completion counts, commonly completed subsets, online planning time, and Holm-adjusted paired Wilcoxon signed-rank tests are reported alongside makespan. A mean over a successful subset must not be ranked directly against a full-test-set mean from another method.

## Reproduction plan

The later code release will include the GPRAN model and PPO training code, baseline adapters, deterministic geometry/environment evaluation, the dynamic event interface, SCIP sources, and plotting utilities. Historical source directories named `PAIR_Stable` and `PAIR_Ablation` contain the GPRAN implementation and its ablations.

Pretrained checkpoint weights are not included in the present local preparation. Evaluating a policy requires its checkpoint and the corresponding `args.json`; saved numerical results can be inspected independently of model weights.

## Paper and citation

**Title:** Geometry-aware Pairwise Residual Attention Network for Cooperative Close-Enough Task Assignment of Heterogeneous UAVs.

The paper link, authors, publication details, citation entry, and release license will be supplied before the corresponding public release. No acceptance or publication status is implied by this repository.
