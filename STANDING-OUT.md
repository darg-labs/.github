# Standing out as a Darg Labs contributor

A merged pull request is good. A merged pull request that people can find, that you can explain in an interview, and that led to the next piece of work is much better. This guide is about the second kind. None of it is required: contribute however suits you. If you want your open-source work in robotics and physical AI to count for your career, this is what works.

## 1. Make your work easy to find

- **Star the projects you work on or use.** Starred repos show on your profile and tell visitors what you care about. Stars also help other people find the projects, which brings in more contributors and reviewers for your own work.
- **Work from a fork.** Your fork of `darg-labs/<project>` appears on your profile. It's also the normal way to open a pull request.
- **Follow [@darg-labs](https://github.com/darg-labs).** New projects, roadmap items and good first issues appear in your feed first.
- **Follow the people you work with.** Follow the people whose code you've reviewed, or who reviewed yours. Robotics is a small field, and they are the ones who will remember your name.

Do these things because they're true: star what you'd recommend, and follow people you've actually worked with. Mass-starring and follow-for-follow get noticed for the wrong reasons.

## 2. Be visible in the conversation, not only in the diff

The contributors people remember are the ones who help in the open.

- **Reply on issues.** Reproduce a bug someone reported on your machine and say which OS, Python and Rust versions you used. Confirm a fix works. Point to the line of code that answers a question.
- **Review other people's pull requests.** You don't need to be a maintainer. A careful review that catches one real problem is worth more than a drive-by approval. In our projects the problems that matter are usually a seed that leaks from the test split into tuning, a result with no command behind it, or a change that alters a trajectory without saying so.
- **Answer in Q&A.** If you got the simulator building last week, someone is stuck on it this week.
- **Weigh in on design questions** in the Ideas category. People who run real robots, fleets or plants see problems that simulation people miss, and their views count as much as engineering ones.
- **Take a research question** if you're a student or researcher. A notebook, a baseline run on sealed seeds or a short write-up counts as a contribution.

Keep comments specific. "I'd like to work on this" plus a two-line plan gets you assigned. "+1" doesn't help anyone.

## 3. Join a contributor team

Every project and curated list has a contributor team, named after the repository (for example `contrib-waremax`), with triage access to that one repository. Members can label, assign and close issues, and they are asked to review pull requests in their area.

After your first pull request is merged in a repository, a maintainer may invite you to its team; a merged entry in a curated list counts. Reviews, answers in Discussions and careful issue triage are what make an invitation likely, and what make the role useful once you have it. If you think you're ready, say so in the [General category](https://github.com/orgs/darg-labs/discussions/categories/general). Accepting puts you in the GitHub organisation, and if you make your membership public, your profile shows the Darg Labs badge. The details are in [CONTRIBUTING.md](CONTRIBUTING.md#credit-and-contributor-teams).

## 4. Put it on your CV

Open-source work is evidence an employer can click on. Make that easy for them.

- **Link the merged PRs, not just the repo.** A hiring manager won't dig through a commit history.
- **Name the robot, the task or the benchmark, and the measured outcome,** not only the language. For example:
  - *Added a golden-trajectory test to WareMax, an open-source warehouse-robot simulator and RL benchmark, so CI now checks that a seeded episode replays identically on Linux, macOS and Windows (link to PR).*
  - *Trained a MaskablePPO dispatcher on WareMax's `MixedFleetTight-v1` and reported its service level over the 30 sealed benchmark seeds, paired against the best heuristic with a 95% interval; results, command and commit are in the repo (link to PR).*
  - *Reviewed licences and added 12 entries to a curated list of open warehouse simulators and multi-robot path-finding tools (link to PRs).*
- **Use the number the repo reports, with its interval and its seeds.** "Beat the baseline" means little. "Plus N points of service level over 30 sealed seeds, paired, 95% CI" means a lot, and a reviewer can check it.
- **Count reviews and domain work.** "Reviewed 6 pull requests on a deterministic robot simulator" is a real line. So is "checked licences for 40 entries in a curated list".
- Add the projects to LinkedIn under **Projects** or **Volunteering**, with the same links.

## 5. Write about what you built

One short post about a real problem you solved is worth more than a long list of PRs. Good topics:

- **a benchmark result with receipts:** what you ran, on which scenario and seeds, the command, the commit, the hardware and the raw CSV, with the controls (random and the best heuristic) beside your number;
- a negative result: what you expected to beat the heuristic, and why it didn't;
- the determinism or seeding bug you found and how you proved the fix;
- getting a simulator, policy or perception model running on hardware you own (a laptop CPU, a Raspberry Pi, a Jetson, a real arm);
- what you learned on your first open-source robotics contribution.

Post it wherever you write (your blog, dev.to, Medium, LinkedIn or Hashnode), then share the link in **[Show and tell](https://github.com/orgs/darg-labs/discussions/categories/show-and-tell)**. We read every one, and we link good posts from the project.

Keep the facts right: link the PR and the results file, report the seeds and the interval, and don't present a simulation result as a result on a real robot, or an experimental feature as a production system.

## 6. Let a coding agent update your profile README

Your GitHub profile README (`<your-username>/<your-username>`) is the first thing people see. A coding agent such as Claude Code, Codex, Cursor or Copilot can update it in a few minutes. Paste something like this:

> Look at my GitHub activity with the `gh` CLI: my merged pull requests and reviews in the darg-labs organisation and my other recent open-source work. Then update the README in my `<username>/<username>` profile repo. Add an "Open source" section listing each project I've contributed to, with a one-line description, links to my merged PRs and what each one changed, in plain language. Where a PR reports a benchmark or measured result, name the environment or robot, the seeds and the number exactly as the PR states it. Keep my existing content, don't invent anything I didn't do, and show me the diff before committing.

Check the result before you push. You're responsible for what it claims.

## 7. A few things to avoid

- **Claiming several issues at once.** Take one, finish it, then take the next. Good first issues are kept for newcomers. If you've already had a few merged, pick `help wanted` work instead.
- **Opening a PR for an issue that isn't assigned to you.** Comment first and wait to be assigned.
- **Tuning on the test seeds.** Every benchmark here separates the seeds you may tune on from the seeds results are reported on. A result tuned on the sealed seeds will be sent back, however good it looks.
- **Posting unreviewed AI output.** Use coding agents as much as you like, but read, run and understand what you submit. Reviewers can tell.

## Get hired for it

Once you have a merged pull request, you can add yourself to **[darg-labs/talent](https://github.com/darg-labs/talent)**, a directory of people who have shipped Darg Labs work, for robotics, physical-AI and industrial-AI hiring.

## Where to start

- Roadmap board: https://github.com/orgs/darg-labs/projects/1
- Call for contributors: https://github.com/orgs/darg-labs/discussions/1
- Pick a track: https://github.com/orgs/darg-labs/discussions/9
- Introduce yourself: https://github.com/orgs/darg-labs/discussions/3
- Open research questions: https://github.com/orgs/darg-labs/discussions/6
