# Runbook: Proxmox unreachable after moving the boot drive to new hardware

**Date:** 2026-11-26
**Host:** `pve-nuc-g6fn` (192.168.50.156/24)
**Trigger:** Moved the Proxmox boot drive into a different NUC

Similar to [[Fix boot after adding nvme]]
## Symptom

- Proxmox boots normally and the local console works
- The web UI (`https://<ip>:8006`) and can't be reached
- `ip a` shows `vmbr0` UP with the expected static IP, so the host *looks* configured.

## Cause

Proxmox names NICs by PCI path (predictable names like `enp1s0`, `eno1`, `enp86s0`). New hardware means new PCI paths, so the NICs come up with **different names**.

`/etc/network/interfaces` still references the old NIC name in `bridge-ports`. So `vmbr0` comes up with an IP but **no physical port**, and nothing reaches the wire.

The MAC address change is not the cause. The default config uses a static IP, so the MAC only matters if the router has a DHCP reservation for it.

### How to confirm

```bash
ip -br link
```

Look for:
- Physical NICs (`enp*`, `eno*`) in state `DOWN` with no `LOWER_UP`.
- No `master vmbr0` on any physical NIC (`ip link show <nic>`).
- `vmbr0` UP/UNKNOWN with the IP but no ports.

On `pve-nuc-g6fn` after the move, the NICs were:

| Name | Type | MAC |
|---|---|---|
| `enp1s0` | wired | a8:a1:59:5d:1b:60 |
| `enp2s0f0` | wired | a8:a1:59:5d:22:0e |
| `wlp3s0` | wifi | 08:5b:d6:cc:5f:51 |

Both wired NICs were down and unbridged.

## Fix (from the local console)

1. **Find the cabled NIC:**
   ```bash
   for n in enp1s0 enp2s0f0; do ip link set "$n" up; done
   sleep 3
   ip -br link
   ```
   The cabled NIC shows `UP` with `LOWER_UP`. If neither does, check the cable, the switch port and the link lights before touching config.

2. **Point the bridge at the new name:**
   ```bash
   cp /etc/network/interfaces /etc/network/interfaces.bak
   nano /etc/network/interfaces
   ```
   Replace the old NIC name in **both** places:
   ```
   iface <new-nic> inet manual

   auto vmbr0
   iface vmbr0 inet static
       address 192.168.50.156/24
       gateway <gateway>
       bridge-ports <new-nic>
       bridge-stp off
       bridge-fd 0
   ```

3. **Apply:**
   ```bash
   ifreload -a
   ```

4. **Verify:**
   ```bash
   ip link show <new-nic>   # should include "master vmbr0"
   ip a show vmbr0          # should show the static IP
   ping -c3 <gateway>
   ```
   Then load `https://192.168.50.156:8006`.

## Also check

- **Router DHCP reservation:** if it's keyed to the old MAC, update it. (`vmbr0` takes its MAC from the bridge port, so it changes with the hardware.)
- **`/etc/hosts`:** the hostname should still map to the host IP, or `pveproxy`/`pve-cluster` will complain.
- **VM/LXC NICs:** guests attach to `vmbr0`, not the physical NIC, so they don't need changes once the bridge is fixed.

## Prevention

Pin NIC names so future hardware swaps don't rename them. On PVE 9+:

```bash
pve-network-interface-pinning generate
```

This writes systemd `.link` files that give stable names (e.g. `nic0`) and updates `/etc/network/interfaces` to match. Reboot afterwards to confirm the names stick.

On older releases, add a `/etc/systemd/network/10-<name>.link` file that matches on `MACAddress=` and sets `Name=`.

Before moving a boot drive to new hardware, note the target machine's NIC names (a live USB works) or pin names beforehand. That way the bridge config can be updated before the first boot.
