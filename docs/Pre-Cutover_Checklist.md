# KCL Technologies -- Pre-Cutover Checklist

**Target Hardware:** Cisco ISR4331 Router + Cisco Catalyst 2960-24TT Switch
**Companion Files:** `00_Variables_Sheet.md`, `../configs/Edge-R1_Golden_Baseline.txt`, `../configs/Core-SW1_Golden_Baseline.txt`

---

## 1. Console Safety & Rollback Protection

- [ ] **Local console access ready:** Physical rollover/USB console cable connected (real IOS) OR dedicated Packet Tracer CLI tab open BEFORE pasting AAA, SSHv2, ACL, or ZPF changes.
- [ ] **Pre-cutover backup saved:** Capture existing `show running-config` on both devices (or save a backup copy of the `.pkt` file in PT 9.2.0) before making changes.
- [ ] **Real-IOS rollback timer armed:** On remote production changes, execute `reload in 15` before touching AAA/VTY/ZPF. Cancel with `reload cancel` ONLY after confirming a brand-new SSH session succeeds.
- [ ] **Console fallback verified:** Test logging in via console using `<LOCAL_ADMIN_USER>` / `<LOCAL_ADMIN_SECRET>` (`CONSOLE-LOCAL`) before closing your working session.
- [ ] **Maintenance window confirmed:** Client stakeholders notified of brief outage during parallel cutover, legacy `Router1`/`Switch1` decommission, and ISR4331 `securityk9` reload (if needed).

---

## 2. Bitwarden Secret Storage & Placeholder Scrub

- [ ] **Unique per-client secrets generated in Bitwarden:** `<ENABLE_SECRET>`, `<LOCAL_ADMIN_SECRET>`, `<RADIUS_ADMIN_PASS>`, `<RADIUS_SHARED_SECRET>`, `<SNMP_RO_COMMUNITY>`, and `<GUEST_WIFI_PSK>` are all freshly generated and unique to this client.
- [ ] **Stored in client Bitwarden folder:** All credentials and AAA client entries are saved in the client's dedicated Bitwarden collection before deployment.
- [ ] **Zero default or reused strings:** Confirmed no `cisco`, `admin`, `public`, `private`, or secrets borrowed from another client or lab remain anywhere.
- [ ] **Placeholder scrub passed:** Run the command below against both populated working configs (outside any Git repo) and confirm **zero hits**:
  ```text
  grep -E '<[A-Z0-9_]+>' Edge-R1_<CLIENT_CODE>.txt Core-SW1_<CLIENT_CODE>.txt
  ```

---

## 3. Packet Tracer 9.2.0 vs. Real-IOS Pre-Flight Gates

- [ ] **`securityk9` active on router:** `show version` confirms `securityk9` is loaded (if not, run the Pre-Step block in `../configs/Edge-R1_Golden_Baseline.txt` and reload first).
- [ ] **ISR4331 RADIUS syntax verified:** Router uses the `radius server` block (not legacy `radius-server host` one-liner ignored by IOS 15.4). On real IOS/IOS-XE, uncomment `ip radius source-interface` on the router subinterface (rejected on subinterfaces in PT 9.2.0).
- [ ] **ZPF subinterface & default action checked:** In PT 9.2.0, `zone-member security` is rejected on dot1q subinterfaces (rely on inbound ACLs `ACL-LEGACY-ISOL-IN` / `ACL-GUEST-IN`) and `class class-default` uses plain `drop`. On real IOS/IOS-XE, bind `zone-member security` on all subinterfaces and change `drop` to `drop log`.
- [ ] **Switch HTTP disable checked:** On real IOS switches, uncomment `no ip http server` and `no ip http secure-server` (rejected by Catalyst 2960-24TT in PT 9.2.0).
- [ ] **DHCP Snooping Option 82 set:** `no ip dhcp snooping information option` included on the switch to prevent Option 82 drops on VLAN 40; `ip dhcp snooping trust` applied to `<SW_UPLINK_PORT>` only.
- [ ] **AAA/RADIUS server parity confirmed:** On `<AAA_SERVER_IP>`, verify matching `<RADIUS_SHARED_SECRET>`, port (`1645` in PT 9.2.0 / `1812` on real IOS), and registered client IPs (router = `<SERVERS_GW_IP>`, switch = `<SW_MGMT_IP>`).
- [ ] **Real-IOS production upgrades applied:** ISP default route + NAT/PAT overload active, SNMPv3 `authPriv` replacing SNMPv2c RO, SCP/SFTP replacing TFTP, and STP PortFast/BPDU Guard + native VLAN hardening scheduled/applied.

