# SY0-801 Sample Flashcards: 15 Active-Recall Prompts

Fifteen original recall prompts for CompTIA Security+ V8 (SY0-801), three for each domain. Read the question, answer it in your own words (out loud or on paper), then click **Show answer** to check yourself. Mark any prompt you missed and come back to it the next day.

These are study prompts written for this guide. They are **not** exam questions.

[Back to README](../README.md) · [Quick-reference tables](quick-reference-tables.md) · [4-week roadmap](study-roadmap-4-weeks.md)

---

## Domain 1 · General Security Concepts (16%)

### 1. Control categories vs. control types

What are the four **categories** of security controls, and what are the six **functional types**?

<details>
<summary>Show answer</summary>

**Categories:** technical, managerial, operational, physical.

**Functional types:** preventive, deterrent, detective, corrective, compensating, directive.

A single control can belong to one category and one or more types. For example, a security camera is a *physical* control that is mainly *detective* (and can also *deter*).

</details>

### 2. Change management

Before a production change is approved, which change management elements should be documented, and why does each matter?

<details>
<summary>Show answer</summary>

- **Change request and approval** (often by a change advisory board): makes sure the change is authorized and reviewed.
- **Impact analysis:** identifies affected systems, users, and security controls.
- **Testing or sandbox results:** shows the change works and does not weaken security.
- **Backout (rollback) plan:** lets the team undo the change quickly if it fails.
- **Maintenance window:** limits disruption to users and operations.
- **Documentation updates after deployment:** keeps diagrams, procedures, and asset records accurate.

Emergency changes may use expedited approval, but they still need a rollback plan and a review afterward.

</details>

### 3. TPM vs. HSM

How does a TPM differ from an HSM, and when would you use each?

<details>
<summary>Show answer</summary>

A **TPM** is a chip on an individual device's motherboard. It stores that device's keys, supports disk encryption such as BitLocker, and records boot measurements.

An **HSM** is a tamper-resistant appliance, card, or cloud service that manages keys for many systems, such as certificate authority root keys or payment keys, and performs high-volume cryptographic operations.

Use a TPM to protect one endpoint; use an HSM to protect enterprise or organization-wide keys.

</details>

---

## Domain 2 · Threats, Vulnerabilities, and Attacks (24%)

### 4. Password attacks

How do password spraying, credential stuffing, and brute force differ?

<details>
<summary>Show answer</summary>

- **Password spraying:** tries a few common passwords against many accounts, which helps avoid account lockouts.
- **Credential stuffing:** reuses username and password pairs leaked from another service, relying on password reuse.
- **Brute force:** tries many passwords against one account.

Mitigations include MFA (ideally phishing-resistant), lockout and throttling policies, blocking known-breached passwords, and monitoring for unusual login patterns.

</details>

### 5. SSRF

A web application has a feature that fetches an image from a URL the user supplies. An attacker supplies a URL pointing to the cloud instance metadata service. What attack is this, and how can it be mitigated?

<details>
<summary>Show answer</summary>

This is **server-side request forgery (SSRF)**. The attacker makes the server send requests to destinations the attacker cannot reach directly, such as internal services or cloud metadata endpoints that may expose temporary credentials.

Mitigations include allowlisting permitted destinations, blocking requests to internal and link-local addresses, requiring session-based metadata access (such as IMDSv2 on AWS), validating and normalizing URLs, and restricting outbound network access from the server.

</details>

### 6. AI security risks (Objective 2.6)

What is the difference between **prompt injection**, **jailbreaking**, and **evasion** in AI systems?

<details>
<summary>Show answer</summary>

- **Prompt injection:** input crafted to override the model's instructions, either typed directly by a user or hidden in content the model reads (indirect).
- **Jailbreaking:** prompts designed specifically to get past a model's safety restrictions.
- **Evasion:** input crafted at inference time so that a model misclassifies it, for example malware modified to be labeled benign by an ML detector.

Prompt injection and jailbreaking target the instructions or guardrails of a generative model; evasion targets the classification decision of a model.

</details>

---

## Domain 3 · Security Architecture (19%)

### 7. Shared responsibility

In the cloud shared responsibility model, what does the customer remain responsible for in IaaS, PaaS, and SaaS?

<details>
<summary>Show answer</summary>

- **IaaS:** the customer manages the guest operating system, patching, applications, virtual network configuration, identity and access, and data.
- **PaaS:** the provider manages the operating system and runtime; the customer manages application code, configuration, identity and access, and data.
- **SaaS:** the provider manages most of the stack; the customer still owns its data, user accounts and MFA, access permissions, and tenant configuration.

Across all models, the customer is responsible for its data and for managing who can access it.

</details>

### 8. RPO vs. RTO

Explain RPO and RTO, and say which one mainly drives backup frequency and which one mainly drives the choice of disaster recovery site.

<details>
<summary>Show answer</summary>

- **RPO (recovery point objective):** the maximum acceptable amount of data loss measured in time. It mainly drives **how often backups or replication run**.
- **RTO (recovery time objective):** the maximum acceptable downtime before service is restored. It mainly drives **the disaster recovery site tier** (hot, warm, or cold) and recovery procedures.

