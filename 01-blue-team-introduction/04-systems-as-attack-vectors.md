# Systems as Attack Vectors

- **Section:** 1. Blue Team Introduction
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/systemsattackvectors?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** Not recorded

## What I Learned

Attackers can target systems directly, without tricking a user. A system can be a physical server, a lab machine or a cloud platform such as Microsoft 365. Compromising one system can expose a lot of information.

I learned three common ways systems are compromised (human-led attacks, vulnerabilities and supply chain attacks), plus misconfigurations. I also learned how mitigation and detection work together, and that SOC analysts must detect attacks that get past protections.

## Key Concepts

### Examples of System Attacks

| Breached system | Potential impact |
|---|---|
| Personal laptop of a school student | Steal a Steam profile and add the computer to a botnet |
| Laptop of a bank's senior IT administrator | Gain access to internal banking systems |
| Mail server of a criminal law company | Steal mailboxes and blackmail the victim |
| Server in an industrial network | Encrypt the whole network with ransomware |
| Government website management panel | Change website content (defacement) |

The attacker's first goal is usually access. After that they may steal confidential information, deploy ransomware or destroy data with no way to recover it.

### Human-Led Attacks

Users unknowingly help the attacker. Examples:

- **Malicious USB:** Connecting an unknown USB device that contains malware. The room introduced the Rubber Ducky, a USB device that can run malicious commands.
- **Pirated software:** Downloading software from untrusted or pirated sites that may contain malware.
- **Weak or reused passwords:** Easy-to-guess passwords, or the same password on several websites. The room states that 81% of breaches involve stolen or breached passwords.

### Vulnerabilities

A vulnerability is a weakness or flaw in software or a system that attackers can exploit. Every piece of software may contain them. The room mentioned over 40,000 vulnerabilities published in 2024, with more than 300 actively exploited in major attacks.

IT administrators can add risk by setting weak passwords or allowing unrestricted access. The room showed Internet-exposed Windows XP and Windows Server 2008 machines as examples.

- **Shellshock:** A major Linux vulnerability. It existed for many years before it was discovered in 2014, which shows that some vulnerabilities stay hidden for a long time.
- **Zero-day:** A vulnerability that attackers find before a fix is available to defenders. It is dangerous because it can be exploited before a patch exists.
- **CVE (Common Vulnerabilities and Exposures):** A unique ID given to a publicly known vulnerability. After a CVE is published, attackers build exploits and defenders update their systems.

| Year | Windows vulnerability mentioned |
|---|---|
| 2017 | EternalBlue |
| 2021 | PrintNightmare |
| 2022 | Follina |

**Responding:** A patch is a vendor update that fixes a vulnerability. For a zero-day there may be no patch yet, so organisations use temporary measures and monitor for exploitation:

1. **Restrict access:** Allow access to the vulnerable system only from trusted IP addresses.
2. **Vendor workarounds:** Apply temporary protections supplied by the vendor.
3. **Block attack patterns:** Use an IPS or WAF to block known malicious patterns.

### Supply Chain Attacks

Attackers compromise software or one of its dependencies and use it to affect the software's users. Applications depend on many libraries. If attackers compromise a library and push a malicious update, many users and organisations can be affected.

Examples in the room: the SolarWinds attack, the 3CX compromise, and the compromise of the Lottie Player library used for TryHackMe room animations.

These attacks are hard to prevent because organisations cannot control every piece of software on their laptops, servers and web applications.

### Misconfigurations

A misconfiguration is a mistake in how a system or software is set up, often by IT administrators. It is not a bug in the software itself. Examples include weak passwords such as `1111` or `123456`, badly configured cloud environments and badly configured smart devices.

Real-world examples from the room:

| Example | What happened |
|---|---|
| McDonald's job application data | A weak `123456` password exposed chats linked to 64 million job applications |
| Capital One breach | A misconfigured AWS-related environment contributed to a breach affecting 106 million bank customers |
| Smart fridges | Badly configured fridges can be infected and used in botnet attacks |

Example scenario: an administrator sets a weak database password, exposes the database directly to the Internet, attackers find it, and it is compromised.

