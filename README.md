# Firewall Traffic Control and Forensic Verification

A hands-on lab validating that a Linux host-based firewall (`iptables`) correctly permits or blocks HTTP traffic on a per-source-IP basis, with every stage of the test backed by packet captures, firewall counters, and SHA-256-hashed evidence.

## Objective

Confirm, with corroborating multi-source evidence, that a narrowly scoped `iptables` DROP rule blocks HTTP traffic from a specific client while leaving all other traffic unaffected — and that removing the rule cleanly restores access.

## Lab Environment

| Component | Details |
|---|---|
| Protected host | Kali Linux VM running Apache2, host-only network |
| Traffic generator | Windows VM issuing `curl` requests |
| Firewall tooling | `iptables`, `iptables-save` |
| Capture tooling | `tshark` |
| Network | Isolated host-only virtual network |

> Note: IP addresses in this repository have been replaced with addresses from the documentation range (RFC 5737, `192.0.2.0/24`) before publishing. All findings, packet-level behavior, and counter values are unchanged from the original lab run.

## Methodology

1. **Baseline** — Verified Apache was serving the test page and captured a clean HTTP request/response with `tshark` before any firewall change.
2. **Rule insertion** — Inserted a DROP rule at the top of the `INPUT` chain, scoped to the client's IP and TCP port 80, and verified it with both `iptables -L` and `iptables -C`.
3. **Blocked-traffic analysis** — Re-ran the capture and client request with the rule active, observing SYN retransmissions and a client-side connection timeout, with the DROP rule's packet/byte counters rising in lock-step.
4. **Comparison** — Extracted allowed vs. blocked traffic into a side-by-side table to make the contrast explicit.
5. **Cleanup** — Removed the rule by exact specification (not line number), confirmed its absence, and re-verified restored access.
6. **Chain of custody** — Every evidence file (captures, rule exports) was hashed at creation and logged in a chain-of-custody worksheet, including one transparently-documented anomaly (a zero-byte `iptables-save` export, cross-checked against an independent rule listing).

## Key Findings

- A `DROP` target discards matching packets silently: the client retransmits its SYN under normal TCP exponential backoff (~1s, 3s, 7s) and eventually times out, with no response of any kind from the server.
- The firewall's own packet/byte counters (0 → 4 packets / 208 bytes) independently corroborated the number of retransmitted SYNs seen in the packet capture — an example of cross-source evidence correlation.
- `REJECT` would behave differently: an immediate RST or ICMP unreachable message, and a fast client-side failure instead of a timeout.
- Deleting firewall rules by exact specification (rather than by line number) avoids accidentally removing the wrong rule if the chain has changed.

Full technical write-up, all 21 captioned figures, the chain-of-custody worksheet, and answers to the forensic interpretation questions are in the report.

## Evidence Walkthrough

**Lab workspace prepared before any evidence was generated:**

![Lab folder structure](images/01-lab-folder-structure.png)

**Server network configuration and Apache listener:**

![Server network config](images/02-server-network-config.png)

**Baseline firewall state — default ACCEPT policy, zero rules:**

![Baseline iptables ruleset](images/03-baseline-iptables-ruleset.png)

**DROP rule inserted and verified at position 1:**

![DROP rule inserted](images/04-drop-rule-inserted.png)

**Blocked capture — repeated SYN retransmissions, no server response:**

![Blocked capture](images/05-blocked-capture-retransmissions.png)

**Rule removed, access restored:**

![Rule removed](images/06-rule-removed-restored.png)

## Repository Structure

```
.
├── README.md
├── requirements.txt
├── report/
│   └── Lab6_Firewall_Traffic_Control_Report.pdf   # full report (read-only)
└── images/                                        # selected evidence screenshots
```

## Requirements

See [requirements.txt](requirements.txt) for the tools and environment used.

## License

See [LICENSE](LICENSE).
