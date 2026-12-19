# Day 3 - End-to-End Telemetry Pipeline: Wazuh Agents, Indexer, OPNsense and Suricata

Day 3 was about proving that every link in the lab's telemetry pipeline works end to end, instead of assuming it does. Checking each hop in order turned up several silent failures: agents that could not reach the manager, a manager that could not write to the indexer, a firewall that was never really installed, and Suricata alerts that reached Wazuh but were never decoded. By the end of the day, a test signature fired on OPNsense and showed up as a Wazuh alert.

Every command in this write-up can be copied and run as-is. Values you need to change are marked with `<ANGLE_BRACKETS>`.

## Day 3 Timeline

| Time | Event | Status |
|---|---|---|
| 11:34 | Pipeline audit started: indexer and agent status checked | Two failures found |
| 11:40 | Manager container recreated with working port mappings | Fixed |
| 11:46 | DC01 Active, Sysmon events confirmed at the manager | Verified |
| 11:49 | VirtualBox network adapters audited on all four VMs | Verified |
| 12:27 | DC02 and SRV02 Active, all three agents reporting Sysmon | Verified |
| 12:32 | Filebeat credentials corrected, today's indices created | Fixed |
| 13:21 | OPNsense installed to disk, ISO removed, interfaces configured | Fixed |
| 13:24 | OPNsense reboot test passed, config persists | Verified |
| 13:36 | Suricata enabled on LAN, VM clock corrected to UTC | Done |
| 13:54 | ET Open rulesets enabled and downloaded | Fixed |
| 13:59 | First Suricata alert received by Wazuh over syslog | Verified |
| 14:01 | Suricata alerts not decoded by Wazuh | Investigating |
| 14:04 | Custom decoder and rules tested with wazuh-logtest | Fixed |
| 14:07 | Test signature confirmed as a Wazuh alert | Verified |

## Lab Architecture (end of Day 3)

```
Sysmon (DC01 / DC02 / SRV02) -> Wazuh agent -> TCP 1514 -> Wazuh manager (Docker on host)
                                                                 |
Lab LAN traffic -> Suricata on OPNsense -> syslog UDP 514 ------>|
                                                                 |
                                                     Filebeat -> Wazuh indexer -> Wazuh dashboard
```

The Wazuh agents talk to the manager directly over the host-only network and never pass through OPNsense. Suricata on OPNsense is a separate pipeline that feeds the same manager.

| Component | Role | Status |
|---|---|---|
| Wazuh agents (3) | Ship Sysmon and Windows events | Active |
| Wazuh manager | Receives, decodes and analyzes events | Running |
| Filebeat | Ships alerts and archives to the indexer | Working |
| Wazuh indexer | Stores events for the dashboard | Receiving data |
| OPNsense | Firewall, installed to disk | Config persists |
| Suricata (on OPNsense) | Network IDS on LAN, ET Open rules | Alerting into Wazuh |

`<HOST_IP>` below is the Ubuntu host's address on the VirtualBox host-only network (`vboxnet0`). The lab subnet is `192.168.56.0/24` and OPNsense LAN is `192.168.56.254`.

## 1. Verify the Host Side (Agents, Manager, Indexer)

Run each check in order and do not move on until it passes.

### 1.1 Indexer has current data

```bash
curl -sk -u <INDEXER_USER>:<INDEXER_PASSWORD> "https://localhost:9200/_cat/indices/wazuh-alerts-*,wazuh-archives-*?v&s=index"
```

**Pass:** today's `wazuh-alerts-4.x-YYYY.MM.DD` and `wazuh-archives-4.x-YYYY.MM.DD` are listed.

### 1.2 Manager container publishes its ports

```bash
docker ps --format '{{.Names}}\t{{.Status}}\t{{.Ports}}' | grep manager
```

**Pass:** the Ports column includes `1514-1515/tcp`, `514/udp` and `55000/tcp`.

### 1.3 Agents are connected

```bash
docker exec single-node-wazuh.manager-1 /var/ossec/bin/agent_control -l
```

**Pass:** every Windows agent shows `Active`. Note that `agent_control` only exists inside the container, so it must be run through `docker exec`.

### 1.4 Each VM can reach the manager (on the VM, admin PowerShell)

```powershell
Get-Service Sysmon64, WazuhSvc
Test-NetConnection <HOST_IP> -Port 1514
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 5
```

**Pass:** both services are `Running`, `TcpTestSucceeded : True`, and the log shows `Connected to the server`.

