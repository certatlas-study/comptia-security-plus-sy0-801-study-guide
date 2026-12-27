# SY0-801 Quick-Reference Tables

Scannable comparison tables for the CompTIA Security+ V8 (SY0-801) exam. Use them for review, not as a substitute for the official objectives. Objective numbers are given where they help you find the topic in the official document.

[Back to README](../README.md) · [Sample flashcards](sample-flashcards.md) · [4-week roadmap](study-roadmap-4-weeks.md)

---

## 1. Cryptography comparison

### Symmetric vs. asymmetric vs. hashing

| Property | Symmetric encryption | Asymmetric encryption | Hashing |
| --- | --- | --- | --- |
| Keys | One shared secret key | Public/private key pair | No key (except HMAC, which uses a secret key) |
| Speed | Fast, suited to bulk data | Slow, suited to small amounts of data | Fast |
| Main security goals | Confidentiality (with AEAD modes, also integrity) | Key exchange, digital signatures, identity | Integrity; password storage (with salt and a slow algorithm) |
| Common examples | AES-256, ChaCha20 | RSA, ECC, Diffie-Hellman / ECDHE | SHA-256, SHA-3; bcrypt, Argon2, PBKDF2 for passwords |
| Typical exam trigger | "Encrypt a large database or disk" | "Exchange keys securely" or "prove who signed it" | "Verify a download was not altered" |

### Key concepts

| Concept | What it means | Remember |
| --- | --- | --- |
| Digital signature | Sender hashes the message and signs the hash with the **sender's private key**; the receiver verifies with the **sender's public key** | Provides integrity, authentication, and non-repudiation. It does **not** encrypt the message. |
| Perfect forward secrecy (PFS) | Each session uses temporary (ephemeral) keys, so stealing a long-term private key later does not decrypt past sessions | Enabled by ephemeral Diffie-Hellman (DHE/ECDHE) |
| Salting | Adding a unique random value to each password before hashing | Defeats rainbow tables and hides identical passwords |
| Key stretching | Running a password through many iterations of a slow function | Slows down brute-force attacks on stolen hashes |
| HMAC | Hash combined with a secret key | Integrity **and** authenticity of a message |
| Collision | Two different inputs producing the same hash | Why older hashes such as MD5 and SHA-1 are deprecated for security use |
| Tokenization | Replacing sensitive data with a random token mapped in a secure vault | Often used to reduce PCI DSS scope |
| Data masking | Hiding part of a value, e.g. `****1234` | Protects display and test data; the original may still exist |

### Key storage hardware

| | TPM (Trusted Platform Module) | HSM (Hardware Security Module) |
| --- | --- | --- |
| Form | Chip on a device's motherboard | Dedicated appliance, card, or cloud service |
| Scope | One device | Many systems across an organization |
| Typical use | Disk encryption keys (e.g. BitLocker), measured boot, device identity | Certificate authority root keys, payment keys, high-volume cryptographic operations |

### Certificates and revocation

| Term | Meaning |
| --- | --- |
| PKI | The system of certificate authorities, certificates, and policies that binds public keys to identities |
| CA / RA | Certificate authority issues and signs certificates; registration authority verifies identity requests |
| CRL | Certificate revocation list downloaded from the CA; can be large and slightly out of date |
| OCSP | Online check of a single certificate's status with the CA |
| OCSP stapling | The web server attaches a recent, signed OCSP response to the TLS handshake, which improves privacy and speed |
| CSR | Certificate signing request sent to a CA |
| Wildcard certificate | Covers one level of subdomains, e.g. `*.example.com` |
| Self-signed certificate | Signed by its own key; fine for internal testing, not trusted publicly |

---

## 2. Common secure ports and protocols

| Protocol | Port(s) | Replaces / secures | Notes |
| --- | --- | --- | --- |
| SSH, SFTP, SCP | TCP 22 | Telnet (TCP 23), FTP (TCP 20/21) | Encrypted remote administration and file transfer; prefer key-based authentication |
| FTPS | TCP 990 (implicit) or 21 (explicit) | Plain FTP | FTP protected by TLS |
| DNS | UDP/TCP 53 | — | Plain DNS is unencrypted |
| DNS over TLS (DoT) | TCP 853 | Plain DNS | Encrypts DNS queries |
| DNS over HTTPS (DoH) | TCP 443 | Plain DNS | DNS queries inside HTTPS |
| DNSSEC | UDP/TCP 53 | — | **Signs** DNS records for integrity and authenticity; does not encrypt them |
| Kerberos | TCP/UDP 88 | NTLM (legacy) | Ticket-based authentication; needs synchronized clocks |
| HTTP / HTTPS | TCP 80 / TCP 443 | HTTP | HTTPS uses TLS |
| SMTPS | TCP 465 (implicit TLS) or 587 (STARTTLS) | SMTP 25 | Encrypted mail submission |
| IMAPS | TCP 993 | IMAP 143 | Encrypted mail retrieval |
| POP3S | TCP 995 | POP3 110 | Encrypted mail retrieval |
| LDAP / LDAPS | TCP 389 / TCP 636 | LDAP | LDAPS encrypts directory queries |
| SMB | TCP 445 | SMBv1 | Disable SMBv1; block 445 at the internet perimeter |
| RDP | TCP 3389 | — | Do not expose directly to the internet; use a VPN or jump host |
| SNMP | UDP 161 (queries), 162 (traps) | SNMPv1/v2c | SNMPv3 adds authentication and encryption |
| Syslog | UDP 514 / TCP 6514 (TLS) | Plain syslog | Use TLS for tamper-resistant log shipping |
| NTP | UDP 123 | — | Time sync matters for logs, Kerberos, and certificates |
| RADIUS | UDP 1812 (authentication), 1813 (accounting) | Local device accounts | Common for Wi-Fi and VPN; encrypts only the password |
| TACACS+ | TCP 49 | Local device accounts | Common for network device administration; encrypts the whole packet |
| IPsec | UDP 500 (IKE), UDP 4500 (NAT-T) | PPTP | ESP provides encryption and integrity; AH provides integrity only |
| DHCP | UDP 67/68 | — | Watch for rogue DHCP servers |

