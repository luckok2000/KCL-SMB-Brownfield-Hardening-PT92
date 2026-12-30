# Portfolio Screenshots (`images/`)

Place sanitized PNG exports from Cisco Packet Tracer 9.2.0 in this directory before committing to GitHub:

| Filename | Status | Description |
| --- | --- | --- |
| `01_before_topology.png` | Required | Original flat brownfield SMB topology prior to parallel cutover (legacy `Router1` / `Switch1`, shared LAN). |
| `02_after_topology.png` | Required | Final segmented, hardened SMB architecture (`Edge-R1` ISR4331 + `Core-SW1` Catalyst 2960-24TT) after cutover and legacy device decommissioning. |
| `03_syslog_tftp_proof.png` | Optional | Centralized Syslog UDP 514 event table (`msec` timestamps) and verified off-box TFTP backup file list. |

## Pre-Commit Screenshot Check

- Confirm no personal email addresses, real client names, local OS usernames, or plaintext passwords appear in any screenshot or window title bar.
- Prefer cropping directly to the Packet Tracer workspace or sanitized CLI/service panels.