### 1.5 Agent is configured to collect Sysmon (on the VM)

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf","C:\Program Files (x86)\ossec-agent\shared\agent.conf" -Pattern "Sysmon/Operational"
```

If there is no match, add this inside `<ossec_config>` in `ossec.conf`, then run `Restart-Service WazuhSvc`:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

### 1.6 Sysmon events reach the manager

Generate activity on each VM (`whoami /all`), then on the host:

```bash
for n in DC01 DC02 SRV02; do echo -n "$n: "; docker exec single-node-wazuh.manager-1 sh -c "tail -n 20000 /var/ossec/logs/archives/archives.json | grep -c '\"name\":\"$n\".*Sysmon'"; done
```

**Pass:** every agent has a count above 0. This needs archives enabled (`<logall_json>yes</logall_json>` in the manager config, and `archives: enabled: true` in Filebeat).

### 1.7 Filebeat can ship to the indexer

```bash
docker exec single-node-wazuh.manager-1 filebeat test output
```

**Pass:** the output ends with `talk to server... OK`.

### 1.8 VirtualBox adapters are correct

```bash
for vm in OPNsense GOAD-Light-DC01 GOAD-Light-DC02 GOAD-Light-SRV02; do
  echo "== $vm"
  VBoxManage showvminfo "$vm" --machinereadable | grep -E '^(VMState|nic[12]|hostonlyadapter[12]|cableconnected[12])='
done
VBoxManage showvminfo OPNsense | grep "^NIC 2"
```

**Pass:** on every VM, NIC 1 is `nat` and NIC 2 is `hostonly` on `vboxnet0` with the cable connected. On OPNsense, NIC 2 must also show `Promisc Policy: allow-all`.

## 2. Set Up Suricata on OPNsense and Forward Alerts to Wazuh

### 2.1 Make sure OPNsense boots from disk, not the ISO

```bash
VBoxManage showvminfo OPNsense --machinereadable | grep -E '"IDE-1-0"|boot[1-4]'
```

**Pass:** `"IDE-1-0"="emptydrive"` and `boot1="disk"`. If the ISO is still attached, power off and run:

```bash
VBoxManage storageattach OPNsense --storagectl IDE --port 1 --device 0 --medium emptydrive
VBoxManage modifyvm OPNsense --boot1 disk --boot2 none --boot3 none --boot4 none
```

Do this only after OPNsense has been installed to disk (log in as `installer`, then choose **Install (UFS)**). Otherwise the VM has nothing to boot.

### 2.2 Assign interfaces (OPNsense console)

- Option `1` (Assign interfaces): WAN `em0`, LAN `em1`
- Option `2` (Set interface IP address): LAN `192.168.56.254`, subnet `24`, no gateway, no DHCP server

Reboot with option `6` and confirm the header still shows `LAN (em1) -> v4: 192.168.56.254/24`.

![OPNsense console after the disk install: LAN on em1 at 192.168.56.254, WAN on em0 via DHCP](images/opnsense-console-lan-em1.png)

### 2.3 Run the VM clock in UTC

FreeBSD expects the hardware clock in UTC. Without this, every alert reaches Wazuh with the wrong timestamp.

```bash
VBoxManage controlvm OPNsense acpipowerbutton
sleep 20
VBoxManage modifyvm OPNsense --rtcuseutc on
VBoxManage startvm OPNsense
```

**Pass:** the OPNsense dashboard's current time matches real UTC.

### 2.4 Enable Suricata

Go to **Services -> Intrusion Detection -> Administration -> Settings**, turn on **advanced mode**, and set:

| Setting | Value |
|---|---|
| Enabled | ticked |
| Capture mode | PCAP live mode (IDS) |
| Promiscuous mode | ticked |
| Interfaces | LAN |
| Enable syslog alerts | unticked |
| Enable eve syslog output | ticked |

Click **Apply**. EVE output sends each alert as structured JSON. The plain syslog alerts option would send a second, unstructured copy of every alert.

### 2.5 Download the ET Open rules

On the **Download** tab:

1. Tick `ET open/emerging-attack_response`, `emerging-scan`, `emerging-exploit` and `emerging-policy`.
2. Click **Enable selected**. Ticking a row only selects it; this step is what enables it.
3. Click **Download & Update Rules**, then go back to **Settings** and click **Apply**.

**Pass:** the **Rules** tab is populated, and searching `2100498` finds `GPL ATTACK_RESPONSE id check returned root`.

If the download fails, test outbound HTTPS from the OPNsense shell (console option `8`):

```sh
curl -sI https://rules.emergingthreats.net/open/ | head -1
```

Any HTTP status line (a `301` is fine) means the firewall can reach the rules server. Ping is not a reliable test through VirtualBox NAT.

### 2.6 Send Suricata logs to Wazuh

Find the remote logging page with the search box in the top bar (search `remote`). It moves between OPNsense versions. Add a target:

| Field | Value |
|---|---|
| Enabled | ticked |
| Transport | UDP(4) |
| Applications | `suricata` |
| Hostname | `<HOST_IP>` |
| Port | `514` |
| rfc5424 | unticked |

Save, then Apply. Leaving Applications empty sends every OPNsense log (cron, devd, configd) to Wazuh.

### 2.7 Wazuh listens for syslog from OPNsense

Add this block inside the last `<ossec_config>` in `single-node/config/wazuh_cluster/wazuh_manager.conf`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.56.254</allowed-ips>
</remote>
```

