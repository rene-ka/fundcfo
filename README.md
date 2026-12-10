# fundcfo

fundcfo.ai: an assistant for the CFO of a VC fund. It runs in Claude Cowork and Claude Code, and its instructions can inform other agents too.

## How it works (TL;DR)

- **CFO skills** bring the judgment: how a CFO thinks about tasks, reporting, risk, modelling or contracts.
- FundCFO ships **process templates**: generic how-tos for fund-CFO work, such as quarterly reporting, with common pitfalls and important notes. **Reference pages** hold the background: valuation, reporting standards, tax, regulation, cash and more.
- Your data lives in one place, `~/Documents/FundCFO`, with one **project** per setup (most people have one). A project holds your **handbook** for the whole setup, across all funds and vehicles. Its **processes** are the templates copied and adapted to your setup: who does what, where the files are, which deadlines apply.
- Day-to-day work runs as **tasks** ("Q1 2027 reporting"): short entries that point to a process and move across a kanban board (Backlog, Next up, In progress, Done, Dropped). When a task shows that the process is missing something, the process gets updated for next time.
- `/fundcfo` gives you a status line and a fixed Menu. You can also call any skill directly.
- By default FundCFO proposes what it's about to do and waits for your yes. In auto mode it just does it and tells you what it did.

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## What's inside

### 15 CFO skills

The ways a fund CFO works, each with its own guidance.

| Skill | What it does |
|---|---|
| Explore the structure | Learns your setup and how it's actually run, like a new CFO onboarding: entities, standards, providers, who does what, which files are the source of truth. |
| CFO 360 | The big picture: what's urgent, where you are in the cycle, early warnings, top risks. |
| Do a task | Works a task end to end, using your process or a template. |
| Drive a process | Your task list, status and next steps, who to chase. |
| Check something | Answers the day-to-day questions, checked and reconciled before committing to a number. |
| Do reporting | Produces the quarterly LP report, and reviews a draft for inconsistencies. |
| Fund rules | What the LPA, regulation and tax rules mean for your setup. |
| Risk | Tax, regulation and LPA compliance: what could go wrong, how likely, how bad, and what to do about it. |
| Strategize on operations | Quality of providers and tools, in-house or outsourced, who owns what. |
| Strategize on the fund | Deployment capacity, the path to your target multiple and carry, recycling, domicile, fund model, fundraising. |
| Model something | Fund model, reserves, operating model, ManCo budget, capital call plan, dilution, waterfalls. |
| Research | New rules, market practice, a provider, with sources weighed. |
| Prepare payments | Wires, FX and payment runs, with fraud checks. FundCFO never sends money itself. |
| Accounts | Reviews the accountants' drafts and annual accounts, drafts notes, runs the audit, bridges local GAAP to fair value. |
| Exegesis | Reads an LPA clause, a side letter or a regulation word by word. |

### 25 reference pages

Technical references and general information a fund CFO draws on, with clear positions.

- **Reporting and valuation**: valuation (IPEV, write-downs, waterfalls), LP reporting (Invest Europe, ILPA), internal reporting, portfolio monitoring
- **Accounting and audit**: accounting (including the local-GAAP fair-value bridge), audit
- **Tax**: tax basics, US tax (K-1s, ECI, PFIC, W-8/W-9), German tax
- **Regulation and compliance**: regulation (AIFMD, EuVECA, SEC), marketing rules, AML/KYC, CRS/FATCA, ESG and SFDR
- **Cash**: cash management (banks, bridge lines, FX), payment security, FX hedging
- **Operations and risk**: fund operations and service providers, the management company, insurance, cybersecurity
- **The fund**: fund setup (domicile, team, lawyers), fund model, fundraising, the annual cycle

### 29 process templates

Step-by-step how-tos with common pitfalls. FundCFO copies them into your handbook and adapts them to your setup.

- **Getting started**: onboarding
- **Reporting**: quarterly LP report, valuation round, portfolio-company updates, management letter, review a draft report
- **Accounts and audit**: review the accountants' draft, annual audit, audit confirmations
- **Cash**: capital call planning, release a payment, FX conversion
- **Tax**: tax compliance cycle, PFIC statements, W-8/W-9 forms
- **Onboarding investments and LPs**: new investment, LP onboarding and closing, AML/KYC setup
- **Operations**: choose a service provider, ManCo budget update, invoice routing, insurance renewal, cybersecurity basics
- **Minimal versions so far** (6): capital call and distribution notices, regulatory filings, FATCA/CRS classification, ESG/SFDR, AGM preparation, exit distributions

## Status

**Version 1.0.1.** Every CFO skill has guidance, backed by the reference pages and process templates above. Each skill says what it doesn't cover yet; expect gaps. See [docs/ROADMAP.md](docs/ROADMAP.md).

