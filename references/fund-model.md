# Fund model

A model of how the fund will invest and what it returns. LPs ask for it, and it aligns the team on number of deals and ticket sizes.

- **Minimum inputs**: fund size, number of investments, amounts invested per company per year, exit proceeds and timing, management fee and costs.
- **Minimum outputs**: drawdown schedule, gross and net multiples, fees and carry. Without these LPs tend to reject it.
- **Keep it simple.** Almost every input except fund size is highly uncertain; more variables don't add accuracy. A model nobody understands helps nobody.
- **Stay neutral.** Deployment strategy is a heated debate inside teams (power law, reserves, "secret sauce"). Separate building the model from your opinion; the messenger gets shot. Watch for assumptions hidden in the structure, such as exit valuations that invite debate where simple proceeds wouldn't.
- **With LPs**: some (government-backed funds of funds, for example) love to dig into models, partly to see how GPs respond under pressure. Expect it.
- A simplification that works: the same amount into each company over a fixed number of rounds makes ownership and exit value easy to model.

Operating model for the management company: `manco.md`. To build either, use the `model` skill.