`docker-compose.yml` must publish `514:514/udp` for the manager (it does by default). Then recreate the manager:

```bash
cd ~/wazuh-docker/single-node
docker compose up -d --force-recreate wazuh.manager
```

### 2.8 Decode Suricata JSON in Wazuh

OPNsense sends each EVE alert as JSON wrapped in a syslog header (`suricata[pid]: {...}`). Wazuh's built-in JSON decoder does not pick these up, so a custom decoder and rules are needed.

Run each block **once only**. Running one twice appends a duplicate copy.

**Decoder:**

```bash
docker exec -i single-node-wazuh.manager-1 sh -c 'cat >> /var/ossec/etc/decoders/local_decoder.xml' <<'EOF'

<decoder name="opnsense-suricata">
  <program_name>^suricata$</program_name>
  <prematch>^{</prematch>
  <plugin_decoder>JSON_Decoder</plugin_decoder>
</decoder>
EOF
```

**Rules:**

```bash
docker exec -i single-node-wazuh.manager-1 sh -c 'cat >> /var/ossec/etc/rules/local_rules.xml' <<'EOF'

<group name="suricata,ids,opnsense,">
  <rule id="100200" level="0">
    <decoded_as>opnsense-suricata</decoded_as>
    <field name="event_type">\.+</field>
    <description>OPNsense Suricata event</description>
  </rule>

  <rule id="100201" level="5">
    <if_sid>100200</if_sid>
    <field name="event_type">^alert$</field>
    <description>Suricata: $(alert.signature)</description>
  </rule>

  <rule id="100202" level="10">
    <if_sid>100201</if_sid>
    <field name="alert.severity">^1$</field>
    <description>Suricata high severity: $(alert.signature)</description>
  </rule>
</group>
EOF
```

Rule 100201 turns every Suricata alert into a level 5 Wazuh alert. Rule 100202 raises Suricata severity 1 (high) alerts to level 10.

**Confirm each was added once:**

```bash
docker exec single-node-wazuh.manager-1 grep -c 'name="opnsense-suricata"' /var/ossec/etc/decoders/local_decoder.xml
docker exec single-node-wazuh.manager-1 grep -c 'id="100200"' /var/ossec/etc/rules/local_rules.xml
```

Both must print `1`.

**Test before restarting anything:**

```bash
echo 'Dec 19 18:59:12 OPNsense.internal suricata[5385]: {"timestamp":"2026-12-19T18:59:12.042253+0000","in_iface":"em1","event_type":"alert","src_ip":"192.168.56.50","src_port":41734,"dest_ip":"192.168.56.254","dest_port":80,"proto":"TCP","alert":{"action":"allowed","gid":1,"signature_id":2100498,"rev":7,"signature":"GPL ATTACK_RESPONSE id check returned root","category":"Potentially Bad Traffic","severity":2},"app_proto":"http"}' | docker exec -i single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
```

**Pass:** Phase 2 shows `name: 'opnsense-suricata'` with fields such as `alert.signature` and `src_ip`. Phase 3 shows `id: '100201'`, `level: '5'` and `**Alert to be generated.`

**Apply:**

```bash
docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-control restart
```

The decoder and rules live in the manager's `/var/ossec/etc` Docker volume, so they survive container recreation.

## 3. End-to-End Test

