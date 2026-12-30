# Methodology

How the AI productivity transfer test computes its numbers and reaches a decision.

These are proposed operating rules, not empirically established industry benchmarks.

## The signature metric

The productivity transfer ratio measures additional downstream labor as a percentage of the originating team's time savings.

```
productivity transfer ratio = additional downstream labor / originating team's time saved x 100
net time saved = originating team's time saved - additional downstream labor
```

Both inputs describe the same unit of work, such as one document or one ticket, in minutes.

**Originating team's time saved** is the time the team using the AI tool no longer spends on that unit.

**Additional downstream labor** is the work the AI workflow added for everyone else: review, rework, correction, escalation, and any new step that didn't exist before. Review that already happened under the conventional process doesn't count.

## Reading the ratio

| Ratio | State | Meaning |
|---|---|---|
| Under 100% | Net savings | The organization keeps part of the savings. |
| 100% | Break-even | Downstream work absorbs every minute saved. |
| Over 100% | Productivity loss | The organization absorbs more work than AI eliminates. |

Worked example: 60 minutes saved and 90 minutes of additional downstream labor give a ratio of 150% and net time saved of -30 minutes.

## The four gates

**Gate 1. Outcome integrity.** AI-assisted work meets the same acceptance criteria as conventional work. You answer this one. The tool records your answer.

**Gate 2. Productivity transfer.** Net time saved is above zero. The tool computes this from your two inputs.

**Gate 3. Specialist capacity.** The organization's experts can sustain the projected review workload at scale. You answer this one.

**Gate 4. Economic conversion.** The recovered hours translate into meaningful business value after AI-related costs. You answer this one.

## Decision rules

The tool applies these in order and stops at the first match.

| Decision | Condition |
|---|---|
| Stop | Gate 1, gate 2, or gate 4 fails. Rework consumes the savings, quality deteriorates, or costs become unacceptable. |
| Hold | Gates 1, 2, and 4 pass and gate 3 fails. Productivity improves, but downstream bottlenecks make scaling unsustainable. |
| Scale | All four gates pass. Quality holds, net savings materialize, and specialist capacity supports expansion. |

Break-even counts as a stop. At a 100% ratio, rework consumed the savings.

## Edge cases

- Time saved must be above zero. At zero the ratio is undefined, and the tool asks for valid inputs.
- Downstream labor can be zero. The ratio is then 0% and all the savings stay.
- The tool rounds displayed figures to one decimal place.

## What the tool doesn't do

- It doesn't verify your inputs. A ratio built on a guess is a guess.
- It doesn't compute gates 1, 3, or 4. Those need your acceptance data, your specialists' available hours, and your cost figures.
- It doesn't weight the gates. One failing gate decides the outcome.
- It doesn't store or send anything. Reloading the page clears your entries.

## Getting good inputs

Pilots usually time the originating team and ask nobody else. Before you trust the ratio, time a sample of downstream reviews for the same units of work. Ten timed reviews beat one confident estimate.
