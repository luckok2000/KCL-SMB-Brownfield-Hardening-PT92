# KCL Technologies Golden Config Template Pack -- Variables Sheet

**Organization:** KCL Technologies
**Template Pack:** Small-Business Cisco Network Security Baseline
**Target Hardware:** Cisco ISR4331 Router + Cisco Catalyst 2960-24TT Switch
**Supported Environments:** Cisco Packet Tracer 9.2.0 and Real Cisco IOS / IOS-XE
**Document:** `docs/00_Variables_Sheet.md`

---

## 1. Quick-Start Deployment Workflow

1. **Duplicate this folder** into a dedicated private working directory per client before editing any files. Keep this sanitized repository clean and unmodified.
2. **Generate unique secrets in Bitwarden** for every row in Table 5 below. Store them in the client's dedicated Bitwarden collection/folder before touching any network hardware or lab file.
3. **Fill out every `Client Value` cell** in Tables 1 through 5. Keep IP masks, wildcard masks, and VLAN IDs consistent across both devices.
4. **Replace placeholders** in working copies of `../configs/Edge-R1_Golden_Baseline.txt` and `../configs/Core-SW1_Golden_Baseline.txt` using exact find-and-replace.
5. **Confirm zero unreplaced tokens remain** before pasting any config:
   ```text
   grep -E '<[A-Z0-9_]+>' Edge-R1_<CLIENT_CODE>.txt Core-SW1_<CLIENT_CODE>.txt
   ```
   Expected result: zero matching lines.
6. **Follow `Pre-Cutover_Checklist.md`** step by step for console safety, verification tests, and off-box backups.

---

## 2. Bitwarden Secret Hygiene Notice

> **IMPORTANT -- UNIQUE PER-CLIENT SECRETS REQUIRED**
>
> - **NEVER** reuse passwords, RADIUS shared secrets, SNMP community strings, or Wi-Fi PSKs between clients or between lab and production environments.
> - Generate **every** secret uniquely using the Bitwarden password/passphrase generator (recommended minimum: 20+ random characters for enable/local admin/RADIUS/SNMP secrets; avoid shell-breaking characters such as `?` or leading spaces on Cisco IOS CLI).
> - Record every secret inside the client's dedicated Bitwarden folder **before** applying configuration changes.
> - **NEVER** commit populated plaintext config files containing real client secrets to Git, unencrypted cloud drives, or public repos. Archive finalized configs in encrypted off-box backup storage or vault attachments.
> - Remember to set `RADIUS_SHARED_SECRET`, `RADIUS_ADMIN_USER`, and `RADIUS_ADMIN_PASS` identically on the central AAA/RADIUS server.

---

## 3. Client Variables Tables

### Table 1: Client Identity & Device Hostnames

| Placeholder | Description | Recommended Default / Example | Client Value |
| --- | --- | --- | --- |
| `<CLIENT_NAME>` | Legal or display name shown in MOTD banners | `Example SMB LLC` | |
| `<CLIENT_CODE>` | Short uppercase prefix for backup filenames | `SMB` | |
| `<CLIENT_DOMAIN>` | Local DNS/SSH domain for RSA key generation | `SMB.LOCAL` | |
| `<RTR_HOSTNAME>` | Edge router hostname (ISR4331) | `Edge-R1` | |
| `<SW_HOSTNAME>` | Core access switch hostname (2960-24TT) | `Core-SW1` | |

### Table 2: VLAN Plan, Subnets, Wildcard Masks & Gateways

