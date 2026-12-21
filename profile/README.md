<p align="center">
  <img src="assets/banner.svg" alt="Darg Labs: physical AI, industrial AI, open research. Scotland, UK." width="100%">
</p>

**Darg Labs** is an open-research lab for physical and industrial AI, based in Scotland, UK. We build the worlds, benchmarks and runtimes that robots, fleets and industrial machines learn in and are tested against. Every result we publish comes with the seeds, the command and the file it came from.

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

| Project | What it is |
|---|---|
| [**waremax**](https://github.com/darg-labs/waremax) | Deterministic warehouse simulator and RL benchmark for robot fleets, with Gymnasium environments, heuristic baselines and an LLM-agent interface. On `MixedFleetTight-v1`, a one-step rollout over the simulator's own snapshots beats the best hand-written rule by 9.3 ± 2.7 points of service level over 30 benchmark seeds, so there is measured room for learners. |
| [**rus**](https://github.com/darg-labs/rus) | A robotics runtime in Rust where a language model plans, learned policies act, and an answer-set solver checks every step against hard rules. In a grid warehouse, DQN without the shield broke a hard rule 484–575 times per 200 training episodes across 5 recorded reruns; with the shield, never. |
| [**haud**](https://github.com/darg-labs/haud) | A safety shield for any robot policy: RL, LLM planner or VLA. Rules are answer-set denials or plain English; unsafe actions are blocked or replaced before they run. A local 3B LLM planner broke a hard rule on 56 of 100 sealed tasks; with haud, on none, and an empty-rules control matches the unshielded run step for step. |
| [**popgen**](https://github.com/darg-labs/popgen) | A seeded population simulator with spatial RL tasks, where the simulator computes the reward. On `SpatialReciprocity-v0` the district-aware heuristic leaves +312.4 ± 26.5 to a partner-aware oracle on 30 of 30 sealed seeds, and PPO ties the best heuristic on `Commute-v0` but falls behind on held-out maps. |
| [**aumrie**](https://github.com/darg-labs/aumrie) | Kitchen and pantry perception with local open vision-language models: a camera watches the door, pose spots each take or put, and the model keeps a grounded, structured inventory on a CPU. Early: a smoke test, not yet an evaluation. |

### How we work

- **Receipts.** Every number in a README links to the committed file it came from, and each repo keeps a claims ledger.
- **Sealed evaluation.** Test seeds are never used to build or tune, and a test fails if selection code reads them.
- **Controls and headroom.** Random, heuristic and oracle baselines sit beside every result, so the room left for learning is visible.
- **Negative results stay in.** What doesn't work yet is listed in each README.

### Work with us

- **Contribute.** Everything we plan is an issue on the [Darg Labs roadmap](https://github.com/orgs/darg-labs/projects/1). Start with the [good first issues](https://github.com/issues?q=org%3Adarg-labs+label%3A%22good+first+issue%22+is%3Aopen) across our repositories, and read the [contributing guide](https://github.com/darg-labs/.github/blob/main/CONTRIBUTING.md).
- **Research collaborators are welcome.** If you want to run an experiment on one of our worlds, add a baseline or propose a new environment, open an issue or start a thread in [Discussions](https://github.com/darg-labs/.github/discussions).
- **Community forum.** The [Darg Labs forum](https://github.com/orgs/darg-labs/discussions) has the [call for contributors](https://github.com/orgs/darg-labs/discussions/1), the [mentorship programme](https://github.com/orgs/darg-labs/discussions/2) and [eight contributor tracks](https://github.com/orgs/darg-labs/discussions/9), from robot learning to robot safety.
- **Where we are.** Scotland, UK. We work in the open, so you can contribute from anywhere.

---

<sub>Darg Labs · Scotland, UK · sibling of <a href="https://github.com/skelf-labs">Skelf Labs</a></sub>
