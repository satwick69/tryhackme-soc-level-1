# Introduction to SOAR

- **Section:** 3. Core SOC Solutions
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/soar?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 9 December 2026

## What I Learned

### 1. Introduction to SOAR

Learned about Security Orchestration, Automation, and Response (SOAR) and how it helps Security Operations Centers overcome challenges in their security operations.

Understood that SOC teams use several security solutions, including:

- SIEM (Security Information and Event Management)
- EDR (Endpoint Detection and Response)
- Firewalls
- Threat Intelligence Platforms
- IAM (Identity and Access Management)
- Ticketing Systems

These tools help SOC analysts monitor systems, detect threats, investigate incidents, and respond to security events.

However, traditional SOC teams face challenges such as:

- Alert fatigue.
- Manual processes.
- Too many disconnected security tools.
- Communication difficulties between teams.
- Shortage of skilled security professionals.

Learned that SOAR brings different security tools together through a unified interface and provides automation, orchestration, ticketing, and case management capabilities.

### 2. How Traditional SOCs Work

Learned that a Security Operations Center (SOC) is a centralized function responsible for monitoring and protecting an organisation's digital assets.

The main purpose of a SOC is to improve security incident handling through continuous monitoring and analysis.

Understood the three important requirements of a SOC:

- **People:** SOC analysts, incident responders, and other security professionals.
- **Processes:** Procedures followed for monitoring, investigating, and responding to incidents.
- **Technologies:** Security solutions such as SIEM, EDR, firewalls, and threat intelligence platforms.

**Four key capabilities of a SOC:**

**A. Monitoring and Detection**

- Continuously monitors network and system activities.
- Identifies and flags suspicious activities.
- Mainly uses SIEM to monitor and analyse security events.
- Example: Detecting numerous failed login attempts on a critical workstation or a login from an unknown location.

**B. Recovery and Remediation**

- Handles recovery and remediation activities when security incidents occur.
- SOC teams act as first responders when cyber threats are identified.
- Activities include isolating infected endpoints, removing malware, and stopping malicious processes.
- Uses security solutions such as EDR, firewalls, and IAM.
- Examples:
  - Isolating an infected endpoint through EDR.
  - Blocking a malicious IP on the firewall.
  - Disabling a compromised user through IAM.

**C. Threat Intelligence**

- Uses continuously updated threat intelligence feeds.
- Collects information about malicious IP addresses, file hashes, domains, and other indicators.
- Helps identify known malicious activities.
- Example: Blocking a malicious domain identified through threat intelligence feeds.

**D. Communication**

- Coordinates with IT teams and management.
- Communicates threats and ensures incidents are addressed.
- Example: Generating a ticket for the IT team to verify a recently deployed patch.

### 3. Challenges Faced by Traditional SOCs

Learned about four major challenges faced by traditional SOC teams.

**A. Alert Fatigue**

- Multiple security tools generate large numbers of alerts.
- Many alerts are false positives or do not contain sufficient information for investigation.
- Analysts become overwhelmed and may struggle to identify serious security incidents.

**B. Too Many Disconnected Tools**

- Security tools are often deployed independently without proper integration.
- Analysts need to navigate between different platforms to investigate incidents.
- For example, firewall logs and endpoint security logs may be handled separately.
- Managing multiple tools increases the complexity of security operations.

**C. Manual Processes**

- SOC investigation procedures may not be properly documented.
- Experienced analysts often depend on tribal knowledge.
- Tribal knowledge refers to practical experience and information held by experienced employees rather than formally documented procedures.
- This makes investigations slower and increases incident response time.

**D. Talent Shortage**

- SOC teams face difficulties recruiting enough skilled professionals.
- Increasingly sophisticated threats require more security expertise.
- Combined with alert overload, the shortage increases analyst workload.
- This results in less efficient work and extended incident response times.

### 4. What is SOAR?

SOAR stands for **Security Orchestration, Automation, and Response**.

Learned that SOAR unifies different security tools used within a SOC through a single interface.

Instead of switching between SIEM, EDR, firewalls, and other security platforms, analysts can coordinate these tools through SOAR.

SOAR also provides:

- **Ticketing:** Creating and tracking security-related tasks and incidents.
- **Case Management:** Documenting, organising, tracking, and resolving security incidents in a structured manner.

Learned the three core capabilities of SOAR.

**A. Orchestration**

- Connects and coordinates different security tools through a unified interface.
- Allows tools from different vendors to work together.
- Uses predefined workflows called Playbooks.
- Reduces the need for analysts to manually switch between multiple security platforms.

