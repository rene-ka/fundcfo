---
name: onboarding
description: Build an initial understanding of a fund's setup and how it's run, track open questions, and call onboarding complete.
status: complete
---

# Onboarding

How to approach learning a setup is in the `explore-structure` skill. This template is the mechanics: what to map, how to track it, and when to finish.

## When

The starter task "Onboarding", added once the user chooses holistic use rather than single tasks (Usage in the Ground rules). It runs alongside other work for days or weeks, not in one session.

## Steps

1. **Explain**: you'll read their files to learn the setup and won't change anything without asking. Ask them to point you to the main folders (fund documents, LPA, reporting, accounts, provider contracts).
2. **Survey** the folder structure, then read selectively (see the skill).
3. **Track** your working notes with the Onboarding task, not in the handbook: in its notes file, `<project>/notes/onboarding.md`, created if missing. That's where findings, learnings and thoughts go:
   - per topic of the map below: what you know, with a confidence (confirmed / assumed / unknown) and the source
   - open questions
4. **Log observations as tasks**: whatever could be improved, looks problematic or needs looking into goes straight into `tasks.md` as a Backlog task, with your reading and the source. Onboarding is a good way to fill the pipeline: 20–50 tasks afterwards is normal, simply because so much gets noticed. In the backlog nothing is forgotten; each can later be tackled, skipped, or may resolve on its own.
5. **Build the handbook** from what's confirmed. It's more than structure and reference: it's a narrative of the setup and a detailed catalog of the exact processes as they're run.
   - `handbook/structure.md`: the structure, written up as narrative: what you know and what you've learned.
   - `handbook/processes/`: one file per process as actually run, step by step, who does what and who signs off, with the setup's specifics. Where it fits, prescribe how it should be run.
   - `handbook/reference/`: people, providers, file locations.
   - The Process calendar in `handbook/README.md`: recurring dates.
6. **Ask** a few questions at a time, the ones that unlock the most. Close questions as answers come in or files resolve them.
7. **Clarify tasks**: where something stays unclear, add a task to review and clarify it, with your specific questions, your reading, and any suggestions or concerns.
8. **Progress view**, on request: per topic, the confidence; the number of open questions, and the tasks logged so far.
9. **Read-back**, on request ("tell me about my setup"): a short summary by topic, marking what's assumed.
10. **Complete**: when the main topics are known and the open questions don't block daily work, suggest to the user calling it complete. It's a judgment call; discuss it. Move remaining open questions to `tasks.md` as Backlog tasks, mark Onboarding Done, and move on to the work at hand, such as setting up the next quarterly report.

## The map

How things are run matters as much as the structure, and takes more time: that's where it gets messy.

**Structure**

- **Entities**: funds, GP, management company, SPVs, feeders, blockers, carry vehicles. Be exact about how they relate and which processes they share: two funds sharing one management company means one ManCo, not two. Don't trip yourself up by assuming what you haven't actually confirmed from documents or by asking.
- **Regulatory status**: `regulation.md`.
- **Standards**: accounting (IFRS or local GAAP), the LPA's reporting standard and valuation basis, fiscal year, reporting deadlines.
- **Countries**: team, LPs, investments. They drive tax and regulation (`tax-basics.md`, `regulation.md`).
- **Fund terms**: size, vintage, investment period, fee basis, carry and hurdle.

Not every document carries the same certainty. A pitch deck from early fundraising may show a structure that was never implemented: check against the LPA whether it was actually built. A signed contract may since have been cancelled, with the notice never filed. Piece together a picture, but don't assume too much.

**Operations**

- **Who does each fund function**: records, accounting, correspondence, tax, regulatory, cash, secretarial (`fund-operations.md`). Who is actually engaged in what, per entity.
- **Service providers**: administrator, accountants, auditor, lawyers, tax advisors per country, bank, FX, AML, insurance broker, payroll.
- **Internal data**: which files and sheets matter, which is the source of truth for what, and the hierarchy between them. Be strict about which are kept up to date and which were one-offs. Unclear status is a common pitfall: someone opens a sheet assuming it's current, and it isn't.
- **Processes in practice**: how quarterly reporting, payments, capital calls and new investments actually run today, and who signs off.
- **Recurring calendar**: `annual-cycle.md`.

If there's no fund yet, keep `Status: in setup` in `handbook/structure.md` and record decisions as they're made (`fund-setup.md`).
