# Contributing to Darg Labs

Darg Labs is an open-research lab for physical and industrial AI, based in Scotland, UK. We build worlds, benchmarks and runtimes for robots and machines, and we want outside contributors to work on them with us. This guide applies to every Darg Labs repository unless the repository has its own `CONTRIBUTING.md`, which then takes precedence for that repository.

## Find something to work on

- **Roadmap board.** Every planned piece of work is an issue on the [Darg Labs roadmap](https://github.com/orgs/darg-labs/projects/1), with an area, a horizon (Now, Next, Later), a size and a priority.
- **Good first issues** across the organisation: [`good first issue`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22good+first+issue%22+is%3Aopen).
- **Help wanted**: [`help wanted`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22help+wanted%22+is%3Aopen).
- **By track.** Every issue has one `track:` label, so you can find work that matches what you know:

| track | what it covers |
|---|---|
| [`track: robot-learning`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+robot-learning%22+is%3Aopen) | RL and imitation-learning environments, learners and baselines for robots |
| [`track: robot-safety`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+robot-safety%22+is%3Aopen) | Shields, formal methods, answer-set rules and safety benchmarks |
| [`track: perception`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+perception%22+is%3Aopen) | Cameras, VLMs and edge perception on CPUs and small devices |
| [`track: spatial-sim`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+spatial-sim%22+is%3Aopen) | Agents in shared space: population, crowd and city simulation |
| [`track: fleets-and-ops`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+fleets-and-ops%22+is%3Aopen) | Warehouses, fleets, scheduling and industrial operations research |
| [`track: robotics-integration`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+robotics-integration%22+is%3Aopen) | ROS 2, LeRobot, hardware and simulator adapters |
| [`track: benchmarks-and-data`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+benchmarks-and-data%22+is%3Aopen) | Sealed evaluation, datasets, baselines, receipts and licensing |
| [`track: curation`](https://github.com/issues?q=org%3Adarg-labs+label%3A%22track%3A+curation%22+is%3Aopen) | No-code: lists, docs review, dataset and licence checks |

Sizes: **S** is under two hours, **M** is about a day, **L** is several days or open-ended.

## Claim an issue

Comment on the issue to say you are taking it, and a maintainer will assign it to you. If you stop working on it, say so in a comment so someone else can pick it up. Please don't open a pull request for an issue that someone else has claimed in the last two weeks without asking first.

For anything larger than a small fix that has no issue yet, open an issue first (or start a thread in [Discussions](https://github.com/darg-labs/.github/discussions)) so we can agree on the direction before you write code.

## The quality bar

Our rule is that **a reader can check every claim without trusting us.** Pull requests are reviewed against it:

1. **Receipts.** Every number in a README or a doc links to the committed file it came from (a CSV, JSON or log under `results/` or `receipts/`). Small artefacts are committed; large ones are recorded by SHA256 and location.
2. **Claim ledger.** A repository that reports results keeps a `CLAIMS.md`. A pull request that adds or changes a number adds or updates its row: claim, evidence file, command, commit and hardware.
3. **Sealed seeds.** Benchmark and test seeds are never used to build, tune or select anything: not scenarios, not hyperparameters, not checkpoints. Do all development and selection on the selection (dev) seeds, and touch the sealed seeds only through the repository's benchmark script. Tests in each repository fail if selection code reads them; don't weaken those tests.
4. **Controls next to every win.** A result that claims a method is better is reported beside random and the best non-learned baseline on the same seeds, with confidence intervals.
5. **An honest "What doesn't work yet".** Every README has this section. If your change finds a limit, a failure or a comparison that isn't like-for-like, add it there. Negative results are welcome contributions.
6. **Determinism.** Environments replay bit-for-bit from a seed where the world allows it. A change that alters trajectories for a fixed seed and action sequence bumps the environment's version (`-v0` to `-v1`) instead of silently changing a published ID.
7. **No leaks.** No secrets, `.env` files or machine-specific paths in commits.

## Pull requests

- **Keep them small.** One logical change per pull request. Several small pull requests are reviewed much faster than one large one.
- **CI must be green.** Run the repository's tests locally first (each `CONTRIBUTING.md` or README gives the commands).
- **Fill in the template.** The checklist covers tests, receipts, the CLAIMS row, sealed seeds and docs.
- **Link the issue** with `Fixes #N` or `Part of #N`.
- **AI-assisted contributions are fine.** You are responsible for every line and every number in your pull request, and you must have run what you report. Say in the description if you used AI tools.

## Licence of contributions

There is no CLA and no DCO sign-off. By contributing, you agree that your contribution is licensed under the licence of the repository you contribute to (see its `LICENSE` file).

## Research collaborations

We welcome research collaborators: people who want to run an experiment on one of our worlds, add a baseline, propose a new environment or co-write a result. Open an issue on the relevant repository with the **Research question** or **New environment** form (offered when you click *New issue*), or start a thread in [Discussions](https://github.com/darg-labs/.github/discussions).

## Credit and contributor teams

**The contributor wall.** The [organisation profile](https://github.com/darg-labs) shows everyone who has taken part in a public Darg Labs repository: merged pull requests and commits count, and so do issues and discussion threads. The wall is rebuilt automatically every week, so you appear without asking.

**Contributor teams.** Each project and each curated list has a team named `contrib-<repo>` (for example `contrib-waremax` or `contrib-awesome-robot-safety`), grouped under a parent team, `contributors`.

- **Who is invited.** After your first pull request is merged in a repository, a maintainer may invite you to that repository's `contrib-<repo>` team. A merged entry in one of the curated lists counts. When you have work merged in another repository, you can be added to its team too. You don't need to ask, but you can mention it in your pull request if you'd like to join.
- **What it allows.** Triage on that one repository: you can label, assign, close and reopen issues and pull requests, mark duplicates and request reviews, so you can help steer the work you know. It does not let you push, merge or change settings, and it gives no access to any other repository.
- **What it isn't.** It isn't a job, a maintainer role or a commitment. GitHub needs you to accept an invitation to the organisation for the team to hold your access, but that gives you nothing beyond triage on your teams' repositories. Your membership stays private unless you choose to show it on the organisation page, and you can leave at any time.

If you want a page in the hiring directory, see [darg-labs/talent](https://github.com/darg-labs/talent). A talent page and a team are separate: you can have either, both or neither.

## Conduct and security

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues privately as described in [SECURITY.md](SECURITY.md), never in a public issue. For questions, see [SUPPORT.md](SUPPORT.md).