**Responding:** Misconfigurations usually need corrected settings, not software updates. Three ways to find them:

| Method | What it does |
|---|---|
| Penetration testing | Ethical hackers simulate attacks, find weaknesses and report them |
| Vulnerability scans | Regularly scan systems for weaknesses such as default passwords and outdated software |
| Configuration audits | Manually review settings against best practice, using CIS Benchmarks as a reference |

### Mitigation and Detection

Organisations must protect both people and systems, because attackers take whichever path is easier.

| Mitigation | Detection |
|---|---|
| Prevents or reduces attacks | Identifies attacks |
| Reduces the chance and impact of threats | Finds attacks that bypass security measures |
| Examples: applying patches, antivirus protection | Examples: SOC analysts spotting and investigating suspicious activity |

System mitigation measures from the room:

1. **Patch management:** Find vulnerable systems and apply patches.
2. **Training for IT:** Teach IT staff the risks of misconfiguration so they set systems up securely.
3. **Network protection:** Allow only trusted people or IP addresses to connect.
4. **Antivirus protection:** Use reliable antivirus to prevent or detect malicious attacks.

## Practical Work

The practical activity used a TryHackMe security dashboard, opened with the **View Site** button.

1. Looked at the systems listed in the **Systems at Risk** tab.
2. Identified which systems needed protection.
3. Opened the **Remediation Plan** tab.
4. Chose suitable security measures for the vulnerable systems.

The aim was to spot risks and match each one with a suitable mitigation measure. Flags and task answers are not published here.

## Commands and Tools

- No terminal commands were used in this room.
- **Tool:** TryHackMe's browser-based security dashboard (Systems at Risk and Remediation Plan tabs).
- **Concepts and tools covered, but not used hands-on:** CVE, patches, IPS, WAF, antivirus, vulnerability scanners and CIS Benchmarks.

## Observations

These come from my notes on the room, not from separate testing.

- Not every problem is fixed with a patch. Vulnerabilities need updates or temporary measures, while misconfigurations need corrected settings.
- Weak or reused passwords appear in several places: human-led attacks, the McDonald's example and misconfigured databases.
- A zero-day is hard to defend against because no patch exists, so access restrictions, vendor workarounds, IPS/WAF rules and monitoring matter.
- Supply chain attacks can come from trusted software, so a well-trained user can still be affected.
- Exposing a system directly to the Internet increases risk, particularly with weak passwords or outdated software.

## Relevance to SOC Work

Mitigation will not stop every attack, so SOC analysts need to detect and investigate the ones that get through. For an analyst, this room explains common ways systems are compromised, such as exploited vulnerabilities, zero-days, supply chain attacks and exposed or weakly configured systems. It also helps to understand why a vulnerability needs a different response from a misconfiguration.

## Points to Verify

- [ ] **81% of breaches involve passwords:** Find the original report, its year and how it defines "involve".
- [ ] **Over 40,000 vulnerabilities in 2024, over 300 actively exploited:** Check the source of both numbers and what counts as "actively exploited".
- [ ] **Shellshock:** Check how long the bug existed before its 2014 discovery. My notes do not record the starting year, and the room's figure should be checked against a reliable source.
- [ ] **McDonald's (64 million applications) and Capital One (106 million customers):** Confirm the figures and causes against the original reports. The Capital One incident involved more than a single misconfiguration.
- [ ] **Lottie Player compromise:** Check the date and impact in an independent source.
- [ ] **Zero-day:** Check the formal definition. It is often described as a vulnerability unknown to the vendor.
- [ ] **WAF and IPS:** Check what each one blocks, and how they differ.
- [ ] **CIS Benchmarks:** Check what they cover and how they are used in audits.

## Interview Questions

1. What is the difference between a vulnerability and a misconfiguration?
2. What is a zero-day vulnerability, and how can an organisation reduce its risk before a patch exists?
3. What is a CVE, and why is it useful?
4. What is a supply chain attack? Give an example.
5. What is the difference between mitigation and detection in protecting systems?