**B. Automation**

- Automatically executes predefined tasks and actions in a playbook.
- Reduces repetitive manual work.
- Helps SOC analysts handle a large number of alerts more efficiently.

**C. Response**

- Allows security response actions to be performed through connected security tools.
- Can automate response actions according to predefined workflows.
- Example: Blocking a suspicious IP through a firewall, disabling a user through IAM, and creating an incident ticket.

### 5. SOAR Playbooks

Learned that a SOAR Playbook is a predefined workflow containing steps that tell SOAR what actions to take when handling a particular security alert.

SOC analysts create playbooks for general categories of recurring alerts.

Understood that playbooks can contain conditional steps.

For example, in a VPN brute-force investigation:

1. Receive an alert from SIEM.
2. Query SIEM to check whether the user normally uses the source IP.
3. Check the IP reputation using Threat Intelligence platforms.
4. Query SIEM for successful login attempts.
5. Escalate to containment actions if required.

Learned that playbooks are dynamic, meaning the next action depends on the result of the previous step.

For example:

- If the IP is normally used by the user and failed attempts are minimal, the playbook may stop early.
- If the IP is suspicious and successful logins are found, the workflow may proceed towards escalation and containment.

### 6. Automation of a VPN Brute-Force Investigation

Understood how the same VPN brute-force playbook can execute its steps automatically.

The automated workflow includes:

1. SOAR receives an alert from SIEM.
2. Automatically queries SIEM for the user's historical login activity.
3. Automatically checks the IP reputation using Threat Intelligence platforms.
4. If the IP is malicious, automatically disables the user through IAM.
5. Automatically creates a ticket containing incident details.

Learned that this saves time by reducing repetitive investigation activities and manual interactions with different tools.

### 7. Importance of SOC Analysts in SOAR

Learned that SOAR does not completely replace SOC analysts.

Although SOAR can automate many repetitive tasks, analysts are still required for:

- Complex investigations.
- Critical judgment calls.
- Understanding threats in the broader business context.
- Creating playbooks for different types of alerts.
- Important decisions and verifications.

Understood that SOAR assists SOC analysts by reducing their workload, automating repetitive tasks, and organising security operations.

### 8. Phishing Playbook

Learned how SOAR can automate phishing email investigations.

Phishing attacks are a common attack vector in security breaches.

Investigating phishing emails can consume time because analysts need to:

- Analyse email attachments.
- Examine URLs.
- Verify indicators using Threat Intelligence platforms.

SOAR can execute predefined investigation activities in the background through a phishing playbook.

**Phishing Playbook workflow:**

1. Receive the alert: Suspicious email received.
2. Create an incident ticket.
3. Check whether the email contains a URL or attachment.
4. If neither is present, notify the users.
5. If a URL is present, follow the URL investigation path.
6. If an attachment is present, follow the attachment investigation path.
7. Analyse the relevant indicators and verify them using threat intelligence.
8. Perform remediation when a phishing email is positively identified.

Learned that phishing playbooks use conditional instructions such as "if this happens, do this; otherwise, do that."

This allows the investigation to follow different paths depending on the email content.

### 9. CVE Patching Playbook

Learned about CVE and how SOAR can help automate vulnerability management.

**CVE:** Common Vulnerabilities and Exposures.

A CVE is a publicly disclosed vulnerability that is assigned a CVE identification number.

SOC teams need to monitor newly released CVEs, check whether affected vulnerabilities exist in their network, and arrange patching when required.

**Challenges of manual CVE management:**

- New CVEs are released frequently.
- Analysts must continuously monitor vulnerability publications and remediation plans.
- Manual handling consumes time and resources.
- Pending vulnerabilities create a growing backlog.
- Delayed patches leave systems more vulnerable.

**CVE Patching Playbook workflow:**

1. Fetch newly published CVEs from advisory lists.
2. Analyse CVE details.
3. Assess the risk threshold.
4. Create a patching ticket.
5. Test the patch before pushing it to the production environment.
6. If assets remain vulnerable even after patch deployment, develop a mitigation plan.

Learned that a mitigation plan helps reduce the risk when an asset remains vulnerable even after patching.

Also understood that human verification and analyst involvement remain important in the patching process.

### 10. Threat Intelligence Integration Workflow – Practical

Completed the practical Threat Intelligence integration exercise using the SOAR workflow interface.

The objective was to decide which activities should be automated and which should remain manual.

