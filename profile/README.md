<p align="center">
  <img src="assets/banner.svg" alt="Darg Labs: physical AI, industrial AI, open research. Scotland, UK." width="100%">
</p>

**Darg Labs builds open-source software for teaching robots and testing them before they touch the real world:** simulated worlds to train in, benchmarks that measure them, and safety checks that stop them breaking rules. We are an open-research lab for physical and industrial AI, based in Scotland, UK. Every result we publish comes with the seeds, the command and the file it came from, so anyone can check it.

*Darg* is Scots for a day's work.

### What we work on

- **Data and RL environments.** We gather data and build up reinforcement-learning environments for robotics and industrial domains, held to the same standard as our own work: deterministic replay, rewards a program can check and sealed test seeds.
- **Worlds for embodied reinforcement learning.** Simulators that replay bit-for-bit from a seed, and in which the simulator computes the reward instead of a model judging it.
- **Fleets and warehouses.** Dispatching, path finding and coordination for many robots sharing one floor.
- **Agents in shared space.** Populations of agents that move, meet and cooperate, as testbeds for robots that work among people.
- **Safety that can be checked.** Hard rules verified at every step, so a policy that breaks one is caught instead of averaged away.
- **Industrial AI.** Inspection, maintenance and process control on the plant floor.
- **Perception on hardware you already own.** Real-time sensing on CPUs and embedded boards, within the control loop's deadline.

### Projects

#### Worlds and benchmarks

Simulated worlds where robots and AI agents train, and benchmarks that score them with checks a program can run.

