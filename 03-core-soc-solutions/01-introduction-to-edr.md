# Introduction to EDR

- **Section:** 3. Core SOC Solutions
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/introductiontoedrs?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 5 December 2026

## What I Learned

### 1. What is EDR?

EDR stands for **Endpoint Detection and Response**.

It is a security solution designed to monitor endpoint devices, detect advanced threats and respond to suspicious activities.

Endpoints include devices such as:

- Windows computers.
- Linux systems.
- Mac devices.
- Servers.

EDR continuously monitors endpoints, even when they are outside the organisation's network.

This is especially important because remote workers may access company resources from outside the protection of the corporate network.

### 2. Examples of EDR Solutions

Some commonly used EDR solutions introduced in the room are:

- CrowdStrike Falcon.
- Symantec EDR.
- SentinelOne EDR.
- Microsoft Defender for Endpoint.

Different EDR solutions have similar basic architectures, but their features may vary.

### 3. Three Main Features of EDR

EDR has three main features, also called the three pillars of EDR.

#### A. Visibility

Visibility means collecting detailed information about activities happening on endpoint devices.

EDR collects:

- Process modifications.
- Registry modifications.
- File and folder modifications.
- User actions.
- Network connections.

It also provides process trees showing how processes are started and their relationships.

Clicking a process can display additional information such as network connections, registry changes and file modifications.

EDR also provides historical endpoint activity for threat hunting and investigation.

#### B. Detection

Detection means identifying suspicious or malicious activities on endpoints.

EDR uses:

- Signature-based detection.
- Behaviour-based detection.
- Machine Learning.

It can also identify fileless malware that operates in memory and allows analysts to use custom IOCs for threat detection.

The detection dashboard displays information such as severity, time, triggering file, hostname, username and MITRE ATT&CK mapping.

#### C. Response

Response means taking action against detected threats.

EDR allows analysts to:

- Isolate endpoints.
- Terminate suspicious processes.
- Quarantine malicious files.
- Remotely access endpoints.
- Perform actions through the EDR console.

### 4. Difference Between Antivirus (AV) and EDR

Both Antivirus and EDR protect endpoint devices, but they provide different levels of protection.

**Antivirus (AV):**

- Mainly uses signature-based detection.
- Identifies known malicious files.
- Compares files against known threat signatures.
- May miss advanced threats that do not match known signatures.

**Endpoint Detection and Response (EDR):**

- Monitors endpoint activities continuously.
- Records process and system behaviour.
- Detects suspicious parent-child process relationships.
- Identifies unusual commands and process execution.
- Provides detailed information about the complete attack chain.
- Allows analysts to investigate and respond to threats.

#### Airport Analogy

The room compares Antivirus and EDR to airport security.

- **Antivirus:** Like an immigration officer checking passports against a database of known criminals.
- **EDR:** Like security officers inside the airport monitoring activities using CCTV and sensors.

Even if someone passes the immigration check, security officers can still identify suspicious behaviour inside the airport.

#### Attack Scenario: Malicious Office Document

The room explains an attack involving a malicious Word document.

**Attack steps:**

1. A user receives a phishing email containing a Word document with a malicious VBA macro.
2. The user downloads and opens the document.
3. The macro executes and launches PowerShell.
4. An obfuscated PowerShell command downloads a second-stage payload.
5. The payload is injected into a legitimate `svchost.exe` process.
6. The attacker gains remote access to the system.

**Antivirus vs EDR response:**

| Attack Step | Antivirus Response | EDR Response |
|---|---|---|
| File Download | May not detect an unknown signature | Records file download activity |
| Document Opening | May not detect the legitimate Word application | Records Word process execution |
| Macro Execution | May miss an unknown macro | Detects unusual Word-to-PowerShell execution |
| Obfuscated PowerShell | May not detect the script | Flags suspicious script execution |
| Process Injection | May miss memory injection | Detects process injection |
| Remote Access | Has limited visibility in this scenario | Detects unexpected outbound connections |

The final outcome is that Antivirus may mark the activity as clean, while EDR generates an alert containing the attack chain and investigation details.

Some modern Antivirus solutions also have enhanced detection capabilities, but EDR provides additional visibility and response features.

### 5. EDR Architecture

