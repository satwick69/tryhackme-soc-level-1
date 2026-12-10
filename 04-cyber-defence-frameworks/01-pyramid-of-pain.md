# Pyramid Of Pain

- **Section:** 4. Cyber Defence Frameworks
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/pyramidofpainax?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 10 December 2026

## What I Learned

### 1. Introduction to Pyramid of Pain

- Learned how the Pyramid of Pain helps improve Cyber Threat Intelligence (CTI), threat hunting, and incident response.
- Understood that it represents how difficult it is for attackers to change different indicators and techniques used in their attacks.

### 2. Hash Values

- A hash is a fixed-length value generated using a hashing algorithm.
- Learned about MD5 and SHA-256.
- Understood how security analysts use hashes to identify known malicious files.
- Explored VirusTotal and MetaDefender for hash lookups.
- Learned that even a small file modification can produce a different hash, making exact hash-based detection easier to bypass.

### 3. IP Addresses

- Learned how malicious IP addresses are used as Indicators of Compromise (IOCs).
- Understood how firewalls block suspicious IP addresses.
- Studied Fast Flux, a DNS technique that uses multiple changing IP addresses associated with a domain to hide malicious infrastructure.

### 4. Domain Names

- Learned about domains, subdomains, and top-level domains.
- Studied Punycode attacks, where visually similar characters make malicious domains appear legitimate.
- Learned how attackers abuse URL shorteners to hide malicious destinations.
- Explored how proxy logs and web server logs help identify malicious domains.

### 5. Host Artifacts

- Host artifacts are traces left by attackers on compromised systems.
- Examples include:
  - Registry modifications.
  - Suspicious process execution.
  - Suspicious system events.
  - Dropped and modified files.
- Learned how these artifacts help SOC analysts identify malicious activities.

### 6. Network Artifacts

- Network artifacts are suspicious indicators found in network communications.
- Examples include User-Agent strings, C2 information, and URI patterns.
- Learned how Wireshark, TShark, PCAP files, and Snort help identify suspicious network activity.
- Studied how custom User-Agent strings can help identify the Emotet malware.

### 7. Tools

- Learned how attackers use malicious documents, backdoors, executables, DLLs, payloads, and password crackers.
- Explored antivirus signatures, detection rules, and YARA rules.
- Studied MalwareBazaar, Malshare, and SOC Prime as threat intelligence and detection resources.
- Learned about fuzzy hashing and SSDeep for comparing files with minor modifications.
- Understood that fuzzy hashing is also known as Context-Triggered Piecewise Hashing (CTPH).

### 8. TTPs

- TTPs stands for Tactics, Techniques, and Procedures.
- Learned how TTPs describe the methods attackers use to achieve their objectives.
- Explored the MITRE ATT&CK Enterprise Matrix v20.1.
- Studied Pass-the-Hash as an example of an attack that can be detected through Windows Event Log Monitoring.
- Answered questions related to the Exfiltration techniques in MITRE ATT&CK and the Cobalt Strike tool used by the Chimera group.

## Key Concepts

- The Pyramid of Pain ranks indicators by how hard it is for an attacker to change them when defenders detect and block them.
- Indicators covered, from simplest to hardest to change: hash values, IP addresses, domain names, host and network artifacts, tools, and TTPs.
- Exact hash matching is easy to bypass, because a small file change gives a different hash. Fuzzy hashing (SSDeep, also called CTPH) compares files with minor changes.
- Fast Flux, Punycode and URL shorteners are ways attackers hide malicious infrastructure and destinations.
- Host and network artifacts, such as registry changes, User-Agent strings and URI patterns, give extra evidence of attacker activity.
- Detection rules and YARA help identify malicious tools.
- TTPs describe how attackers work, and detecting them makes it much harder for attackers to change their overall approach.

**Key takeaway (from my notes):** The Pyramid of Pain explains how different detection indicators affect attackers.

As defenders move higher in the pyramid, detecting those indicators becomes more difficult for attackers to overcome.

**Main learning:** Detecting attacker TTPs is more impactful than relying only on individual indicators such as file hashes, IP addresses, and domain names.

## Practical Work

- Explored hash lookup concepts using VirusTotal and MetaDefender.
- Studied how file modifications affect MD5 hash values through a PowerShell demonstration.
- Examined Fast Flux and malicious domain detection concepts.
- Explored shortened URL preview techniques.
- Studied ANY.RUN network analysis, including HTTP Requests, Connections, and DNS Requests.
- Practised identifying Network Artifacts using TShark query syntax.
- Studied fuzzy hashing and SSDeep.
- Navigated the MITRE ATT&CK Enterprise Matrix v20.1.
- Completed the Pyramid of Pain matching exercise.

