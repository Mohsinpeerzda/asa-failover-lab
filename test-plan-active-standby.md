# Track 1 Test Plan & Results — Active/Standby Failover

This is a test plan, not a report of results I ran myself — I don't have live ASA hardware/ASAv licensing to execute against from this environment. Build this in GNS3/EVE-NG (ASAv images) or on physical lab units, run each scenario, and fill in the blanks with real numbers. A template with real recorded results — even modest ones — is far more credible in an interview than invented numbers presented as fact.

## Test setup

- Continuous ICMP ping to the **inside VIP-equivalent** (in single-context Active/Standby, this is simply the shared interface IP, since there's no separate cluster VIP concept like Check Point — the physical Standby unit's IP is dormant until it becomes Active) from a host on the internal LAN
- A long-lived TCP session (persistent SSH or a large file transfer) through the firewall, to directly observe whether **stateful** failover actually preserves it
- `show failover state` polled on both units every 1–2 seconds during each test, to timestamp the actual state transition

## Test scenarios

| # | Scenario | Trigger | Expected behavior |
|---|---|---|---|
| 1 | Planned failover | `no failover active` on ASA-A | ASA-B becomes Active; long-lived session survives (stateful failover working) |
| 2 | Monitored interface failure | Shut/disconnect ASA-A's `outside` interface | Automatic failover triggers; confirm via `show failover` last-reason field |
| 3 | Full unit outage | Power off / reload ASA-A | ASA-B takes over; ASA-A rejoins as Standby once back online |
| 4 | Failover link severed | Disconnect the dedicated FAILOVER link only (both units otherwise healthy) | **Must NOT** result in both units believing they're Active (split-brain) — this is the most important negative test |
| 5 | Stateful vs. non-stateful comparison | Repeat scenario 1 with the stateful link intentionally disabled | Long-lived session should now RESET instead of surviving — this isolates exactly what the stateful link buys you |

## Results (fill in after running each scenario)

| # | Scenario | Failover time (s) | Long-lived session survived? | Notes |
|---|---|---|---|---|
| 1 | Planned failover | | | |
| 2 | Interface failure | | | |
| 3 | Full unit outage | | | |
| 4 | Failover link severed | | | (confirm no split-brain — record both units' `show failover state` output) |
| 5 | Stateful disabled | | (expect: NO) | confirms stateful link's actual function |

## Lessons learned template

_After running the tests: what matched the expected behavior, what didn't, and why. This section — not the raw timing numbers — is what actually demonstrates troubleshooting ability to a reader._
