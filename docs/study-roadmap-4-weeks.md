# SY0-801 4-Week Study Roadmap

A practical plan for preparing for CompTIA Security+ V8 (SY0-801) in four weeks. It splits study time roughly by the official domain weights and pairs concept review with daily spaced repetition.

[Back to README](../README.md) · [Quick-reference tables](quick-reference-tables.md) · [Sample flashcards](sample-flashcards.md)

---

## Before you start

- **Download the official SY0-801 exam objectives** from CompTIA and use them as your checklist. Tick off each objective as you can explain it without notes.
- **Pick a daily time budget.** This plan assumes about **1.5–2 hours per study day**, six days a week, with one lighter review day. If you have more or less time, keep the proportions and stretch or compress the calendar.
- **Set up spaced repetition.** Use any flashcard app that schedules reviews (for example Anki). Review due cards at the **start** of every session, before learning new material.
- **Keep a miss log.** Write down every concept you get wrong, with the domain. Your final week is built around this log.

### How the time is weighted

| Domain | Weight | Approx. share of the 4 weeks | Main days |
| --- | --- | --- | --- |
| 1. General Security Concepts | 16% | ~3 days | Week 1, Days 1–3 |
| 2. Threats, Vulnerabilities, and Attacks | 24% | ~5 days | Week 1, Days 4–6 and Week 2, Days 1–2 |
| 3. Security Architecture | 19% | ~4 days | Week 2, Days 3–6 |
| 4. Security Operations | 27% | ~6 days | Week 3, Days 1–6 |
| 5. Security Program Management and Oversight | 14% | ~3 days | Week 4, Days 1–3 |
| Mixed review and practice | — | ~3 days | Week 4, Days 4–6, plus weekly review days |

Each week ends with a lighter **review day** for catching up and clearing due flashcards.

### Daily session template (about 90–120 minutes)

| Block | Time | What to do |
| --- | --- | --- |
| 1. Spaced review | 15–25 min | Review all due flashcards. Say the answer before revealing it. |
| 2. Concept study | 40–60 min | Read or watch the day's topics; take short notes in your own words. |
| 3. Active recall | 15–20 min | Close your notes and write or explain what you learned. Use the [sample flashcards](sample-flashcards.md) for that domain. |
| 4. New cards and miss log | 10–15 min | Add cards for anything you could not recall; update your miss log. |

---

## Week 1 · Foundations and threats (Domains 1 and 2)