### Quick contrasts

- **DNSSEC vs. DoH/DoT:** DNSSEC protects *integrity* (records are genuine); DoH and DoT protect *confidentiality* (queries cannot be read).
- **Tunnel mode vs. transport mode (IPsec):** Tunnel mode protects the whole original packet and is typical for site-to-site VPNs; transport mode protects only the payload and is typical host-to-host.
- **RADIUS vs. TACACS+:** RADIUS combines authentication and authorization and is common for network access; TACACS+ separates authentication, authorization, and accounting and is common for device administration.

---

## 3. Incident response lifecycle

The phases below follow the widely taught NIST SP 800-61 incident handling model. NIST SP 800-61 Revision 3 (2025) reorganizes incident response around the NIST CSF 2.0 functions, but the phase names remain common in study material and exam scenarios.

| Phase | Goal | Typical activities | Common mistake to avoid |
| --- | --- | --- | --- |
| 1. Preparation | Be ready before anything happens | Incident response plan and playbooks, trained team, contact list, logging and monitoring, jump bag, tabletop exercises | Treating preparation as a one-time document instead of an ongoing program |
| 2. Detection and analysis | Confirm whether an incident occurred and understand it | Triage alerts, validate indicators of compromise (IoCs) and attack (IoAs), determine scope, severity, and affected assets, start documentation | Declaring an incident closed as a false positive without checking scope |
| 3. Containment | Stop the incident from spreading | Isolate hosts or VLANs, block command-and-control traffic, disable compromised accounts, **preserve volatile evidence** such as RAM | Wiping or rebooting a system before collecting volatile evidence |
| 4. Eradication | Remove the cause | Remove malware, backdoors, and persistence, patch the root-cause vulnerability, reset compromised credentials | Removing malware but leaving the entry point open |
| 5. Recovery | Return to normal operations safely | Restore from known-clean backups, rebuild or reimage, validate systems, monitor closely for reinfection | Restoring from a backup taken after the compromise began |
| 6. Lessons learned | Improve for next time | Post-incident review (often blameless), root-cause report, update playbooks, controls, and training | Skipping the review once systems are back up |

### Digital forensics essentials

| Topic | Key point |
| --- | --- |
| Order of volatility | Collect the most volatile data first: CPU registers and cache → RAM → network state and running processes → disk → remote logs and backups |
| Chain of custody | Document who collected, handled, transferred, and stored each piece of evidence, and when |
| Integrity | Hash forensic images (e.g. SHA-256) and work on copies, not originals |
| Legal hold | Preserve relevant data and pause routine deletion when litigation or investigation requires it |
| NetFlow vs. PCAP | NetFlow records connection metadata (who, where, how much); PCAP records full packet contents |

---

## 4. Zero Trust and IAM controls

### Zero Trust architecture (NIST SP 800-207)

| Component | Plane | Role |
| --- | --- | --- |
| Policy engine (PE) | Control plane | Decides whether to grant access using identity, device posture, and risk signals |
| Policy administrator (PA) | Control plane | Establishes or shuts down the connection between subject and resource based on the PE decision |
| Policy enforcement point (PEP) | Data plane | Sits in the path of actual traffic and enforces the decision (allow, monitor, terminate) |

**Core idea:** never trust implicitly based on network location. Authenticate and authorize every access request, apply least privilege, and keep evaluating.

| Related term | Meaning |
| --- | --- |
| Implicit trust zone | The area behind a PEP where traffic is treated as trusted; Zero Trust aims to shrink it to the minimum |
| Microsegmentation | Dividing networks into small zones so workloads are isolated and lateral movement is limited |
| ZTNA | Zero Trust Network Access: per-application, identity- and posture-based access instead of broad network access |
| SASE / SSE | Cloud-delivered security combining networking (SASE includes SD-WAN) with services such as ZTNA, secure web gateway, CASB, and firewall-as-a-service |

### AAA

