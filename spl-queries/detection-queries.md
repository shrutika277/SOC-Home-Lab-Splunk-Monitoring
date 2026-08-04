# Splunk Detection Queries

This document contains the SPL queries used in the SOC home lab to monitor endpoint telemetry, Metasploit payload activity, and post-exploitation discovery activity.

## 1. Total Sysmon Events

```spl
index=endpoint
| stats count AS "Total Sysmon Events"
```

## 2. Metasploit Payload Activity

```spl
index=endpoint "resume1.pdf.exe" "192.168.20.11"
| table _time host source sourcetype EventCode
```

## 3. Metasploit Activity Over Time

```spl
index=endpoint "resume1.pdf.exe" "192.168.20.11"
| timechart span=10s count AS "Metasploit Activity"
```

## 4. Endpoint Activity During the Metasploit Exercise

```spl
index=endpoint
| timechart span=1m count AS "Endpoint Events"
```

## 5. Post-Exploitation Discovery Events

```spl
index=endpoint source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" ("whoami" OR "hostname" OR "systeminfo" OR "ipconfig" OR "tasklist")
| stats count AS "Post-Exploitation Discovery Events"
```

## 6. Post-Exploitation Discovery Activity

```spl
index=endpoint source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" ("whoami" OR "hostname" OR "systeminfo" OR "ipconfig" OR "tasklist")
| eval Activity=case(
    match(_raw,"(?i)whoami"),"User Discovery - whoami",
    match(_raw,"(?i)hostname"),"System Name Discovery - hostname",
    match(_raw,"(?i)systeminfo"),"System Information Discovery - systeminfo",
    match(_raw,"(?i)ipconfig"),"Network Configuration Discovery - ipconfig",
    match(_raw,"(?i)tasklist"),"Process Discovery - tasklist",
    true(),"Other Discovery Activity"
)
| table _time host Activity
```

## 7. Post-Exploitation Discovery Activity Over Time

```spl
index=endpoint source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" ("whoami" OR "hostname" OR "systeminfo" OR "ipconfig" OR "tasklist")
| timechart span=1m count AS "Discovery Activity"
```