| Placeholder | Description | Recommended Default / Example | Client Value |
| --- | --- | --- | --- |
| `<VLAN_STAFF_ID>` | Staff workstation VLAN ID (`STAFF`) | `10` | |
| `<STAFF_SUBNET>` | Staff network address | `192.168.10.0` | |
| `<STAFF_MASK>` | Staff subnet mask | `255.255.255.0` | |
| `<STAFF_WILDCARD>` | Staff ACL wildcard mask | `0.0.0.255` | |
| `<STAFF_GW_IP>` | Staff default gateway on router `.10` | `192.168.10.1` | |
| `<VLAN_SERVERS_ID>` | Internal servers VLAN ID (`SERVERS`) | `20` | |
| `<SERVERS_SUBNET>` | Servers network address | `192.168.20.0` | |
| `<SERVERS_MASK>` | Servers subnet mask | `255.255.255.0` | |
| `<SERVERS_WILDCARD>` | Servers ACL wildcard mask | `0.0.0.255` | |
| `<SERVERS_GW_IP>` | Servers default gateway on router `.20` (also router RADIUS/Syslog source IP) | `192.168.20.1` | |
| `<VLAN_MGMT_ID>` | Network management VLAN ID (`MGMT`) | `30` | |
| `<MGMT_SUBNET>` | Management network address | `192.168.30.0` | |
| `<MGMT_MASK>` | Management subnet mask | `255.255.255.0` | |
| `<MGMT_WILDCARD>` | Management ACL wildcard mask | `0.0.0.255` | |
| `<MGMT_GW_IP>` | Management default gateway on router `.30` | `192.168.30.1` | |
| `<SW_MGMT_IP>` | Switch SVI IP inside Management VLAN | `192.168.30.2` | |
| `<VLAN_GUEST_ID>` | Guest Wi-Fi VLAN ID (`GUEST-WIFI`) | `40` | |
| `<GUEST_SUBNET>` | Guest Wi-Fi network address | `192.168.40.0` | |
| `<GUEST_MASK>` | Guest Wi-Fi subnet mask | `255.255.255.0` | |
| `<GUEST_WILDCARD>` | Guest Wi-Fi ACL wildcard mask | `0.0.0.255` | |
| `<GUEST_GW_IP>` | Guest Wi-Fi default gateway on router `.40` | `192.168.40.1` | |
| `<GUEST_DHCP_EXCL_START>` | Start of excluded static range in Guest pool | `192.168.40.1` | |
| `<GUEST_DHCP_EXCL_END>` | End of excluded static range in Guest pool | `192.168.40.49` | |
| `<GUEST_DNS_IP>` | DNS server handed out by Guest DHCP pool | `9.9.9.9` (real) / `198.51.100.10` (lab) | |
| `<VLAN_LEGACY_ID>` | Isolated legacy devices VLAN ID (`LEGACY-ISOL` / `LEGACY-XP` in lab) | `50` | |
| `<LEGACY_SUBNET>` | Legacy isolated network address | `192.168.50.0` | |
| `<LEGACY_MASK>` | Legacy isolated subnet mask | `255.255.255.0` | |
| `<LEGACY_WILDCARD>` | Legacy isolated ACL wildcard mask | `0.0.0.255` | |
| `<LEGACY_GW_IP>` | Legacy isolated default gateway on router `.50` | `192.168.50.1` | |
| `<VLAN_PARKING_ID>` | Unused dead parking VLAN ID (`PARKING-UNUSED`, not trunked) | `999` | |

### Table 3: WAN / ISP, Admin Workstation, Infrastructure Servers & Legacy Targets

