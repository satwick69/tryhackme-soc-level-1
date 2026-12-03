# SOC Workbooks and Lookups

- **Section:** 2. SOC Team Internals
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/socworkbookslookups?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 3 December 2026

## What I Learned

I learned how SOC analysts add context to an alert using identity and asset inventories and network diagrams, how to read CIDR notation to tell whether an IP address belongs to a subnet, and how SOC workbooks guide L1 analysts through specific investigations.

## Key Concepts

### Identity Inventory

An Identity Inventory is a collection of information about an organisation's employees, user accounts and service accounts. It can hold names and usernames, email addresses, job roles, locations, access permissions, privileges and contact details.

It helps an analyst understand **who** is accessing company resources and whether the activity is expected. Entries can be people (for example a finance or technology executive) or service accounts (for example a backup or web application account).

| Source | Examples |
|---|---|
| Active Directory | On-premises AD, Entra ID |
| SSO providers | Okta, Google Workspace |
| HR systems | BambooHR, SAP, HiBob |
| Custom solutions | CSV or Excel sheets |

### Asset Inventory

An Asset Inventory, also called an Asset Lookup, is a list of computing resources in an organisation. This room focused on servers and workstations. It can hold the hostname, location, IP address, operating system, owner and purpose of each system.

| Source | Examples |
|---|---|
| Active Directory | On-premises AD, Entra ID |
| SIEM / EDR | Elastic, CrowdStrike |
| MDM solutions | Microsoft Intune, Jamf MDM |
| Custom solutions | CSV or Excel sheets |

### Identity Inventory vs Asset Inventory

| Identity Inventory | Asset Inventory |
|---|---|
| Employee and account information | Computer and server information |
| Shows **who** is accessing a system | Shows **which** system is being accessed |
| Username, role, permissions | Hostname, IP address, operating system |

### Network Diagrams

A network diagram is a visual representation of an organisation's network. It can show network locations, subnets, the connections between them, and firewalls and other components. Analysts use it to understand suspicious network activity and trace the path an attacker followed.

**Attack path pattern from the room's example** (specific values are not published here):

1. An external address repeatedly connects to the corporate firewall, which suggests VPN brute-force attempts.
2. After a successful VPN login, the attacker receives an internal VPN IP address.
3. The attacker scans one internal subnet and finds nothing open, likely because of firewall rules.
4. The attacker then scans another subnet, looking for another target.

### IP Addresses and CIDR

CIDR notation shows how much of an IP address is the network portion. The number after the slash is the number of network bits.

| Prefix | Network bits | Total addresses | Usable host addresses |
|---|---|---|---|
| /24 | First three octets | 256 | 254 |
| /16 | First two octets | 65,536 | 65,534 |

Using a generic `/24` as an example, `192.168.1.0/24`:

- Network address: `192.168.1.0`
- First usable address: `192.168.1.1`
- Last usable address: `192.168.1.254`
- Broadcast address: `192.168.1.255`

To check whether an IP belongs to a subnet, compare the network portion. For a `/24`, the first three octets must match. For a `/16`, the first two octets must match.

### SOC Workbooks

A SOC workbook is a structured document with step-by-step instructions for investigating and handling a specific type of alert. It is also called a playbook, runbook or workflow. Senior analysts prepare workbooks to guide L1 analysts. They help analysts follow the right steps, avoid missing evidence, stay consistent and make accurate decisions.

### Unusual Login Location Workbook

| Stage | Actions |
|---|---|
| Enrichment | Collect information about the affected user, using the Identity Inventory and threat intelligence |
| Investigation | Analyse the information and review SIEM logs to decide whether the login is expected or suspicious |
| Escalation | Escalate to L2 if more investigation is needed, and contact the affected user to verify the login when necessary |

### Email Phishing Investigation Workbook

1. Take ownership of the alert.
2. Use the Identity Inventory to understand who received the email.
3. Investigate the email with an EML analyser.
4. Check SPF, DKIM, the email content and the sender domain's reputation.
5. Analyse attachments with a sandbox for binary files, and by manual code review for scripts.
6. Decide whether the attachment is malicious, the origin failed authentication, or the email is unexpected for the recipient's role.

**If suspicious:** collect the recipient list, the sandbox report, the EML analyser results and other indicators, then escalate to L2.

**If safe:** write a comment explaining why the email is legitimate and expected, and close the alert as a False Positive.

## Practical Work

- Examined the Identity Inventory to understand employee roles and access permissions.
- Examined Asset Inventory details for servers and workstations, including a system's purpose and location.
- Analysed a network activity scenario with an external IP and an internal VPN address.
- Identified subnets using CIDR notation and practised checking whether an IP belongs to a subnet.
- Studied the Unusual Login Location and Email Phishing workbooks.

Specific names, addresses and task answers are not published here.

## Commands and Tools

| Tool or resource | Purpose |
|---|---|
| Identity Inventory | Look up employee and account details |
| Asset Inventory | Look up server and workstation information |
| Network diagrams | Understand network connections and subnets |
| Threat intelligence | Gather information about suspicious activity |
| SIEM | Review security logs |
| EML analyser | Analyse suspicious email information |
| Malware sandbox | Analyse suspicious binary attachments |
| SOC workbooks | Follow structured investigation steps |

No terminal commands or scripting were needed in the sections covered.

## Observations

- The Identity Inventory shows users, their roles and their access permissions.
- The Asset Inventory shows company systems and what they are used for.
- Network diagrams show how subnets connect.
- A successful VPN connection can give a user an internal IP address.
- Scanning between subnets can indicate suspicious activity.
- Evidence gathered during an investigation helps an L1 analyst decide whether to escalate or close an alert.

### What confused me

I first confused the Identity Inventory with the Asset Inventory. The examples helped: the Identity Inventory tells us **who** is accessing a resource, and the Asset Inventory tells us **which** system is being accessed.

I also needed to understand how a VPN assigns internal IP addresses and how CIDR notation decides whether an IP belongs to a subnet. After studying `/24` and `/16` examples, I understood how to read network ranges and usable host addresses.

## Relevance to SOC Work

Alerts often contain only a username, hostname or IP address. Inventories and network diagrams turn them into context, such as the person's role, the system's purpose and where it sits in the network. Workbooks then give L1 analysts a consistent path from enrichment to a decision, which supports the triage and reporting steps from the earlier rooms.

## Points to Verify

- [ ] **Workbook, playbook, runbook and workflow:** My notes treat these as the same thing. Check how they differ in practice.
- [ ] **CIDR usable hosts:** The "total minus 2" rule does not apply to very small subnets such as `/31` and `/32`.
- [ ] **Private address ranges:** Check which ranges are private (RFC 1918) and how VPN address pools are chosen.
- [ ] **SPF and DKIM:** Check what each one validates, and what DMARC adds.
- [ ] **Sandbox and manual review:** Check why sandboxes suit binaries and manual review suits scripts, and the limits of each.
- [ ] **Inventory sources:** The product names are examples, and an inventory may be incomplete or out of date.

## Interview Questions

1. What is the difference between an Identity Inventory and an Asset Inventory?
2. Why is a network diagram useful when investigating suspicious network activity?
3. How would you check whether an IP address belongs to a `/24` subnet?
4. What is a SOC workbook, and why do L1 analysts use one?
5. What steps would you take to investigate a suspicious email alert?
