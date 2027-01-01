# KCL-SMB-Brownfield-Hardening-PT92

Sanitized Cisco Packet Tracer 9.2.0 brownfield security hardening lab and reusable **KCL Technologies** Golden Config Template Pack for small-business networks (Cisco **ISR4331** router + **Catalyst 2960-24TT** switch).

> **Sanitization Notice:** All client identifiers, passwords, RADIUS shared secrets, SNMP community strings, and Wi-Fi passphrases have been scrubbed and replaced with `<REDACTED>` or uppercase `<PLACEHOLDER>` tokens. No live credentials, emails, or client files exist in this repository.

---

## 1. Engagement Summary

This portfolio project demonstrates a **brownfield SMB office upgrade** built in Cisco Packet Tracer 9.2.0 to transform a flat, unmanaged small-office network into a segmented, centrally logged, least-privilege architecture:

- **Parallel Staging to Minimize Downtime:** The hardened `Edge-R1` (`ISR4331`) and `Core-SW1` (`Catalyst 2960-24TT`) stack was staged and validated alongside the legacy network before moving production endpoints over.
- **Legacy Decommissioning:** After verifying positive business connectivity and negative containment tests, legacy `Router1` and `Switch1` were decommissioned and removed to shrink the attack surface and eliminate unmanaged equipment.
- **Legacy Endpoint Containment:** An unsupported legacy workstation/quoting system (`LEGACY-XP`) that could not be retired immediately was placed into an isolated VLAN with return-only traffic controls and zero outbound initiation rights.
- **Reusable Operational Standards:** Distilled into sanitized, zero-prompt IOS baseline templates (`configs/`) plus a variable sheet and pre-cutover checklist (`docs/`) ready for repeat SMB deployments.

---

## 2. Before vs After Architecture

### Before: Flat Brownfield SMB Topology
![Before Topology -- Flat Brownfield SMB Network](images/01_before_topology.png)

### After: Segmented Hardened SMB Architecture
![After Topology -- Segmented Hardened SMB Architecture](images/02_after_topology.png)

| Architectural Area | Before (Legacy Flat LAN) | After (KCL Hardened Baseline) |
| --- | --- | --- |
| Core Hardware | Legacy `Router1` + `Switch1` (decommissioned) | `Edge-R1` (`ISR4331`) + `Core-SW1` (`2960-24TT`) |
| Network Segmentation | Single flat broadcast domain | 6 VLANs (5 active ROAS subinterfaces + `VLAN 999` dead parking) |
| Legacy XP Exposure | Unrestricted east-west & internet access | Isolated in `VLAN 50` (`LEGACY-XP`), zero outbound initiation |
| Guest Wi-Fi | Shared LAN reachability | Isolated `VLAN 40` (`GUEST-WIFI`), RFC1918 blocked, DHCP snooped |
| Remote Management | Cleartext Telnet / local logins | SSHv2 (2048-bit RSA), `ACL-SSH-MGMT`, AAA/RADIUS + local console fallback |
| Layer 2 Port Hygiene | Open unused switch jacks | Unused ports shut down in `VLAN 999`, sticky/restrict port-security on legacy ports |
| Visibility & Recovery | No central logs, no backups | NTP (`msec` timestamps), Syslog UDP 514, ACL-locked RO SNMP, off-box TFTP backups |

### Additional Site & Security Verification Screenshots

#### Multi-Tenant Strip Mall Campus Topology (Suite A Restaurant, Suite B Bank HA, Suite C Clinic)
![Multi-Tenant Strip Mall Campus Topology (Suite A Restaurant, Suite B Bank HA, Suite C Clinic)](images/03_restaurant_floorplan.png)

#### Wireless Guest and POS AP Segmentation View (BEFORE: Flat Network Risk)
![Wireless Guest and POS AP Segmentation View (BEFORE: Flat Network Risk)](images/04_wireless_segmentation_view.png)

#### Bitwarden Masked Secret Storage Verification
![Bitwarden Masked Secret Storage Verification](images/05_bitwarden_secret_vault_masked.png)

*(All secret values shown in the Bitwarden screenshot are masked; zero plaintext credentials are exposed.)*

See [`images/README.md`](images/README.md) for the complete index of screenshots present in `images/`.

---

## 3. VLAN & Zone Segmentation

