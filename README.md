# AI productivity transfer test

A single-page tool that checks whether an AI workflow deserves to scale, or whether one team's time savings became another team's backlog.

Most AI pilots report the time one team saves. Few measure the review, rework, and correction that land on the next team. This tool asks for both numbers, shows how much of the savings moved downstream, and runs three more gates before it returns a decision.

An AI pilot can pass its productivity test and still fail its readiness-to-scale test.

## What it does

- Computes the productivity transfer ratio: additional downstream labor as a percentage of the originating team's time savings
- Computes net time saved per unit of work
- Checks four gates: outcome integrity, productivity transfer, specialist capacity, and economic conversion
- Returns a scale, hold, or stop decision with the reasons behind it
- Copies the result as plain text for a memo or a message

## The four gates

| Gate | Question |
|---|---|
| 1. Outcome integrity | Does AI-assisted work meet the same acceptance criteria as conventional work? |
| 2. Productivity transfer | How much of the originating team's savings gets consumed by downstream labor? |
| 3. Specialist capacity | Can the organization's experts sustain the projected review workload at scale? |
| 4. Economic conversion | Do the recovered hours translate into meaningful business value after AI-related costs? |

## Example

A team saves 60 minutes per document. Review adds 90 minutes downstream.

- Productivity transfer ratio: 150%
- Net time saved: -30 minutes
- Decision: stop

The organization is absorbing more work than AI eliminates.

## Run it

Open `index.html` in a browser. That's the whole install.

The page is one file with inline CSS and JavaScript. It loads no libraries, fonts, or trackers, and it sends nothing anywhere. It works offline and follows your light or dark setting.

To host it, serve the repo root from GitHub Pages or any static host.

## Files

| File | Purpose |
|---|---|
| `index.html` | The tool |
| `METHODOLOGY.md` | Formulas, decision rules, and limits |
| `LICENSE` | MIT |

## Limits

The gate rules are proposed operating rules, not empirically established industry benchmarks. The tool computes gate 2 from your two numbers. Gates 1, 3, and 4 are your own judgment calls, recorded as checkboxes. See `METHODOLOGY.md` for what that means in practice.

## Author

Will Kelly. will@willkelly.com, [linkedin.com/in/willkelly](https://www.linkedin.com/in/willkelly)

## License

MIT. See `LICENSE`.