| Placeholder | Description | Recommended Default / Example | Client Value |
| --- | --- | --- | --- |
| `<WAN_IP>` | Router WAN interface IP (`GigabitEthernet0/0/1`) | `198.51.100.1` (lab) / ISP-assigned (real) | |
| `<WAN_MASK>` | Router WAN subnet mask | `255.255.255.0` (lab) / ISP-assigned (real) | |
| `<ISP_GATEWAY_IP>` | ISP upstream next-hop gateway IP (real IOS default route) | `198.51.100.254` (example) | |
| `<ADMIN_PC_IP>` | Authorized admin workstation IP (sole source for SSH and SNMP) | `192.168.30.10` | |
| `<APP_SERVER_IP>` | Primary internal business/app server IP in `SERVERS` VLAN | `192.168.20.10` | |
| `<AAA_SERVER_IP>` | Centralized AAA/RADIUS server IP | `192.168.20.20` | |
| `<RADIUS_AUTH_PORT>` | RADIUS authentication UDP port | `1645` (PT 9.2.0) / `1812` (real IOS) | |
| `<SYSLOG_SERVER_IP>` | Centralized Syslog collector IP (UDP 514) | `192.168.20.20` | |
| `<NTP_SERVER_IP>` | Centralized NTP time server IP (UDP 123) | `192.168.20.20` | |
| `<TFTP_SERVER_IP>` | Lab TFTP backup server IP (UDP 69; use SCP/SFTP in production) | `192.168.20.20` | |
| `<LEGACY_HOST_IP>` | Isolated legacy host IP in `LEGACY-ISOL` VLAN | `192.168.50.50` | |
| `<LEGACY_APP_PORT>` | Single TCP port staff must reach on legacy host | `80` (or client-required TCP port) | |
| `<LEGACY_PRINTER_IP>` | Isolated legacy printer IP in `LEGACY-ISOL` VLAN | `192.168.50.51` | |

### Table 4: Catalyst 2960-24TT Switch Port Allocation

| Placeholder | Description | Recommended Default / Example | Client Value |
| --- | --- | --- | --- |
| `<SW_UPLINK_PORT>` | 802.1Q trunk uplink port to router `GigabitEthernet0/0/0` (DHCP snooping trusted) | `GigabitEthernet0/1` | |
| `<SW_PORT_MGMT>` | Access port for authorized Admin PC (`MGMT` VLAN) | `FastEthernet0/1` | |
| `<SW_PORTS_STAFF>` | Access port range for staff workstations (`STAFF` VLAN) | `FastEthernet0/2 - 4` | |
| `<SW_PORTS_SERVERS>` | Access port range for internal servers (`SERVERS` VLAN) | `FastEthernet0/5 - 6` | |
| `<SW_PORTS_LEGACY>` | Access port range for legacy host/printer (`LEGACY-ISOL` VLAN, port-security sticky + restrict) | `FastEthernet0/10 - 11` | |
| `<SW_PORT_GUEST_AP>` | Access port for Guest Wi-Fi AP (`GUEST-WIFI` VLAN, DHCP rate-limited) | `FastEthernet0/20` | |
| `<SW_PORTS_UNUSED>` | All spare ports parked in `PARKING-UNUSED` VLAN and shut down | `FastEthernet0/7 - 9, FastEthernet0/12 - 19, FastEthernet0/21 - 24, GigabitEthernet0/2` | |

### Table 5: Secret Placeholders (Bitwarden Required -- Unique Per Client)

> Reminder: All secret examples in this public portfolio repository are `<REDACTED>`. Generate every value below uniquely in **Bitwarden** for each client.

| Placeholder | Description | Example Value (Public Repo) / Policy | Client Value (Bitwarden Item Name Only) |
| --- | --- | --- | --- |
| `<ENABLE_SECRET>` | IOS privileged EXEC enable secret (Type 5/8/9 hashed) | `<REDACTED>` (Bitwarden 20+ random chars) | |
| `<LOCAL_ADMIN_USER>` | Emergency local privilege-15 fallback username | `<REDACTED>` (unique non-default name) | |
| `<LOCAL_ADMIN_SECRET>` | Password for emergency local fallback account | `<REDACTED>` (Bitwarden 20+ random chars) | |
| `<RADIUS_ADMIN_USER>` | Primary admin username configured on RADIUS server | `<REDACTED>` (named account in production) | |
| `<RADIUS_ADMIN_PASS>` | Password for primary RADIUS admin account | `<REDACTED>` (Bitwarden 20+ random chars) | |
| `<RADIUS_SHARED_SECRET>` | Shared secret between router/switch and RADIUS server | `<REDACTED>` (Bitwarden 24+ random chars) | |
| `<SNMP_RO_COMMUNITY>` | Non-default read-only SNMPv2c string (lab only; SNMPv3 `authPriv` in production) | `<REDACTED>` (Bitwarden 20+ random chars) | |
| `<GUEST_WIFI_SSID>` | Guest Wi-Fi broadcast network name | `<REDACTED>` (client-specific guest SSID) | |
| `<GUEST_WIFI_PSK>` | Guest Wi-Fi WPA2-PSK / WPA3 passphrase (configure on AP) | `<REDACTED>` (Bitwarden 16+ char passphrase) | |

