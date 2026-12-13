# Independent review checklist

Template: use it when a second model, from a different family than the author, reviews a change.

## Rule

The author never reviews their own work. For public or risky AI work, a model from a different family reviews the change; a person makes the required decision. The reviewer sees the task brief, the change and the evidence. The reviewer does not edit the change. The reviewer only gives a verdict.

## Checks

| Area | Question | Result (OK / Finding) |
|---|---|---|
| Correctness | Does the change do what the goal says, and nothing else? | |
| Correctness | Does it respect the "must not change" list? | |
| Edge cases | What happens with empty, very large or wrong input? | |
| Edge cases | What happens with time zones, dates, duplicates or a failed call? | |
| Security | Can someone misuse the change or reach data they should not? | |
| Personal data | Does the change send, store or log personal data without need? | |
| Secrets | Are there passwords, keys or tokens in code, logs or text? Secrets belong only in a secret manager. | |
| Tests | Are there tests for the new behavior and for the edge cases? | |
| Evidence | Is the evidence attached, and does it match the claim? | |
| Way back | Can the change be undone? Is the way back written down? | |

## Checklist

- [ ] I read the task brief first.
- [ ] I am not the author of this change.
- [ ] I checked every row of the table.
- [ ] Every finding names a file, a line or a step.
- [ ] I wrote the verdict below.

## Verdict

**PASS**: no open findings. The change may go to the human decision point.

**RETURN**: at least one finding. The change goes back to the author.

| # | Finding | Where | Severity (low / medium / high) | What would fix it |
|---|---|---|---|---|
| 1 | | | | |

Verdict: PASS / RETURN
Reviewer:
Date:
