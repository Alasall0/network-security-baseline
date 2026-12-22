# Network Security Baseline

A segmented virtual network with default-deny rules between segments, tested from each side. It is Project 1 of a [six-project portfolio](https://alasall0.github.io), and every later project depends on the isolation built here.

## Architecture

![Network architecture diagram](diagrams/network-architecture-v2.0.png)

The environment runs on a single Proxmox host. OPNsense routes between three segments and enforces policy at each boundary.

Internal addresses in this repository are replaced with documentation ranges (RFC 5737).

| Segment | Subnet | Purpose | Policy |
|---|---|---|---|
| Management (VLAN 10, untagged) | 192.0.2.0/24 | Administration and analyst workstation | May reach all segments |
| Monitoring (VLAN 20) | 198.51.100.0/24 | SIEM and log collection | DNS and NTP outbound only. Cannot open connections to other segments |
| Lab (VLAN 30) | 203.0.113.0/24 | Scan targets and deliberately vulnerable hosts | TCP/9997 to Monitoring for log forwarding. All other traffic blocked |

## Validation

Rules were tested in both directions. Permitted traffic had to pass, and denied traffic had to fail.

| Test | Expected | Result |
|---|---|---|
| Management to OPNsense gateway | Pass | Pass |
| Management to Monitoring | Pass | Pass |
| Management to Lab | Pass | Passed by OPNsense, then dropped by the Windows host firewall |
| Lab to Management host | Block | Blocked |
| Lab to firewall interface | Block | Blocked |
| Monitoring to Lab | Block | Blocked |
| Monitoring to Management | Block | Blocked |

The full record, including the firewall log evidence for the third test, is in the [control catalog](https://github.com/Alasall0/grc-program/blob/main/control-catalog/control-catalog.md).

## What went wrong

VLAN tagging failed on the first build. The Windows host could not get a DHCP lease on its segment, and a packet capture on the firewall showed no frames arriving. The cause was an OPNsense interface configured as an access port, which left the bridge with nowhere to forward tagged frames. The [risk register](https://github.com/Alasall0/grc-program/blob/main/risk-register/risk-register.md) tracks the problem as R-001 from the first symptom through the verified fix.

## NIST CSF 2.0 mapping

| Function | Subcategory | Implementation |
|---|---|---|
| Identify | ID.AM-01 | Hardware inventory from the Nmap asset scanner |
| Identify | ID.AM-02 | Services inventory from Nmap version detection |
| Identify | ID.AM-03 | Network communication and data flows mapped in the diagram |
| Protect | PR.AA-05 | Least-privilege firewall rules between segments |
| Protect | PR.IR-01 | Network segmented by risk |

These mappings show which outcomes the project supports. The [gap assessment](https://github.com/Alasall0/nist-csf-gap-assessment) rates how completely each one is met.

## Known limitations

- Management uses the untagged VLAN. Tagging it would risk locking out the only administrator, so the exposure is accepted as R-002.
- Traffic between two hosts on the same segment does not cross the firewall and is not filtered by it.
- The Proxmox host is a single point of failure.

## Related documents and repositories

| Item | Location |
|---|---|
| Data classification policy | [grc-program](https://github.com/Alasall0/grc-program/blob/main/policies/data-classification-policy.md) |
| Business risk context | [grc-program](https://github.com/Alasall0/grc-program/blob/main/docs/business-risk-context-project1.md) |
| Project reflection | [grc-program](https://github.com/Alasall0/grc-program/blob/main/docs/reflection-project1.md) |
| Asset discovery tool | [nmap-asset-scanner](https://github.com/Alasall0/nmap-asset-scanner) |
| Firewall log tool | [pfsense-log-parser](https://github.com/Alasall0/pfsense-log-parser) |

## Author

Anthony LaSalle. [Portfolio](https://alasall0.github.io) and [LinkedIn](https://www.linkedin.com/in/anthony-lasalle-1819891b7).