| VLAN ID | VLAN Name (Lab / Template) | ZPF Zone | Subnet / Gateway (Lab) | Role & Enforcement Policy |
| --- | --- | --- | --- | --- |
| `10` | `STAFF` | `ZONE-STAFF` | `192.168.10.0/24` (GW `.1`) | Staff PCs; permitted to internal app server (80/443/ICMP), legacy app/print ports, and WAN web/DNS/ICMP. |
| `20` | `SERVERS` | `ZONE-SERVERS` | `192.168.20.0/24` (GW `.1`) | Internal app server (`.10`) and centralized AAA/Syslog/NTP/TFTP server (`.20`). |
| `30` | `MGMT` | `ZONE-MGMT` | `192.168.30.0/24` (GW `.1`, SW `.2`) | Switch SVI and authorized Admin PC (`.10`); sole permitted source for SSHv2 and SNMP polling. |
| `40` | `GUEST-WIFI` | `ZONE-GUEST` | `192.168.40.0/24` (GW `.1`) | Guest AP + DHCP pool (`.50+`); `ACL-GUEST-IN` permits DHCP (`bootps`), blocks all RFC1918, allows WAN web/DNS/ICMP. |
| `50` | `LEGACY-XP` (`LEGACY-ISOL`) | `ZONE-LEGACY` | `192.168.50.0/24` (GW `.1`) | Isolated legacy host/printer; `ACL-LEGACY-XP-IN` allows only `established` TCP and ICMP `echo-reply` back; **0 outbound ZPF pairs**. |
| `999` | `PARKING-UNUSED` | N/A (not trunked) | None | Dead VLAN holding all unused switch ports (`shutdown`); excluded from `Gig0/1` allowed trunk list. |
| WAN | External / ISP Edge | `ZONE-WAN` | `198.51.100.0/24` (GW `.1` lab) | Simulated ISP edge (`Gig0/0/1`); zero inbound zone-pairs to internal zones. |

---

## 4. Security Controls Applied

- **Router-on-a-Stick (ROAS) & Trunk Pruning:** 802.1Q subinterfaces on `Edge-R1` (`Gig0/0/0.10` through `.50`) paired with a pruned `Gig0/1` trunk carrying only VLANs `10,20,30,40,50` (dead `VLAN 999` excluded, `Vlan 1` shut down).
- **DHCP & Snooping:** Dedicated `GUEST-WIFI-POOL` with excluded static range on `Edge-R1`; switch DHCP snooping trusting uplink `Gig0/1` only, `limit rate 15` on the Guest AP port, and `no ip dhcp snooping information option`.
- **Inbound Containment ACLs:**
  - `ACL-GUEST-IN`: Permits `udp any any eq bootps` for DHCP, denies and logs all RFC1918 internal ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), permits external internet traffic.
  - `ACL-LEGACY-XP-IN` (generalized as `ACL-LEGACY-ISOL-IN` in templates): Permits only `established` TCP return packets to Staff and Admin PC plus ICMP `echo-reply` to Admin PC; denies and logs all other initiated traffic.
- **Zone-Based Policy Firewall (`securityk9` ZPF):** 6 security zones (`ZONE-STAFF`, `ZONE-SERVERS`, `ZONE-MGMT`, `ZONE-GUEST`, `ZONE-LEGACY`, `ZONE-WAN`) and 8 unidirectional zone-pairs enforcing least privilege, with **0 outbound zone-pairs from `ZONE-LEGACY`**.
- **Encrypted Management & Access Control:** SSHv2 with 2048-bit RSA keys, `transport input ssh` (Telnet disabled), `ACL-SSH-MGMT` locking VTY access solely to the Admin PC, `service password-encryption`, `exec-timeout 5 0`, and `no ip http server` / `no ip http secure-server` (see PT 9.2.0 note below).
- **Centralized Identity & Console Safety:** `aaa new-model` with RADIUS authentication (secret `<REDACTED>`) and local fallback account (`CONSOLE-LOCAL` on `line console 0`) so admin lockout is prevented if the AAA server goes offline.
- **Layer 2 Hardening:** Port-security (`maximum 1`, `mac-address sticky`, `violation restrict`) on legacy ports, plus all unused switch ports parked in `VLAN 999` and administratively shut down.
- **Legal Notice Banner:** `banner motd` warning unauthorized users that access and activity are logged and monitored.
- **Telemetry & Time Sync:** Centralized NTP with `service timestamps log datetime msec`, 16 KB local RAM log buffer, Syslog forwarding (`UDP 514`, severity `informational`), and ACL-locked read-only SNMP (`ACL-SNMP-POLL`, community `<REDACTED>`).
- **Off-Box Backups & Production Upgrades:** Startup config saved to NVRAM plus off-box TFTP backups (`<REDACTED>` lab server paths). Real-IOS production engagements upgrade SNMPv2c RO to **SNMPv3 `authPriv`**, TFTP to **SCP/SFTP**, and add ISP default route + **NAT/PAT overload**.

---

## 5. Verification & Troubleshooting Notes -- PT 9.2.0 vs Real IOS/IOS-XE

