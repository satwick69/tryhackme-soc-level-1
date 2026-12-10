# Cyber Kill Chain

- **Section:** 4. Cyber Defence Frameworks
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/cyberkillchainzmt?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 10 December 2026

## What I Learned

### 1. Introduction to Cyber Kill Chain

- Learned that the Cyber Kill Chain framework was developed by Lockheed Martin in 2011.
- Understood how it describes the different stages followed by adversaries during a cyberattack.
- Learned how SOC analysts can use the framework to identify intrusion attempts and understand attacker objectives.
- Understood its importance in defending against ransomware, security breaches, and Advanced Persistent Threats (APTs).

### 2. Reconnaissance

- The first phase, where attackers collect information about their targets.
- Learned about OSINT (Open-Source Intelligence), which involves gathering publicly available information.
- Explored sources such as search engines, social media, forums, public records, and WHOIS information.
- Understood the two types:
  - **Passive Reconnaissance:** Gathering information without directly interacting with the target.
  - **Active Reconnaissance:** Directly interacting with the target through activities such as port scanning and banner grabbing.
- Learned about email harvesting and tools such as theHarvester, Hunter.io, and OSINT Framework.

### 3. Weaponization

- The phase where attackers prepare malicious tools and payloads.
- Learned the differences between:
  - **Malware:** Software designed to damage, disrupt, or gain unauthorised access.
  - **Exploit:** Code that takes advantage of a vulnerability.
  - **Payload:** Malicious code executed on the target system.
- Studied malicious Office documents, macros, VBA scripts, backdoors, C2 infrastructure, and phishing templates.

### 4. Delivery

Learned about the methods attackers use to deliver malicious payloads:

- **Phishing Emails:** Sending malicious links or attachments to targeted users.
- **USB Drop Attacks:** Distributing infected USB drives to victims.
- **Watering Hole Attacks:** Compromising websites frequently visited by a specific group to infect visitors.

Also understood drive-by downloads, where malware is downloaded unintentionally through malicious web activity.

### 5. Exploitation

- The phase where attackers execute malicious code by exploiting vulnerabilities.
- Learned about malicious macro execution, zero-day exploits, and known CVEs.
- Understood:
  - **Privilege Escalation:** Obtaining higher-level permissions.
  - **Lateral Movement:** Moving between systems within a network.
- Learned signs of exploitation, including unexpected process creation, Registry changes, new services, and suspicious command-line arguments.

### 6. Installation

- Learned how attackers establish persistence on compromised systems.
- Understood persistent backdoors, which allow attackers to regain access to previously compromised systems.
- Studied persistence methods:
  - Web shells.
  - Meterpreter backdoors.
  - Creating or modifying Windows services.
  - Registry Run Keys and Startup Folders.
- Learned about masquerading and Timestomping (modifying file timestamps to hide malicious activity).

### 7. Command and Control (C2)

- Learned how attackers communicate with and remotely control compromised systems.
- Understood C2 Beaconing, which involves repeated communication between malware and an attacker's C2 server.
- Studied common C2 communication channels:
  - IRC (Internet Relay Chat).
  - HTTP (Port 80).
  - HTTPS (Port 443).
  - DNS and DNS Tunneling.

### 8. Actions on Objectives

Learned about the final phase, where attackers perform activities to achieve their objectives.

These include:

- Collecting user credentials.
- Performing privilege escalation.
- Conducting internal reconnaissance.
- Performing lateral movement.
- Collecting and exfiltrating sensitive data.
- Deleting backups and Shadow Copies.
- Overwriting or corrupting data.

Also learned that Windows Shadow Copy is a Microsoft technology used to create backup copies or snapshots of files and volumes, even while they are in use.

### 9. Real-World Case Study – Target Data Breach (2013)

Studied the Target cyberattack scenario and applied the Cyber Kill Chain framework to classify attack activities into the relevant stages.

Completed the six-stage matching exercise using the following items:

| Cyber Kill Chain Stage | Associated activity |
|---|---|
| Weaponization | PowerShell |
| Delivery | Spearphishing Attachment |
| Exploitation | Exploit Public-Facing Application |
| Installation | Dynamic Linker Hijacking |
| Command & Control | Fallback Channels |
| Actions on Objectives | Data from Local System |

Reconnaissance was not included in this particular exercise.

### 10. Limitations of Traditional Cyber Kill Chain

Learned that the traditional Cyber Kill Chain has limitations:

- The framework was established in 2011 and has not kept pace with all modern attack techniques.
- It mainly focuses on network perimeter security and malware delivery.
- Attackers can modify indicators such as file hashes and IP addresses to evade detection.
- It does not adequately address insider threats.

Learned that MITRE ATT&CK and Unified Kill Chain can complement the traditional Cyber Kill Chain for a broader security approach.

## Key Concepts

- The Cyber Kill Chain has seven phases: Reconnaissance, Weaponization, Delivery, Exploitation, Installation, Command and Control, and Actions on Objectives.
- It describes the stages of an attack, so analysts can identify intrusion attempts and attacker objectives.
- Malware is software designed to cause harm, an exploit takes advantage of a vulnerability, and a payload is the malicious code executed on the target.
- Installation is about persistence (web shells, services, Run Keys, Startup Folders), and C2 beaconing is repeated contact between malware and the attacker's server.
- Breaking the chain at any stage can prevent or limit an attack.
- The framework has limitations, so MITRE ATT&CK and the Unified Kill Chain are useful alongside it.

