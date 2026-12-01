# SOC Role in Blue Team

- **Section:** 1. Blue Team Introduction
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/socroleinblueteam?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** Not recorded

## What I Learned

I learned how security teams are organised, what the Blue Team and SOC do, and where a SOC career can lead.

- Organisations have different security priorities and structures.
- The CEO focuses on business objectives, while the CISO oversees security direction.
- The Red Team focuses on offensive security, the Blue Team on defensive security, and the GRC team on governance, risk and compliance.
- The SOC handles security monitoring and alert investigation, while the CIRT handles critical incidents.
- SOC L1 is a common entry-level cybersecurity role, and SOC L2 is the natural next step.
- An internal SOC protects its own organisation. An MSSP serves multiple customers.

## Key Concepts

### Security Priorities

Priorities differ between organisations. Examples:

| Organisation | Priority |
|---|---|
| Law firm | Privacy of legal documents |
| Factory | Availability of production lines |
| Hospital | Patient safety |

### Security Management Structure

The typical high-level structure explained in the room:

1. **CEO (Chief Executive Officer):** Focuses on business objectives and does not usually manage technical security work directly.
2. **CISO (Chief Information Security Officer):** Understands the business's security needs and sets up suitable security departments.
3. **Department Managers:** Manage their security departments.
4. **Technical Employees:** Carry out technical security work.

### Security Structure by Company Size

- **Tiny companies:** The IT department may also handle security.
- **Small and medium-sized companies:** A general Information Security team may handle different security tasks.
- **Large companies:** A CISO may oversee several specialised security departments.

### Main Security Departments

| Team | Focus | Details |
|---|---|---|
| Red Team | Offensive security | Penetration testers and ethical hackers who test systems to find weaknesses |
| GRC Team | Governance, Risk and Compliance | Manages security policies and ensures compliance with regulations and standards, such as PCI DSS (Payment Card Industry Data Security Standard) |
| Blue Team | Defensive security | Protects against threats, monitors systems and responds to incidents. Includes SOC analysts, engineers and incident responders |

### Blue Team

The Blue Team continuously monitors systems, detects threats and responds to attacks quickly. Depending on the organisation's size and sector, it may have about 3–50 members and multiple departments.

### Security Operations Center (SOC)

The SOC is the central hub of an organisation's cybersecurity operations. It acts as the first line of defence, monitors alerts, investigates attacks, works with IT teams and creates detection rules.

| Role | Responsibilities |
|---|---|
| L1 Analyst | Junior analyst who does initial alert triage and escalates complex cases to L2 |
| L2 Analyst | Experienced analyst who investigates more advanced attacks |
| Engineer | Configures security tools such as EDR and SIEM |
| Manager | Manages the whole SOC team |

### Cyber Incident Response Team (CIRT)

A CIRT is also known as a CSIRT (Computer Security Incident Response Team) or CERT (Computer Emergency Response Team). It is the emergency response team for critical incidents, or when the SOC's expertise is not enough. Its members work together to support the SOC and handle major incidents.

| Specialist | Focus |
|---|---|
| Forensics Expert | Investigates digital evidence |
| Threat Intelligence Expert | Studies cyber threats and threat information |
| Threat Hunter | Searches for hidden threats |
| Malware Analyst | Analyses malicious software |

The room explains that CIRT members should have broad cybersecurity knowledge and be able to handle breaches without depending on tools such as EDR or SIEM.

| Example | Responsibility |
|---|---|
| JPCERT | Handles cybersecurity incidents across Japan |
| Mandiant | Responds to cyber incidents globally |
| AWS CIRT | Investigates security incidents affecting AWS customers |

### Specialised Defensive Roles

Large companies, technology-focused startups and government organisations may need specialists. These roles need deep knowledge of one area and broader experience in fields such as SOC or IT.

| Role | Focus |
|---|---|
| Digital Forensics Analyst | Uncovers hidden threats in disk and memory |
| Threat Intelligence Analyst | Collects information about emerging threat groups |
| AppSec Engineer | Maintains a secure Software Development Life Cycle (SDLC) |
| AI Researcher | Studies AI threats and defensive techniques |

The room also showed DevSecOps, Penetration Tester and GRC Auditor roles.

### Starting a SOC Career

Starting as a SOC L1 Analyst is a good way to gain experience and understand specialised security roles. It can give chances to deal with real attacks, protect organisations and learn about advanced threat groups.

1. **Build core SOC skills:** Learn and practise them. General IT and Red Team knowledge also help.
2. **Be proactive:** Join CTF challenges, follow cybersecurity news and consider the Security Analyst Level 1 (SAL1) certification.
3. **Prepare for interviews:** Understand the difference between an internal SOC and an MSSP, then apply for jobs.
4. **Advance:** After gaining junior experience, prepare for senior roles.

The room recommends applying for any available SOC position as a starting point.

### Internal SOC and MSSP

A Managed Security Services Provider (MSSP) provides outsourced security services, most commonly SOC services. Some organisations use an MSSP because they do not have the expertise to run their own SOC.

| Topic | Internal SOC | MSSP |
|---|---|---|
| Example scenario | Works for a bank and protects its systems | Works for a provider protecting 60 customers across Europe |
| Working pace | Usually calmer shifts with less time pressure | Shifts often begin with a queue of urgent alerts |
| Security tools | Fewer tools, understood deeply | Many different tools and platforms |
| Incident experience | May investigate two major attacks in a year | May deal with attacks and breaches every week |

Working at an MSSP can be high-pressure, but it can also build experience quickly.

### Career Growth After SOC L1

| Path | Direction |
|---|---|
| SOC L2 Analyst | More advanced investigations (the most natural next step) |
| SOC Engineer | Configuring and maintaining security tools |
| CIRT | Major incident response |
| SOC Manager | Managing security teams |
| CISO | Senior information security leadership |

The room recommends using the first one or two years to gain real work experience and make good use of it.

## Practical Work

The final challenge had seven security scenarios, each needing a suitable security role. The scenarios and answers are not published here.

## Commands and Tools

No commands or hands-on tool use recorded for this room. EDR and SIEM were covered as concepts.

## Observations

No separate observations recorded.

## Relevance to SOC Work

An L1 Analyst needs to know where their job starts and ends: they do the initial triage and escalate complex cases to L2. Knowing the CIRT, engineering and GRC roles helps show which team handles other kinds of work.

## Points to Verify

- [ ] CIRT, CSIRT and CERT are often used in a similar way, but their scope can differ between organisations.
- [ ] Check what "handling breaches without depending on EDR or SIEM" means in practice, as response teams may still use these tools.
- [ ] Check the current names, ownership and scope of JPCERT (JPCERT/CC), Mandiant and AWS CIRT.
- [ ] Check who can formally assess PCI DSS compliance, such as a Qualified Security Assessor (QSA).
- [ ] Team size, working pace, tool count and incident frequency are examples and vary between employers.
- [ ] Check the current details of the SAL1 certification.

## Interview Questions

1. What are the differences between the Red Team, Blue Team and GRC team?
2. How do the duties of an L1 Analyst and an L2 Analyst differ?
3. When would a SOC involve a CIRT?
4. What is the difference between an internal SOC and an MSSP?
5. What is the role of a CISO?
