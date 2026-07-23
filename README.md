# Cisco ASA Failover Lab — Active/Standby & Multi-Context Active/Active

A documented lab build and validation methodology for both Cisco ASA failover models — the same HA-testing discipline as the [Check Point ClusterXL lab](../checkpoint-clusterxl-ha-lab) in this portfolio, applied to Cisco ASA's two distinct failover architectures.

## Problem

"We have failover configured" only means something once it's actually been tested — under a planned failover, an unplanned one, and the specific failure mode (a severed failover link) that risks split-brain instead of a clean transition. This is doubly true for Active/Active, where a failure needs to be proven **independent per failover group**, not just "the pair failed over."

## Environment

- Two tracks, each on its own pair of Cisco ASA units (ASAv in GNS3/EVE-NG, or physical hardware)
- **Track 1**: single-context Active/Standby
- **Track 2**: multi-context Active/Active (two contexts, two failover groups)
- All addressing throughout is example/lab-only — not tied to any employer or client environment

## Architecture

### Track 1 — Active/Standby
![Active/Standby topology](diagram-active-standby.svg)

One unit passes all traffic; the other holds a synced state table via a dedicated stateful link and takes over on failure. Failover (control-plane) and stateful (data-sync) links are kept separate — sharing them with production data traffic, or with each other, removes the isolation that makes split-brain unlikely.

### Track 2 — Multi-Context Active/Active
![Multi-context Active/Active topology](diagram-multi-context-aa.svg)

Contexts are split into two failover groups; each physical unit is the preferred Active owner of one group. Both units genuinely pass traffic under normal conditions — but any *single* context is still Active/Standby, never processed by both units at once. The admin context is always a member of failover group 1 — a fixed platform rule.

## Implementation

```
asa-failover-lab/
├── README.md
├── diagram-active-standby.svg
├── diagram-multi-context-aa.svg
├── verification-commands.md          # commands for both tracks, with what each tells you
├── test-plan-active-standby.md       # 5 scenarios, results left blank for real lab data
├── test-plan-active-active.md        # 5 scenarios, results left blank for real lab data
└── configs/
    ├── active-standby-unit-A-primary.txt
    ├── active-standby-unit-B-secondary.txt
    ├── multi-context-system-unit-A.txt
    ├── multi-context-customerA.txt
    └── multi-context-customerB.txt
```

All configs are sanitized, lab-only reference material — see the disclaimer in each file. The multi-context Active/Active syntax in particular is flagged for verification against Cisco's current documentation before any production use; that flag is intentional, not a gap in the writeup — see `configs/multi-context-system-unit-A.txt`.

## Verification & Testing

- [`verification-commands.md`](verification-commands.md) — `show failover`, `show failover group 1/2`, `show context detail`, and what each one actually tells you during an incident
- [`test-plan-active-standby.md`](test-plan-active-standby.md) — 5 scenarios including a direct stateful-vs-non-stateful comparison
- [`test-plan-active-active.md`](test-plan-active-active.md) — 5 scenarios proving per-group independence, plus the higher-risk shared-failover-link case

## Outcome

Between the two tracks, this project demonstrates the full range of ASA HA reasoning a Senior Network Security Engineer interview is likely to probe: the mechanics of stateful vs. non-stateful failover, the architectural trade-off of Active/Active's added complexity versus two independent Active/Standby pairs, and — most importantly — a test methodology that explicitly includes the negative case (split-brain) that most write-ups skip entirely.

## Lessons learned / next steps

- A natural extension: a small Netmiko/Paramiko script that logs into both units of either track, parses `show failover` / `show failover group`, and alerts on any state that doesn't match an expected baseline — generalizing the same idea as the `firewall-rule-audit` project from health-checking rule bases to health-checking HA state, across vendors.
- Track 2's resource-class capability (`limit-resource`, referenced in `configs/multi-context-customerB.txt`) is deliberately left as a stub rather than fully built out here — a good focused follow-up lab on its own, specifically testing what happens to Context B when Context A is deliberately overloaded without a resource class in place.
- Pairing both tracks' test plans with the ClusterXL lab's identical structure makes a strong talking point on its own: the same HA-validation discipline applied consistently across two different firewall vendors.

## Disclaimer

All IPs, VLANs, hostnames, and addressing in this repo are example/lab values. No real employer or client environment, configuration, or credentials are represented. The multi-context Active/Active configuration syntax should be verified against Cisco's current official documentation for your specific ASA software version before any production use.
