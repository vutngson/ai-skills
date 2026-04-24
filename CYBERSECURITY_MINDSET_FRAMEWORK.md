# Cybersecurity Mindset & Techniques Framework

**Synthesized from 24 cybersecurity books - Comprehensive Reference for Threat Modeling & Security Review**

---

## Core Security Mindset

### 1. **Layered Threat Perspective**
Security is NOT about preventing all attacks - it's about understanding threats and layering defenses strategically.

- **Asset-Based Thinking**: Start with what you're protecting (data, systems, people, reputation)
- **Attacker-Based Thinking**: Understand motivations, capabilities, and constraints of potential attackers
- **Control-Based Thinking**: Recognize that no single control is perfect; defense in depth matters

### 2. **Human Factor is Primary**
Technology fails because humans misuse it, misconfigure it, or trust it too much.

- **Social Engineering**: The easiest path often bypasses technology entirely
- **User Behavior**: People naturally seek convenience; security adds friction
- **Organizational Culture**: Security is ultimately a human/process problem, not just technical

### 3. **Risk, Not Perfection**
Cannot eliminate all risk - must intelligently accept and manage risk based on business context.

- **Threat Actors**: Not all threats are equally likely or dangerous
- **Cost-Benefit**: Security measures must be proportional to what's being protected
- **Acceptance**: Some risks are acceptable; others must be mitigated, avoided, or transferred

---

## Threat Modeling Frameworks

### **STRIDE** (Microsoft - Threat Categories)
- **S**poofing: Pretending to be someone/something else
- **T**ampering: Modifying something on disk/network/memory
- **R**epudiation: Denying responsibility for actions
- **I**nformation Disclosure: Exposing sensitive information
- **D**enial of Service: Making system unavailable
- **E**levation of Privilege: Gaining higher access than authorized

### **PASTA** (Process for Attack Simulation & Threat Analysis)
- Identify assets worth protecting
- Map attack surface
- Define threat scenarios
- Identify vulnerabilities
- Create countermeasure strategies
- Validate with testing

### **Asset-Based Approach**
1. **Identify Assets**: Data, systems, people, reputation, physical items
2. **Asset Classification**: What's critical? What's sensitive?
3. **Asset Ownership**: Who's responsible?
4. **Asset Threats**: What can go wrong with each asset?

### **Attacker-Based Approach**
1. **Threat Actors**: Nation states, cybercriminals, insiders, activists, script kiddies
2. **Motivation**: Financial gain, espionage, disruption, revenge, curiosity
3. **Capability**: What tools/skills do they have?
4. **Constraints**: What limits do they face? (Time, budget, detectability)

---

## Attack Vector Categories

### **Technical Attacks**

#### Network-Based
- **Protocol Exploitation**: DNS, BGP, routing protocol vulnerabilities
- **Man-in-the-Middle (MitM)**: Intercepting communications
- **DDoS**: Volumetric, protocol, application-layer attacks
- **Wireless Attacks**: WEP/WPA cracking, rogue access points

#### Application-Level
- **Injection Attacks**: SQL injection, command injection, template injection
- **Cross-Site Issues**: XSS, CSRF, XXE
- **Authentication Bypass**: Weak credentials, session fixation, password reset flows
- **Authorization Flaws**: Privilege escalation, horizontal privilege escalation
- **Cryptography Failures**: Weak algorithms, poor implementation, key exposure

#### System-Level
- **Malware**: Trojans, worms, ransomware, rootkits, bootkits
- **Reverse Engineering**: Binary analysis to find vulnerabilities
- **Memory Attacks**: Buffer overflows, use-after-free, heap sprays
- **Firmware Attacks**: BIOS/UEFI attacks, supply chain compromise

#### Data-Focused
- **Data Extraction**: Exfiltration via covert channels, side channels
- **Data Manipulation**: Tampering with data integrity
- **Data Exposure**: Backup theft, cloud misconfiguration, database dumps
- **Forensics Evasion**: Anti-forensics, log deletion, timeline manipulation

### **Social Engineering Attacks**

#### Pretexting
- Building false scenarios (impersonation, fabricated emergencies)
- Pretending to be IT support, vendor, authority figure
- Creating plausible cover stories