| Project | What it is | Result |
|---|---|---|
| [**waremax**](https://github.com/darg-labs/waremax)<br>[docs](https://darg-labs.github.io/waremax/) | A warehouse simulator: software dispatches a fleet of robots, and the simulator scores how many orders ship on time. A benchmark for RL and LLM agents. | A simple look-ahead beats the best hand-written dispatch rule by **9.3 ± 2.7** points of service level, so there is room for learning. [receipt](https://github.com/darg-labs/waremax/blob/main/crates/waremax-gym/python/results/baselines_v1.md) |
| [**popgen**](https://github.com/darg-labs/popgen)<br>[docs](https://darg-labs.github.io/popgen/) | A simulated town whose people move, meet and commute, for training AI that has to act among others in shared space. | A trained agent matches the best hand-written route planner in the training town (**66.0** vs **62.1**) but falls to **10.0** in unseen towns. [receipt](https://github.com/darg-labs/popgen/blob/main/crates/popgen-gym/results/baselines_heldout_v0.md) |

#### Safety and runtime

Software that stands between a policy and the robot and checks every action against hard rules before it runs.

| Project | What it is | Result |
|---|---|---|
| [**haud**](https://github.com/darg-labs/haud)<br>[docs](https://darg-labs.github.io/haud/) | A safety check you put in front of any robot policy: write the rules once (as logic or plain English) and unsafe actions are blocked before they run. | Unshielded planners broke a rule on **56–77 of 100** test tasks; behind haud, **0**, and no task was lost (with replanning, success rose). [receipts](https://github.com/darg-labs/haud/blob/main/CLAIMS.md) |
| [**rus**](https://github.com/darg-labs/rus)<br>[docs](https://darg-labs.github.io/rus/) | Robot control software in Rust: an AI model plans, a learned policy acts, and a logic solver checks every step against hard safety rules. | Without the safety check, a learner broke a rule **432** times in 200 training episodes; with it, **0**. Bit-reproducible from a fixed seed. [receipt](https://github.com/darg-labs/rus/blob/main/receipts/rl/summary.md) |

#### Engineering and integration toolchain

From a CAD model to a shipped robot skill to a whole programme, built for engineering teams and the coding agents (Claude Code, Codex) that work with them.

| Project | What it is | Result |
|---|---|---|
| [**worldir**](https://github.com/darg-labs/worldir)<br>[docs](https://darg-labs.github.io/worldir/) | Reads a CAD (STEP) assembly the way a robot needs to: which screw goes where, how tight each fit is, and what a robot cell needs to build it. Tools for AI agents included. | With every part name removed, it identifies **435 of 437** standard parts on a Voron 2.4 printer to the exact size (**99.5%**) and finds Voron Trident's fastener stacks at **91.5%** F1, on one CPU core. [receipt](https://github.com/darg-labs/worldir/blob/main/receipts/2026-12-21-voron-gates/README.md) |
| [**graith**](https://github.com/darg-labs/graith)<br>[docs](https://darg-labs.github.io/graith/) | A package for a robot skill: the policy (learned, scripted or an AI planner) ships together with its safety rules and the test results behind it, so anyone can check the skill before running it. | All **7** test results that graith produced re-run episode by episode in CI and match exactly. [receipt](https://github.com/darg-labs/graith/actions/runs/50927303191) |
| [**ettle**](https://github.com/darg-labs/ettle)<br>[docs](https://darg-labs.github.io/ettle/) | Project and system integration for a robotics programme, kept in git: requirements, hazards, calibrations, test evidence and release gates from every subsystem in one place. Your coding agent pulls data in through the connectors it already has and proposes updates; people approve them. | No measured result yet. Worked example: the field-test gate lists exactly what's missing. [example](https://github.com/darg-labs/ettle/blob/main/examples/delivery-pilot/projects/kerbside-pilot/state/snapshot.md) |

#### Perception

Seeing the physical world with small open models on hardware you already own.

| Project | What it is | Result |
|---|---|---|
| [**aumrie**](https://github.com/darg-labs/aumrie)<br>[docs](https://darg-labs.github.io/aumrie/) | A camera watches a fridge or pantry door and keeps a list of what is inside, using small open AI models on an ordinary computer. | First test only: it reads shelf photos into a structured list on a CPU, but misses items and is not yet evaluated. [receipt](https://github.com/darg-labs/aumrie/tree/main/receipts/2026-12-21-snapshot-qwen3.5-4b-cpu) |

Results from simulators are on sealed test seeds that are never used to build or tune, with 95% confidence intervals where they apply; worldir's are on CAD files with every part name removed. Each repo that reports a number keeps a `CLAIMS.md` listing every number and where it comes from.

### Curated lists

Seven awesome lists for physical and industrial AI. Each one includes Darg Labs projects where they fit; those entries are marked as ours and meet the same inclusion criteria as every other entry. Suggestions are welcome as pull requests.

- [Awesome Warehouse Simulation](https://github.com/darg-labs/awesome-warehouse-simulation): warehouse and fulfilment simulators, RL environments, multi-robot path finding, fleet control and routing solvers.
- [Awesome Spatial Agent Simulation](https://github.com/darg-labs/awesome-spatial-agent-simulation): simulating many agents that move and interact in space, and learning in those simulations.
- [Awesome Robot Safety](https://github.com/darg-labs/awesome-robot-safety): tools, benchmarks, guidance and papers for making robots and embodied agents provably or measurably safe.
- [Awesome Robot Learning Environments](https://github.com/darg-labs/awesome-robot-learning-environments): simulators, RL and imitation-learning environments, benchmarks and training frameworks for robot learning.
- [Awesome Robot Foundation Models](https://github.com/darg-labs/awesome-robot-foundation-models): open VLA models, robot policies, world models, datasets and training code.
- [Awesome Industrial AI](https://github.com/darg-labs/awesome-industrial-ai): AI for factory floors, process plants, robot cells and industrial equipment.
- [Awesome Edge Robot Perception](https://github.com/darg-labs/awesome-edge-robot-perception): real-time robot perception on CPUs and embedded hardware.

### How we work

- **Receipts.** Every number in a README links to the committed file it came from, and each repo keeps a claims ledger.
- **Sealed evaluation.** Test seeds are never used to build or tune, and a test fails if selection code reads them.
- **Controls and headroom.** Random, heuristic and oracle baselines sit beside every result, so the room left for learning is visible.
- **Negative results stay in.** What doesn't work yet is listed in each README.

### Work with us

- **Contribute.** Everything we plan is an issue on the [Darg Labs roadmap](https://github.com/orgs/darg-labs/projects/1). Start with the [good first issues](https://github.com/search?q=org%3Adarg-labs+label%3A%22good+first+issue%22+is%3Aopen&type=issues) across our repositories, and read the [contributing guide](https://github.com/darg-labs/.github/blob/main/CONTRIBUTING.md).
- **Research collaborators are welcome.** If you want to run an experiment on one of our worlds, add a baseline or propose a new environment, open an issue or start a thread in [Discussions](https://github.com/darg-labs/.github/discussions).
- **Community forum.** The [Darg Labs forum](https://github.com/orgs/darg-labs/discussions) has the [call for contributors](https://github.com/orgs/darg-labs/discussions/1), the [mentorship programme](https://github.com/orgs/darg-labs/discussions/2) and [eight contributor tracks](https://github.com/orgs/darg-labs/discussions/9), from robot learning to robot safety.
- **Where we are.** Scotland, UK. We work in the open, so you can contribute from anywhere.

### Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/dantebo3010"><img src="https://github.com/dantebo3010.png?size=96" width="48" height="48" alt="dantebo3010" title="dantebo3010"></a>
<a href="https://github.com/VENKATESH7569"><img src="https://github.com/VENKATESH7569.png?size=96" width="48" height="48" alt="VENKATESH7569" title="VENKATESH7569"></a>
<a href="https://github.com/olaf6630"><img src="https://github.com/olaf6630.png?size=96" width="48" height="48" alt="olaf6630" title="olaf6630"></a>
<a href="https://github.com/Neeraj111010"><img src="https://github.com/Neeraj111010.png?size=96" width="48" height="48" alt="Neeraj111010" title="Neeraj111010"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/orgs/darg-labs/discussions/26), take an item from the [roadmap](https://github.com/orgs/darg-labs/projects/1) or say hello in [Discussions](https://github.com/orgs/darg-labs/discussions).

<!-- contributors:end -->

---

<sub>Darg Labs · Scotland, UK · sibling of <a href="https://github.com/skelf-labs">Skelf Labs</a></sub>
