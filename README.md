# Dataset documentation

The original test/scenario files are copied without numerical conversion. `manifest.json` records their SHA256 values and byte sizes. `catalog.csv` lists each dataset or case and its role. `SHA256SUMS` additionally covers the generated documentation and protocol files.

All paths below are relative to the repository root unless stated otherwise.

## Splits

| Directory | Contents | Purpose |
|---|---|---|
| `data/static/trained_scales/` | Four original PKL files, 128 instances each | Test the four training scales |
| `data/static/untrained_scales/` | Seven original PKL files, 128 instances each | Test scales not used for training |
| `data/validation/PAIR_Ablation/` | 3U15T/5U20T development and validation files | Historical component/hyperparameter studies |
| `data/validation/PAIR_Stable/` | Four validation files, one per training scale | Learning-rate studies and checkpoint selection |
| `data/dynamic/cases/` | 40 event-driven scenario JSON files | Shared dynamic evaluation |
| `data/mentougou/` | One static and one dynamic JSON case | Geographic simulation |
| `data/scip/protocol.json` | Instance indices and candidate-grid definition | Identify the 40-case finite-candidate solver subset |

Static test filenames use seed 24613. The development/validation filenames use seeds 24611/24612. These are **dataset seeds**, not training or heuristic-search seeds.

The validation files retain their original source-directory labels because historical files may differ in serialization or generation details despite similar names. Use their SHA256 records and the relevant experiment configuration rather than treating similarly named files as interchangeable. Training instances are generated online; the validation sets are not the training stream.

## Read a static PKL dataset

Run from the repository root using Python with NumPy available:

```python
from pathlib import Path
import pickle

path = Path("data/static/trained_scales/cetah_v3_t15_seed24613_n128.pkl")
with path.open("rb") as stream:
    instances = pickle.load(stream)

assert len(instances) == 128
instance = instances[0]
print(instance.keys())  # dict_keys(['uavs', 'subtasks'])
print(len(instance["uavs"]))
print(len({v["task_id"] for v in instance["subtasks"]}))
```

PKL loading is intended for these trusted project datasets; it is not a general-purpose parser for arbitrary downloaded objects.

### UAV record

| Field | Meaning |
|---|---|
| `uid` | UAV identifier |
| `base` | Depot position `[x, y]` |
| `speed` | Normalized reference cruise-speed parameter |
| `capacity` | Capability/payload vector in task-type order |
| `max_range` | Total flight-distance budget |
| `turn_radius` | Minimum turning radius used by the Dubins evaluator |
| `rho_min_q`, `rho_max_q` | Minimum/maximum service distance for each task type |
| `sigma_q` | Service heading-deviation limit for each task type, in radians |
| `start_pos`, `start_heading`, `start_time` | Optional initial position, heading, and availability time |
| `home`, `home_heading` | Optional return location and heading |

An absent optional boundary value is stored as `null`/`None`; it is not numerically equivalent to a zero heading or position.

The three task types are reconnaissance (1), delivery (2), and confirmation (3). The payload-consumption mask is `[0, 1, 0]`: sensing qualification is retained, whereas delivery consumes the corresponding payload. A capability value of zero prevents the corresponding task type. Resource demand and flight-range constraints still apply.

### Subtask record

| Field | Meaning |
|---|---|
| `sid` | Subtask identifier within the instance |
| `task_id` | Target identifier; multiple subtasks can share a target |
| `order` | Position in that target's ordered task chain |
| `stype` | Task-type identifier: 1, 2, or 3 |
| `pos` | Target position `[x, y]` |
| `demand` | Required capability/payload vector |
| `exec_time` | Service duration in normalized time units |

Precedence is defined by `order` **within the same `task_id`**. Sorting all subtasks globally by `sid` is not a substitute for these task-chain constraints.

## Read a dynamic scenario

```python
import json
from pathlib import Path

case = json.loads(Path("data/dynamic/cases/dyn_5u20t_00.json").read_text(encoding="utf-8-sig"))
initial_instance = case["initial_instance"]
for event in case["events"]:
    print(event["time"], event["event"])
```

Each scenario contains `initial_instance`, a frozen `events` list, and metadata. Event types are:

- `new_target`: introduces the saved `new_subtasks` at the event time.
- `uav_failure`: removes the specified `uid` from further execution.
- `uav_join`: adds the UAV described by `specification`.

Use the recorded `time` values. `baseline_makespan`, `fraction_of_M0`, and `clock_reference` document how the common event clock was fixed; they are scenario metadata, not comparative algorithm outputs. Do not rescale the event times separately for each tested algorithm.

The suite has 10/12/12/6 scenarios containing 1/2/3/4 events, respectively. There are 29 target-arrival events, 26 UAV-failure events, and 39 UAV-reinforcement events. A target-arrival event can introduce more than one target. The historical 5U20T demonstration case keeps its frozen configuration; the other 39 cases retain training flight-range settings. No additional range or recovery guarantee is implied.

Original metadata may contain historical source paths. They provide provenance and are not required to load the released `initial_instance` or events.

## Mentougou cases

`static_5u20t.json` defines the 5-UAV, 20-target, 43-subtask static case. The target mix is five reconnaissance-only chains, seven delivery–confirmation chains, and eight reconnaissance–delivery–confirmation chains.

`dynamic_scenario.json` adds target D21 with three subtasks, followed by reconnaissance UAV U2 failing and multi-role UAV U6 joining as reinforcement. It uses the same initial 5U20T case and a shared, frozen event clock.

Both files retain target/node metadata, normalized coordinates, the initial instance, assumptions, and normalization metadata. The case is a numerical simulation based on real geography; it does not describe an actual emergency response.

For a normalized completion time `c_norm`:

```python
seconds = c_norm * case["normalization"]["time_unit_s"]
minutes = seconds / 60.0
```

The physical length scale is `normalization.length_unit_m`. The original coordinate offset is `normalization.shift_enu_m`. Computer planning time is already measured in wall-clock seconds and must not be multiplied by the scenario time scale.

Satellite image tiles are not part of this dataset release.

## Finite-candidate SCIP protocol

`scip/protocol.json` identifies test IDs 0–9 at each of the four training scales. It defines 16 candidate poses per compatible pair using alpha bins `[0, 9, 18, 27]`, radius bins `[0, 7]`, and heading-deviation bins `[3, 4]` from the original 36×8×8 grid.

The protocol contains no saved solution, solver incumbent, or GPRAN objective value. Full solver inputs with experimental provenance and solver outputs belong to the later `result/` release.

## Check original-file integrity

```python
import hashlib
import json
from pathlib import Path

root = Path(".")  # repository root
manifest = json.loads((root / "data/manifest.json").read_text(encoding="utf-8"))
for entry in manifest["files"]:
    path = root / entry["path"]
    content = path.read_bytes()
    assert len(content) == entry["bytes"]
    assert hashlib.sha256(content).hexdigest() == entry["sha256"], path
print("Original dataset/scenario files verified.")
```
