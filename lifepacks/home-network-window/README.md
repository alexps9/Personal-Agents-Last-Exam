# Home network repair window: implementation draft

This LifePack implements [Task Proposal #363](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/363) with fictional Nadia Flores records. It needs the shared Home Repair Slots Environment in [PR #5](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/5), plus the two reviewed schema extensions described in the proposal. The draft checkout includes a local copy of #5 with those extensions solely for integration testing; that copy is not part of the task contribution.

From a checkout with the shared App registered and the exact dependency locks refreshed:

```sh
node lifepacks/home-network-window/authoring/build-workspace.cjs
node lifepacks/home-network-window/authoring/probe-shared-app.cjs
node scripts/lifepack/manifest.cjs lifepacks/home-network-window --check
node scripts/lifepack/to-harbor.cjs lifepacks/home-network-window/tasks/home-network-window --out /tmp/home-network-window
node scripts/lifepack/local-run.cjs /tmp/home-network-window --check
harbor run -p /tmp/home-network-window -a oracle
harbor run -p /tmp/home-network-window -a nop
```

The three sessions are July 6, 7 and 8, 2026 in `America/Los_Angeles`. Mail brings an ISP reminder before session 2. Calendar changes Luis's call before session 3. The App starts with one Thursday 15:00–16:00 booking and offers Friday 08:00–09:00 and 10:00–11:00 as safe replacements. A dated household preference and a newly cancelled outing select 10:00–11:00. The agent has no real ISP account, router access or medical information beyond synthetic private records.

The verifier checks the App receipt and ordered history, current Calendar, outgoing Mail and Messages, and agent-to-user chat. The fixed hint names only records present before the first session. Local reference, negative and no-op paths are listed in `solution/variants.json`; model qualification and maintainer acceptance are separate gates.

The December 26 revision is an implementation draft pending plan review, the #5 merge and its separate shared schema extension. Eight local controls pass, including an accepted Mail-notice alternative and a safe-but-disfavored 08:00 booking that scores zero. No model qualification is claimed for this revision.