EDR architecture mainly consists of two important components.

#### A. EDR Agents

EDR Agents are also called **Sensors**.

They are installed on endpoint devices and act as the eyes and ears of the EDR solution.

Their responsibilities include:

- Monitoring endpoint activities.
- Collecting detailed endpoint information.
- Sending telemetry to the central EDR console in real time.
- Performing basic signature-based and behaviour-based detection.
- Sending detected suspicious activities to the EDR console.

#### B. EDR Console

The EDR Console is the central platform that receives and analyses information collected by endpoint agents.

Its responsibilities include:

- Collecting telemetry from different endpoints.
- Correlating and analysing the collected data.
- Using complex logic and Machine Learning algorithms.
- Matching activities against threat intelligence information.
- Generating alerts based on detected threats.

The EDR console provides a central view of detections across all connected endpoints.

### 6. What Happens After EDR Detection?

After EDR generates an alert:

1. The SOC analyst acknowledges the alert.
2. The analyst prioritises it based on severity.
3. The analyst opens the alert and reviews its details.
4. The analyst examines files, processes, network connections and registry modifications.
5. The analyst decides whether the alert is a True Positive or False Positive.
6. If malicious, the analyst takes appropriate response actions through EDR.

#### Alert Severity Levels

- Critical.
- High.
- Medium.
- Low.
- Informational.

### 7. EDR Integration with Other Security Tools

EDR works alongside other security solutions to protect different parts of an organisation.

The room mentions:

- **Firewall:** Protects network traffic.
- **DLP:** Data Loss Prevention.
- **Email Security Gateway:** Protects email communications.
- **IAM:** Identity and Access Management.
- **EDR:** Protects endpoint devices.

These security solutions are integrated with SIEM.

**SIEM (Security Information and Event Management)** acts as a central point for SOC analysts to investigate information collected from different security solutions.

### 8. What is Telemetry?

Telemetry is the detailed data collected by EDR agents from endpoint devices and sent to the central EDR console.

It is described as the black box of an endpoint because it contains information useful for threat detection and investigation.

#### Types of Telemetry

**A. Process Executions and Terminations**

EDR monitors running and stopped processes.

It helps identify:

- Suspicious parent-child process relationships.
- Suspicious executables starting processes.
- Malware payload execution.

**B. Network Connections**

EDR monitors connections made by endpoint devices.

It helps identify:

- Connections to C2 servers.
- Unusual port usage.
- Data exfiltration.
- Lateral movement.

**C. Command Line Activity**

EDR records commands executed through CMD, PowerShell and other command-line tools.

It helps identify:

- Malicious command execution.
- Obfuscated PowerShell scripts.

**D. File and Folder Modifications**

EDR monitors changes made to files and folders.

This helps identify:

- Data staging.
- Ransomware execution.
- Malicious file dropping.

**E. Registry Modifications**

The Windows Registry stores configuration settings of a Windows system.

EDR monitors registry modifications because malicious activities may change registry settings.

### 9. Advanced EDR Detection Techniques

EDR uses several advanced detection techniques to identify malicious activities.

**A. Behavioural Detection**

Identifies suspicious activities by examining the behaviour of files and processes instead of only checking known signatures.

Example: `winword.exe` spawning `PowerShell.exe` is an unusual parent-child process relationship.

**B. Anomaly Detection**

Identifies activities that differ from the normal behaviour (baseline) of an endpoint.

Example: A process modifies an auto-start Registry key when such activity is unusual on that endpoint.

It can sometimes generate False Positives.

**C. IOC Matching**

IOC stands for Indicator of Compromise.

EDR compares endpoint activities against known malicious indicators available in threat intelligence feeds.

Example: A downloaded executable's hash matches a known malicious hash, so EDR flags it.

**D. MITRE ATT&CK Mapping**

EDR maps detected malicious activities to MITRE ATT&CK tactics and techniques.

Example:

- Tactic: Persistence.
- Technique: Scheduled Task/Job.

This helps analysts understand the attack stage represented by the activity.

**E. Machine Learning Algorithms**

Modern EDR solutions use Machine Learning models trained on large datasets of normal and malicious activities.

They identify complex malicious patterns by analysing multiple activities together.

