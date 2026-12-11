# Unified Kill Chain

- **Section:** 4. Cyber Defence Frameworks
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/unifiedkillchain?pathCode=soclevel1)
- **Category:** Threat Intelligence
- **Status:** Notes added
- **Date completed:** 11 December 2026

## What I Learned

### 1. Introduction to Threat Modelling

- Threat modelling helps identify possible threats and weaknesses in a system.
- It helps us understand how attackers may exploit vulnerabilities and how to protect systems.
- The basic steps are:
  1. Identify systems, applications, their importance and sensitive data.
  2. Identify vulnerabilities and understand how they could be exploited.
  3. Create an action plan to secure the systems.
  4. Apply preventive measures such as secure SDLC practices and phishing awareness training.
- Common threat modelling frameworks include **STRIDE, DREAD and CVSS**.

### 2. Unified Kill Chain Overview

- The Unified Kill Chain was developed by **Paul Pols** and published in 2017.
- It complements the Lockheed Martin Cyber Kill Chain and MITRE ATT&CK framework.
- It contains **18 attack phases** and was updated in 2022, according to the room.
- It provides a more detailed view of an attack, including attacker motivation and repeated movement between attack stages.

### 3. The 18 Phases of the Unified Kill Chain

| No. | Phase | What I learned |
|---|---|---|
| 1 | Reconnaissance | Collecting information about the target, its systems, employees and network. |
| 2 | Weaponization | Preparing attack infrastructure, payloads or Command and Control (C2) servers. |
| 3 | Delivery | Delivering the attack to the target. |
| 4 | Social Engineering | Manipulating people through methods such as phishing or fake login pages. |
| 5 | Exploitation | Exploiting vulnerabilities to execute malicious code. |
| 6 | Persistence | Maintaining access to a compromised system, for example through a backdoor. |
| 7 | Defense Evasion | Avoiding security controls such as firewalls, antivirus and IDS. |
| 8 | Command and Control | Establishing communication between the attacker and compromised system. |
| 9 | Pivoting | Using a compromised system to reach other systems in the network. |
| 10 | Discovery | Identifying users, permissions, applications, files and network information. |
| 11 | Privilege Escalation | Gaining higher permissions, such as administrator or root access. |
| 12 | Execution | Running malicious code or commands on a compromised system. |
| 13 | Credential Access | Stealing credentials using methods such as keylogging or credential dumping. |
| 14 | Lateral Movement | Moving from one compromised system to another within the network. |
| 15 | Collection | Gathering valuable information from systems, browsers, emails and files. |
| 16 | Exfiltration | Transferring stolen information outside the target environment. |
| 17 | Impact | Affecting the confidentiality, integrity or availability of systems and data. |
| 18 | Objectives | Achieving the attacker's final goal, such as financial gain or reputational damage. |

### 4. Important Concepts

- **Persistence:** Helps an attacker maintain access even after the initial compromise.
- **Defense Evasion:** Techniques used to avoid being detected by security tools.
- **Command and Control (C2):** Communication channel used to control compromised systems.
- **Pivoting:** Using one compromised machine as a route to access other systems.
- **Discovery:** Gathering information about the compromised environment.
- **Privilege Escalation:** Obtaining higher-level permissions.
- **Lateral Movement:** Moving between systems in the same network.
- **Collection vs Exfiltration:** Collection means gathering data; exfiltration means transferring that data out.

## Key Concepts

- Threat modelling identifies threats and weaknesses and plans how to secure systems. STRIDE, DREAD and CVSS are frameworks named in the room.
- The Unified Kill Chain (Paul Pols, 2017) has 18 phases and complements the Lockheed Martin Cyber Kill Chain and MITRE ATT&CK.
- It shows more detail than the traditional kill chain, including attacker motivation and repeated movement between phases.
- An attack is not always a simple one-way sequence, and attackers may move between phases or repeat activities.

**Key takeaway (from my notes):** The Unified Kill Chain provides a detailed understanding of how cyberattacks happen, from reconnaissance to the attacker's final objectives. It helps security analysts understand attacker behaviour, identify possible attack stages and strengthen defensive security controls.

## Practical Work