#### Phishing/Spearphishing
- Email-based deception
- Targeted phishing with personal details
- Watering hole attacks (compromised legitimate sites)

#### Baiting
- Offering something attractive (free WiFi, USB sticks with "private data")
- Curiosity or greed as motivation

#### Quid Pro Quo
- Offering service/benefit in exchange for information
- "Can you help me?" manipulation

#### Manipulation Through Trust-Building
- Gradual trust escalation over time
- Establishing false relationships
- Exploiting reciprocity principle

#### Authority/Intimidation
- Creating false sense of urgency
- Impersonating authority figures
- Threats or intimidation tactics

### **Physical Attacks**

#### Environmental
- Eavesdropping (physical proximity)
- Dumpster diving (discarded materials)
- HVAC/utility penetration
- Climbing/defeating physical barriers

#### Credential-Based
- Shoulder surfing (watching passwords/PINs)
- Badge cloning/theft
- Lock picking
- Social engineering guards/employees

#### Hardware Attacks
- Device theft
- USB/peripheral attacks
- Supply chain compromise
- Hardware keyloggers/implants

---

## Security Design Principles

### **Prevention vs. Detection vs. Response**
- **Prevention**: Stop attacks before they succeed (firewalls, encryption)
- **Detection**: Identify when attacks are happening (IDS/IPS, monitoring)
- **Response**: Mitigate damage and recover (incident response, backups)
- **All three are necessary** - prevent what you can, detect what gets through, respond quickly

### **Defense in Depth**
- Multiple overlapping layers of controls
- No single point of failure
- Each layer defends against different attacks
- Example: Encryption + Access Control + Monitoring + Incident Response

### **Principle of Least Privilege**
- Users/processes get minimum permissions needed
- Time-limited elevated access
- Regular access reviews
- Privilege escalation detection

### **Fail Secure vs. Fail Open**
- **Fail Secure**: When system fails, default to denying access (safe but inconvenient)
- **Fail Open**: When system fails, default to allowing access (convenient but risky)
- Choose based on risk tolerance and business need

### **Security Through Obscurity Doesn't Work**
- Attackers often reverse engineer, social engineer, or buy information
- Never rely on secrecy of implementation as primary defense
- Use obscurity as *additional* layer only

### **Zero Trust Architecture**
- Never trust, always verify
- Assume breach mentality
- Verify every access, every time
- Monitor continuously

---

## Techniques by Use Case

### **For Building Threat Models**

1. **Data Flow Diagramming**
   - Entities (users, systems, data stores)
   - Flows (how data moves between entities)
   - Boundaries (trust boundaries, network boundaries)
   - Identify threats at each boundary

2. **Attack Trees/Attack Graphs**
   - Root goal: what attacker wants to achieve
   - Sub-goals: intermediate steps needed
   - Leaf nodes: atomic attacks
   - Helps identify all possible attack paths

3. **Threat Enumeration**
   - Use STRIDE/PASTA frameworks
   - Ask: "For each asset/system, what can go wrong?"
   - Be systematic; don't miss categories

4. **Threat Ranking**
   - Impact: How bad if this happens? (confidentiality, integrity, availability, business)
   - Likelihood: How probable? (attacker motivation, capability, opportunity)
   - Risk = Impact × Likelihood

5. **Mitigation Strategies**
   - Reduce Impact: Limit blast radius, quick detection
   - Reduce Likelihood: Technical controls, process controls
   - Accept: Document and monitor
   - Avoid: Don't do risky business

### **For Security Review (Existing System)**

1. **Architecture Review**
   - Understand system design
   - Identify critical components
   - Look for security by design (or lack thereof)
   - Check for defense in depth

2. **Trust Boundary Identification**
   - Where does untrusted input enter?
   - Where do different security contexts meet?
   - Where could attacker inject/intercept?

3. **Input Validation Assessment**
   - What input does system accept?
   - Is validation done on client, server, or both?
   - Are there bypass techniques?
   - Does validation match security requirements?

