# Humans as Attack Vectors

- **Section:** 1. Blue Team Introduction
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/humansattackvectors?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** Not recorded

## What I Learned

I learned that social engineering attacks target people rather than directly exploiting technical weaknesses. Attackers use deception, trust and emotions to get access to company systems and information.

Organisations need mitigation measures to reduce these attacks, and detection to find the threats that get past their protections. SOC analysts detect and investigate these attacks.

## Key Concepts

### Why Humans Are Targeted

Attackers do not always need to exploit a technical vulnerability or bypass a firewall. Tricking an employee into giving access can be an easier way into an organisation. People have access to resources such as websites, email accounts and mailboxes, and company databases.

Attackers may target specific accounts, or compromise many accounts and decide how to use them later.

| Attack example | Attacker's objective |
|---|---|
| Compromising an HR manager's Google account | Steal and sell employee information |
| Tricking a wealthy person into running malware | Hijack their online banking session |
| Compromising an IT administrator's VPN account | Get access to the corporate network |
| Tricking a government employee into sharing secrets | Use the information to make future attacks easier |

### Social Engineering

Social engineering means manipulating people into helping an attacker get access to systems or confidential information. It exploits human psychology rather than technical vulnerabilities.

To succeed, the attack is designed to be:

- **Trustworthy:** The attacker pretends to be a legitimate, trusted person.
- **Emotional:** The attacker triggers urgency, fear or curiosity, so the victim acts without thinking carefully.

### Phishing

Phishing uses fake emails or messages to trick people into revealing sensitive information. The room describes email phishing as the most common form of social engineering and mentions an estimated 3.4 billion malicious emails sent daily.

Example: a victim receives an email saying "Your account has been compromised. Click here for details!"

1. The victim clicks the link and a fake login page opens.
2. The page looks like a legitimate website.
3. The victim enters their credentials.
4. The credentials are sent to the attacker.

The room showed phishing emails with links to fake login pages and with malicious ZIP archives.

### Malware Downloads

Attackers trick users into downloading and installing malicious software that appears to be a legitimate application.

| Technique | Description |
|---|---|
| Fake CAPTCHA | A fake verification page that tricks users into actions that can lead to malware installation |
| Malicious QR code | A QR code that leads to a malicious website or download |
| SEO poisoning | Manipulating search results so that malicious websites appear in them |

The room showed a fake Firefox download website and a fake CAPTCHA page.

### Deepfakes

Deepfakes are AI-generated video or audio that imitates real people, such as family members, colleagues, company executives or corporate partners.

Example from the room: a finance employee joined a deepfake video call with someone who appeared to be their boss, and was convinced to transfer $25 million for an urgent business deal.

### Impersonation

Impersonation means pretending to be another person to gain trust. It can be done by phone or other communication methods without deepfake technology.

Example from the room: some ransomware attacks started with attackers calling employees as the company's IT department and asking for account access for a quick "system repair".

### Other Social Engineering and Related Threats

| Threat | Description |
|---|---|
| USB drop campaign | Leaving USB devices to tempt people into connecting them to computers |
| Physical attack | An attack involving unauthorised physical access |
| Insider threat | A threat from people within an organisation |
| Fake job offer | A fraudulent job opportunity used to trick people |

### Mitigation and Detection

| Mitigation | Detection |
|---|---|
| Prevents or reduces attacks | Identifies attacks |
| Reduces the chance and impact of threats | Finds attacks that bypass security measures |
| Example: anti-phishing solution | Example: SOC analyst investigating suspicious activity |

Even with good mitigation, some attacks may still succeed.

### Mitigation Measures for Protecting Employees

1. **Anti-phishing solution:** Blocks phishing emails before employees notice or interact with them.
2. **Antivirus / EDR:** Reliable antivirus or Endpoint Detection and Response on corporate computers helps prevent employees from running malware.
3. **Trust but verify:** Employees should verify suspicious or unusual requests, even from trusted people such as the CEO or IT department, and learn to identify deepfakes.
4. **Security awareness training:** Teaches employees to identify phishing, recognise social engineering and follow good security practices. Phishing simulations test and reinforce this awareness.

## Practical Work

No separate practical work recorded for this room.

## Commands and Tools

No commands or hands-on tool use recorded for this room.

## Observations

No separate observations recorded.

## Relevance to SOC Work

Mitigation will not stop every attack, so SOC analysts need to detect and investigate the ones that get through. Knowing how social engineering works helps in understanding what a suspicious email, download or request is trying to achieve.

## Points to Verify

- [ ] **3.4 billion emails:** This figure is often repeated. One traceable source is a [2019 Valimail report](https://www.helpnetsecurity.com/2019/06/12/fake-emails/) about *fake* emails per day, so do not treat it as a current count of malicious emails.
- [ ] **$25 million deepfake:** The room example is unnamed here. It appears to match the [2024 Arup case](https://fortune.com/europe/2024/05/17/arup-deepfake-fraud-scam-victim-hong-kong-25-million-cfo/) in Hong Kong, where the call included a fake CFO and other fake staff.
- [ ] Anti-phishing, antivirus and EDR tools reduce risk but cannot block every attack.
- [ ] Deepfakes can be hard to spot by eye or ear. Check how requests can be verified through a separate, known channel.
- [ ] Insider threats can be accidental as well as intentional.

## Interview Questions

1. What is social engineering, and why do attackers use it?
2. How can emotions such as urgency or fear affect a victim?
3. What happens in a phishing attack that uses a fake login page?
4. What is the difference between mitigation and detection?
5. How should an employee handle an unusual request that appears to come from the CEO or IT department?