Building and validating this baseline directly in Cisco Packet Tracer 9.2.0 uncovered seven concrete simulator-vs-hardware behaviors. All templates in `configs/` and docs in `docs/` reflect these findings:

| # | Control / Command | Packet Tracer 9.2.0 Behavior | Real Cisco IOS / IOS-XE Behavior |
| --- | --- | --- | --- |
| 1 | RADIUS Server Syntax | ISR4331 IOS 15.4 ignores legacy `radius-server host` one-liner; use the `radius server` block (`address ipv4 ... auth-port ...` / `key <REDACTED>`). | Use modern `radius server` block with `auth-port 1812 acct-port 1813` and `aaa group server radius`. |
| 2 | `ip radius source-interface` | ISR4331 rejects `ip radius source-interface` on dot1q subinterfaces in PT 9.2.0. | Supported and recommended so RADIUS packets always egress from the registered AAA client IP. |
| 3 | `zone-member security` on dot1q | ISR4331 rejects `zone-member security` on dot1q subinterfaces in PT 9.2.0; inbound ACLs (`ACL-LEGACY-XP-IN` / `ACL-GUEST-IN`) enforce subinterface policy in PT. | Supported on dot1q subinterfaces for full stateful 6-zone/8-pair ZPF enforcement. |
| 4 | ZPF `class class-default` Action | Use plain `drop` (PT 9.2.0 rejects `drop log`). | Use `drop log` to emit firewall drop events to centralized Syslog. |
| 5 | `no ip http server` / `no ip http secure-server` | Catalyst 2960-24TT rejects both commands in PT 9.2.0. | Supported and mandatory on real Catalyst switches to disable cleartext/legacy HTTP admin. |
| 6 | DHCP Snooping Option 82 | `no ip dhcp snooping information option` is required to prevent Option 82 drops on `VLAN 40`. | Also required when the upstream DHCP server rejects relayed requests carrying Option 82 with `giaddr=0.0.0.0`. |
| 7 | TFTP Backup Transfer | `copy running-config tftp:` requires interactive prompts (inline `tftp://` URLs are rejected). | Supports both interactive and inline URL syntax; prefer **SCP/SFTP** over SSH in production. |

### Verification Proof Summary
- **Negative checks (all blocked & logged):** Legacy host -> Staff/Servers/Mgmt/Guest/WAN; Guest -> internal RFC1918 subnets; Staff -> SSH on Mgmt plane; Admin PC -> Telnet to router/switch.
- **Positive checks (all passed):** Staff -> internal app server, legacy app/print ports, and WAN; Guest -> DHCP lease + WAN web; Admin PC -> SSHv2 via RADIUS with MOTD banner; Admin PC -> ICMP echo-reply check against legacy host.
- **Key `show` commands:** `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip dhcp binding`, `show ip dhcp snooping`, `show port-security`, `show access-lists`, `show zone security`, `show zone-pair security`, `show ip ssh`, `show ntp associations`, `show logging`, `show snmp`.

---

## 6. Reusable Golden Config Templates & Secret Management

This repository includes sanitized, zero-prompt IOS baseline templates and operational documentation ready for reuse across SMB engagements:

| File | Purpose |
| --- | --- |
| [`configs/Edge-R1_Golden_Baseline.txt`](configs/Edge-R1_Golden_Baseline.txt) | Clean zero-prompt ISR4331 router baseline template (ROAS, DHCP, ACLs, ZPF, SSHv2, AAA/RADIUS, NTP, Syslog, SNMP, TFTP backup block). |
| [`configs/Core-SW1_Golden_Baseline.txt`](configs/Core-SW1_Golden_Baseline.txt) | Clean zero-prompt Catalyst 2960-24TT switch baseline template (VLANs, VLAN 999 parking, MGMT SVI, trunk pruning, port-security, DHCP snooping, SSHv2, AAA/RADIUS, NTP, Syslog, SNMP). |
| [`docs/00_Variables_Sheet.md`](docs/00_Variables_Sheet.md) | Fill-in variable registry mapping every `<PLACEHOLDER>` token, secret policy, and PT 9.2.0 vs. real-IOS caveats table. |
| [`docs/Pre-Cutover_Checklist.md`](docs/Pre-Cutover_Checklist.md) | Console-safety, `reload in 15` rollback, Bitwarden storage, placeholder scrub (`grep`), verification matrix, and off-box backup sign-off checklist. |

### Bitwarden Secret Management Policy
- Every credential, RADIUS shared secret, SNMP string, and Wi-Fi PSK is generated **uniquely per client in Bitwarden** (never reused across clients or labs).
- Populated working configs containing real secrets are excluded by `.gitignore` and must never be committed to Git.
- Always run the placeholder scrub command from `docs/Pre-Cutover_Checklist.md` before deployment and verify zero secret leakage before any public repository commit.