| Step | Question answered | Example |
| --- | --- | --- |
| Authentication | Who are you? | Password plus a FIDO2 security key |
| Authorization | What are you allowed to do? | Role grants read-only access to a database |
| Accounting | What did you do? | Logs of logins, commands, and session length |

### Access control models

| Model | Who decides access | Typical use |
| --- | --- | --- |
| RBAC (role-based) | Permissions assigned to job roles | Most enterprise environments |
| ABAC (attribute-based) | Rules using user, resource, and context attributes (time, location, device) | Dynamic, Zero Trust-style cloud access |
| MAC (mandatory) | System-enforced labels and clearances | Military and government systems |
| DAC (discretionary) | The resource owner sets permissions | File system ACLs such as NTFS |

### Federation and authentication protocols

| Protocol | Format | Purpose | Typical scenario |
| --- | --- | --- | --- |
| SAML 2.0 | XML | Authentication and authorization assertions between an identity provider and a service provider | Workforce single sign-on to enterprise SaaS apps |
| OAuth 2.0 | JSON tokens | **Delegated authorization**: lets an app act on a user's behalf with limited scope | "Allow this app to read your calendar" |
| OpenID Connect (OIDC) | JWT ID token | **Authentication** layer built on top of OAuth 2.0 | "Sign in with..." buttons on web and mobile apps |
| FIDO2 / WebAuthn | Public-key challenge-response bound to the site's origin | Phishing-resistant authentication (passkeys, security keys) | Stopping adversary-in-the-middle phishing proxies |

### Privileged access

| Control | What it does |
| --- | --- |
| PAM (privileged access management) | Vaults privileged credentials, controls checkout, and records sessions |
| Just-in-time (JIT) access | Grants elevated rights only when needed and for a limited time |
| Least privilege | Gives each user, service, or process only the access required for its task |
| Separation of duties | Splits critical tasks so no single person can complete a sensitive action alone |

---

## 5. AI security risks (Objective 2.6)

Objective 2.6 asks you to *summarize* threats and vulnerabilities associated with AI usage. Learn to define each term and tell similar terms apart.

| Concept | What it means | Example or contrast |
| --- | --- | --- |
| Prompt injection | Input crafted to override the model's instructions | **Direct:** the user types the malicious instruction. **Indirect:** the instruction is hidden in a web page, email, or document the AI reads. |
| Jailbreaking | Prompts designed to bypass a model's safety restrictions | Related to prompt injection, but the goal is specifically to defeat safety guardrails |
| Poisoning | Tampering with training or fine-tuning data so the model learns the wrong behavior | Mislabeled samples planted in a public dataset used for fine-tuning |
| Model manipulation | Altering a model's behavior or parameters after training | Tampering with stored model weights or a model file in the supply chain |
| Evasion | Crafting input at inference time so a model misclassifies it | Malware modified slightly so an ML-based detector labels it benign |
| Data loss | Sensitive data leaving through prompts, outputs, logs, or integrations | Employees pasting source code or customer records into an unapproved public chatbot |
| Privacy | Exposure of personal data through training data, prompts, or model responses | A model revealing personal details that appeared in its training data |
| Hallucinations | Confident output that is false | An AI coding assistant inventing a package name that attackers then register with malware |
| Bias | Systematically skewed results caused by skewed data or design | A screening model that consistently disadvantages one group |
| Explainability | Whether people can understand why a model produced an output | Needed for audits, accountability, and investigating AI-related incidents |
| Ethical considerations | Fairness, accountability, transparency, and appropriate use of AI | Deciding when a human must review an AI decision that affects people |
| Session hijacking | Taking over an authenticated AI session or its tokens | Stealing a session token to read another user's AI chat history |
| Code execution | A model or agent running code, or its output being executed, in a way an attacker can influence | AI-generated code run automatically without review, or an agent with tool access executing attacker-supplied commands |

### Where else AI appears in SY0-801

| Objective | AI topic |
| --- | --- |
| 2.4 Vulnerabilities and attack surfaces | Large language models (LLMs) as an attack surface |
| 2.5 Indicators of malicious activity | Deepfakes as part of social engineering |
| 4.6 Automation and orchestration | AI capabilities (agentic, chatbot, predictive analysis, AI-augmented baselines) and guardrails |

### Common AI risk mitigations

| Risk | Mitigations |
| --- | --- |
| Sensitive data in public AI tools (shadow AI) | AI acceptable use policy, DLP or CASB controls on unsanctioned AI services, approved enterprise AI with suitable data-retention terms |
| Prompt injection and excessive agency | Treat model input and retrieved content as untrusted, give agents least-privilege tool access, require human approval for high-impact actions |
| Hallucinated or insecure output | Human review, software composition analysis and code scanning, verify packages and links before use |
| Poisoning and model manipulation | Trusted data sources, dataset validation, model integrity checks and signing, access control on model artifacts |

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by CompTIA, Inc. "CompTIA" and "Security+" are registered trademarks of CompTIA, Inc. Original study content only; no exam dumps or recalled exam questions, and no guarantee of passing.*
