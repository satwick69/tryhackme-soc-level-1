# SOC L1 Alert Reporting

- **Section:** 2. SOC Team Internals
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/socl1alertreporting?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 2 December 2026

## What I Learned

I learned how to document an investigation before closing or escalating an alert, when and how to escalate to L2, how to ask for L2 support, and how to communicate in unexpected or critical situations.

## Key Concepts

### Alert Reporting

Alert reporting means documenting the investigation findings before an alert is closed or escalated.

**Why reports are important**

1. **Context for escalation:** L2 analysts can understand the incident without starting again.
2. **Records:** Raw SIEM logs may be kept for only 3–12 months, while alerts may be kept indefinitely.
3. **Skills:** Writing reports helps analysts understand and explain their findings.

**Five Ws approach**

| Question | Information needed |
|---|---|
| Who | Which user or person was involved? |
| What | What activity or event occurred? |
| When | When did the suspicious activity start and end? |
| Where | Which device, IP address or website was involved? |
| Why | Why was the alert classified as True Positive or False Positive? |

### Alert Escalation

Escalation means transferring an alert from L1 to L2 for deeper investigation or additional actions.

**When to escalate**

- A major cyberattack needs deeper investigation or DFIR.
- Remediation is needed, such as malware removal, host isolation or a password reset.
- Communication with customers, partners, management or law enforcement is needed.
- The L1 analyst does not fully understand the alert and needs senior support.

**Escalation process**

1. Investigate the alert.
2. Write an alert report and select the verdict.
3. Reassign the alert to the L2 analyst on shift.
4. Notify L2 through corporate chat or in person.
5. L2 reviews the report and continues the investigation.

### Requesting L2 Support

L1 analysts can ask senior analysts for help whenever they are unsure about an alert. L2 reviews the situation, gives guidance and helps the L1 analyst understand the investigation.

### Crisis Communication

Crisis communication means procedures that help SOC teams communicate and act in unexpected or critical situations. The room covers five scenarios:

| Scenario | What to do |
|---|---|
| L2 analyst is not responding | Find the emergency contact details and contact L2. If unavailable, contact L3, then the SOC manager. |
| Slack or Teams account is compromised | Do not contact the affected user through that account. Use another method, such as a phone call. |
| Too many alerts | Prioritise according to the established workflow and tell L2. |
| Incorrect alert classification found | Tell L2 immediately and explain your concerns, because attackers may stay inactive for weeks before causing damage. |
| SIEM logs not working | Do not skip the alert. Investigate the available information and report the problem to L2 or the SOC Engineer. |

## Practical Work

I used the TryHackMe SOC Dashboard to practise investigation, classification and escalation. Specific values, names and answers are not published here.

- **Phishing alert:** Investigated an email marked as phishing after delivery. I reviewed the sender, recipient, subject, body keywords and attachment, noted failed email authentication checks and a suspicious attachment, and classified the alert as a True Positive. I wrote the comment using the Five Ws approach and escalated it to an L2 analyst.
- **Domain discovery alert:** Investigated a spike of domain discovery commands. I reviewed the alert information and process details, identified suspicious command execution, classified it as a True Positive, wrote a report and reassigned it to L2.
- **Escalation practice:** Practised handing True Positive alerts from L1 to L2 by selecting the right L2 assignee, keeping the status In Progress, selecting the True Positive verdict, adding comments and saving the alert after reassignment.

## Commands and Tools

- **TryHackMe SOC Dashboard:** Practised reporting and escalation.
- **Corporate chat or in-person contact:** Described as the way to notify L2 after reassigning an alert.
- No terminal commands or scripting were needed.

## Observations

- Failed email authentication checks and a suspicious attachment can indicate phishing.
- Domain discovery commands can indicate suspicious activity inside an organisation.
- Good alert comments help L2 analysts understand earlier investigation work.
- Escalation lets experienced analysts handle complex incidents.
- Communication with other teams and departments matters during investigations.

### What confused me

I initially found it hard to write an alert comment with the Five Ws approach and to reassign alerts to L2 correctly. After practising on the dashboard, I understood how to document findings and follow the escalation workflow.

## Relevance to SOC Work

A clear report lets L2 continue without repeating the investigation, and keeps a record after raw logs expire. Knowing when to escalate, who to contact and what to do in a crisis helps an L1 analyst avoid delays and avoid skipping alerts.

## Points to Verify

- [ ] **Log retention (3–12 months):** The retention period varies between organisations, so check it for the tools you use.
- [ ] **Escalation criteria:** Check how a real organisation's escalation policy differs from the room.
- [ ] **DFIR:** Check what Digital Forensics and Incident Response includes.
- [ ] **Contact order (L2, then L3, then SOC manager):** This comes from the room. Real procedures depend on the organisation.
- [ ] Check what a good analyst comment includes besides the Five Ws.

## Interview Questions

1. What is the Five Ws approach, and why is it useful in an alert report?
2. When should an L1 analyst escalate an alert to L2?
3. What steps do you follow to escalate an alert?
4. What would you do if the Slack or Teams account of a user was compromised?
5. What should you do if SIEM logs stop working while you are investigating an alert?
