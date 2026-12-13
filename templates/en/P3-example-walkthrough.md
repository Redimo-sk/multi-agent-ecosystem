# Example walkthrough: one task from request to release

Fictional example: the project, the people and the data are invented.

A small workshop wants online booking. The task: send the customer a reminder one day before the appointment.

## Steps

| When | Role | What happens |
|---|---|---|
| Day 1 | Owner | Asks for the reminder. Writes the goal in one sentence. |
| Day 1 | Project manager agent | Turns the request into a task brief: goal, "must not change" (the booking form), done means, evidence, deadline. |
| Day 1 | Owner | Decides the channel on a decision card: e-mail first. |
| Day 1 | Executor agent | Builds the reminder job and writes tests. |
| Day 2 | Reviewer agent (different model family) | Reviews the change. Verdict: RETURN. |
| Day 2 | Executor agent | Fixes the finding and adds a test. |
| Day 2 | Reviewer agent | Reviews again. Verdict: PASS. |
| Day 2 | Owner | Checks the evidence and approves the release. |
| Day 2 | Project manager agent | Records the evidence and marks the task as waiting for the live check. |

## The finding

The Reviewer agent found that the job computes "one day before" in the server time zone. The workshop works in a local time zone. On the day the clocks change, a customer with an early appointment gets the reminder at the wrong hour, or on the wrong day.

**Fix:** store each appointment with the workshop time zone. Compute the reminder time in that zone. **New test:** an appointment on a clock-change date.

## Safety gates before release

- [ ] Personal data check: the reminder log holds no full e-mail address, only a booking number.
- [ ] Secrets are protected: the mail service key is a reference, not text in the code.
- [ ] Independent review by a different model family: PASS on the second round.
- [ ] The way back is written down: switch the reminder job off.

## Evidence record

| What | Evidence | Verified by | When | Next step |
|---|---|---|---|---|
| Reminder sent one day before | Test log, normal date | Reviewer agent | Day 2 | None |
| Clock-change case | Test log, new test | Reviewer agent | Day 2 | None |
| Release approved | Owner note | Owner | Day 2 | Check the first real reminders on Day 3 |
