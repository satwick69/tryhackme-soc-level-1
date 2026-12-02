# SOC L1 Alert Triage

- **Section:** 2. SOC Team Internals
- **Type:** Room
- **TryHackMe:** [Open](https://tryhackme.com/room/socl1alerttriage?pathCode=soclevel1)
- **Difficulty:** Beginner
- **Status:** Notes added
- **Date completed:** Not recorded

## What I Learned

This room is about security alerts and how SOC L1 analysts investigate and handle them. I learned:

- Alerts are generated from system events and logs.
- How to find the important information in an alert.
- How to prioritise alerts by severity and time.
- The alert triage process: review the alert, investigate suspicious activity, decide whether it is a True Positive or a False Positive, document the findings and close the alert.

**Learning objectives**

- Understand SOC alerts
- Learn alert properties, statuses and classifications
- Understand alert prioritisation
- Learn the responsibilities of an L1 analyst during triage
- Practise investigating alerts in a SOC dashboard
- Learn how to handle and resolve security alerts

**Prerequisites:** basic network attacks, basic Windows and Linux attacks, and SOC roles and responsibilities (especially L1 analysts).

## Key Concepts

### Alerts

An alert is a notification, raised from system events and logs, that something may need a security analyst's attention. Not every alert is a real attack, which is why triage is needed.

### Alert Properties, Statuses and Classifications

The room covers these three topics. My notes do not list the exact fields or labels, so check them against the room. The generic background section below gives typical examples.

- **Classification:** Whether the alert is a **True Positive** (real malicious activity) or a **False Positive** (harmless activity wrongly flagged).

### Alert Prioritisation

Alerts are prioritised by **severity** and **time**. The most serious and most urgent alerts are handled first.

### Alert Triage Process

1. Review the alert.
2. Investigate the suspicious activity.
3. Decide whether it is a True Positive or a False Positive.
4. Document the findings.
5. Close the alert.

## Additional Background (general knowledge, not from my room notes)

This section is general SOC background that I asked to have added. It may not match the room's wording exactly.

| Term | Meaning |
|---|---|
| True Positive | An alert for real malicious activity |
| False Positive | An alert for harmless activity |
| True Negative | No alert, and no malicious activity |
| False Negative | No alert, but malicious activity happened (the most dangerous case) |

**Typical alert information an analyst checks:** alert name or rule, severity, time, affected host or user, source and destination IP addresses, and the related event or log entries.

**Typical alert statuses:** new or open, in progress, escalated and closed. Names differ between tools.

**Questions an L1 analyst can ask during triage:**

- What triggered the alert, and is the rule reliable?
- Which user, host or IP address is involved?
- Is this normal for that user or system?
- Are there other related alerts or events?
- Should this be closed, or escalated to L2?

**Why documentation matters:** clear notes let another analyst understand the decision, support later investigations and help tune noisy detection rules.

## Practical Work

I used TryHackMe's simulated SOC dashboard to:

- Explore security alerts
- Review alert information
- Practise alert prioritisation
- Perform alert triage

Specific alerts, findings and answers are not published here.

## Commands and Tools

- No terminal commands were used.
- **Tool:** TryHackMe SOC Dashboard (a simulated browser-based environment).

## Observations

These come from my notes on the room, not from separate testing.

- Alerts are only a starting point. An analyst must investigate before deciding that an alert is real.
- Severity and time both matter when choosing which alert to handle first.
- Triage ends with a decision and documentation, not only with closing the alert.

## Relevance to SOC Work

Alert triage is the core daily task of a SOC L1 analyst. Handling alerts consistently, with a clear classification and documented reasoning, reduces missed attacks and wasted time on harmless activity. It also builds on the earlier rooms about SOC roles, mitigation and detection.

## Points to Verify

- [ ] Check the exact **alert properties, statuses and classifications** used in the room and compare them with my notes.
- [ ] Check how the room defines **severity** and how it combines severity with time.
- [ ] Check when an L1 analyst should **escalate** instead of closing an alert.
- [ ] The **Additional Background** section is general knowledge. Verify it against the room and a reliable source.
- [ ] Check the difference between an **event**, an **alert** and an **incident**.

## Interview Questions

1. What is the difference between a True Positive and a False Positive?
2. How do you decide which alert to investigate first?
3. What are the main steps of alert triage?
4. What information do you look for in an alert?
5. Why is a False Negative more dangerous than a False Positive?
