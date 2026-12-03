# SOC Metrics and Objectives

- **Section:** 2. SOC Team Internals
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/socmetricsobjectives?pathCode=soclevel1)
- **Status:** Notes added
- **Date completed:** 3 December 2026

## What I Learned

A SOC's main goal is to protect the Confidentiality, Integrity and Availability (CIA) of an organisation's digital assets. It does this by creating, receiving and investigating security alerts.

SOC metrics measure how efficiently the team does this. I learned four alert metrics (Alerts Count, False Positive Rate, Alert Escalation Rate and Threat Detection Rate), the Service Level Agreement (SLA) and its three time-based metrics (MTTD, MTTA and MTTR), and how to improve weak metrics.

## Key Concepts

### The Four Alert Metrics

| Metric | Formula | Purpose |
|---|---|---|
| Alerts Count (AC) | Total number of alerts received | Measures analyst workload |
| False Positive Rate (FPR) | False Positives / Total Alerts × 100 | Measures unnecessary alert noise |
| Alert Escalation Rate (AER) | Escalated Alerts / Total Alerts × 100 | Measures the experience and independence of L1 analysts |
| Threat Detection Rate (TDR) | Detected Threats / Total Threats × 100 | Measures the SOC's ability to detect threats |

**Alerts Count**

- Too many unresolved alerts can overload analysts and make genuine threats harder to find.
- Very few alerts over a long period may point to SIEM problems or a lack of monitoring.
- The room suggests about 5–30 alerts per day per L1 analyst as a good general guide.

**False Positive Rate**

- Example: 80 alerts, of which 75 are False Positives, gives an FPR of (75 / 80) × 100 = 93.75%. That is high, because most alerts waste analysts' time.
- 0% is ideal but practically unachievable, and the room treats an FPR of 80% or more as a serious problem.
- Reducing it means tuning detection rules and tools. This is called **False Positive Remediation**.

**Alert Escalation Rate**

- Example: 100 alerts, of which 30 are escalated, gives an AER of 30%.
- The room's target is below 50%, and ideally below 20%.
- It shows how independently and confidently L1 analysts investigate. They should still ask for senior help when they do not understand an alert.

**Threat Detection Rate**

- It is the percentage of real attacks the SOC detected.
- Example: if six attacks happen and four are detected, TDR = (4 / 6) × 100 = 66.67%.
- The room states that TDR should always be 100%, because missed attacks can lead to ransomware infections and data exfiltration. Attacks can be missed because of a broken detection rule or an alert wrongly classed as a False Positive.

### Service Level Agreement (SLA)

An SLA is an agreement between an internal SOC and company management, or between an MSSP and its customers. It sets expected time limits for detecting, acknowledging and responding to threats.

| Metric | Meaning | Common SLA |
|---|---|---|
| SOC availability | When the SOC team is available | 24/7 |
| MTTD (Mean Time to Detect) | Average time from an attack happening to its detection by SOC tools | 5 minutes |
| MTTA (Mean Time to Acknowledge) | Average time for an L1 analyst to start triage after a new alert | 10 minutes |
| MTTR (Mean Time to Respond) | Average time from the SOC receiving an alert until the breach is stopped, including acknowledgement time | 60 minutes |

**Working schedules:** **8/5** means 8 hours a day, usually Monday to Friday. **24/7** means round-the-clock coverage.

**My own worked example** (not the room's scenario):

| Time | Event |
|---|---|
| 14:00 | Alert received by the SOC |
| 14:08 | L1 analyst starts triage (MTTA for this alert: 8 minutes) |
| 14:20 | Alert escalated to L2 |
| 15:10 | Breach stopped (MTTR for this alert: 70 minutes, counted from 14:00) |

The "mean" in these metrics is the average over many alerts. A single alert only gives one data point.

### Improving SOC Metrics

Metrics help improve security operations and evaluate analyst performance. Good performance can also support career growth from L1 to roles such as L2.

| Metric | Problem | Recommended improvement |
|---|---|---|
| FPR above 80% | Too many unnecessary alerts | Exclude trusted activity, such as normal system updates, from SIEM or EDR rules, and automate common triage with SOAR or scripts |
| MTTD above 30 minutes | Slow detection | Ask SOC Engineers to make detection rules run faster or more often, and check that SIEM logs are collected in real time without delays |
| MTTA above 30 minutes | Slow start on new alerts | Give analysts real-time notifications and spread alerts evenly across the shift |
| MTTR above 4 hours | Slow response | Escalate threats to L2 quickly and keep documented procedures for different attack scenarios |

## Practical Work

I studied the four alert metrics and practised the calculations, including False Positive Rate, Alert Escalation Rate and Threat Detection Rate. I also practised working out MTTD, MTTA and MTTR from a malware scenario, then reviewed the recommendations for improving SOC performance.

The room's scenario, figures and answers are not published here.

## Commands and Tools

No terminal commands or scripting tools were needed. The room focused on SOC performance metrics, SLA requirements, alert handling time calculations and ways to improve performance.

## Observations

- A high FPR creates unnecessary work for analysts.
- A low TDR means the SOC is missing real attacks.
- AER helps show how independently L1 analysts handle alerts.
- Real-time log collection and notifications reduce delays.
- Proper escalation and documented procedures speed up incident response.

### What confused me

I first mixed up MTTD, MTTA and MTTR because all three are time-based. The examples helped:

- **MTTD:** How long does it take to detect an attack?
- **MTTA:** How long does it take the L1 analyst to acknowledge an alert and start triage?
- **MTTR:** How long does it take the SOC to stop the breach after receiving the alert?

I also learned that MTTR includes the acknowledgement time.

## Relevance to SOC Work

An L1 analyst directly affects these numbers. Starting triage quickly lowers MTTA, correct verdicts protect the TDR and FPR, and well-judged escalation affects AER and MTTR. The metrics also show managers where the SOC needs better tools, rules or staffing.

## Points to Verify

- [ ] **Targets (5–30 alerts per analyst per day, FPR 80%, AER 20%/50%, SLA times):** These come from the room. Real targets vary between organisations.
- [ ] **TDR:** It needs the total number of real attacks, including missed ones, which is hard to know in practice. Check how organisations estimate it.
- [ ] **"TDR should always be 100%":** Check whether this is realistic or an ideal target.
- [ ] **MTTD, MTTA and MTTR definitions:** Check how different sources define them, especially whether MTTR means respond, resolve or recover, and where the clock starts.
- [ ] **Mean vs median:** Check why some teams prefer medians for time metrics.
- [ ] **Low alert counts:** Check how to tell a quiet period from a broken log source.

## Interview Questions

1. What are the four main alert metrics for a SOC, and what does each one measure?
2. How do you calculate the False Positive Rate, and what would you do if it was very high?
3. What is the difference between MTTD, MTTA and MTTR?
4. What is an SLA in a SOC?
5. What is a high Alert Escalation Rate telling you about L1 analysts or the alerts?