Understood that repetitive and predictable activities can be automated, while important decisions and verifications should involve SOC analysts.

**A. Case Ticket**

Configured the following activities:

| Activity | Configuration |
|---|---|
| Create Case Ticket | Automated |
| Assign Case Ticket | Automated |
| Communicate Case Ticket | Automated |
| Update Case Ticket | Automated |
| Delete Case Ticket | Manual |

Reason: Creating, assigning, communicating, and updating tickets are repetitive activities that can follow predefined rules. Deleting a case should remain under manual control.

**B. Threat Intelligence**

| Activity | Configuration |
|---|---|
| Fetch New Incident Alerts | Automated |
| Set Fetch Intervals | Automated |
| Failed Fetch Notifications | Automated |
| Discard Old Alerts | Manual |

Reason:

- Automatically fetch new threat intelligence information.
- Automatically schedule when intelligence should be fetched.
- Automatically notify the team when fetching fails.
- Keep the decision to discard old alerts under human control.

**C. Data Extraction**

| Activity | Configuration |
|---|---|
| Extract Domains | Automated |
| Extract IPs | Automated |
| Extract URLs | Automated |
| Analyst Extraction | Manual |

Reason: Extracting domains, IP addresses, and URLs from available data can be automated. Analyst extraction remains manual to allow human involvement when additional examination is required.

**D. Reputation Checks**

| Activity | Configuration |
|---|---|
| Reputation Results Output | Automated |
| Analyst Validation | Manual |
| Sandbox Testing | Manual |

Reason:

- Reputation results can be retrieved and displayed automatically.
- Analysts should validate the results.
- Sandbox testing remains under manual control in this exercise.

**E. Course of Action (COA)**

| Activity | Configuration |
|---|---|
| Block Domains | Automated |
| Block IPs | Automated |
| Block URLs | Automated |
| Update Case Tickets | Automated |
| Analyst Approve COA | Manual |

Reason:

- Blocking domains, IPs, and URLs can be performed through configured security-tool integrations.
- Case tickets can be updated automatically.
- Analyst approval remains manual for important response decisions.

**Practical workflow summary:**

- Case Ticket
- Threat Intel
- Data Extraction
- Reputation Checks
- Course of Action

Configured the manual and automated switches for the workflow and used the RUN option to validate the configuration.

## Key Concepts

- SOAR stands for Security Orchestration, Automation, and Response. It unifies SOC tools through one interface and adds ticketing and case management.
- **Orchestration** connects tools, **Automation** runs predefined tasks, and **Response** performs security actions through connected tools.
- A **playbook** is a predefined, conditional workflow for a category of recurring alerts.
- Traditional SOC challenges: alert fatigue, disconnected tools, manual processes (tribal knowledge) and talent shortage.
- SOAR does not replace analysts. They handle complex investigations, judgment calls, business context, playbook creation, and important decisions and verifications.
- Repetitive, predictable tasks can be automated, while validation, approvals and risky actions should involve a human.

**Key takeaway (from my notes):** This room provided an introduction to Security Orchestration, Automation, and Response (SOAR), explaining how it helps modern SOC teams manage security operations more efficiently.

I learned how SOAR integrates security tools, automates repetitive activities, coordinates incident response through playbooks, and supports workflows such as phishing investigation, CVE patching, and threat intelligence integration.

**Main learning:** SOAR reduces repetitive manual work and improves coordination between security tools, but SOC analysts remain essential for complex investigations, critical decisions, validation, and response approvals.

## Practical Work

- Studied how traditional SOC teams operate and examined their responsibilities and challenges.
- Learned the purpose of SOAR and its three main capabilities: Orchestration, Automation, and Response.
- Analysed a VPN brute-force investigation example and understood how SIEM, Threat Intelligence, IAM, and ticketing systems can work together.
- Studied how SOAR Playbooks define predefined investigation steps and conditional actions.
- Examined a phishing playbook and understood how the workflow handles suspicious emails containing URLs or attachments.
- Studied a CVE Patching Playbook and its vulnerability analysis, risk assessment, ticket creation, patch testing, and mitigation stages.
- Explored how SOAR can fetch newly released CVEs from advisory lists.
- Completed the practical Threat Intelligence integration workflow.
- Configured activities as manual or automated across the five practical screens: Case Ticket, Threat Intel, Data Extraction, Reputation Checks, and Course of Action.
- Practised identifying which repetitive activities can be automated and which activities require human involvement.

## Commands and Tools

**Tools and concepts:**