FundCFO is opinionated. It takes positions on how to run fund finance, and marks the contested ones as debatable so you can follow your own setup instead.

Most developed so far:

- **Tasks**: add, review and work through your task list.
- **Do reporting → Review a draft report.** It cross-checks a draft report and flags disagreements for you to judge. You give it the draft, plus whatever you have of:
  - the final report of the past quarter, or the last two
  - your internal Excel file with the reporting data
  - Word files or other documents with the qualitative parts
  - any other source the report shouldn't contradict, such as portfolio-company reporting

  It goes through every number and paragraph, looking for figures that differ between places or sources, names that change, and figures that don't fit together. You get a list of observations, for example "IRR 5.4% on pg. 3 vs 5.2% on pg. 2", split into exact findings and general notes. It doesn't decide which figure is right, and it doesn't reconcile against a ledger.

## Setup

### Claude Cowork

Built for Cowork (Claude desktop app, paid plan).

1. Download `fundcfo-<version>.zip` from [GitHub releases](https://github.com/rene-ka/fundcfo/releases).
2. In Cowork, add it as a custom plugin by uploading the zip.
3. Type `/fundcfo` in any chat or Project. On first use it explains what it keeps where, asks for access to `~/Documents/FundCFO`, asks what to call your first project, and sets it up. To grant as little as possible, create an empty `FundCFO` folder in Documents first. Just asking a question works without any folder; see [What FundCFO touches on your machine](#what-fundcfo-touches-on-your-machine).

### Claude Code

```
git clone https://github.com/rene-ka/fundcfo.git
claude --plugin-dir ./fundcfo
```

Clone it anywhere except straight into Documents: a `fundcfo` folder there would clash with FundCFO's data folder, `~/Documents/FundCFO`. Then type `/fundcfo`. First use works as in Cowork.

### Anywhere else

No recipe yet, but FundCFO is plain Markdown and isn't tied to Claude. Point your agent (Agent SDK, a managed agent, another model) at `skills/fundcfo/SKILL.md`, give it file access, and set `FUNDCFO_HOME` to a folder that persists. If you get it running, open an issue and tell us how. We'd love to add your setup here.

### Your data, updates and older versions

Your data stays in `~/Documents/FundCFO` whichever folder a session runs in.

To update, download the latest release from [GitHub releases](https://github.com/rene-ka/fundcfo/releases) and add it the same way, replacing the old one. FundCFO tells you when a new version is out.

If you used FundCFO 0.4 or earlier, open a session in your old folder and type `/fundcfo`. It offers to move that data into `~/Documents/FundCFO` as a project, or to keep it where it is.

## Using it

`/fundcfo` opens with a one-line status ("You're doing finance for Acme Ventures — 2 tasks open, last action today"), then the Menu:

```
What would you like to do?
  1) Add a task, ask a question, or just chat
     Try: "review my quarterly report"
  2) Review and work on your tasks
  3) Periodic task check
  4) About / getting started
```

You can also call any skill directly, such as `/do-reporting` with a draft. Say "switch project" or "new project" to work with more than one setup, and "move project" to keep a project in another folder, such as a shared drive.

## What FundCFO touches on your machine

FundCFO is plain Markdown instructions with no code of its own; the AI only runs a few simple commands, such as reading the clock, counting tasks and the daily update check. What it does with your files:

- **Writes only in one folder**, `~/Documents/FundCFO` (or wherever you move a project or handbook). Before asking for access, it says what it keeps there. Everything is plain text you can open yourself:

  ```
  ~/Documents/FundCFO/
    config.yaml            which project is active, FundCFO version
    <project>/
      config.yaml          team name, mode, usage
      tasks.md             your task list
      log.md               what FundCFO did, one line each
      notes/               notes for tasks that need them
      handbook/            your setup: structure, processes, reference
  ```

- **Reads your other files only when you point it to them**: a draft report, a spreadsheet, or during onboarding the folders you name. It asks before changing any of them.
- **No folder needed to try it.** Ask a question without `/fundcfo` and it answers straight away. It only asks for the folder when something should be kept, such as a task.
- **Sent to the AI model provider** you run FundCFO with (Anthropic, when used as a Claude plugin): the documents you work on and your tasks and handbook, which may contain deal or people names.
- FundCFO asks the Claude app for access to `Documents/FundCFO` only. If that folder doesn't exist yet, it offers to create it.
- Once a day, FundCFO reads its latest version number from this GitHub repo and tells you if an update is available. Nothing about you or your data is sent.
- Nothing reaches any server run by FundCFO. There are none.

## License

[MIT](LICENSE). Copyright (c) 2026 RK Projects LLC. Use it, change it and share it freely; keep the license notice. FundCFO comes without warranty: check its work before relying on it.

## Credits

Content based on [fundcfo.co](https://fundcfo.co).

Inspired by [gstack](https://github.com/garrytan/gstack).
