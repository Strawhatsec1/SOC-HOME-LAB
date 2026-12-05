# Day 1 - Building a SOC Home Lab: VirtualBox + GOAD + OPNsense

Goal: build an Active Directory attack and detection lab where attacker traffic goes through a firewall/IDS, and endpoint activity is logged to a SIEM.

Day 1 covered getting the hypervisor, the AD environment and the firewall running and talking to each other. Most of the day went into network troubleshooting, all of which is written up below, with the real errors and when each one was fixed.

---

## Day 1 Timeline

| Time | Event | Status |
|---|---|---|
| 12:55 | VirtualBox crashing with 3 VMs + OPNsense running | Fixed: fewer VMs, less RAM per VM |
| 13:19 | Logged in to the OPNsense console | Done |
| 13:26 | `em1` rejected as an invalid interface | Fixed: Adapter 2 enabled |
| 13:33 | OPNsense WAN has no IP address | Fixed: NAT + Cable Connected + DHCP |
| 13:42 | Windows: "Ethernet 2 doesn't have a valid IP configuration" | Fixed at 14:03 |
| 13:46 | PowerShell "Access is denied" | Fixed: elevated PowerShell |
| 13:49 | "Destination host unreachable" to OPNsense | Fixed at 14:03: root cause found |
| 14:03 | Default route through OPNsense added | Done |
| 14:23 | **Internet working on the Windows VM through OPNsense** | Done |

---

## Lab Architecture (end of Day 1)

```mermaid
flowchart LR
    Internet((Internet)) --- NAT[VirtualBox NAT]
    NAT --- WAN["OPNsense WAN (em0)<br/>DHCP 10.0.2.x"]
    WAN --- FW[OPNsense Firewall<br/>Suricata IDS - planned]
    FW --- LAN["OPNsense LAN (em1)<br/>192.168.56.254/24"]
    LAN --- HO[VirtualBox Host-only network<br/>192.168.56.0/24]
    HO --- WF["winterfell (DC)<br/>192.168.56.11"]
    HO --- OTHER[Other GOAD VMs]
```

| Component | Role | Network |
|---|---|---|
| VirtualBox | Hypervisor | - |
| GOAD (Game of Active Directory) | Vulnerable multi-domain AD lab, built with Vagrant | Host-only `192.168.56.0/24` |
| OPNsense | Firewall / router / IDS (Suricata) | WAN: NAT, LAN: Host-only |
| Sysmon | Endpoint telemetry on Windows VMs | Next step |
| Wazuh | SIEM (manager + agents) | Planned |

---

## 1. Installing the Base Lab

### VirtualBox
- Installed VirtualBox on the host.
- Note: in VirtualBox 7.1+, the VM Settings window has a **Basic / Expert** toggle. Most network options (adapter type, promiscuous mode, cable connected) only show up in **Expert** mode.

### GOAD (Game of Active Directory)
- Deployed GOAD with Vagrant on the VirtualBox provider.
- GOAD VMs get two adapters:
  - **Adapter 1 - NAT**: used by Vagrant to manage the VM (and gives internet by default)
  - **Adapter 2 - Host-only**: the lab network, `192.168.56.0/24`, with fixed IPs per host (for example `winterfell` = `192.168.56.11`)

### OPNsense
- Created an OPNsense VM with two adapters:
  - **Adapter 1 -> WAN** (NAT)
  - **Adapter 2 -> LAN** (later moved to the GOAD Host-only network)
- Installed OPNsense to disk and removed the ISO afterwards so it boots the installed system, not the live installer.

---

## 2. Troubleshooting Log

### Issue 1 - VirtualBox crashing with too many VMs
**Reported:** 12:55 | **Status:** Fixed

**Symptom:** Running 3 Windows VMs plus OPNsense at the same time crashed VirtualBox.

**Cause:** Not enough host RAM for the full GOAD lab plus the firewall. A Windows host with Hyper-V / VBS / Memory Integrity turned on can also make VirtualBox unstable.

**Fix:**
- Cut down to only the VMs needed for now (a DC, a user machine and OPNsense).
- Lowered RAM per VM (OPNsense runs fine on 1 GB).
- Things to check on a Windows host if crashes continue: Hyper-V, Virtual Machine Platform, Memory Integrity (`bcdedit /set hypervisorlaunchtype off`).

---