- SOAR (Security Orchestration, Automation, and Response)
- SIEM
- EDR
- IAM
- Firewall
- Threat Intelligence Platforms
- Ticketing and Case Management
- SOAR Playbooks
- CVE (Common Vulnerabilities and Exposures)
- Threat Intelligence Integration Workflow

**Practical interface:**

- Case Ticket
- Threat Intel
- Data Extraction
- Reputation Checks
- Course of Action (COA)
- Manual / Automated switches
- RUN command

No command-line commands were required for the practical workflow covered in this room.

## Observations

- Traditional SOC teams rely on multiple security tools and face challenges managing alerts, manual activities, and communication.
- SOAR provides a unified interface to coordinate different security tools.
- Orchestration connects the tools, Automation executes predefined activities, and Response performs configured security actions.
- Playbooks make investigations more structured by defining predefined steps and conditional paths.
- Phishing investigations can be streamlined by automating repetitive URL, attachment, and threat intelligence checks.
- CVE Patching Playbooks help manage newly published vulnerabilities and reduce the manual workload associated with patching.
- Threat Intelligence integration involves different stages, including fetching alerts, extracting indicators, checking reputation, and taking appropriate action.
- Repetitive activities can be automated, while important decisions, validation, and approvals should involve SOC analysts.
- SOAR reduces the burden of repetitive work but does not eliminate the need for skilled SOC analysts.

### What confused me

- Understanding the difference between Orchestration, Automation, and Response.
- Understanding how different security tools communicate through a unified SOAR interface.
- Understanding how conditional branches work inside dynamic playbooks.
- Understanding how phishing playbooks handle emails containing URLs and attachments.
- Understanding the difference between patching and mitigation.
- Understanding why an asset may still require a mitigation plan even after patch deployment.
- Deciding which activities in the Threat Intelligence integration workflow should be manual or automated.
- Understanding why reputation validation, sandbox testing, and important response approvals require human involvement.

## Additional Background (added, not from my room notes)

- **SIEM vs SOAR:** A SIEM collects and analyses logs and raises alerts. A SOAR takes those alerts and runs the response steps across tools. This matches the earlier alert-triage room, where SOAR was listed as an alert-management platform.
- **Playbook vs workbook:** In the workbooks room, a workbook guides an analyst through the steps by hand. A SOAR playbook is similar, but the tool can run the steps. Some organisations use the terms interchangeably.
- **Human in the loop:** The practical shows a common design: automate the repetitive, low-risk steps, and keep a person in charge of approvals and destructive actions.
- **Risk of automatic response:** In the VPN example, the playbook disables a user automatically if the IP is malicious. If the reputation data is wrong, a legitimate user could be locked out, so many teams add an approval step or a confidence check.
- **Good candidates for automation:** Tasks that are frequent, predictable and well documented, such as enrichment, ticket creation and notifications.
- **Why documentation matters:** A playbook has to be written down before it can be automated, which also reduces the tribal-knowledge problem from my notes.

## Relevance to SOC Work

L1 analysts often work with alerts that SOAR has already enriched with reputation checks, tickets and logs. Understanding playbooks helps an analyst see what has been done automatically, what still needs a human decision and when to escalate. It also builds on the earlier rooms: alert triage, workbooks, EDR and SIEM are the tools and procedures that SOAR connects and automates.

## Points to Verify

- [ ] **Orchestration, automation and response:** Check how vendors define each term, since the boundaries are not always clear.
- [ ] **Playbook, workbook and runbook:** Check how they differ in practice.
- [ ] **Automatic user disabling:** Check when organisations require approval before disabling an account or blocking an address.
- [ ] **Patching vs mitigation:** Check the difference, and what typical mitigations are, such as isolating a system or restricting access.
- [ ] **Practical choices (manual vs automated):** These are the room's exercise answers. Real choices depend on an organisation's risk tolerance.
- [ ] **Sandbox testing as manual:** My notes say it stays manual in this exercise. Check whether many SOAR tools automate it.
- [ ] **CVE risk threshold:** Check how organisations score and prioritise CVEs, such as CVSS and known-exploited lists.
- [ ] **Product names:** Check the current names and features of SOAR products such as Splunk SOAR and Cortex SOAR.

## Interview Questions

1. What is SOAR, and what problems does it solve for a SOC?
2. What is the difference between orchestration, automation and response?
3. What is a SOAR playbook? Describe one for a phishing alert.
4. Which SOC tasks would you automate, and which would you keep manual? Why?
5. Does SOAR replace SOC analysts? Explain.
