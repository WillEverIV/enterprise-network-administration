# Project 01 — Cisco Enterprise Network Administration Lab

**Will Everhard | Personal technical portfolio | December 2026**

A hands-on, guided Cisco Packet Tracer lab demonstrating foundational network administration, infrastructure troubleshooting and configuration management. The objective is to practice responsibilities relevant to junior network administrator, associate systems engineer and infrastructure support roles using established Cisco technologies. This was an isolated simulation, not production work. No employer infrastructure or confidential data was used, and no expenditure was required.

## Architecture

![Final Packet Tracer logical topology](enterprise-network-topology.png)

| Device | Role |
|---|---|
| R1 — ISR 4331 | Router-on-a-stick, DHCP, ACLs, SSH |
| SW1 — Catalyst 2960 | Layer 2 switching, access ports, 802.1Q trunk, management SVI |
| PC0 | USERS VLAN 10 endpoint |
| PC1 | IT VLAN 20 endpoint |
| SRV1 | Static-addressed configuration backup server (TFTP) |

| VLAN | Subnet | Gateway |
|---|---|---|
| 10 — USERS | 192.168.10.0/24 | 192.168.10.1 |
| 20 — IT | 192.168.20.0/24 | 192.168.20.1 |

SW1 management: 192.168.20.2; SRV1: 192.168.20.3. PC0 and PC1 received .50 addresses in their respective subnets through DHCP. The first 49 usable addresses in each subnet are excluded from dynamic allocation.

## Implemented competencies

- Cisco IOS CLI administration, device naming, interface descriptions and configuration persistence.
- VLAN creation, access port configuration and IEEE 802.1Q trunking.
- IPv4 addressing, router subinterfaces, connected/local routing and DHCP.
- Extended ICMP ACL with directional policy; standard management ACLs on VTY lines; SSHv2 and local authentication.
- Fault isolation, targeted remediation, positive/negative connectivity checks and regression testing.
- Local flash and centralized TFTP configuration backup, VLAN database backup, controlled configuration-merge recovery and reboot testing.

## Validation results

57 numbered test cases ultimately met their functional objectives, including successful retests and remediation. Six controlled faults were resolved: disabled access port, wrong access VLAN, missing trunk VLAN, disabled DHCP service, disabled router subinterface and missing ACL permit statement. The separate validation report preserves initial failures and the SW1 privilege correction. These results are based on CLI outputs and user confirmations from the guided lab; independent competency assessment is pending.

The final policy denies ICMP echo requests initiated from USERS to IT while allowing IT-to-USERS pings and permitted return traffic. It does **not** isolate all traffic between VLANs. SSH is permitted from VLAN 20 with valid credentials and denied from VLAN 10; Telnet sessions are unavailable.

## Evidence and documentation

- [Infrastructure documentation](Infrastructure-Documentation.pdf)
- [Network validation report](Network-Validation-Report.pdf)
- [Troubleshooting report](Troubleshooting-Report.pdf)
- [Backup and recovery documentation](Backup-and-Recovery.pdf)
- [Sanitized R1 configuration](configs/R1-running-config-sanitized.txt)
- [Sanitized SW1 configuration](configs/SW1-running-config-sanitized.txt)

Local working artifact: `enterprise-network-final.pkt` (Cisco Packet Tracer 9.0.1). The original and troubleshooting copies are separate local checkpoints. Before making the working simulation publicly available, review a separate publication copy for embedded lab credentials and configuration backups. Public repository publication has not yet occurred.

## Reproduction and validation

Open the final lab in Cisco Packet Tracer, inspect the device configurations and compare them to the sanitized exports. Verify VLAN membership with `show vlan brief`, trunk status with `show interfaces trunk`, routes with `show ip route`, DHCP bindings with `show ip dhcp binding` and ACLs with `show access-lists`. Test both local gateways, permitted IT-to-USERS pings, prohibited USERS-to-IT pings and authorized/unauthorized remote management. Use a copy of the lab for fault injection. The sanitized configurations omit secrets and are not standalone deployment scripts; VLAN creation and endpoint/server settings are documented separately.

## Limitations and next steps

- Packet Tracer simulates a subset of IOS; observed behavior does not establish physical hardware performance or production experience.
- Two VLANs and one backup server were implemented. A dedicated guest or server VLAN, Internet routing, redundancy and enterprise-scale monitoring were not implemented.
- The trunk retains native VLAN 1 and the default allowed range; the ICMP policy is limited, not a comprehensive segmentation control.
- TFTP is unauthenticated and unencrypted; it is used only in this isolated lab. SSH negotiation showed legacy cryptographic algorithms. Centralized AAA and production hardening were not implemented.
- The VLAN database was backed up but not independently restored; recovery was by configuration merge, not full replacement.
- SW1 required privilege-level remediation after reboot. The corrected session was verified; persistence across another SW1 reboot was not tested.
- DHCP counters and SSH version displays showed simulator-specific discrepancies explored in the troubleshooting report; causes or vendor design intent were not fully established. The uplink's negotiated speed remained 100 Mbps with no observed errors.

Technical implementation and documentation are complete; repository publication and independent technical assessment remain pending. CCNA and AZ-104 are in progress, not earned certifications.