### Issue 2 - `em1` rejected as an invalid interface
**Reported:** 13:26 | **Status:** Fixed

**Symptom:** During console option 1 (Assign interfaces):
```
Enter the LAN interface name: em1
invalid
```

**Cause:** OPNsense only saw one NIC. **Adapter 2 was not enabled** in VirtualBox.

**Fix:**
- Powered off OPNsense, then enabled Adapter 2 and set its type to Intel PRO/1000 MT Desktop.
- Option 1 then listed `em0` and `em1`. Assigned **WAN = em0** and **LAN = em1**.

**Lesson:** use the interface names shown in the "Valid interfaces" list. They depend on the adapter type:

| VirtualBox adapter type | OPNsense name |
|---|---|
| Intel PRO/1000 | `em0`, `em1` |
| virtio-net | `vtnet0`, `vtnet1` |
| PCnet | `le0`, `le1` |

---

### Issue 3 - OPNsense WAN has no IP address
**Reported:** 13:33 | **Status:** Fixed

**Symptom:** After a reboot, LAN showed an IP but WAN didn't, so OPNsense had no internet.

**Side problem:** with Adapter 1 set to NAT, the **Adapter Type** option seemed to be missing. It's hidden in VirtualBox 7.1+ until you switch Settings to **Expert** mode.

**Fix:**
- Set Adapter 1 to **NAT**, with **Cable Connected** ticked (under Advanced, in Expert mode).
- Matched MAC addresses in VirtualBox against the option 1 list to make sure WAN and LAN were not swapped.
- Set WAN to DHCP with console option 2, then forced a lease from the shell (option 8):
```sh
dhclient em0
ifconfig em0      # "status: no carrier" = cable unplugged in VirtualBox
```
- WAN picked up `10.0.2.x` and the ping to `8.8.8.8` from console option 7 worked.

> Note: if WAN sits on a private range (like VirtualBox NAT `10.0.2.x`), uncheck **Block private networks** under Interfaces -> WAN in the web GUI.

---

### Issue 4 - Windows VM: "Ethernet 2 doesn't have a valid IP configuration"
**Reported:** 13:42 | **Status:** Fixed at 14:03 (see Issue 6)

