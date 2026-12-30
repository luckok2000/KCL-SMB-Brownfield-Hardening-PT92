# Portfolio Screenshots (`images/`)

Sanitized PNG screenshots tracked in this repository:

| Filename | Description |
| --- | --- |
| `01_before_topology.png` | Original flat brownfield SMB topology prior to parallel cutover (legacy `Router1` / `Switch1`, shared LAN). |
| `02_after_topology.png` | Final segmented, hardened SMB architecture (`Edge-R1` ISR4331 + `Core-SW1` Catalyst 2960-24TT) after cutover and legacy device decommissioning. |
| `03_restaurant_floorplan.png` | Physical SMB restaurant site floor plan showing Dining Area, Kitchen, IT Closet, Office, Storage, Breakroom, and Restrooms. |
| `04_wireless_segmentation_view.png` | Wireless zone view showing `Guest-AP`, `Customer-Laptop`, and POS tablet endpoints (`POS-AP-1`, `POS-AP-2`, `POS-AP-3`). |
| `05_bitwarden_secret_vault_masked.png` | Bitwarden vault screenshot confirming per-client secret storage with masked value (zero plaintext passwords shown). |

## Pre-Commit Screenshot Check

- Confirm no personal email addresses, local OS usernames, or plaintext passwords appear in any screenshot, filename, or window title bar.
- Prefer cropping directly to the Packet Tracer workspace or masked vault views.
