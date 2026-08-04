# SOC Home Lab – Splunk Security Monitoring

## Project Overview

This project demonstrates a SOC home lab built to simulate and monitor controlled endpoint activity in an isolated virtual environment.

The lab uses **Kali Linux** as the attack machine and **Windows** as the monitored endpoint. Sysmon generates detailed endpoint telemetry, while Splunk is used to collect, search, analyze, and visualize security events through a custom SOC monitoring dashboard.

The project includes controlled Metasploit payload activity and post-exploitation discovery commands to demonstrate how endpoint behavior can be investigated using SPL queries and security dashboards.

> **Disclaimer:** All activities were performed in an isolated home-lab environment using virtual machines owned and controlled by the project author. No unauthorized systems were targeted.

---

## Lab Architecture

```text
┌──────────────────────┐
│      Kali Linux      │
│   Attack Machine     │
│                      │
│ Metasploit Framework │
└──────────┬───────────┘
           │
           │ Controlled lab traffic
           │
┌──────────▼───────────┐
│    Windows Endpoint  │
│                      │
│ Sysmon Event Logging │
└──────────┬───────────┘
           │
           │ Endpoint telemetry
           │
┌──────────▼───────────┐
│        Splunk        │
│                      │
│ SPL Detection Queries│
│ SOC Monitoring       │
│ Dashboard            │
└──────────────────────┘
```

---

## Tools and Technologies

- **Kali Linux** — Attack simulation
- **Metasploit Framework** — Controlled payload activity
- **Windows** — Monitored endpoint
- **Sysmon** — Endpoint telemetry and process monitoring
- **Splunk Enterprise** — Log analysis, SPL searches, and dashboard visualization
- **VirtualBox / VMware** — Virtualized lab environment

---

## Dashboard Features

The custom Splunk dashboard contains the following security monitoring panels:

1. **Total Sysmon Events**  
   Displays the total volume of Sysmon telemetry collected from the Windows endpoint.

2. **Metasploit Payload Activity**  
   Displays events associated with the controlled payload activity.

3. **Metasploit Activity Over Time**  
   Visualizes payload-related events over the duration of the exercise.

4. **Endpoint Activity During the Metasploit Exercise**  
   Displays broader endpoint event activity during the controlled exercise.

5. **Post-Exploitation Discovery Events**  
   Displays the total number of detected discovery-related events.

6. **Post-Exploitation Discovery Activity**  
   Displays endpoint discovery commands and their associated activity.

---

## Post-Exploitation Discovery Activities

The following controlled discovery commands were executed on the Windows endpoint:

| Command | Security Context |
|---|---|
| `whoami` | User and account discovery |
| `hostname` | System name discovery |
| `systeminfo` | System information discovery |
| `ipconfig` | Network configuration discovery |
| `tasklist` | Process discovery |

These activities generated endpoint telemetry that was analyzed using Splunk.

---

## Detection and Analysis

Splunk SPL queries were used to:

- Count total Sysmon events
- Identify payload-related endpoint activity
- Visualize Metasploit-related activity over time
- Monitor endpoint event volume
- Detect post-exploitation discovery behavior
- Categorize discovery commands into meaningful activities

The complete SPL queries are available in:

[`spl-queries/detection-queries.md`](spl-queries/detection-queries.md)

---

## Dashboard Screenshots

### SOC Dashboard Overview

![SOC Dashboard Overview](dashboard-overview.png)

### Metasploit Activity

![Metasploit Activity](metasploit-activity.png)

### Post-Exploitation Discovery

![Post-Exploitation Discovery](post-exploitation-discovery.png)

---

## Key Findings

- Sysmon successfully generated endpoint telemetry during the controlled security exercise.
- Splunk collected and indexed the endpoint events for investigation.
- Payload-related activity was identified using indicators associated with the lab exercise.
- Post-exploitation discovery commands generated observable endpoint events.
- SPL queries were used to transform raw telemetry into security-focused findings.
- The dashboard provided a centralized view of endpoint activity, payload-related events, and discovery behavior.

---

## Skills Demonstrated

- SOC monitoring
- Security event analysis
- Endpoint telemetry analysis
- Sysmon log investigation
- Splunk SPL
- Security dashboard development
- Detection engineering fundamentals
- Attack simulation in an isolated lab
- Post-exploitation activity analysis
- Security documentation

---

## Repository Structure

```text
SOC-Home-Lab-Splunk-Monitoring/
│
├── README.md
├── LICENSE
├── dashboard-overview.png
├── metasploit-activity.png
├── post-exploitation-discovery.png
│
└── spl-queries/
    └── detection-queries.md
```

---

## Future Improvements

- Add MITRE ATT&CK technique mapping
- Create detection rules for additional endpoint behaviors
- Add alert thresholds and severity classifications
- Integrate additional Windows security event logs
- Expand the lab with multiple monitored endpoints
- Add incident-response playbooks for detected activity

---

## Author

**Shrutika Satav**

Aspiring SOC Analyst | Log Analysis | Incident Response | Blue Team