---

## 4. Verification Commands & Quick Proof Matrix

### Router (`<RTR_HOSTNAME>`) Show Commands
```text
show ip interface brief
show ip dhcp binding
show access-lists ACL-LEGACY-ISOL-IN
show access-lists ACL-GUEST-IN
show zone security
show zone-pair security
show ip ssh
show ntp associations
show logging
show snmp
```

### Switch (`<SW_HOSTNAME>`) Show Commands
```text
show vlan brief
show interfaces trunk
show port-security
show ip dhcp snooping
show interfaces status
show ip ssh
show logging
show ntp status
```

### Quick Positive / Negative Proof Matrix

| Check | Source -> Action | Expected Result | Pass? |
| --- | --- | --- | :---: |
| Legacy isolation | Legacy host (`<LEGACY_HOST_IP>`) -> ping Staff, Servers, Mgmt, Guest, WAN | **FAIL** (blocked by inbound ACL + zero outbound ZPF pairs) | [ ] |
| Guest isolation | Guest laptop -> ping `<APP_SERVER_IP>` and `<LEGACY_HOST_IP>` | **FAIL** (blocked by `ACL-GUEST-IN` + ZPF) | [ ] |
| Guest Internet | Guest laptop -> browse external HTTP/HTTPS target | **PASS** (permitted via `ZP-GUEST-WAN` + DHCP lease) | [ ] |
| Staff access | Staff PC -> browse `<APP_SERVER_IP>` and legacy `<LEGACY_APP_PORT>` | **PASS** (`ZP-STAFF-SERVERS` / `ZP-STAFF-LEGACY`) | [ ] |
| Admin SSHv2 | Admin PC (`<ADMIN_PC_IP>`) -> SSH to `<MGMT_GW_IP>` and `<SW_MGMT_IP>` | **PASS** (RADIUS login + MOTD banner) | [ ] |
| Non-admin SSH | Staff PC -> SSH to `<MGMT_GW_IP>` | **FAIL** (blocked by `ACL-SSH-MGMT` + ZPF) | [ ] |
| Legacy mgmt off | Admin PC -> Telnet to `<MGMT_GW_IP>` and `<SW_MGMT_IP>` (plus HTTP/HTTPS on real IOS) | **FAIL** (disabled) | [ ] |
| Telemetry live | `<SYSLOG_SERVER_IP>` Syslog view after running tests above | **PASS** (timestamped msec events from router + switch) | [ ] |

---

## 5. Startup Save & Off-Box Backup Sign-Off

- [ ] **Router saved to NVRAM:** `copy running-config startup-config` completed cleanly.
- [ ] **Switch saved to NVRAM:** `copy running-config startup-config` completed cleanly.
- [ ] **Real-IOS rollback cancelled:** `reload cancel` executed after SSHv2 verification (if timer was armed).
- [ ] **Off-box backups verified non-zero:** In PT 9.2.0, run interactive `copy running-config tftp:` (no inline `tftp://` URL) and confirm `<CLIENT_CODE>-<RTR_HOSTNAME>-BAK.cfg` and `<CLIENT_CODE>-<SW_HOSTNAME>-BAK.cfg` exist on `<TFTP_SERVER_IP>` with non-zero file sizes. In production, archive via encrypted SCP/SFTP.
- [ ] **Secrets & working files secured:** Bitwarden client folder updated with final notes; temporary plaintext working `.txt` copies containing real client secrets securely deleted or encrypted.

| Sign-Off Item | Technician Initials | Date |
| --- | --- | --- |
| Console safety & rollback verified | | |
| Bitwarden unique secrets stored | | |
| Proof matrix passed (all items) | | |
| Startup configs & off-box backups verified | | |