## Commands and Tools

**PowerShell:**

```powershell
echo "AppendTheHash" >> .\OpenVPN_2.5.1_I601_amd64.msi

Get-FileHash .\OpenVPN_2.5.1_I601_amd64.msi -Algorithm MD5
```

**TShark:**

```bash
tshark -Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap
```

**Tools and resources explored:**

- VirusTotal
- MetaDefender Cloud
- ANY.RUN
- Wireshark
- TShark
- Snort
- YARA
- SSDeep
- MalwareBazaar
- Malshare
- SOC Prime
- MITRE ATT&CK

## Observations

- Hash-based detection can be bypassed by modifying file contents.
- IP blocking can be avoided by switching IP addresses.
- Fast Flux makes malicious infrastructure harder to identify and block.
- Punycode and URL shorteners can hide malicious destinations.
- Host and Network Artifacts provide additional evidence of attacker activity.
- Detection rules and YARA help identify malicious tools.
- Fuzzy hashing helps identify similarities between modified files.
- Detecting TTPs makes it much harder for attackers to change their overall attack methodology.

### What confused me

- Difference between traditional hashing and fuzzy hashing.
- How Fast Flux changes IP addresses associated with a domain.
- How Punycode makes malicious domains look legitimate.
- Difference between Host Artifacts and Network Artifacts.
- How User-Agent strings can help identify malware.
- Understanding the relationship between Tactics, Techniques, and Procedures in MITRE ATT&CK.

## Additional Background (added, not from my room notes)

**The pyramid, from the bottom (easiest for an attacker to change) to the top (hardest):**

| Level | Indicator | Effort for the attacker to change it |
|---|---|---|
| 1 (bottom) | Hash values | Trivial |
| 2 | IP addresses | Easy |
| 3 | Domain names | Simple |
| 4 | Network and host artifacts | Annoying |
| 5 | Tools | Challenging |
| 6 (top) | TTPs | Tough |

- **What my PowerShell demo shows:** Adding a line to the end of a file changes the file's bytes, so its MD5 hash changes even though the program may behave the same. That is why a blocklist of exact hashes is easy to dodge.
- **Fast Flux in plain words:** The domain name stays the same while the IP addresses behind it change quickly, so blocking one IP does not stop the domain.
- **Punycode in plain words:** Some characters in other alphabets look like Latin letters. A domain can use them to look like a trusted site, and Punycode is the way those characters are encoded in the DNS.
- **Why the top matters to a SOC:** Blocking a hash, IP or domain is quick but short-lived. Detecting a behaviour, such as a credential-stealing technique, still works after the attacker changes tools or infrastructure, but it takes more effort to build and test.
- **How the TShark command reads:** `-Y http.request` shows only HTTP requests, `-T fields` with `-e` prints chosen fields (host and User-Agent), and `-r` reads from a capture file.

## Relevance to SOC Work

SOC analysts constantly work with indicators. This room helps an analyst judge how useful each indicator is: a hash or IP address may help with a quick block, but an alert based on behaviour or TTPs is more durable. It links to the earlier rooms on threat intelligence, EDR (which maps detections to MITRE ATT&CK) and SIEM searches, and prepares for the kill chain, MITRE and phishing rooms that follow.

## Points to Verify

- [ ] **MITRE ATT&CK Enterprise Matrix "v20.1":** Check the version number and the current version on the MITRE ATT&CK site.
- [ ] **Key takeaway wording:** My notes say it becomes "more difficult for attackers to overcome" as defenders move up. Check that this means harder for attackers to change, and not harder for defenders to detect, because higher levels are also harder for defenders to build.
- [ ] **Hashing:** Check why MD5 is considered weak for security uses, how collisions work, and when SHA-256 is preferred.
- [ ] **Fuzzy hashing:** Check how SSDeep similarity scores work and their limits.
- [ ] **Fast Flux:** Check how it differs from normal DNS load balancing or CDN use, which can look similar.
- [ ] **Emotet and User-Agent strings:** User-Agent values can be changed by attackers, so check how reliable this indicator is.
- [ ] **Pass-the-Hash:** Check which Windows event IDs help detect it, and where false positives come from.
- [ ] **ANY.RUN and TShark:** Check how to read a TShark filter and what each option does.

## Interview Questions

1. What is the Pyramid of Pain, and what does it show?
2. Why is blocking a file hash a weak defence compared with detecting TTPs?
3. What are Fast Flux and Punycode attacks?
4. What is the difference between host artifacts and network artifacts? Give an example of each.
5. What is fuzzy hashing, and when would you use it instead of a normal hash?
