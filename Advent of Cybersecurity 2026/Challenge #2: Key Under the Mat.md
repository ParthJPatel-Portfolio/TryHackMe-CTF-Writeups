# TryHackMe Advent of Cyber 2026 – Day 2: Key Under the Mat

| | |
|---|---|
| **Room** | Key Under the Mat |
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Topic** | Password Security |
| **Difficulty** | Easy |
| **Status** | ✅ Completed |

🔗 [View TryHackMe Room](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Learning Objectives](#2-learning-objectives)
3. [Tasks and Technical Concepts](#3-tasks-and-technical-concepts)
4. [Security Concepts Reinforced](#4-security-concepts-reinforced)
5. [Key Takeaways](#5-key-takeaways)
6. [Additional Defensive Recommendations](#6-additional-defensive-recommendations)
7. [Conclusion](#7-conclusion)

---

## 1. Overview

This writeup documents my completion of Day 2 of TryHackMe's Advent of Cyber 2026, focusing on password security and common credential-based attacks.

The room introduces a scenario in Wareville where multiple elf accounts have been compromised due to weak and predictable passwords. The attacker gained unauthorized access to SleighTrack, the town's gift-tracking system, and modified shipment routes across several regions.

The investigation highlights how poor password practices can expose user accounts and critical systems to unauthorized access.

Through this room, I explored common password weaknesses, how attackers obtain and exploit credentials, and the security measures organizations can implement to strengthen authentication.

## 2. Learning Objectives

- Identify characteristics of weak and strong passwords.
- Understand common password-based attacks.
- Learn how attackers use publicly available information to guess passwords.
- Understand the importance of password length, complexity, and uniqueness.
- Explore password managers and secure credential storage.
- Understand how Multi-Factor Authentication (MFA) strengthens account security.
- Apply password security concepts through interactive challenges.

## 3. Tasks and Technical Concepts

### Task 1 – Introduction

The scenario begins with McSkidy investigating unauthorized access to SleighTrack, Wareville's gift-tracking platform.

Several compromised accounts were found to have weak passwords, including:

- `snowflake123`
- `santa`
- `wareville1`

These examples demonstrate how passwords based on common words, predictable patterns, and recognizable information can make accounts vulnerable to compromise.

> **Key takeaway:** Weak credentials can become an entry point for attackers, potentially allowing unauthorized access to business applications and critical systems.

### Task 2 – What Makes a Password Weak?

This task explored common password weaknesses and how attackers take advantage of predictable user behaviour.

**Common password weaknesses:**

| Weakness | Description |
|---|---|
| Short passwords | Fewer characters generally mean fewer combinations an attacker needs to test. |
| Dictionary words | Common words can be included in password dictionaries used during guessing attacks. |
| Personal information | Names, birthdays, pets, and other publicly available details can help attackers make targeted guesses. |
| Predictable patterns | Keyboard sequences, number sequences, and simple substitutions are easy to anticipate. |
| Password reuse | Reusing credentials across multiple services increases the impact of a single account compromise. |

**Password attack techniques:**

1. **Brute-force attacks:** Systematically attempting possible password combinations until the correct password is discovered.
2. **Dictionary attacks:** Testing passwords from lists of commonly used words and known passwords.
3. **Credential stuffing:** Using previously exposed username and password combinations to attempt access to other services.
4. **Password spraying:** Testing a small number of commonly used passwords against multiple accounts to avoid triggering account lockout protections.

> **Key takeaway:** Passwords that are easy to remember because they follow predictable patterns are often easier for attackers to guess.

### Task 3 – A Password Nobody Can Guess

This task focused on developing stronger passwords and understanding the characteristics that make credentials resistant to guessing attacks.

Three important principles were emphasized:

**1. Length**

Longer passwords generally provide greater resistance to brute-force attacks by increasing the number of possible combinations.

**2. Unpredictability**

Passwords should avoid dictionary words, personal information, recognizable patterns, and predictable character substitutions.

Using unrelated words in a passphrase can provide a balance between memorability and security, provided the combination is sufficiently unpredictable.

**3. Uniqueness**

Every account should have its own password. If one service experiences a data breach, unique credentials help prevent attackers from using the exposed password to access other accounts.

> **Key takeaway:** A strong password should be long, unpredictable, and unique rather than simply containing a mixture of uppercase letters, numbers, and symbols.

### Task 4 – Managing and Protecting Passwords

This task introduced password managers and Multi-Factor Authentication (MFA) as important defensive measures.

**Password Managers**

Password managers help users generate, store, and manage unique credentials for different services.

Benefits include:

- Generating strong and randomly generated passwords
- Reducing password reuse across accounts
- Securely storing credentials in an encrypted vault
- Simplifying credential management without requiring users to memorize every password

A strong, unique master password is essential for protecting the password manager itself.

**Multi-Factor Authentication (MFA)**

MFA requires users to provide two or more authentication factors from different categories:

| Authentication Factor | Examples |
|---|---|
| Something you know | Password or PIN |
| Something you have | Smartphone, authenticator app, or hardware security key |
| Something you are | Fingerprint or facial recognition |

MFA adds another layer of protection because an attacker who obtains a password may still be unable to authenticate without the additional factor.

> **Key takeaway:** Password managers reduce credential-related risks, while MFA helps protect accounts when passwords are compromised.

### Task 5 – Save Wareville Passwords: PassSec Challenges

The final task introduced PassSec, an interactive application containing three practical challenges.

The activities reinforced the concepts covered throughout the room by demonstrating how attackers exploit weak credentials and how defenders can reduce these risks.

#### Challenge 1 – The Break-In

This challenge focused on identifying weak passwords and evaluating their resistance to password-guessing attacks.

The activity presented different password examples and required evaluating whether each password would survive or be cracked.

The challenge reinforced the importance of:

- Password length
- Unpredictable character combinations
- Avoiding common dictionary words
- Recognizing predictable password patterns

#### Challenge 2 – The Stalker's Notebook

This challenge demonstrated how attackers can use publicly available information to make targeted password guesses.

Information shared through social media and other public sources can reveal details such as:

- Names and nicknames
- Pets and personal interests
- Important dates
- Other recognizable personal information

This information can be used to build targeted password guesses, making passwords based on personal details particularly risky.

#### Challenge 3 – The Spare Key

This challenge demonstrated the risks associated with password reuse and credential stuffing.

The scenario introduced credentials exposed through a fictional PizzaGo data breach. These credentials were then tested against other services to demonstrate how a compromise on one platform can affect multiple accounts.

The activity reinforced:

- Why users should avoid reusing passwords
- How attackers exploit previously leaked credentials
- Why unique passwords are essential across different services
- How password managers can help users maintain unique credentials

The challenge also reinforced the importance of MFA as an additional layer of account protection.

## 4. Security Concepts Reinforced

| Security Concept | Defensive Importance |
|---|---|
| Password complexity and length | Makes password guessing more difficult. |
| Brute-force protection | Helps reduce automated password-guessing attempts. |
| Credential stuffing prevention | Reduces the impact of previously exposed credentials. |
| Password managers | Encourage strong and unique passwords. |
| Multi-Factor Authentication | Adds another authentication requirement beyond passwords. |
| Security awareness | Helps users recognize and avoid risky password practices. |

## 5. Key Takeaways

Completing this room strengthened my understanding of authentication security and the relationship between user behaviour and account compromise.

My main takeaways include:

- Weak and predictable passwords remain a significant security risk
- Attackers can use dictionary attacks, brute-force techniques, and publicly available information to guess credentials
- Credential stuffing demonstrates why password reuse can turn an isolated breach into multiple account compromises
- Password managers help users maintain strong and unique credentials
- MFA provides an additional layer of protection against unauthorized access
- Security awareness and proper password practices are important components of an organization's overall security posture

## 6. Additional Defensive Recommendations

Based on the concepts explored in this room, organizations should consider implementing the following controls:

1. Enforce strong password policies that prioritize length and discourage predictable passwords
2. Enable MFA for user accounts, particularly privileged and administrative accounts
3. Encourage the use of approved password managers
4. Monitor authentication logs for repeated failed login attempts and suspicious login patterns
5. Implement rate limiting and appropriate account lockout protections
6. Screen new passwords against known compromised-password lists
7. Provide regular security awareness training to reduce credential-related risks

## 7. Conclusion

TryHackMe's Day 2 Advent of Cyber challenge provided practical insight into password security, common credential-based attacks, and defensive authentication practices.

The interactive PassSec challenges helped reinforce how attackers exploit weak passwords, personal information, and credential reuse.

This exercise strengthened my understanding of authentication security and the importance of implementing layered defensive controls to protect user accounts and organizational systems.

---

**Room Status:** Completed  
**Event:** TryHackMe Advent of Cyber 2026  
**Day:** 2 – Password Security

*Part of my ongoing TryHackMe Advent of Cyber 2026 learning journey.*
