# Day 2 - Recovering GOAD DC01, Deploying Wazuh (Docker) and Sysmon

## Day 2 Timeline

| Time  | Activity |
|-------|----------|
| 11:38 | Lab check: only OPNsense, GOAD-Light-DC02 and GOAD-Light-SRV02 in VirtualBox. DC01 missing |
| 11:52 | GOAD console fails to start (`ModuleNotFoundError: ansible_runner`) |
| 11:53 | GOAD starts through `goad.sh`; wrong default instance loaded (stale VMware instance) |
| 11:55 | `set_as_default` fails with `PermissionError` on the workspace folder |
| 11:57 | `status` confirms `GOAD-Light-DC01` = not created; rebuilt with `provide` + `provision_lab` |
| 12:33 | Wazuh deployed and configured in Docker |
| 15:22 | Sysmon install attempts: config file not found |
| 15:32 | Sysmon running with the sysmon-modular config |
| 15:39 | Wazuh agents (4.14.6) deployed and connected to the manager |

## Lab Architecture (end of Day 2)

```
                    +----------------------------+
                    |  Host (Ubuntu)             |
                    |  Wazuh 4.14.6 (Docker)     |
                    |  <HOST_IP> (vboxnet0)      |
                    +-------------+--------------+
                                  | 1514/1515 TCP (agent traffic)
                                  |
   +--------------+    192.168.56.0/24 host-only network
   |   OPNsense   |---------------+---------------------------+
   +--------------+               |               |           |
                          +-------+------+ +------+------+ +--+-----------+
                          | DC01         | | DC02        | | SRV02        |
                          | kingslanding | | winterfell  | | castelblack  |
                          | Sysmon+Agent | | Sysmon+Agent| | Sysmon+Agent |
                          +--------------+ +-------------+ +--------------+
```

> Note: `<HOST_IP>` is the Ubuntu host's address on the VirtualBox host-only adapter (`vboxnet0`), where the Wazuh manager is reachable. Find yours with `ip -4 addr show vboxnet0`. `192.168.56.0/24` is the default GOAD lab range, an isolated private network.

| Component | Role | Status |
|-----------|------|--------|
| OPNsense | Firewall / gateway | Running |
| GOAD-Light-DC01 | Root DC, `sevenkingdoms.local` | Rebuilt and provisioned |
| GOAD-Light-DC02 | Child DC, `north.sevenkingdoms.local` | Running |
| GOAD-Light-SRV02 | Member server (IIS, MSSQL) | Running |
| Wazuh manager / indexer / dashboard | SIEM, Docker on host | Running |
| Sysmon v15.22 | Endpoint telemetry | Installed on DC01, DC02, SRV02 |
| Wazuh agent 4.14.6 | Log shipping to manager | Installed on all three VMs, Active |

## 1. Recovering the Missing DC01

At the start of the day, VirtualBox listed only three VMs. `GOAD-Light-DC01` was gone:

![VirtualBox showing OPNsense, DC02 and SRV02 - DC01 missing](images/virtualbox-dc01-missing.png)

I had removed DC01 from VirtualBox, including its files. Because DC01 is the forest root (`sevenkingdoms.local`), the lab can't work without it. DC02's child domain and the trust both depend on it.

First check whether the VM files still exist (if they do, just re-register the VM):

```bash
find ~ -iname "*DC01*.vbox" 2>/dev/null
# if found:
VBoxManage registervm "$HOME/VirtualBox VMs/GOAD-Light-DC01/GOAD-Light-DC01.vbox"
```

