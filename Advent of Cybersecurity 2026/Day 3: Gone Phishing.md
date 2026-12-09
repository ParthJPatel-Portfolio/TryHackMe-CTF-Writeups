# 🎣 TryHackMe Advent of Cyber 2026 – Day 3: Gone Phishing

| | |
|---|---|
| **Room** | [Gone Phishing – TryHackMe](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet) |
| **Category** | Phishing / Social Engineering |
| **Focus** | Email security, phishing detection, threat identification |

---

## 📑 Table of Contents

1. [Overview](#1-overview)
2. [Understanding Phishing](#2-understanding-phishing)
3. [Identifying Phishing Indicators](#3-identifying-phishing-indicators)
4. [Practical Exercise: Email Investigation](#4-practical-exercise-email-investigation)
5. [Key Technical Concepts](#5-key-technical-concepts)
6. [Defensive Recommendations](#6-defensive-recommendations)
7. [Key Takeaways](#7-key-takeaways)
8. [Conclusion](#8-conclusion)

---

## 1. Overview

This room focuses on identifying phishing emails and understanding how attackers use social engineering to manipulate victims.

**Scenario:** Employees in Wareville receive an email offering a fully paid December vacation. It appears to come from their employer, but it is actually a phishing campaign designed to deceive recipients.

### 🎯 Learning Objectives

- Understand phishing and social engineering
- Identify suspicious email senders and domains
- Inspect hyperlinks and detect malicious destinations
- Recognize urgency, impersonation, and deceptive offers
- Distinguish legitimate emails from phishing attempts

---

## 2. Understanding Phishing

**Phishing** is a social-engineering attack in which attackers impersonate trusted individuals or organizations to trick victims into revealing sensitive information, clicking malicious links, or opening harmful attachments.

### Common Social Engineering Techniques

| Technique | Description |
|---|---|
| **Authority** | Impersonating executives, HR, or IT departments |
| **Urgency** | Creating artificial deadlines or threatening account suspension |
| **Temptation** | Offering rewards, discounts, or unexpected benefits |

> 💡 Modern campaigns may use AI to generate convincing, personalized emails with flawless grammar. Poor spelling is no longer a reliable red flag.

---

## 3. Identifying Phishing Indicators

| Indicator | What to Look For |
|---|---|
| **Suspicious Sender** | Email address does not match the claimed organization |
| **Lookalike Domains** | Misspelled or deceptive domains resembling legitimate sites |
| **Malicious Links** | Hyperlinks that redirect to unrelated or suspicious websites |
| **Urgency** | Threats, deadlines, or pressure to act immediately |
| **Unexpected Requests** | Requests for credentials, payments, or sensitive information |
| **Impersonation** | Messages pretending to come from executives or trusted departments |

### Second-Channel Verification

Unexpected requests should be verified through a **separate, trusted communication channel**. For example, contact HR or the supposed sender using a previously verified phone number or official internal platform, rather than replying to the suspicious email.

---

## 4. Practical Exercise: Email Investigation

The main challenge involved examining emails in a simulated corporate inbox and classifying each as legitimate or phishing.

### Investigation Workflow

```text
Sender  ->  Domain  ->  URL  ->  Content  ->  Verification
```

1. **Sender Analysis:** Check the actual sender address and compare it with the claimed organization.
2. **Domain Analysis:** Look for misspellings, lookalike domains, and suspicious domain extensions.
3. **URL Inspection:** Examine hyperlink destinations *before* interacting with them (hover, don't click).
4. **Content Analysis:** Look for urgency, unusual requests, suspicious rewards, and impersonation.
5. **Verification:** Decide whether the request was expected and can be independently confirmed.



---
## 5. Defensive Recommendations

- [x] Deploy email security gateways and spam filtering
- [x] Configure SPF, DKIM, and DMARC
- [x] Enforce Multi-Factor Authentication (MFA)
- [x] Run regular phishing awareness training
- [x] Establish independent verification procedures for financial requests
- [x] Give employees an easy way to report suspicious emails
- [x] Monitor authentication activity for signs of compromised accounts

---

## 6. Key Takeaways

- Phishing detection and email analysis
- Social-engineering techniques and psychological manipulation
- Identifying suspicious senders and domains
- Hyperlink inspection and URL analysis
- Second-channel verification


---

## 8. Conclusion

This room showed how attackers exploit human trust and decision-making to compromise individuals and organizations. It reinforced the importance of examining senders, verifying links, questioning unusual requests, and using independent channels before acting.

These skills are directly relevant to **SOC analysts** and security professionals handling phishing investigations, threat identification, and incident response.

**Status:** ✅ Successfully completed TryHackMe Advent of Cyber 2026 – Day 3: Gone Phishing
