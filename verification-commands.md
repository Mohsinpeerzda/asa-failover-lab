# ASA Failover Verification Commands

## Track 1 — Active/Standby

```
show failover
```
The primary command. Shows This host / Other host, current state (Active / Standby Ready), per-interface monitored status, and — critically — the **last failover reason**. That field is usually the first real clue in an incident, and the first thing to paste into an incident writeup.

```
show failover state
```
Quick current-state summary: role, state, last transition reason — useful for a fast health check without the full verbose output.

```
show monitor-interface
```
Confirms exactly which interfaces are being watched for failover triggering — if an interface isn't listed here, its failure will NOT cause a failover.

```
show running-config failover
```
The actual failover configuration as running — compare Active vs Standby output here if you suspect config-sync drift.

```
no failover active   /   failover active
```
Manually force a graceful failover (run on the Active unit) — the way to test a *planned* failover without waiting for a real fault.

---

## Track 2 — Multi-Context Active/Active

```
show context
show context detail
```
From the system execution space: lists every context, its allocated interfaces, config-url, and load state, plus per-context resource utilization in the `detail` form.

```
show failover group 1
show failover group 2
```
Each failover group's independent Active/Standby state. You are now tracking **two separate HA relationships** on the same physical pair — always check both, never assume group 2 mirrors whatever you just saw for group 1.

```
changeto context CustomerA
```
Switches your CLI session into that context — every single-context command (`show conn`, `show xlate`, ACL hit counters, etc.) then applies exactly as documented in the ASA Fundamentals topic.

```
changeto system
```
Returns to the system execution space, where all failover-group and context-allocation commands live.

---

**Note:** command output formatting varies by ASA software train, and the multi-context failover-group syntax specifically has had documented changes across releases — cross-check exact output fields against the Cisco ASA configuration guide for your running version before relying on a specific field in production, or before quoting one verbatim in an interview.