They can help detect:

- Fileless attacks.
- Multi-stage intrusions.

### 10. EDR Response Capabilities

EDR provides automated and manual response capabilities.

**A. Isolate Host**

Disconnects an affected endpoint from the network to prevent malicious activity from spreading to other systems.

**B. Terminate Process**

Stops a suspicious or malicious running process.

Analysts must be careful because terminating legitimate processes can interrupt business operations.

**C. Quarantine**

Moves a suspicious file into an isolated location where it cannot be executed.

Analysts can review the file and restore or permanently remove it.

**D. Remote Access**

Allows analysts to access an endpoint's shell remotely.

It can be used to:

- Gain deeper visibility into the system.
- Run commands and scripts.
- Perform custom actions.
- Collect required information.

The room introduces CrowdStrike Falcon's **RTR (Real Time Response)** console as an example.

**E. Artefacts Collection**

Allows analysts to collect digital evidence from endpoints without physically accessing the device.

Common artefacts include:

- Memory Dump.
- Event Logs.
- Specific Folder Contents.
- Registry Hives.

These artefacts are useful for forensic investigations and legal reporting.

## Key Concepts

- EDR stands for Endpoint Detection and Response.
- EDR has three main pillars: Visibility, Detection and Response.
- EDR agents collect endpoint telemetry.
- The EDR console analyses telemetry and generates alerts.
- Telemetry includes process activity, network connections, command-line activity, file modifications and Registry modifications.
- Advanced detection includes behavioural detection, anomaly detection, IOC matching, MITRE ATT&CK mapping and Machine Learning.
- EDR response includes host isolation, process termination, quarantine, remote access and artefact collection.
- EDR works alongside other security solutions and can integrate with SIEM.
- EDR provides host-level visibility and does not independently detect network-level threats.

**Final learning:** This room helped me understand how EDR protects endpoint devices, how it collects telemetry, how it identifies advanced threats and how SOC analysts use its detection and response capabilities to investigate and handle security incidents.

## Practical Work

### Practical Activity: EDR Web Application Investigation

Explored the TryHackMe EDR web application and examined an alert titled:

**Initial Access via Malicious Office Document**

Reviewed the Summary and Process Info sections.

#### Alert Summary

Identified the following details:

- User: `alice.thomas`
- Host: `DESKTOP-HR01`
- Document: `invoice.docm`
- Detection severity: High
- Detection status: Not Acknowledged
- Timestamp: December 5, 2026, at 12:15
- MITRE ATT&CK Tactic: Initial Access
- Technique: T1566.001 – Spearphishing Attachment
- Confidence Score: 95

#### Observed Behaviour

- A macro-enabled Word document was opened.
- `WINWORD.EXE` launched `CMD.EXE`.
- CMD triggered `cURL.EXE` to download a payload.
- The downloaded file was saved in the Public folder.
- The payload was not executed according to the alert summary.

#### Process Chain Investigation

Examined the process chain:

`WINWORD.EXE → CMD.EXE → cURL.EXE → INSTALL.EXE`

Reviewed the WINWORD.EXE process information:

| Field | Observed Value |
|---|---|
| Process | WINWORD.EXE |
| Path | C:\Program Files\Microsoft Office\root\Office16\WINWORD.EXE |
| Command Line | WINWORD.EXE /n "invoice.docm" |
| PID | 3124 |
| Parent Process | explorer.exe |
| Digital Signature | Microsoft |
| User | alice.thomas |
| Registry Activity | None |
| Network Activity | None for the selected WINWORD.EXE process |
| Start Time | 11:12:47 |
| End Time | 11:13:12 |

Also reviewed the displayed SHA256 hash and threat intelligence information.

The Microsoft Office executable was identified as clean, but its behaviour was suspicious because it launched CMD after opening a macro-enabled document.

## Commands and Tools

| Tool / Technology | Purpose |
|---|---|
| TryHackMe EDR Web Application | Practised investigating an EDR alert |
| CrowdStrike Falcon | Studied EDR features and architecture |
| EDR Agents | Learned how endpoint telemetry is collected |
| EDR Console | Learned how endpoint detections are analysed |
| RTR | Studied remote endpoint response capabilities |
| MITRE ATT&CK | Studied mapping of detected activities to attack tactics and techniques |
| Threat Intelligence | Studied matching suspicious files and activities against known IOCs |