**Key takeaway (from my notes):** The Cyber Kill Chain provides a structured way to understand how cyberattacks are carried out through seven phases.

Understanding these phases helps SOC analysts identify attacker behaviour, detect intrusions, investigate security incidents, and implement security controls to break the attack chain.

**Main learning:** Detecting and stopping an attack during its early stages can prevent adversaries from reaching their final objectives.

## Practical Work

- Studied the seven phases of the Cyber Kill Chain.
- Explored OSINT concepts and reconnaissance tools.
- Analysed different attack delivery methods.
- Studied exploitation indicators and persistence techniques.
- Explored C2 communication channels.
- Completed the real-world Target breach case study by mapping six attack-related activities to their corresponding Cyber Kill Chain stages.
- Identified Shadow Copy technology and its role in Windows.
- Completed the room's assessment questions.

## Commands and Tools

**Tools and resources explored:**

- theHarvester
- Hunter.io
- OSINT Framework
- Metasploit Meterpreter
- Windows Services (`sc.exe`)
- Windows Registry (`Reg`)
- MITRE ATT&CK
- Windows Event Logs

**Reference frameworks:**

- Lockheed Martin Cyber Kill Chain
- MITRE ATT&CK
- Unified Kill Chain

No command-line practical execution was required in the activities covered.

## Observations

- Cyberattacks follow different stages, beginning with reconnaissance and ending with the attacker's objectives.
- Understanding each stage helps SOC analysts identify suspicious activities earlier.
- Reconnaissance helps attackers collect information before preparing their attacks.
- Weaponization and Delivery focus on preparing and transmitting malicious payloads.
- Exploitation and Installation help attackers gain access and establish persistence.
- C2 allows attackers to communicate with compromised systems.
- Actions on Objectives involve achieving the attacker's final goals.
- Breaking the attack chain at any stage can prevent or limit the attack.
- The traditional Cyber Kill Chain has limitations, so additional frameworks such as MITRE ATT&CK and Unified Kill Chain are useful.

### What confused me

- Difference between Weaponization and Delivery.
- Difference between Exploitation and Installation.
- Understanding persistent backdoors and how attackers regain access.
- Difference between HTTP, HTTPS, IRC, and DNS-based C2 communication.
- Understanding how Timestomping hides forensic evidence.
- Mapping real-world attack activities to the correct Cyber Kill Chain stages.

## Additional Background (added, not from my room notes)

**The seven phases in order, with a one-line memory aid:**

| # | Phase | In one line |
|---|---|---|
| 1 | Reconnaissance | Research the target |
| 2 | Weaponization | Build or prepare the attack tool or payload |
| 3 | Delivery | Send it to the target |
| 4 | Exploitation | Run it by abusing a weakness or a user action |
| 5 | Installation | Stay on the system (persistence) |
| 6 | Command and Control | Remotely control the compromised system |
| 7 | Actions on Objectives | Achieve the goal, such as stealing or destroying data |

- **Weaponization vs Delivery:** Weaponization happens on the attacker's side (preparing a malicious document, for example). Delivery is the moment it is sent to the victim (for example, in a phishing email).
- **Exploitation vs Installation:** Exploitation is the first code execution on the target. Installation is what the attacker does afterwards to keep access if the system is restarted.
- **Why defenders like the kill chain:** If you stop an attack at an early stage, such as delivery, the later stages never happen. It also helps match each alert to a stage, which shows how far an attacker has got.
- **Why Shadow Copy deletion matters:** Deleting backups and shadow copies makes recovery harder. This is a common step before ransomware encrypts files, so it is a useful warning sign.
- **Timestomping in plain words:** If an attacker changes a malicious file's timestamps to look old, an analyst who sorts files by time may overlook it.

## Relevance to SOC Work

The kill chain gives SOC analysts a common way to describe an incident: which stage was observed, what probably came before it, and what could come next. That helps with prioritising alerts, writing clear reports and deciding which controls could have stopped the attack earlier. It follows on from the Pyramid of Pain, where defending against behaviour is more valuable than blocking single indicators, and leads into the Unified Kill Chain and MITRE rooms.

## Points to Verify

- [ ] **Lockheed Martin and 2011:** Check the original source and date of the Cyber Kill Chain.
- [ ] **Target breach mapping:** Check the match between each stage and its activity against the room and MITRE ATT&CK. In particular, check Dynamic Linker Hijacking, which is usually described for Linux and macOS, and whether the mapping fits the case.
- [ ] **Weaponization vs Delivery and Exploitation vs Installation:** Check these boundaries, since sources describe them slightly differently.
- [ ] **Timestomping:** Check how it is detected, for example by comparing file system metadata sources.
- [ ] **C2 channels:** Check how analysts spot beaconing and DNS tunneling in practice.
- [ ] **Shadow Copy:** Check how deletion of shadow copies appears in Windows logs and EDR alerts.
- [ ] **Limitations:** Check how the Unified Kill Chain and MITRE ATT&CK differ from the Cyber Kill Chain, and the criticisms of the model.

## Interview Questions

1. What are the seven phases of the Cyber Kill Chain?
2. What is the difference between Weaponization and Delivery?
3. What is C2 beaconing, and how might a SOC analyst notice it?
4. Why do attackers delete backups and shadow copies?
5. What are the limitations of the Cyber Kill Chain, and what can complement it?