- Studied the Unified Kill Chain and its 18 phases.
- Explored how attackers move from initial reconnaissance to achieving their objectives.
- Practised identifying attack activities and matching them to the relevant phases.
- Reviewed how threat modelling helps defenders understand and prevent attacks.

## Commands and Tools

- No specific command-line tools or commands were covered in my room notes.
- Frameworks studied: Unified Kill Chain, STRIDE, DREAD, CVSS and MITRE ATT&CK.

## Observations

- An attack does not always follow a simple, one-way sequence.
- Attackers may move between phases or repeat certain activities.
- Compromising one system can help an attacker access other internal systems.
- Understanding each phase helps security teams identify attack behaviour and improve defenses.

### What confused me

- **Persistence vs C2:** Persistence maintains access, while C2 provides communication with the compromised system.
- **Pivoting vs Lateral Movement:** Pivoting uses a compromised system as a route; lateral movement involves moving between systems.
- **Collection vs Exfiltration:** Collection gathers information, while exfiltration transfers it outside the environment.
- **Impact vs Objectives:** Impact describes the effect on systems or data, while objectives represent the attacker's final goal.

## Additional Background (added, not from my room notes)

**Three groups of phases.** The Unified Kill Chain is often explained by grouping its 18 phases into three stages of an attack:

| Group | Phases from my table | Main question |
|---|---|---|
| Initial foothold | 1 to 8 (Reconnaissance to Command and Control) | How does the attacker get in and stay in? |
| Network propagation | 9 to 14 (Pivoting to Lateral Movement) | How does the attacker spread to other systems? |
| Actions on objectives | 15 to 18 (Collection to Objectives) | What does the attacker do to reach the goal? |

- **Compared with the Cyber Kill Chain:** The Cyber Kill Chain has seven phases and ends at the objectives, with little detail on what happens inside the network. The Unified Kill Chain adds phases such as Pivoting, Discovery, Credential Access and Lateral Movement, which cover that internal movement.
- **Compared with MITRE ATT&CK:** ATT&CK is a large catalogue of tactics and techniques. The Unified Kill Chain is an ordered model of an attack, so the two work well together: the model shows the story, and ATT&CK supplies the detailed techniques.
- **A quick way to separate similar phases:**
  - Persistence is about staying. C2 is about talking.
  - Pivoting is about using a system as a route. Lateral movement is about moving on to another system.
  - Collection is about gathering. Exfiltration is about sending out.
  - Impact is the damage. Objectives are the goal.
- **Example (my own, simplified):** A phishing email (Delivery, Social Engineering) leads to a macro running (Exploitation, Execution). The attacker adds a startup entry (Persistence), connects to their server (C2), steals passwords (Credential Access), logs in to a file server (Lateral Movement), then copies and sends out files (Collection, Exfiltration).

## Relevance to SOC Work

An L1 analyst can use the phases to place an alert in context. If an alert shows credential theft or lateral movement, the attacker is already inside the network, so the incident is more serious than a blocked phishing email. The model also helps in writing reports and deciding what to check next, using the Five Ws from the reporting room. It builds on the Cyber Kill Chain and the Pyramid of Pain, and leads into the MITRE ATT&CK room.

## Points to Verify

- [ ] **Paul Pols, 2017, and the 2022 update:** Check the original publication and what changed in the update.
- [ ] **18 phases and their order:** Check the table against the official Unified Kill Chain material, since my notes follow the room.
- [ ] **STRIDE, DREAD and CVSS:** Check what each one does. STRIDE classifies threat types, DREAD rates risk, and CVSS scores the severity of vulnerabilities, so CVSS may not be a threat modelling framework in the strict sense.
- [ ] **Pivoting vs Lateral Movement:** Check how different sources define them, since the terms overlap.
- [ ] **Initial foothold, network propagation and actions on objectives:** My grouping is from general knowledge, so check it against the official source.
- [ ] **Defense Evasion:** Check how it is mapped in MITRE ATT&CK, where it is a tactic that can occur at several stages.

## Interview Questions

1. What is the Unified Kill Chain, and how does it differ from the Lockheed Martin Cyber Kill Chain?
2. What is the difference between pivoting and lateral movement?
3. What is the difference between persistence and command and control?
4. What is the difference between collection and exfiltration?
5. If you saw an alert for credential dumping, which phases might come before and after it?