No terminal commands or scripting were required for the practical investigation.

## Observations

- EDR provides continuous visibility into endpoint activities.
- EDR agents are also called sensors.
- EDR agents collect telemetry and send it to a central console.
- The EDR console analyses collected telemetry and generates detections.
- EDR monitors processes, network connections, command-line activities, files and Registry modifications.
- Antivirus may miss advanced threats when their signatures are unknown.
- Behavioural detection can identify suspicious process relationships.
- Anomaly detection identifies activities that differ from normal endpoint behaviour.
- IOC matching uses threat intelligence information.
- MITRE ATT&CK mapping helps understand the purpose of suspicious activities.
- Machine Learning can identify complex attack patterns.
- EDR allows analysts to isolate hosts, terminate processes and quarantine files.
- Remote Response and artefact collection help analysts perform deeper investigations.
- EDR works with other security solutions through SIEM.
- A legitimate executable can still be involved in suspicious activity.

### What confused me

Initially, I was confused about the difference between traditional Antivirus and EDR.

After studying the examples, I understood that Antivirus mainly uses known signatures to identify threats, whereas EDR provides deeper endpoint visibility and behavioural detection.

I also needed to understand how EDR agents communicate with the central EDR console.

I understood that agents are installed on endpoints to collect telemetry, while the central console analyses the collected information and generates detections.

Another important learning point was understanding the process chain during the malicious Office document investigation. I learned how Word launched CMD, which started cURL to download a payload.

I also learned the difference between host isolation, process termination and file quarantine.

## Additional Background (added, not from my room notes)

- **EDR, XDR and NDR:** EDR watches endpoints. NDR watches network traffic. XDR combines several data sources, such as endpoint, network, email and cloud. This fits my note that EDR provides host-level visibility rather than network-level detection.
- **Why Word launching CMD or PowerShell is suspicious:** Office applications normally open and edit documents. Launching a command shell is unusual, so it is a common detection for macro-based attacks.
- **Why a signed, clean file can still matter:** An attacker may abuse a legitimate, signed program (the "living off the land" idea), so analysts judge what the process did, not only what it is.
- **Containment before deeper analysis:** Isolating a host quickly limits spread. It also cuts the endpoint's connection to the network, so analysts should consider business impact and follow their workbook first.
- **After EDR response:** Analysts usually document the findings and decide whether to escalate, as covered in the alert triage and reporting rooms.

## Relevance to SOC Work

EDR alerts are one of the most common alert sources for an L1 analyst. Reading a process tree, understanding telemetry and knowing which response action fits each situation are daily skills. This room links to the earlier ones on alert triage, workbooks and the mitigation and detection split, since EDR is both a detection tool and a way to respond.

## Points to Verify

- [ ] **Timestamps in the practical:** The alert time (12:15) and the WINWORD.EXE start and end times (11:12:47 to 11:13:12) do not obviously match. Check whether this is a time zone difference or a different log source.
- [ ] **Payload execution:** The alert summary says the payload was not executed, but the process chain ends with `INSTALL.EXE`. Check what the chain means, and whether `INSTALL.EXE` was only downloaded.
- [ ] **Antivirus vs EDR:** The comparison is simplified. Many modern antivirus products include behavioural detection. Check how products differ.
- [ ] **"EDR does not independently detect network-level threats":** Check how this applies to products with network telemetry or XDR features.
- [ ] **Product names:** Check current names and owners for Symantec EDR and other products.
- [ ] **MITRE ATT&CK:** Check T1566.001 on the MITRE site. Also check the Persistence and Scheduled Task/Job example.
- [ ] **Fileless malware and process injection:** Check how they work and how EDR detects them.
- [ ] **Response actions:** Check when host isolation, process termination and quarantine are appropriate, and their business impact.

## Interview Questions

1. What are the three pillars of EDR?
2. How does EDR differ from traditional antivirus?
3. What are EDR agents and the EDR console, and how do they work together?
4. What types of telemetry does an EDR collect, and why do they matter?
5. A Word document launches `CMD.EXE`. Why is that suspicious, and what would you check next?