4. **Authentication & Authorization Review**
   - How are users verified?
   - How are permissions checked?
   - Can identities be spoofed?
   - Are permissions properly enforced?

5. **Encryption Assessment**
   - What's encrypted? (data at rest, in transit, in use)
   - What's NOT encrypted but should be?
   - Cryptographic strength? (key length, algorithm choice)
   - Key management? (generation, storage, rotation, destruction)

6. **Logging & Monitoring Review**
   - What events are logged?
   - Are logs tamper-proof?
   - Can important events be hidden?
   - Is there real-time alerting?

7. **Dependency Analysis**
   - What third-party components are used?
   - Are there known vulnerabilities?
   - Update frequency? (patching cycle)
   - Supply chain risks?

8. **Social Engineering Vulnerability Assessment**
   - Could attackers use phishing/pretexting?
   - Do processes allow credential sharing?
   - Is sensitive info accessible to physical intruders?
   - Do employees follow security policies?

### **For Implementation Guidance**

1. **Secure Coding Practices**
   - Input validation (whitelist, not blacklist)
   - Output encoding/escaping
   - Use safe APIs/libraries
   - Avoid dangerous functions (strcpy, eval)
   - Handle errors securely

2. **Configuration Hardening**
   - Disable unnecessary services
   - Remove default accounts/passwords
   - Set strong security policies
   - Enable logging/auditing
   - Remove development/debug features

3. **Access Control Implementation**
   - Role-based access control (RBAC)
   - Attribute-based access control (ABAC)
   - Default deny principle
   - Regular access reviews
   - Time-limited elevated access

4. **Cryptography Implementation**
   - Use proven algorithms (AES, SHA-256, RSA-2048+)
   - Never roll your own crypto
   - Generate keys securely
   - Protect key material (HSM, key vaults)
   - Rotate keys periodically

5. **Monitoring & Detection**
   - Log important events
   - Analyze patterns (baselines, anomalies)
   - Alert on suspicious activity
   - Preserve logs for forensics
   - Regularly review alerts

6. **Incident Response**
   - Detection: How will we know?
   - Containment: How do we limit damage?
   - Eradication: How do we remove attacker?
   - Recovery: How do we restore service?
   - Lessons Learned: What can we improve?

---

## Reference to Book Sources

Each technique above is synthesized from multiple books in the collection:

- **Threat Modeling, Security Engineering, Security Principles**: *Threat Modeling: Designing for Security*, *Security Engineering*
- **Social Engineering Techniques**: *The Art of Deception*, *The Art of Intrusion*, *Tribe of Hackers*
- **Technical Attack Vectors**: *Advanced Penetration Testing*, *Web Application Hacker's Handbook*, *Malware Analyst's Cookbook*
- **Cryptography Foundations**: *Applied Cryptography*, *Cryptography Engineering*
- **Incident Response**: *Applied Incident Response*
- **Reverse Engineering/Analysis**: *Practical Reverse Engineering*, *Art of Memory Forensics*
- **Physical Security**: *Unauthorized Access*
- **Intelligence Gathering**: *Hunting Cybercriminals*
- **Specialized Domains**: *Investigating Cryptocurrencies*, *Wireshark for Security Professionals*

---

## How to Use This Framework

### When Creating a Threat Model:
1. Define assets (what are we protecting?)
2. Identify attack vectors (STRIDE or PASTA)
3. Understand threat actors (who, motivation, capability?)
4. Build attack trees (how could they succeed?)
5. Rank threats (likelihood × impact)
6. Design mitigations (prevent, detect, respond)

### When Reviewing Existing Security:
1. Map architecture (what do we have?)
2. Identify trust boundaries (where are weak points?)
3. Check each attack vector (could they exploit this?)
4. Assess controls (are defenses effective?)
5. Find gaps (what's missing?)
6. Recommend fixes (prioritized by risk)

### When Implementing Fixes:
1. Choose technique appropriate for threat type
2. Apply security principles (defense in depth, least privilege, etc.)
3. Design for fail-secure
4. Build monitoring/detection
5. Plan incident response
6. Document and train

---

**This framework enables strategic, comprehensive security thinking based on years of real-world experience documented in leading security texts.**