The files were gone, so I rebuilt DC01 with GOAD. The instance list showed my VirtualBox lab plus three stale VMware instances:

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━┓
┃ Instance ID                  ┃ Lab        ┃ Provider   ┃ IP Range        ┃ Status                 ┃ Is Default ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━┩
│ 0c363d-goad-light-virtualbox │ GOAD-Light │ virtualbox │ 192.168.56.0/24 │ ready for provisioning │ No         │
│ 2ec2b6-goad-vmware           │ GOAD       │ vmware     │ 192.168.56.0/24 │ not provided           │ No         │
│ > 8fdccc-goad-vmware         │ GOAD       │ vmware     │ 192.168.56.0/24 │ not provided           │ Yes        │
│ ccf766-goad-vmware           │ GOAD       │ vmware     │ 192.168.56.0/24 │ not provided           │ No         │
└──────────────────────────────┴────────────┴────────────┴─────────────────┴────────────────────────┴────────────┘
```

Rebuild steps in the GOAD console:

```
./goad.sh
load 0c363d-goad-light-virtualbox
set_as_default
status          # GOAD-Light-DC01 -> not created
provide         # Vagrant creates only the missing VM
provision_lab   # Ansible builds domains, trust, users, vulns
```

> Note: The instance status was still "ready for provisioning", which meant the AD forest had never been fully built. So rebuilding only DC01 and then provisioning the whole lab was safe. In a fully provisioned lab, a new DC01 would create a new forest and break DC02 and SRV02. In that case the whole lab would need rebuilding.

## 2. Wazuh (Docker)

Deployed the Wazuh stack (manager, indexer, dashboard) with Docker on the host. Version: **4.14.6**.

Check the exact manager version (the agent must not be newer than the manager):

```bash
docker exec $(docker ps -qf "name=manager") /var/ossec/bin/wazuh-control info
```

Agent ports that must be reachable from the VMs: **1514/TCP** (events) and **1515/TCP** (enrollment).

```bash
docker ps | grep -E '1514|1515'
sudo ufw allow from 192.168.56.0/24 to any port 1514,1515 proto tcp   # if ufw is active
```

## 3. Sysmon

Installed Sysmon v15.22 with the [sysmon-modular](https://github.com/olafhartong/sysmon-modular) config on DC01, DC02 and SRV02 (PowerShell as Administrator):

```powershell
New-Item -ItemType Directory C:\Tools\Sysmon -Force
[Net.ServicePointManager]::SecurityProtocol = 'Tls12'
Invoke-WebRequest https://download.sysinternals.com/files/Sysmon.zip -OutFile C:\Tools\Sysmon.zip
Expand-Archive C:\Tools\Sysmon.zip -DestinationPath C:\Tools\Sysmon -Force
Invoke-WebRequest https://github.com/olafhartong/sysmon-modular/releases/latest/download/sysmonconfig.xml -OutFile C:\Tools\sysmonconfig.xml
C:\Tools\Sysmon\Sysmon64.exe -accepteula -i C:\Tools\sysmonconfig.xml
```

Verification:

```powershell
PS C:\Tools\Sysmon> Get-Service Sysmon64

Status   Name               DisplayName
------   ----               -----------
Running  Sysmon64           Sysmon64
```

```powershell
Get-WinEvent -LogName Microsoft-Windows-Sysmon/Operational -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

## 4. Wazuh Agent

Installed on each VM (`WAZUH_AGENT_NAME` = `DC01`, `DC02`, `SRV02`):

```powershell
[Net.ServicePointManager]::SecurityProtocol = 'Tls12'
Invoke-WebRequest https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.6-1.msi -OutFile C:\Tools\wazuh-agent.msi
msiexec.exe /i C:\Tools\wazuh-agent.msi /q WAZUH_MANAGER="<HOST_IP>" WAZUH_AGENT_NAME="DC01"
Start-Sleep 15
NET START WazuhSvc
```

Connectivity check from each VM:

```powershell
Get-Service WazuhSvc
Test-NetConnection <HOST_IP> -Port 1514
```

The Sysmon channel is forwarded centrally through the `default` group. In the dashboard: **Agents management -> Groups -> default -> agent.conf**:

```xml
<agent_config os="Windows">
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```

Result: all three agents show **Active** in the dashboard, and Sysmon events arrive in Wazuh (filter: `data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"`).

## 5. Troubleshooting Log

### Issue 1 - DC01 missing from VirtualBox

**Symptom:** Only OPNsense, DC02 and SRV02 were listed. All were powered off (see screenshot in section 1).
**Cause:** I had removed the DC01 VM, including its files.
**Fix:** `provide` in the GOAD console recreated only the missing VM, and `provision_lab` built the domains.
**Lesson:** Always choose "Remove only" in VirtualBox unless you really mean to delete the VM. Take snapshots once provisioning is complete.

### Issue 2 - `ModuleNotFoundError: No module named 'ansible_runner'`

**Symptom:** `python3 goad.py` crashed on startup:

```
Traceback (most recent call last):
  File "/home/<user>/GOAD/goad.py", line 486, in <module>
    goad = Goad(args)
  ...
  File "/home/<user>/GOAD/goad/provisioner/ansible/runner.py", line 3, in <module>
    import ansible_runner
ModuleNotFoundError: No module named 'ansible_runner'
```

**Cause:** GOAD v3 runs in its own virtualenv (`~/.goad/.venv`). Running `goad.py` directly used the system Python, which doesn't have the dependencies.
**Fix:** Launch GOAD with `./goad.sh`, which activates the venv and installs the requirements.
**Lesson:** Don't `pip install` the missing modules into the system Python. That only leads to the next missing module and to "externally-managed-environment" errors.

### Issue 3 - Wrong default instance loaded

**Symptom:** GOAD loaded `8fdccc-goad-vmware` (status: not provided) instead of my VirtualBox lab:

```
[+] Instance 8fdccc-goad-vmware loaded
```

**Cause:** Leftover VMware instances from earlier attempts.
**Fix:** `load 0c363d-goad-light-virtualbox`, then `set_as_default`. Stale instances can be removed with `load <id>` + `delete`.

### Issue 4 - `PermissionError` on `workspace/.../instance.json`

**Symptom:** `set_as_default` crashed:

```
  File "/home/<user>/GOAD/goad/instance.py", line 114, in save_json_instance
    with open(self.instance_path + sep + "instance.json", "w") as outfile:
PermissionError: [Errno 13] Permission denied: '/home/<user>/GOAD/workspace/2ec2b6-goad-vmware/instance.json'
```

**Cause:** The workspace folders were owned by root because GOAD had been run with `sudo` earlier.
**Fix:**

```bash
sudo chown -R $USER:$USER ~/GOAD ~/.goad
```

**Lesson:** Never run GOAD, Vagrant or VBoxManage with `sudo`. VMs created as root are invisible to your normal user.

### Issue 5 - Copy/paste not working in the VMs

**Symptom:** I couldn't paste commands into the Windows VMs.
**Fix:** Downloaded the files directly with `Invoke-WebRequest`. Other options are serving them from the host with `python3 -m http.server 8000` (then `http://<HOST_IP>:8000` in the VM), or enabling **Devices -> Shared Clipboard -> Bidirectional** with Guest Additions installed.

### Issue 6 - Sysmon "Failed to open xml configuration"

**Symptom:** The install printed the banner, then failed. `Get-Service Sysmon64` showed "Sysmon is not installed on this computer":

```
PS C:\> C:\Tools\Sysmon\Sysmon64.exe -accepteula -i C:\Users\vagrant\Downloads\sysmonconfig.xml

System Monitor v15.22 - System activity monitor
...
Error: Failed to open xml configuration: C:\Users\vagrant\Downloads\sysmonconfig.xml
```

**Cause:** The config file was never on the VM. A recursive search for `sysmonconfig*.xml` returned nothing.
**Fix:** Installed Sysmon without a config to confirm the binary worked:

```
PS C:\> C:\Tools\Sysmon\Sysmon64.exe -accepteula -i
...
Sysmon64 installed.
SysmonDrv installed.
Starting SysmonDrv.
SysmonDrv started.
Starting Sysmon64..
Sysmon64 started.
```

Then I loaded the config with `-c` once it was downloaded.
**Lesson:** Once Sysmon is installed, re-running `-i` fails:

```
The service Sysmon64 is already registered. Uninstall Sysmon before reinstalling.
```

Use `-c <config>` to change the config, or `-u` to uninstall it.

### Issue 7 - 404 downloading the sysmon-modular config

**Symptom:**

```
PS C:\Tools\Sysmon> Invoke-WebRequest https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml -OutFile C:\Tools\sysmonconfig.xml
Invoke-WebRequest : 404: Not Found
```

**Cause:** sysmon-modular now ships its prebuilt configs as release assets, not files in the repo.
**Fix:**

```powershell
Invoke-WebRequest https://github.com/olafhartong/sysmon-modular/releases/latest/download/sysmonconfig.xml -OutFile C:\Tools\sysmonconfig.xml
C:\Tools\Sysmon\Sysmon64.exe -c C:\Tools\sysmonconfig.xml
```

**Lesson:** Older Windows Server builds need `[Net.ServicePointManager]::SecurityProtocol = 'Tls12'` before downloading from GitHub.

### Issue 8 - Wazuh agent version

**Symptom:** I wasn't sure which agent MSI to download.
**Cause:** The agent must be the same version as the manager or older. A newer agent won't connect.
**Fix:** Read the exact version with `wazuh-control info` (4.14.6), then downloaded `wazuh-agent-4.14.6-1.msi`.

## 6. Key Takeaways

- Check what a tool expects (venv, user, ownership) before trying to "fix" individual errors.
- `sudo` with lab tooling causes problems later: root-owned files and invisible VMs.
- The order matters: Sysmon generates the telemetry, the Wazuh agent ships it, and `agent.conf` tells the agent which channel to read.
- Match agent and manager versions exactly.
- Verify every step (`Get-Service`, `Get-WinEvent`, `Test-NetConnection`) rather than trusting silent output.

## 7. Next Steps (Day 3)

- [ ] Snapshot all VMs in a clean, fully provisioned state
- [ ] Enable Advanced Audit Policy on the DCs (4768, 4769, 4624/4625, Directory Service Changes)
- [ ] Deploy Suricata on OPNsense and forward its alerts to Wazuh
- [ ] First attack simulation (e.g. Kerberoasting) and detection in Wazuh