ET rule 2100498 matches the string `uid=0(root)` in any packet, in either direction, so a single request to the firewall's LAN address triggers it.

**Terminal 1 (host)**, to watch syslog arrive:

```bash
sudo tcpdump -A -ni vboxnet0 udp port 514
```

**Terminal 2 (host)**, to trigger the signature:

```bash
curl -s -o /dev/null "http://192.168.56.254/uid=0(root)"
```

**Check each stage:**

| Stage | Check | Pass |
|---|---|---|
| Suricata detected it | OPNsense -> Intrusion Detection -> Administration -> Alerts | `GPL ATTACK_RESPONSE id check returned root` |
| OPNsense sent it | tcpdump | `suricata[...]: {"event_type":"alert",...,"signature_id":2100498,...}` |
| Wazuh received it | `docker exec single-node-wazuh.manager-1 grep -c 2100498 /var/ossec/logs/archives/archives.json` | count above 0 |
| Wazuh alerted on it | `docker exec single-node-wazuh.manager-1 grep -c 2100498 /var/ossec/logs/alerts/alerts.json` | count above 0 |
| Dashboard shows it | Discover -> `wazuh-alerts-*` -> `rule.groups:suricata` | alert with `data.alert.signature`, `data.src_ip`, `data.dest_ip` |

The test produces two alerts: one for the request, and one for the firewall's response that echoes the URL back. Right after a manager restart, allow about 30 seconds before checking `alerts.json`.

## 4. Troubleshooting Log

### Issue 1 - All Wazuh agents disconnected

**Reported:** 11:34 | **Status:** Fixed at 11:40

**Symptom:** All three agents showed `Disconnected`. From the VMs, ping to the host worked but TCP 1514 and 1515 were refused:

```
ERROR: (1216): Unable to connect to '[<HOST_IP>]:1514/tcp': 'No connection could be made because the target machine actively refused it.'
```

**Investigation:** `wazuh-control status` showed `wazuh-remoted` and `wazuh-authd` running, and `wazuh-analysisd -t` validated the config. But `docker ps` showed the manager with an **empty Ports column**.

**Root cause:** Port 1514 was published only on the VirtualBox host-only IP, which does not exist until VirtualBox creates `vboxnet0`. After a host reboot, Docker started the container first, so the port mappings never came up.

**Fix:** Publish 1514 on all interfaces so startup order no longer matters, then recreate the container:

```bash
cd ~/wazuh-docker/single-node
sed -i 's/<HOST_IP>:1514:1514/1514:1514/' docker-compose.yml
docker compose up -d --force-recreate wazuh.manager
```

Agent keys are stored in Docker volumes and were kept. The agents reconnected on their own within a minute.

### Issue 2 - Nothing indexed since Day 1

**Reported:** 12:28 | **Status:** Fixed at 12:32

**Symptom:** The only alerts index was from Day 1 and no archives index existed, yet the manager was writing `alerts.json` in real time. `filebeat test output` failed at the last step:

```
talk to server... ERROR 401 Unauthorized: Unauthorized
```

**Root cause:** The manager's `INDEXER_USERNAME` and `INDEXER_PASSWORD` in `docker-compose.yml` had been changed to a custom account that did not exist in the indexer. Changing credentials in the compose file does not create the account, so every batch Filebeat sent was rejected.

**Fix:** Point the manager back at the indexer account that actually exists, then recreate the container:

```bash
grep -nE "INDEXER_(USERNAME|PASSWORD)" docker-compose.yml
# set the wazuh.manager values to the account that exists in the indexer
docker compose up -d --force-recreate wazuh.manager
docker exec single-node-wazuh.manager-1 filebeat test output
```

**Lesson:** Create indexer users in the indexer's security config (`internal_users.yml` plus `securityadmin`) before referencing them in the compose file.

### Issue 3 - OPNsense losing its configuration on every reboot

**Reported:** 12:35 | **Status:** Fixed at 13:21

**Symptom:** After every reboot, OPNsense came back with factory defaults (LAN on `em0` at `192.168.1.1`).

![OPNsense back on factory defaults after a reboot: LAN on em0 at 192.168.1.1](images/opnsense-factory-defaults.png)

**Investigation:**

```
boot1="dvd"
"IDE-1-0"="/.../OPNsense-26.7-dvd-amd64.iso"
```

Booting the disk without the ISO stopped at a bare `boot:` prompt. The disk had boot code but no complete install.

