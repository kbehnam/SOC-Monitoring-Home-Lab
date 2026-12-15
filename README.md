# Project 1: SOC Monitoring Home Lab

**Focus:** Network reconnaissance, packet analysis, endpoint telemetry, and SIEM fundamentals  
**Environment:** Oracle VirtualBox, Kali Linux, Windows 11  
**Tools:** Nmap, Wireshark, Microsoft Sysmon, Splunk Enterprise

## Objective

Build a small, isolated security lab to generate network reconnaissance traffic, observe it in Wireshark, investigate Windows endpoint events with Sysmon, and collect Windows event logs in Splunk.

## Lab architecture

| Component | Role | Network details |
|---|---|---|
| Kali Linux VM | Authorized test/scanning machine | Host-only `192.168.56.x` (address may change) |
| Windows 11 VM (`KBEHNAM`) | Monitored endpoint | Host-only `192.168.56.x`; NAT for internet |
| VirtualBox host-only network | Isolated VM-to-VM communication | `192.168.56.0/24` |
| Wireshark and Sysmon | Network and endpoint visibility | Installed on Windows 11 |
| Splunk Enterprise | Search and index Windows logs | Installed on Windows 11; `index=main` |

> **IP note:** Initial captures used Kali `192.168.56.105` and Windows `192.168.56.104`. After VM recovery, Windows used `192.168.56.108`. Use the addresses shown in each individual capture rather than assuming they never changed.

The VMs used separate NAT and host-only adapters. Host-only traffic stayed on the lab network, but NAT enabled internet access; therefore, the overall VMs were **not completely air-gapped**.

## Work performed

1. Configured VirtualBox networking and verified connectivity between Kali and Windows 11.
2. Used Nmap against the Windows lab endpoint, including the command:
   ```bash
   nmap --system-dns -Pn 192.168.56.108
   ```
   `--system-dns` worked around a resolver crash encountered with the Kali Nmap installation. `-Pn` skipped host discovery.
3. Captured the traffic on Windows 11's host-only interface with Wireshark. Observed TCP SYN packets from the scanning VM to multiple destination ports.
4. Installed Microsoft Sysmon and loaded a monitoring configuration. Inspected **Event ID 1** (process creation), including a Notepad launch, and **Event ID 3** (network connection), including an `mmc.exe` connection from `CORP\HelpDesk` to the domain controller.
5. Installed Splunk Enterprise and configured local Windows Event Log inputs. Verified indexed Windows **Application, Security, and System** events with:
   ```spl
   index=main
   ```
   and summarized sourcetypes with:
   ```spl
   index=main | stats count by sourcetype
   ```

## Evidence

Screenshots are stored in `Screenshots/`.

| File | Evidence |
|---|---|
| [01-kali-nmap-scan.png](Project-1-SOC-Monitoring/Screenshots/01-kali-nmap-scan.png) | Nmap scan command and results |
| [02-wireshark-syn-packets.png](Project-1-SOC-Monitoring/Screenshots/02-wireshark-syn-packets.png) | TCP SYN probes captured in Wireshark |
| [03-sysmon-event-id-1.png](Project-1-SOC-Monitoring/Screenshots/03-sysmon-event-id-1.png) | Sysmon process creation telemetry |
| [04-sysmon-event-id-3.png](Project-1-SOC-Monitoring/Screenshots/04-sysmon-event-id-3.png) | Sysmon network connection telemetry |
| [05-splunk-log-ingestion.png](Project-1-SOC-Monitoring/Screenshots/05-splunk-log-ingestion.png) | `index=main` returning Windows events |
| [06-splunk-sourcetypes.png](Project-1-SOC-Monitoring/Screenshots/06-splunk-sourcetypes.png) | SPL statistics by sourcetype |

An optional supporting packet capture is `nmap_scan_detection.pcapng` if retained and reviewed for sensitive content.

## Findings and lessons

- A Windows host can be reachable at the network layer while TCP ports appear **filtered** because probes receive no response; that does not prove every port is closed.
- Wireshark captures packets on the network, whereas Sysmon records configured endpoint activities and attributes events to processes.
- A Sysmon Event ID 3 is **not necessarily an Nmap detection**. The captured `mmc.exe` event demonstrates endpoint network telemetry, not proof of a scan alert.
- Splunk's `main` index successfully contained Windows Application, Security, and System logs. A later search showed more than 32,000 events; counts are time-dependent.
- Troubleshooting involved firewall behavior, Nmap DNS resolution, search time ranges, and VM resource constraints.

## Scope and limitations

- **Verified:** Nmap scan, Wireshark SYN capture, Sysmon Event IDs 1 and 3, and Windows Event Log ingestion into Splunk.
- **Not yet verified:** Sysmon events ingested into Splunk, automated scan-detection alerts, or a complete end-to-end SIEM detection rule. These are future extensions, not completed outcomes.
- All scanning was conducted against lab systems under my control.

## Next improvements

- Configure and verify ingestion of `Microsoft-Windows-Sysmon/Operational` into Splunk.
- Create a documented SPL search for suspicious process creation or network behavior and test it with known benign lab activity.
- Correlate packet timestamps, Sysmon process events, and Windows Security events in a short incident report.

## Skills demonstrated

VirtualBox networking · TCP/IP · Nmap · Wireshark · Sysmon · Windows Event Logs · Splunk SPL · Troubleshooting · Evidence documentation