![Windows Network Diagnostics - Ethernet 2 doesn't have a valid IP configuration](images/ethernet2-invalid-ip.png)

**Symptom:** Windows Network Diagnostics reported no valid IP on `Ethernet 2` (APIPA `169.254.x.x`). The "Diagnostics Policy Service is not running" warning wasn't related.

**Cause:** The adapter was set to DHCP, and nothing on that network was answering DHCP (GOAD uses static IPs).

**Tried:** setting a static IP. The IPv4 entry was hard to find in the adapter Properties, so switched to PowerShell.

---

### Issue 5 - PowerShell "Access is denied"
**Reported:** 13:46 | **Status:** Fixed

**Error:**
```
PS C:\Users\vagrant> New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.1.10 -PrefixLength 24 -DefaultGateway 192.168.1.1
New-NetIPAddress : Access is denied.
    + CategoryInfo          : PermissionDenied: (MSFT_NetIPAddress:ROOT/StandardCimv2/MSFT_NetIPAddress) [New-NetIPAddress], CimException
    + FullyQualifiedErrorId : Windows System Error 5,New-NetIPAddress

PS C:\Users\vagrant> Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 127.0.0.1
Set-DnsClientServerAddress : Access to a CIM resource was not available to the client.
    + CategoryInfo          : PermissionDenied: ... [Set-DnsClientServerAddress], CimException
    + FullyQualifiedErrorId : MI RESULT 2,Set-DnsClientServerAddress
```

**Cause:** PowerShell wasn't elevated (the prompt shows `C:\Users\vagrant` rather than `C:\Windows\system32`).

**Fix:** run it as Administrator:
```powershell
Start-Process powershell -Verb RunAs
```

---

### Issue 6 - "Destination host unreachable" when pinging OPNsense (the root cause)
**Reported:** 13:49 | **Status:** Fixed at 14:03

**Symptom:** After setting a static IP of `192.168.1.x` on the VM, pinging OPNsense at `192.168.1.1` returned `Destination host unreachable`.

**Investigation:** `ipconfig /all` on the VM:
```
   Host Name . . . . . . . . . . . . : winterfell

Ethernet adapter Ethernet:
   Media State . . . . . . . . . . . : Media disconnected
   Description . . . . . . . . . . . : Intel(R) PRO/1000 MT Desktop Adapter
   DHCP Enabled. . . . . . . . . . . : Yes

Ethernet adapter Ethernet 2:
   Description . . . . . . . . . . . : Intel(R) PRO/1000 MT Desktop Adapter #2
   DHCP Enabled. . . . . . . . . . . : No
   IPv4 Address. . . . . . . . . . . : 192.168.1.20(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . . . . . : 127.0.0.1
```

What this showed:
- Hostname `winterfell`: this is a **GOAD** domain controller.
- `Ethernet` (Vagrant NAT adapter): **Media disconnected**, which is why there was no internet in the first place.
- `Ethernet 2`: on GOAD's **Host-only** network, not the network OPNsense's LAN was on.

**Root cause:** two separate problems:
1. The VM and OPNsense LAN were on **different VirtualBox networks** (Host-only vs Internal Network), so they couldn't see each other at layer 2.
2. Changing a GOAD DC's IP breaks AD: DNS records, domain trusts and replication all expect the original `192.168.56.x` addresses.

**Fix: move the firewall onto the lab network instead of moving the lab:**
1. Restored winterfell's original GOAD IP:
   ```powershell
   Remove-NetIPAddress -InterfaceAlias "Ethernet 2" -Confirm:$false
   Remove-NetRoute -InterfaceAlias "Ethernet 2" -Confirm:$false
   New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.56.11 -PrefixLength 24
   ```
2. Moved **OPNsense Adapter 2 (LAN)** to the **same Host-only adapter** as GOAD.
3. Set the OPNsense LAN IP to `192.168.56.254/24` (console option 2). `.1` is taken by the host's Host-only interface, and there's no DHCP server because GOAD uses static IPs.
4. Pointed the Windows VM's default route at OPNsense (14:03):
   ```
   PS C:\Windows\system32> New-NetRoute -InterfaceAlias "Ethernet 2" -DestinationPrefix 0.0.0.0/0 -NextHop 192.168.56.254

   ifIndex DestinationPrefix    NextHop           RouteMetric
   ------- -----------------    -------           -----------
   16      0.0.0.0/0            192.168.56.254            256
   16      0.0.0.0/0            192.168.56.254            256
   ```
   (Listed twice because Windows shows both the active route and the saved copy.)
5. Tested:
   ```
   ping 192.168.56.254   # OPNsense LAN
   ping 8.8.8.8          # routing + NAT through OPNsense
   ping google.com       # DNS
   ```

**Result (14:23): internet working on the Windows VM through OPNsense.**

---

## 3. Final Network Configuration

### OPNsense VM
| Adapter | Attached to | Promiscuous | Inside OPNsense |
|---|---|---|---|
| 1 | NAT | Deny | WAN `em0`, DHCP (`10.0.2.x`) |
| 2 | Host-only (GOAD network) | Allow All (for Suricata) | LAN `em1`, `192.168.56.254/24` |

### GOAD Windows VMs
| Adapter | Attached to | Inside Windows |
|---|---|---|
| 1 | NAT | Vagrant management. Disconnect it to force traffic through OPNsense, and reconnect before `vagrant provision` / `reload` |
| 2 | Host-only (GOAD network) | Original GOAD static IP, gateway `192.168.56.254` |

---

## 4. Key Takeaways
- **Check layer 2 first.** "Destination host unreachable" usually means the two machines aren't on the same virtual network. Compare the VirtualBox "Attached to" type and network name, and match MAC addresses.
- **Don't change the IPs of an existing AD lab.** Move the infrastructure around the lab instead.
- **Know your lab tooling.** Vagrant adds its own NAT adapter, which can quietly bypass the firewall.
- `ipconfig /all`, `ifconfig`, `dhclient` and MAC address matching solved most of the problems.
- VirtualBox **Expert mode** shows the network settings that matter.

---

## 5. Next Steps (Day 2)
- [ ] Install **Sysmon** (olafhartong sysmon-modular config) on the Windows VMs
- [ ] Deploy the **Wazuh** manager and agents, and forward the Sysmon logs
- [ ] Enable **Suricata** on OPNsense (Services -> Intrusion Detection, ET Open rules)
- [ ] Install the `os-wazuh-agent` plugin on OPNsense
- [ ] Run the first attacks against GOAD and check the detections
