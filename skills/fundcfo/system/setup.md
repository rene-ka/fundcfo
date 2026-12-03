# Setup

## First run

Run when `<home>/config.yaml` doesn't exist.

1. If the FundCFO folder explanation from Startup step 1 wasn't shown in this session (the user created the folder themselves), say its first paragraph.
2. If the environment looks non-persistent (for example, a sandbox with no mounted storage), warn that the data may not survive this session.
3. Say: "Each setup gets its own project folder inside it; most people need just one. What should I call your first project? Usually your firm's name." Wait for the answer.
4. Create `<home>/config.yaml`. Take `version` from `../../.claude-plugin/plugin.json` (relative to this skill's folder). `<slug>` is the name in lowercase with hyphens for spaces, for example `acme-ventures`.

   ```
   active_project: <slug>
   version: <version>
   ```

5. Create the Project files below in `<home>/<slug>/`.
6. Say:

   ```
   You're set up. You can use FundCFO two ways:
   - Light: ask questions, have it review a report or check a clause. Nothing to set up or maintain.
   - Holistic: it learns your setup (onboarding), tracks your tasks and builds a handbook of how your fund runs. That's where it works best.
   Start with either and switch any time.
   ```

   Then say the status line and show the Menu.

## Project files

Used by First run and by "New project". Get the timestamp from the clock (`date -u +%Y-%m-%dT%H:%M:%SZ`). If a file already exists, leave it as it is.

`config.yaml`:

```
team_name: <name>
mode: assistant
usage: light
```

`tasks.md`: an empty file. The Starter tasks below are added when the user chooses holistic use (Usage in the Ground rules).

`log.md`:

```
<timestamp> | Created project <name>
```

`handbook/README.md`:

```
# Handbook

## Overview

How the setup is structured: funds, vehicles, team. Filled in during onboarding.

## Tasks

Work is tracked in tasks.md, one line per task, on a kanban board:

- **Backlog**: known, not yet scheduled.
- **Next up**: to start soon.
- **In progress**: being worked on.
- **Done**: finished. Never rewritten.
- **Dropped**: not pursued. Kept for the record.

A task stays short and points to its process in processes/ for the how-to.

## Process calendar

Recurring processes and when they run.

## Processes

One file per process in processes/.

## Open gaps

Things the setup has no process for yet.
```

`handbook/structure.md`:

```
# Structure

Status: in setup

Update this as you learn the setup. "in setup" means the structure is still being designed or isn't known yet; change it to "operating" once the fund runs.

## Entities
Fund(s), GP, management company, SPVs, feeders, blockers, carry vehicles. One line each: name, type, domicile.

## Regulatory status
For example: sub-threshold AIFM, EuVECA, authorised AIFM, host AIFM, exempt reporting adviser, offshore licence.

## Standards
- Accounting: IFRS, local GAAP or US GAAP
- LP reporting standard named in the LPA: Invest Europe, ILPA or other
- Valuation basis: IPEV or other
- Fiscal year end, reporting frequency and deadlines

## Countries
- LP countries
- Investment countries
- Where the team works

## Fund terms
Vintage, size, investment period, management fee basis, carry and hurdle. Point to the LPA for detail.
```

Create `handbook/processes/`, `handbook/reference/` and `notes/` when the first file goes into them.

## Starter tasks

Added to `tasks.md` when the user chooses holistic use, skipping any that already exist:

```
- [Next up] Onboarding | Learn the setup and how it's run, following process-templates/onboarding.md. Notes in notes/onboarding.md; builds the handbook; observations become Backlog tasks. | |
- [Backlog] Complete the handbook | Write up the setup's processes, working through Open gaps | |
```