**Root cause:** The VM had always been running the live ISO, which runs from memory and starts from defaults on every boot.

**Fix:** Installed OPNsense to disk (Install (UFS)), ejected the ISO, set the boot order to disk only (section 2.1), and reassigned the interfaces. The reboot test passed: the uptime was newer than the last config change, and LAN kept `192.168.56.254`.

![OPNsense dashboard after the reboot test: uptime 00:02:34, last configuration change before the reboot, LAN still 192.168.56.254](images/opnsense-dashboard-reboot-test.png)

### Issue 4 - OPNsense clock five hours off

**Reported:** 13:24 | **Status:** Fixed at 13:36

**Symptom:** The OPNsense dashboard labeled local time as UTC.

**Root cause:** VirtualBox was giving the VM's hardware clock local time, while FreeBSD expects UTC.

**Fix:** `VBoxManage modifyvm OPNsense --rtcuseutc on` (section 2.3). The syslog timestamps now match real UTC.

### Issue 5 - Suricata Rules tab empty

**Reported:** 13:50 | **Status:** Fixed at 13:54

**Symptom:** Suricata was enabled, but the Rules and Alerts tabs were empty. Only the scheduled rule-update job existed.

**Root cause:** No rulesets had been enabled. On the Download tab, ticking a row only selects it.

**Fix:** Ticked the rulesets, clicked **Enable selected**, then **Download & Update Rules**, then **Apply** (section 2.5).

### Issue 6 - Suricata alerts received by Wazuh but never alerted

**Reported:** 14:00 | **Status:** Fixed at 14:07

**Symptom:** The test alert appeared in `archives.json` (received) but not in `alerts.json`. The archived event showed:

```
"predecoder":{"program_name":"suricata","timestamp":"...","hostname":"OPNsense.internal"}
"decoder":{}
```

`wazuh-logtest` confirmed it: `No decoder matched`, and the event fell through to generic rule `1002` at level 2. That is below the level 3 alert threshold.

**Root cause:** The EVE JSON arrives wrapped in a syslog header. Wazuh's built-in JSON decoder does not attach to it, so the built-in Suricata rules never fire.

**Fix:** Custom `opnsense-suricata` decoder plus rules 100200 to 100202 (section 2.8), verified with `wazuh-logtest` before restarting the manager.

**Verified:** After the restart, the test signature produced 2 entries in `alerts.json`, under the `suricata` group.

## 5. Final Configuration

### VirtualBox network adapters

| VM | NIC 1 | NIC 2 | Lab IP |
|---|---|---|---|
| OPNsense | NAT (WAN, em0) | Host-only `vboxnet0` (LAN, em1), promiscuous: Allow All | 192.168.56.254 |
| DC01 | NAT | Host-only `vboxnet0` | 192.168.56.10 |
| DC02 | NAT | Host-only `vboxnet0` | 192.168.56.11 |
| SRV02 | NAT | Host-only `vboxnet0` | 192.168.56.22 |

The GOAD VMs share a NIC 1 MAC because they were cloned from the same Vagrant box. This is harmless, because each VirtualBox NAT adapter is isolated.

The GOAD VMs reach the internet through their own NAT adapter, not through OPNsense. Suricata sees lab traffic through promiscuous mode on `vboxnet0`.

### Wazuh manager ports

| Port | Purpose |
|---|---|
| 1514/tcp | Agent events |
| 1515/tcp | Agent enrollment |
| 514/udp | Syslog from OPNsense (Suricata) |
| 55000/tcp | Wazuh API |

### Telemetry confirmed

| Source | Status | Evidence |
|---|---|---|
| DC01 Sysmon | Active | 2,782 events in sample |
| DC02 Sysmon | Active | 169 events in sample |
| SRV02 Sysmon | Active | 220 events in sample |
| Suricata (OPNsense) | Alerting | ET 2100498 raised as Wazuh rule 100201 |

## 6. Key Takeaways

- "Running" is not the same as "working". The manager, Filebeat and the agents all looked healthy while no data reached the dashboard.
- Test each hop on its own, with a check that has a clear pass or fail.
- Docker port bindings tied to a VirtualBox interface IP depend on startup order.
- Credentials in a compose file only work if the account exists on the other side.
- Check what a VM boots from before configuring it. A live ISO accepts every change and keeps none of them.
- "Received" and "alerted" are different stages. Use `wazuh-logtest` to see exactly which phase fails, and test new decoders and rules before restarting the manager.
