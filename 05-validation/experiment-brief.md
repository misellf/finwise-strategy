# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** A user-level A/B test fits because I’m testing one change—the guided setup flow—and need a causal read on first-session imports. The historical monthly data doesn’t establish a link between import usage and conversion, so the test should measure behavior directly in each trial user’s journey.

_____

## Hypothesis + primary metric

If we Give new trial users a guided setup flow to connect or upload financial data, confirm which accounts to use, and reach their first model. for New trial users who haven’t yet imported financial data, randomly split between the guided flow and the current experience., we expect to see More users successfully import financial data in their first session, followed by more users running a first model before their trial ends..

**Primary metric:** Percentage of new trial users who successfully import financial data in their first session.

**Success threshold:** A provisional 10 percentage-point increase in first-session import completion versus control. The dataset’s monthly Import Data rate averages about 39%, but that is not a first-session baseline; confirm the actual baseline and sample size before launch.

_____

## Guardrail + read date

- **Guardrail:** The data-import failure rate must not increase by more than 2 percentage points versus control. Also monitor support contacts related to setup.
- **Read date:** Read the result 8 weeks after launch, after a full weekly cycle has been covered. Don’t check results early; if the planned sample size hasn’t been reached, treat the result as inconclusive.

_____

## Next moves

- **If it clears your threshold:** Roll out the guided flow gradually, keep tracking first-model completion and trial-to-paid conversion, and confirm that the activation lift translates into paid customers.
- **If it doesn't:** Compare the user-level steps—setup started, import completed, model run—and review where users exit. Use that evidence to revise the flow before testing again.

_____