---

## 4. Packet Tracer 9.2.0 vs. Real Cisco IOS / IOS-XE Caveats

| Area | Packet Tracer 9.2.0 Verified Behavior | Real Cisco IOS / IOS-XE Production Caveat |
| --- | --- | --- |
| ISR4331 RADIUS Syntax | IOS 15.4 ignores legacy `radius-server host` one-liner; use the `radius server` block (`address ipv4 ... auth-port ...` / `key ...`). | Use modern `radius server` stanza with `auth-port 1812 acct-port 1813` and `aaa group server radius`. |
| RADIUS Source Interface | ISR4331 rejects `ip radius source-interface` on dot1q subinterfaces in PT 9.2.0. | Enable `ip radius source-interface` on both router subinterface and switch `Vlan <VLAN_MGMT_ID>` so source IPs always match registered RADIUS clients. |
| ZPF on dot1q Subinterfaces | ISR4331 rejects `zone-member security` on dot1q subinterfaces in PT 9.2.0; inbound ACLs (`ACL-LEGACY-ISOL-IN` / `ACL-GUEST-IN`) enforce subinterface policy. | Bind `zone-member security` to each ROAS subinterface and WAN interface for full stateful 6-zone/8-pair ZPF enforcement. |
| ZPF `class class-default` | Use plain `drop` (`drop log` is rejected in PT 9.2.0). | Use `drop log` to send firewall drop events to centralized Syslog. |
| HTTP / HTTPS Admin Disable | Catalyst 2960-24TT rejects `no ip http server` and `no ip http secure-server` in PT 9.2.0. | Enable both `no ip http server` and `no ip http secure-server` on production Catalyst switches. |
| DHCP Snooping Option 82 | `no ip dhcp snooping information option` prevents Option 82 drops on VLAN 40 between switch and router. | Required on Catalyst switches when the upstream DHCP server rejects giaddr=0.0.0.0 with Option 82; add DAI, PortFast, and BPDU Guard on access ports. |
| TFTP Config Backups | `copy running-config tftp:` requires interactive prompts (no inline `tftp://` URL in PT 9.2.0). | TFTP is unencrypted. Use SCP/SFTP over SSH (or `archive` over encrypted transport) to a hardened backup host in production. |
| ISR4331 `securityk9` | Run `license boot module c4300 technology-package securityk9`, save, and `reload` before pasting ZPF commands. | IOS-XE 16.9+/17.x uses Smart Licensing; verify with `show version` and `show license status`. |
| Trunk Encapsulation | Omit `switchport trunk encapsulation dot1q` on Catalyst 2960-24TT (802.1Q only). | Add `switchport nonegotiate` and a dedicated unused native VLAN in production. |
| SNMP Security | Uses ACL-locked read-only SNMPv2c (`RO ACL-SNMP-POLL`) for PT compatibility. | Disable SNMPv2c in production; deploy SNMPv3 `authPriv` (SHA-256 + AES-128/256) locked to the polling server ACL. |
| NAT / Internet Access | Simulated WAN server on `Gig0/0/1` routes directly without NAT. | Add `ip route 0.0.0.0 0.0.0.0 <ISP_GATEWAY_IP>` and configure NAT/PAT overload on `GigabitEthernet0/0/1`. |
| Remote Rollback Safety | Keep Packet Tracer CLI tab open and save a backup `.pkt` copy beforehand. | Run `reload in 15` before remote AAA/SSH/ZPF edits; verify new SSH login succeeds, then run `reload cancel`. |