| Day | Focus | Study tasks | Recall practice |
| --- | --- | --- | --- |
| 1 | Domain 1: controls and core principles | Control categories (technical, managerial, operational, physical) and functional types (preventive, deterrent, detective, corrective, compensating, directive); CIA triad, non-repudiation, AAA | Domain 1 cards, prompt 1 |
| 2 | Domain 1: Zero Trust and change management | Zero Trust principles and components (policy engine, policy administrator, policy enforcement point); change management: approval, impact analysis, testing, backout plan, maintenance window, documentation | Domain 1 cards, prompt 2 |
| 3 | Domain 1: cryptography and PKI | Symmetric vs. asymmetric, hashing, salting, digital signatures, key exchange and PFS, certificates, CRL/OCSP, TPM vs. HSM | [Cryptography table](quick-reference-tables.md#1-cryptography-comparison), prompt 3 |
| 4 | Domain 2: threat actors and attack surfaces | Threat actor types, motivations, and capabilities; attack vectors; attack surfaces including supply chain and LLMs (Objective 2.4) | Domain 2 cards |
| 5 | Domain 2: malware, social engineering, credential attacks | Malware types; phishing, vishing, smishing, pretexting, and deepfakes (Objective 2.5); password spraying vs. credential stuffing vs. brute force | Prompt 4 |
| 6 | Domain 2: application, network, and AI attacks | Injection, XSS, CSRF, SSRF, on-path attacks, DoS/DDoS, wireless attacks; then the AI security risks in **Objective 2.6** | Prompts 5–6, [AI risks table](quick-reference-tables.md#5-ai-security-risks-objective-26) |
| 7 | Review | Catch up on anything unfinished; review all due cards; re-explain Domains 1 and 2 from memory on one page each | Mixed Domain 1–2 cards |

**End-of-week check:** Can you classify a control by category and type from a scenario, and can you define each of the 13 AI topics in Objective 2.6?

---

## Week 2 · Finishing threats, then architecture (Domains 2 and 3)

| Day | Focus | Study tasks | Recall practice |
| --- | --- | --- | --- |
| 1 | Domain 2: vulnerabilities | Vulnerability types (application, OS, hardware, virtualization, cloud, supply chain, misconfiguration); zero-day; race conditions; indicators of compromise | Domain 2 cards |
| 2 | Domain 2: mitigation techniques | Segmentation, isolation, patching, hardening, allowlisting, monitoring, and compensating controls for unpatchable systems | Review Domain 2 miss log |
| 3 | Domain 3: architecture models | Cloud service and deployment models, shared responsibility, on-premises, hybrid, virtualization and containers, OT/ICS/SCADA priorities (safety and availability) | Prompt 7 |
| 4 | Domain 3: infrastructure and segmentation | Screened subnets, microsegmentation, jump servers, proxies, secure protocols and ports, secure network design | Prompt 9, [ports table](quick-reference-tables.md#2-common-secure-ports-and-protocols) |
| 5 | Domain 3: data protection | Data types and classification, data states (at rest, in transit, in use), encryption, tokenization, masking, data sovereignty and geographic restrictions | Cryptography and data rows in the tables |
| 6 | Domain 3: resilience and recovery | High availability, backups (full, incremental, differential, snapshots), the 3-2-1 backup idea, DR sites (hot, warm, cold), RPO, RTO, MTTR, MTBF, testing recovery plans | Prompt 8 |
| 7 | Review | Review all due cards; redo any Domain 2 or 3 prompts you missed; update the miss log | Mixed Domain 1–3 cards |

**End-of-week check:** Can you explain who is responsible for what in IaaS, PaaS, and SaaS, and can you choose a backup type or DR site from RPO and RTO requirements?

---

## Week 3 · Security operations (Domain 4, the largest domain)

| Day | Focus | Study tasks | Recall practice |
| --- | --- | --- | --- |
| 1 | Hardening and baselines | Secure baselines, configuration management, hardening workstations, servers, mobile devices, and network devices; wireless security settings | Domain 4 cards |
| 2 | Asset management and secure hardware/software | Asset inventory, acquisition, assignment, monitoring, disposal and sanitization; secure software development and deployment concepts | Domain 4 cards |
| 3 | Vulnerability management | Scan types (credentialed vs. non-credentialed), CVSS, prioritizing by exposure and asset criticality, remediation, validation rescans, reporting | Domain 4 cards |
| 4 | Monitoring and alerting | SIEM, SOAR, EDR/XDR, IDS vs. IPS, WAF, DLP, file integrity monitoring, NetFlow vs. PCAP, alert tuning and false positives | Prompt 10 |
| 5 | Identity, access, and automation | IAM lifecycle, MFA factors, federation (SAML, OAuth 2.0, OIDC), FIDO2, PAM and just-in-time access; automation and orchestration, including AI capabilities and guardrails (Objective 4.6) | Prompt 11, [Zero Trust and IAM tables](quick-reference-tables.md#4-zero-trust-and-iam-controls) |
| 6 | Incident response and forensics | Incident response phases, containment choices, order of volatility, chain of custody, legal hold, evidence integrity | Prompt 12, [IR lifecycle table](quick-reference-tables.md#3-incident-response-lifecycle) |
| 7 | Review | Review all due cards; write the incident response phases from memory; revisit Domain 4 misses | Mixed Domain 1–4 cards |

**End-of-week check:** Given a scenario, can you pick the right monitoring tool, the right federation protocol, and the right incident response phase?

---

## Week 4 · Oversight, then mixed review (Domain 5 and all domains)

| Day | Focus | Study tasks | Recall practice |
| --- | --- | --- | --- |
| 1 | Domain 5: governance and risk | Policies, standards, procedures, guidelines; governance structures; risk identification, assessment (qualitative vs. quantitative), SLE/ARO/ALE, risk responses (mitigate, transfer, avoid, accept), risk registers | Prompt 13 |
| 2 | Domain 5: third-party risk and compliance | Vendor assessment, due diligence, agreements (SLA, MOU, NDA, MSA, BPA, SOW); compliance reporting; privacy concepts, data roles, and regulations | Prompt 14 |
| 3 | Domain 5: audits, testing, and awareness | Internal and external audits, assessments, penetration testing types and rules of engagement; security awareness programs and measuring their effectiveness | Prompt 15 |
| 4 | Mixed review: Domains 1 and 2 | Work through your miss log for Domains 1 and 2; redo the comparison tables from memory | All Domain 1–2 cards |
| 5 | Mixed review: Domains 3, 4, and 5 | Work through your miss log for Domains 3–5; practice explaining tool and protocol choices in scenarios | All Domain 3–5 cards |
| 6 | Full practice and final check | Take a timed practice test from a reputable source under exam conditions (up to 90 questions in 90 minutes); tag every miss by domain; review the official objectives checklist for gaps | All due cards |
| 7 | Light review | Skim the [quick-reference tables](quick-reference-tables.md), review remaining misses, and rest before exam day | Light review only |

**End-of-week check:** Every objective on the official list is ticked, and your miss log contains only items you have since re-answered correctly.

---

## Spaced repetition tips

- **Review every day, even on busy days.** Ten minutes of due cards keeps memories from fading.
- **Make cards that ask one thing.** "RPO vs. RTO: which drives backup frequency?" is better than "Explain disaster recovery."
- **Write cards for contrasts.** Most confusion comes from similar terms, so make cards that force you to choose between them.
- **Turn misses into cards.** Every item in your miss log should become a card or a short note you revisit.
- **Don't just recognize answers.** If you can only pick the right answer from options, practice recalling it with no options.

---

## Free practice resources

- [Interactive SY0-801 study hub](https://certatlas.apps.grok.bot/security-plus-sy0-801.html): free sample flashcards and reference tables in your browser
- [90 free SY0-801 cards on AnkiWeb](https://ankiweb.net/shared/info/1077456422)
- [Free sample on Gumroad](https://certatlas.gumroad.com/l/sy0-801-sample): 8-page PDF quick atlas, 90 Anki cards, and CSV ($0+, pay what you want)

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by CompTIA, Inc. "CompTIA" and "Security+" are registered trademarks of CompTIA, Inc. Original study content only; no exam dumps or recalled exam questions, and no guarantee of passing.*