A one-hour RPO means backups or replication must capture data at least every hour; a four-hour RTO means service must be back within four hours.

</details>

### 9. Segmentation

What is the difference between a screened subnet (DMZ) and microsegmentation?

<details>
<summary>Show answer</summary>

A **screened subnet (DMZ)** is a buffer zone between the internet and the internal network where public-facing servers such as web or mail servers are placed, so a compromise there does not directly expose the internal LAN.

**Microsegmentation** divides the internal network into small, isolated zones, often down to individual workloads, with policies controlling traffic between them. Its main goal is to limit **east-west lateral movement** inside the network.

</details>

---

## Domain 4 · Security Operations (27%)

### 10. Security tooling

Match each need to the right tool: (a) correlate logs from many sources and alert on multi-step attacks, (b) detect suspicious behavior on a laptop and isolate it, (c) automate repetitive alert triage with playbooks, (d) protect a public web application from SQL injection.

<details>
<summary>Show answer</summary>

- (a) **SIEM**: centralized log aggregation, normalization, correlation, and alerting.
- (b) **EDR**: endpoint behavioral detection, investigation, and host isolation.
- (c) **SOAR**: automated playbooks that enrich, triage, and respond to alerts.
- (d) **WAF**: inspects HTTP/HTTPS traffic for web application attacks and can provide virtual patching.

</details>

### 11. SAML, OAuth, and OIDC

Which of SAML, OAuth 2.0, and OpenID Connect is about delegated authorization rather than authentication, and what does each of the other two do?

<details>
<summary>Show answer</summary>

**OAuth 2.0** is about **delegated authorization**. It issues scoped access tokens so an application can act on a user's behalf without receiving the user's password.

**SAML 2.0** uses signed XML assertions from an identity provider to a service provider and is common for workforce single sign-on to enterprise SaaS applications.

**OpenID Connect** is an authentication layer on top of OAuth 2.0 that adds a signed ID token (JWT), commonly used for "Sign in with..." logins.

</details>

### 12. Incident response and evidence

During containment of a suspected compromise, a technician wants to power off the affected laptop immediately. What evidence could be lost, and what does the order of volatility say to collect first?

<details>
<summary>Show answer</summary>

Powering off loses **volatile evidence** such as memory contents, running processes, network connections, and encryption keys held in RAM.

The **order of volatility** says to collect the most volatile data first: CPU registers and cache, then RAM, then network state and running processes, then disk, then remote logs and backups. Evidence should be hashed, and chain of custody documented.

</details>

---

## Domain 5 · Security Program Management and Oversight (14%)

### 13. Risk calculations

Define SLE, ARO, and ALE, and calculate the ALE if a server worth $20,000 would lose 50% of its value in a single incident expected to happen once every four years.

<details>
<summary>Show answer</summary>

- **SLE (single loss expectancy)** = asset value × exposure factor
- **ARO (annualized rate of occurrence)** = expected incidents per year
- **ALE (annualized loss expectancy)** = SLE × ARO

Calculation: SLE = $20,000 × 0.5 = $10,000. ARO = 1/4 = 0.25. **ALE = $10,000 × 0.25 = $2,500 per year.**

</details>

### 14. Third-party agreements

What is the difference between an SLA, an MOU, an NDA, and an MSA?

<details>
<summary>Show answer</summary>

- **SLA (service level agreement):** defines expected service levels, such as uptime and response times, and often remedies if they are missed.
- **MOU (memorandum of understanding):** expresses an intent to work together; usually less formal and often not legally binding.
- **NDA (non-disclosure agreement):** requires parties to keep shared confidential information secret.
- **MSA (master service agreement):** sets the general terms that govern an ongoing relationship, with specific work defined in separate statements of work.

</details>

### 15. Audits and assessments

How do an internal audit, an external audit, and a penetration test differ in purpose?

<details>
<summary>Show answer</summary>

- **Internal audit:** performed by the organization's own independent audit function to check that controls and policies are followed.
- **External audit:** performed by an independent outside party, often for compliance, certification, or customer assurance.
- **Penetration test:** an authorized, simulated attack that tries to exploit weaknesses to show real-world impact. It requires agreed rules of engagement and written authorization beforehand.

Audits assess whether controls exist and operate as intended; penetration tests actively try to break through them.

</details>

---

## Keep practicing

- Flip more free sample cards and browse reference tables on the [interactive SY0-801 study hub](https://certatlas.apps.grok.bot/security-plus-sy0-801.html).
- Get the 90-card free sample deck on [AnkiWeb](https://ankiweb.net/shared/info/1077456422) or download the [free sample on Gumroad](https://certatlas.gumroad.com/l/sy0-801-sample) (8-page PDF, 90 Anki cards, and CSV).
- Follow the [4-week roadmap](study-roadmap-4-weeks.md) to schedule reviews.

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by CompTIA, Inc. "CompTIA" and "Security+" are registered trademarks of CompTIA, Inc. Original study prompts only; no exam dumps or recalled exam questions, and no guarantee of passing.*
