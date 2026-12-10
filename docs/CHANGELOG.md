# Changelog

## 1.0.1

- Management letter: full process template (who leads it, a format you can keep, a simple structure, tone, what to leave out). Six templates are still minimal versions.
- Roadmap: log as an audit trail.

## 1.0.0

First full release: every CFO skill gets guidance, backed by reference pages and process templates.

- One skill folder per CFO skill (15), each naming the reference pages and processes it uses and what it doesn't cover yet. "Answer fund dynamics / LPA question" becomes `fund-rules`.
- `references/`: 25 shared reference pages, from valuation, LP reporting, accounting and audit to tax, regulation, AML/KYC, CRS/FATCA, ESG, cash, payment security, operations, the management company, fund setup, fund model, fundraising and the annual cycle.
- 29 process templates, from onboarding, the quarterly LP report and the valuation round to payments, audit and tax; seven are minimal versions so far. The draft-report review also flags NAV mismatches, sensitive information and valuation questions.
- Menu option 3, Periodic task check, is live. What each Menu option does now lives in `skills/fundcfo/system/menu.md`.
- A request can draw on several CFO skills at once.
- Two ways to use FundCFO: light (just ask) or holistic (onboarding, tasks, handbook). Setup explains both; new projects start light, with no starter tasks, and FundCFO nudges lightly when knowing the setup would help. Menu option 4, "About / getting started", explains it, and so does asking any time.
- Trust on first use: before asking for folder access, FundCFO says what it keeps where and what it reads. Questions work without any folder. It reads the user's other files only when pointed to them. README: "What FundCFO touches on your machine".
- Tasks can have notes files in `notes/`; onboarding keeps its findings there rather than in the handbook, and logs observations as Backlog tasks.
- General CFO approach: accuracy with pragmatism, attention to risk, clear-cut on technicalities, extra care on cash and tax, and an opinionated stance with **Debatable** markers.
- Handbook gets `structure.md` for the setup's structural facts; existing projects get it on upgrade. It supports funds still in setup.
- `skills/fundcfo/references/` renamed `system/`.

## 0.5.1

MIT license.

## 0.5.0

Data gets a fixed home.

- Instructions are no longer written for a plugin only. They rely on no host features, so the same files can run in Cowork, Claude Code, an Agent SDK agent, a managed agent or another model. Data is found the same way everywhere, and shell commands say what they are for.
- Data lives in one root, `~/Documents/FundCFO` (or `FUNDCFO_HOME`), with one folder per project. The session's folder no longer matters, so the in/outside-a-working-folder logic, `AGENTS.md`/`CLAUDE.md` in the data, and auto-start on "hey" are gone.
- Projects: sticky active project; "switch project", "new project" and "move project". A project can live in any folder; the root config records where.
- `<home>/config.yaml` records the data version. Data upgrades list their changes and ask first. Folders from 0.4 or earlier are offered a move into the data root, or can stay where they are as a project.
- Startup asks for access to the data folder right away, for no more than it needs, and won't set up in an existing `Documents/FundCFO` folder that isn't FundCFO's.
- Update notice: once a day, FundCFO checks GitHub for a newer version and says how to update.
- Menu: dropped "Check email / Slack".

## 0.4.0

Structure for a complete plugin; little new content.

- Entry depends on location. In a working folder: status line and Menu, or straight to a request. Outside one: the plugin asks whether that's intentional and offers a question-only session, directions to the working folder, or setup. The Menu is now part of the shared rules.
- New working-folder layout: `tasks.md` (was `todos.md`), `log.md` (was `actions.md`), `handbook/` with processes and reference notes, `AGENTS.md` as the startup source with `CLAUDE.md` pointing to it. Existing folders are offered a rename.
- Process templates at the plugin root. The draft-report review moved there.
- Modes: `assistant` (default) and `auto`.
- Shared rules gain a General CFO approach. Startup checks the folder on every run and offers fixes instead of stopping.
- `config.yaml`: `team_name` replaces `fund_name`; new `mode` and `handbook` keys.
- First run seeds two tasks: Onboarding and Complete the handbook.

## 0.3.3

Narrower no-narration rule: setup and file mechanics only.

## 0.3.2

Design-rationale prose removed from the operational files.

## 0.3.1

Startup rebuilt inline; the entry skill can be invoked by the model.

## 0.3

Fixes from the second Cowork test round.

## 0.2.2

One cloud-to-local move allowed for plugin-owned files.

## 0.2.1

Dropped the step asking the user to check Finder.

## 0.2

Fixes from the first smoke test in Claude Code.

## 0.1

First version: the Do reporting skill, with draft-report review.
