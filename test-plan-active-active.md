# Track 2 Test Plan & Results — Multi-Context Active/Active Failover

Same honesty note as Track 1: this is a methodology and results template, not fabricated findings. Run it in a multi-context ASAv/EVE-NG lab and fill in real numbers.

## Test setup

- Two continuous ping streams: one to a host behind CustomerA's inside interface, one to a host behind CustomerB's inside interface — run simultaneously so you can see each group fail over **independently**
- `show failover group 1` and `show failover group 2` polled on both units throughout every test
- `show context detail` before and after each test, to confirm resource isolation held even during a failover event

## Test scenarios

| # | Scenario | Trigger | Expected behavior |
|---|---|---|---|
| 1 | Fail an interface inside CustomerA only | Shut CustomerA's `inside` interface on Unit A | Only failover **group 1** flips to Unit B; group 2 (CustomerB) is completely unaffected — this is the core Active/Active claim, and the single most important thing to prove |
| 2 | Fail an interface inside CustomerB only | Shut CustomerB's `inside` interface on Unit B | Only failover **group 2** flips to Unit A; group 1 unaffected — the mirror-image proof of scenario 1 |
| 3 | Shared failover link severed | Disconnect the FAILOVER link (shared by both groups) | Neither group should split-brain — check **both** groups' state on **both** units; a shared-link failure is a bigger blast radius here than in Track 1, since it risks two independent HA relationships at once |
| 4 | Preempt / fail-back behavior | Restore the failed interface/unit from scenario 1, with `preempt` configured | Confirm whether ownership automatically returns to the original preferred unit, and how long that takes |
| 5 | Admin-context confirmation | `show context` + `show failover group 1` | Confirm CustomerA (admin-context) is in fact a member of group 1 — verifying the fixed platform rule, not a failover trigger test |

## Results (fill in after running each scenario)

| # | Scenario | Group affected | Failover time (s) | Other group impacted? (should be NO) | Notes |
|---|---|---|---|---|---|
| 1 | CustomerA interface down | Group 1 | | | |
| 2 | CustomerB interface down | Group 2 | | | |
| 3 | Shared FO link severed | Both (risk) | | | confirm no split-brain in either group |
| 4 | Preempt / fail-back | Group 1 | | n/a | |
| 5 | Admin-context check | — | n/a | n/a | pass/fail only |

## What "good" looks like

- Scenarios 1 and 2 each affect **only** their own group — if failing a CustomerA interface ever changes CustomerB's failover state, that's a real, portfolio-worthy finding (a config or platform issue), not just a failed test.
- Scenario 3 is the one to take most seriously: a shared control-plane link means its failure mode is genuinely riskier than Track 1's single-group case — this is worth being able to articulate as a real architectural trade-off, not just a lab curiosity.

## Lessons learned template

_Capture what actually happened vs. expected, especially for scenario 3 — this is the scenario most likely to surprise you, and the one most worth writing up in detail._
