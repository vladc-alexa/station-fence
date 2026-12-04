# Loop prompting (Antigravity / any agent IDE)

One **window** (the 5-hour quota refresh) = **one loop** = **one verifiable delta**.
The repo is the memory, not the chat: every loop starts a **fresh chat** and re-reads
`AGENTS.md` + `git log`. A long chat re-sends the whole transcript every turn and starts
inventing its own conventions — that is how the palette and the click mapping got broken before.

## The header (paste verbatim at the start of every loop)

```
Repo: this one (station-fence, Godot 4.7, GDScript, no plugins).
First: read AGENTS.md, then `git log --oneline -5`. Follow the rules there over anything else.

Objective: <ONE line — see docs/agent-loop.md for the list>

Rules:
- Plan first (3-6 bullets, files you will touch), then implement. No file outside that plan.
- Sim logic stays in scripts/core + scripts/autoload and stays headless-testable. UI in scenes/fp.tscn only.
- Art is never hand-dropped: regenerate through tools/ and keep the palette locked.
- Verify with the repo's own gate, not by reading code:
    ./check.sh        -> must print ALL GREEN
    (visual loops only) desktop:  godot --path . --rendering-driver opengl3 --resolution 1440x810 -- --shot=loop.png
    (visual loops only) headless: xvfb-run -a godot --path . --rendering-driver opengl3 --resolution 1440x810 -- --shot=/tmp/loop.png
- If the gate fails twice, STOP and report the two failure logs verbatim. Do not widen scope to hide it.
- Commit straight to main when green: one commit, message = what changed + the gate output.
- Stop when the objective is done and the gate is green. Do not start the next objective.
```

## The six loops, in order

| # | Objective (one line for the header) | Gate |
|---|---|---|
| 1 | Every click gives visible confirmation: water level per bench, lamp on/off state, day-end summary card with cash/rating delta | `check.sh` + `/tmp/loop.png` + clicktest PASS |
| 2 | Rating tiers drive content: tier 2/3 unlock 2 new species (data/*.json) and 2 new visitor archetypes | `balance_sim.gd -- 30` table shows rating growth, no bankruptcy |
| 3 | Make data/quests.json real: accept a contract, deliver by day N, reward or penalty applied | unit tests for accept/deliver/expire + `check.sh` |
| 4 | Juice pass: coin SFX on sale, floating +cash number, screen shake on walkout, day-end card | `check.sh` + 3 screenshots (morning/mid/day-end) |
| 5 | Save robustness: save version field, autosave each morning, load an older save without losing the run | new test that loads a v1 fixture + `check.sh` |
| 6 | Content pass: +8 species / +12 goods with palette-locked sprites generated via tools/ | `check.sh` + regenerated atlas preview PNG |

Order matters: 1 before 4 (juice needs the feedback hooks), 2 before 3 (contracts need the
tiers), 6 last (content is the cheapest thing to do with leftover quota).

## Turning the loop

- **One objective per window.** Two objectives = the agent half-finishes both.
- **Fresh chat per loop.** Cost and drift both come from carrying context.
- **Read the diff before accepting the commit.** Cheapest review you will ever do.
- **Parallel only on disjoint files** — art tooling in one agent while sim code runs in another.
  Two agents in `scenes/fp.tscn` will conflict.
- **A failed loop is still progress:** commit nothing, keep the failure log, and make it the
  first line of the next loop's objective ("check.sh fails with X — fix that first, nothing else").
