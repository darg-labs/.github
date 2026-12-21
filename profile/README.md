<p align="center">
  <img src="assets/banner.svg" alt="Darg Labs: physical AI, industrial AI, open research. Scotland, UK." width="100%">
</p>

**Darg Labs** is an open-research lab for physical and industrial AI, based in Scotland, UK. We build the worlds, benchmarks and runtimes that robots, fleets and industrial machines learn in and are tested against. Every result we publish comes with the seeds, the command and the file it came from.

*Darg* is Scots for a day's work.

### What we work on

- **Data and RL environments.** We are in the data-gathering business: we procure reinforcement-learning environments and gather the data behind them for robotics and industrial domains, to the same standard as our own work, with deterministic replay, rewards a program can check and sealed test seeds.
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

### How we work

- **Receipts.** Every number in a README links to the committed file it came from, and each repo keeps a claims ledger.
- **Sealed evaluation.** Test seeds are never used to build or tune, and a test fails if selection code reads them.
- **Controls and headroom.** Random, heuristic and oracle baselines sit beside every result, so the room left for learning is visible.
- **Negative results stay in.** What doesn't work yet is listed in each README.

---

<sub>Darg Labs · Scotland, UK · sibling of <a href="https://github.com/skelf-labs">Skelf Labs</a></sub>
