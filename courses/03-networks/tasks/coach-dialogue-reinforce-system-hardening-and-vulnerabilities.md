# Cybersecurity Learning Journal: Security Hardening Techniques

## Overview

This document summarizes my learning session on security hardening techniques, covering operating system security, network and cloud security, and defense-in-depth strategies.

For each exercise, I included:
- **Question:** The cybersecurity question from the learning exercise.
- **My Answer:** My original explanation.
- **Recommended Version:** A grammatically improved and technically refined answer.
- **Key Takeaway:** The main cybersecurity concept.

The final section contains English grammar and vocabulary notes collected throughout the exercises.

---

# Part 1: OS Hardening Techniques

## 1. Applying Security Patches

**Question:**

Operating systems can contain vulnerabilities that attackers may exploit. What is one OS hardening technique that can reduce these vulnerabilities, and how does it work?

**My Answer:**

> By applying patch security updates, computer will be less exploited to latest known threats.

**Recommended Version:**

> By regularly applying security patches and updates, the operating system becomes less vulnerable to known security flaws. These updates fix vulnerabilities in the OS code and installed applications, preventing attackers from exploiting them to gain unauthorized access or control.

**Key Takeaway:**

Regular patching reduces exposure to known vulnerabilities. Keeping operating systems and applications up to date is an essential part of security hardening.

## 2. Principle of Least Privilege (PoLP)

**Question:**

What hardening technique can help reduce security risks by ensuring users only have the permissions necessary to perform their jobs?

**My Answer:**

> Apply least privilege technique. Users only given access what they need to do their job. Removing any uncessesary access keeps any sensitive files or system configs ous of reach to rpevent any system accydental damage.

**Recommended Version:**

> Apply the Principle of Least Privilege (PoLP). Users are only given access to the resources they need to perform their job responsibilities. Removing unnecessary permissions helps keep sensitive files and system configurations out of reach, reducing the risk of unauthorized access and accidental system damage.

**Key Takeaway:**

Least privilege limits the permissions assigned to users and applications. If an account is compromised, the attacker is also restricted by the permissions available to that account.

## 3. Protecting Weak or Stolen Credentials

**Question:**

What hardening techniques can protect against weak or stolen credentials and help verify user identities more effectively?

**My Answer:**

> implement password policy will eliminate the risk of weak or stolen credential. Strong passwords and policy to reset passrod regulerly reduce the risk of any credential being guessed easily. MFA as extra layer for protection against any stolen credential, will prevent the adversaries to be able to make use of it.

**Recommended Version:**

> Implementing a strong password policy helps reduce the risk of weak or compromised credentials. Requiring users to create strong passwords makes credentials more difficult to guess. Additionally, Multi-Factor Authentication (MFA) provides an extra layer of security by requiring users to verify their identity through an additional authentication factor. This makes it harder for attackers to gain access, even if they manage to steal a user's password.

**Key Takeaway:**

Password policies help reduce weak or easily guessed credentials, while MFA provides an additional authentication layer.

Neither technique guarantees complete protection. MFA can still be bypassed through certain attacks, and strong passwords do not prevent every form of credential theft.

## 4. Removing Unnecessary Programs and Services

**Question:**

Every additional program or service can increase the potential ways attackers might gain access. What hardening technique addresses this issue, and why is it effective?

**My Answer:**

> removing unnecessary programs and services prevents the attacker to gain access to the system by exploiting the related programs or services

**Recommended Version:**

> Removing unnecessary programs and disabling unused services reduces the system's attack surface. This prevents attackers from exploiting vulnerabilities in those programs or services to gain unauthorized access to the system.

**Key Takeaway:**

Reducing the number of installed applications and running services minimizes potential entry points.

This is also known as reducing the system's attack surface.

## 5. Protecting Data on Lost or Stolen Devices

**Question:**

What hardening technique helps protect sensitive data if a laptop or mobile device is physically lost or stolen, and how does it work?

**My Answer:**

> ahhh, i see, enabling encryption will prevent the data to be expploited by attacker.

**Recommended Version:**

> Enabling full-disk encryption protects sensitive data if a device is lost or stolen. It encrypts the data stored on the device, making it unreadable without the correct decryption key. This prevents unauthorized individuals from accessing sensitive information, even if they physically obtain the device.

**Key Takeaway:**

Full-disk encryption protects data confidentiality by transforming readable data (plaintext) into unreadable data (ciphertext).

Examples:
- BitLocker on Windows.
- FileVault on macOS.

Encryption does not prevent physical theft. It protects the information stored on the device.

---

# Part 2: Network and Cloud Hardening Techniques

## 6. Port Filtering

**Question:**

What is port filtering, and how does it target network vulnerabilities such as those that might attempt to exploit open ports?

**My Answer:**

> port filtering is technique to add rules to filter incoming or outgoing traffing on certain ports such as to drop the connection request for connection from certain IP or to only allow any incoming connection only only specific port

**Recommended Version:**

> Port filtering is a network security technique that uses rules to control incoming and outgoing traffic based on port numbers and, when configured, source or destination IP addresses. For example, a firewall can block connection requests from specific IP addresses or allow incoming traffic only through authorized ports. This helps reduce the attack surface by preventing unauthorized access through unnecessary or exposed ports.

**Key Takeaway:**

Port filtering controls which network ports are accessible.

Example:

| Port | Service | Access Policy |
|---|---|---|
| 22 | SSH | Restrict to trusted administrator IPs |
| 80 | HTTP | Allow public traffic if required |
| 443 | HTTPS | Allow public traffic |
| 5432 | PostgreSQL | Allow only authorized internal systems |

Port filtering does not automatically eliminate vulnerabilities in services running on permitted ports.

## 7. Network Segmentation

**Question:**

What is network segmentation, and how does it help prevent attackers from moving through a network (lateral movement)?

**My Answer:**

> segmentation is technique to separate network within network. separating a certain devices with high sensitive or restricted access from general group of devices prevents any unwanted attacker to gain access and exploit the system

**Recommended Version:**

> Network segmentation is a security technique that divides a network into smaller, isolated segments. Separating sensitive systems and devices from general-purpose devices helps prevent unauthorized access. If an attacker compromises one device, segmentation limits their ability to move laterally across the network and access other systems or sensitive resources.

**Key Takeaway:**

Network segmentation divides a network into separate sections based on purpose and access requirements.

It helps:
- Restrict communication between network segments.
- Protect sensitive systems.
- Limit lateral movement.
- Contain the impact of a security breach.

## 8. Intrusion Detection and Prevention Systems (IDPS)

**Question:**

What is an IDPS, and what role does it play in network security?

**My Answer:**

> IDPS is a security tool that detects and also prevents any indicatect security threats. IDPS helps companies by acting first before anything escalates. It reduces the need for human intervention to constanlty do monitoring on a system.

**Recommended Version:**

> An Intrusion Detection and Prevention System (IDPS) is a security tool that monitors network traffic and system activities to detect and prevent potential security threats. It helps organizations identify suspicious behavior and automatically respond to detected threats, such as blocking malicious traffic or preventing unauthorized access. This reduces the need for constant manual monitoring and allows security teams to focus on investigating more complex incidents.

**Key Takeaway:**

There are two related concepts:

- **IDS (Intrusion Detection System):** Detects suspicious activities and generates alerts.
- **IPS (Intrusion Prevention System):** Detects suspicious activities and takes action to block or prevent them.

An IDPS combines detection and prevention capabilities.

## 9. Secure Protocols

**Question:**

How do secure protocols, such as HTTPS and SSH, protect against network vulnerabilities involving eavesdropping or data interception?

**My Answer:**

> These protocols enable encryption that helps protect and reduce the risk of data from getting intercepted on the network.

**Recommended Version:**

> Secure protocols such as HTTPS and SSH use encryption to protect data transmitted over a network. Encryption makes the data unreadable to unauthorized parties who might intercept the communication. These protocols also help ensure data integrity and authenticate the communicating parties, reducing the risk of eavesdropping and man-in-the-middle attacks.

**Key Takeaway:**

Secure protocols provide important security properties:

| Property | Purpose |
|---|---|
| Confidentiality | Prevents unauthorized parties from reading transmitted data. |
| Integrity | Helps detect whether data has been modified. |
| Authentication | Helps verify the identity of communicating parties. |

Examples:
- HTTPS uses TLS to secure web communication.
- SSH provides encrypted remote access to servers.

Encryption does not necessarily prevent packet interception. It protects the information contained in intercepted traffic.

## 10. AWS Security Groups

**Question:**

Why is it safer to configure Security Group rules instead of leaving a cloud resource open to all traffic?

**My Answer:**

> ahh i see. Leaving a resource open to all traffic potentially adding doors for malicious actor to enter. a malicious actor can exploit another open ports and gain acceess to resource that are not open to public or send malwares into the network over these open ports.

**Recommended Version:**

> Leaving a resource open to all traffic increases its attack surface by exposing unnecessary ports and services to potential attackers. Attackers could exploit vulnerabilities in these exposed services to gain unauthorized access or compromise the resource. Configuring Security Group rules to allow only authorized traffic on specific ports helps minimize these risks and prevents unnecessary network exposure.

**Key Takeaway:**

An AWS Security Group acts as a virtual firewall associated with cloud resources.

It controls inbound and outbound traffic through configured rules.

A restrictive configuration follows the principle of least privilege: allow only the traffic necessary for the resource to function.

## 11. Security Audits and Penetration Testing

**Question:**

Why are security audits and penetration testing considered hardening techniques, and how do they help identify hidden vulnerabilities in network or cloud environments?

**My Answer:**

> Audits and pen testing help spot any attack surface and help administration to apply any hardening techniques before attacker did.

**Recommended Version:**

> Security audits and penetration testing help organizations identify vulnerabilities and security weaknesses before attackers can exploit them. Audits evaluate existing security configurations, policies, and controls to identify gaps, while penetration testing simulates real-world attacks to discover exploitable vulnerabilities. These activities allow administrators to address security weaknesses and apply appropriate hardening techniques to reduce the attack surface.

**Key Takeaway:**

These activities have different purposes:

- **Security audits:** Evaluate security configurations, policies, and controls against requirements and best practices.
- **Penetration testing:** Simulate attacks within an agreed scope to determine whether vulnerabilities can actually be exploited.

A typical workflow:

1. Assess the environment.
2. Identify vulnerabilities.
3. Apply appropriate hardening measures.
4. Retest and verify the fixes.

Audits and penetration testing identify weaknesses; administrators must still implement the necessary remediation.

---

# Part 3: Applying Hardening Techniques to Security Scenarios

## 12. Using Segmentation During an Investigation

**Question:**

If suspicious traffic is detected moving between two parts of a network, how can segmentation help narrow the scope of an investigation and prevent the attacker from going further?

**My Answer:**

> ahh i see. segmentation. having groups of networks separated by each purposes can tell what the atacker is trying to do and by restricting sensitive group of network from any unauthorized access prevents attacker to achieve their goals

**Recommended Version:**

> Network segmentation divides a network into separate segments based on their purposes and access requirements. This makes it easier for security teams to identify which segments are affected by suspicious traffic and narrow down the scope of an investigation. Additionally, restricting communication between segments helps contain a potential breach and prevents attackers from moving laterally toward sensitive systems.

**Key Takeaway:**

Segmentation supports both investigation and containment.

- Logs and monitoring provide evidence of suspicious activity.
- Segmentation helps identify affected network boundaries.
- Restricting communication between segments limits lateral movement.

Segmentation alone does not reveal an attacker's intentions. It provides boundaries that make investigation and containment more manageable.

## 13. Preventing Suspicious Connections to Closed Ports

**Question:**

If unusual traffic is attempting to connect to various internal ports that should be closed, which hardening technique would be most effective, and how does it address the vulnerability?

**My Answer:**

> to prevent this kind of suspicious activity, any port that should be closed must be configured properly to not accepting any connection. port filtering helps protect part of network that are not supposed to be closed by adding rule not to accept any connection into the specified ports.

**Recommended Version:**

> Port filtering is the most effective technique for addressing this issue. Ports that are not required for network operations should be blocked through properly configured firewall rules. This prevents unauthorized connection attempts from reaching services running on those ports, reducing the attack surface and limiting opportunities for attackers to exploit exposed services.

**Key Takeaway:**

Understand the difference:

- **Closing a port:** Disabling the service or ensuring it is not listening on that port.
- **Filtering a port:** Configuring firewall rules to block traffic targeting that port.

A firewall can block unauthorized connections without necessarily preventing an attacker from attempting a port scan.

Monitoring and IDPS can help detect suspicious scanning activity.

## 14. Combining Hardening Techniques: Defense in Depth

**Question:**

How do OS-level and network-level hardening techniques work together to form a comprehensive defense strategy against attackers?

**My Answer:**

> these techniques combined working together increase layer of protection and reduce attack surface to a system. keeping OS up to date by constantly applying latest patches prevents malicious actor to exploit any flaws. Applying least privilege will reduce the risk of getting any accidental system damage by users, and prevents any malicious actor from gain access to unauthoried part of system once a credential have already been stolen. IDPS helps detecting unusual activity within system and unusual traffic the network and prevents the system before it escalates.

**Recommended Version:**

> Combining these techniques creates multiple layers of protection, reducing the attack surface and strengthening the overall security of a system.
>
> Regularly applying OS patches helps prevent attackers from exploiting known vulnerabilities. Implementing the Principle of Least Privilege reduces the risk of accidental system damage and limits unauthorized access, even if user credentials are compromised.
>
> Network segmentation restricts communication between different network segments, making it harder for attackers to move laterally. Port filtering limits access to unnecessary or unauthorized ports, while IDPS monitors network traffic and system activities to detect suspicious behavior and automatically respond to potential threats.
>
> Together, these techniques form a defense-in-depth strategy that helps prevent attacks, detect suspicious activity, and contain potential security breaches.

**Key Takeaway:**

Defense in depth means using multiple layers of security so that if one security control fails, other controls can still reduce the impact of an attack.

Three important objectives:

- **Prevent:** Stop attacks from succeeding.
- **Detect:** Identify suspicious activities.
- **Contain:** Limit the damage after a compromise.

No single security control guarantees complete protection. Their combined effectiveness creates a stronger defense.

---

# Part 4: English Learning Notes

These are the grammar patterns, vocabulary, and sentence structures I encountered while explaining cybersecurity concepts.

## 1. Verb Patterns

Different verbs require different grammatical structures when followed by another verb.

The first verb often determines the form of the next verb.

### A. Verb + to + V1

Use this pattern with verbs such as:

- want
- need
- decide
- plan
- agree
- hope

Examples:

- I want to improve my English.
- We need to patch the server.
- We decided to upgrade the system.
- We plan to deploy tomorrow.

### B. Verb + V-ing

Use this pattern with verbs such as:

- enjoy
- avoid
- finish
- consider
- suggest
- recommend

Examples:

- I enjoy learning English.
- Avoid exposing unnecessary ports.
- I finished configuring the server.
- I recommend implementing MFA.

### C. Verb + Someone + to + V1

Examples:

- Allow users to access the application.
- Encourage employees to use MFA.
- Require users to change compromised passwords.
- Enable administrators to monitor traffic.

Common verbs:
- allow
- encourage
- require
- force
- enable

### D. Verb + Someone + from + V-ing

This pattern means stopping someone or something from performing an action.

**Structure:**

`Prevent + someone/something + from + V-ing`

Examples:

- Prevent attackers from exploiting vulnerabilities.
- Prevent users from accessing sensitive files.
- Prevent malware from spreading.
- Stop unauthorized users from modifying data.
- Prevent attackers from moving laterally.

Common verbs:
- prevent
- stop
- discourage
- prohibit

### E. Verb + Someone + V1 (Without to)

Examples:

- Help administrators identify vulnerabilities.
- Make users reset their passwords.
- Let users access the application.

Common verbs:
- help
- make
- let

Important: `help` also allows the infinitive with `to`.

Both are correct:

- Security patches help administrators identify vulnerabilities.
- Security patches help administrators to identify vulnerabilities.

However, this is incorrect:

- Security patches help administrators identifying vulnerabilities.

### F. Some Verbs Accept Multiple Patterns

Examples:

**Start:**
- I started learning English.
- I started to learn English.

Both are correct.

**Enjoy:**
- I enjoy learning English. (Correct)
- I enjoy to learn English. (Incorrect)

**Want:**
- I want to learn English. (Correct)
- I want learning English. (Incorrect)

**Learning strategy:**

Do not memorize only the translation of a verb. Memorize the complete pattern.

For example:

- `prevent someone from doing something`
- `help someone do something`
- `allow someone to do something`
- `avoid doing something`

---

## 2. Prevent vs. Help

These two verbs appeared frequently in my cybersecurity answers.

### Prevent

Use:

`Prevent + someone + from + V-ing`

Examples:

- Security patches prevent attackers from exploiting known vulnerabilities.
- Network segmentation prevents attackers from moving laterally.
- Encryption prevents unauthorized users from accessing readable data.

### Help

Use:

`Help + someone + V1`

Or:

`Help + someone + to + V1`

Examples:

- Security patches help administrators identify vulnerabilities.
- IDPS helps security teams detect suspicious activity.
- Network segmentation helps organizations contain security breaches.

Remember: The verb after `help` is in its base form, not the -ing form, when followed directly by someone.

---

## 3. Useful Grammar: Gerunds as Subjects

When an action functions as the subject of a sentence, use the gerund form (V-ing).

Examples:

- Implementing a strong password policy helps protect users.
- Applying security patches reduces vulnerabilities.
- Monitoring network traffic helps detect suspicious activity.
- Restricting permissions reduces security risks.

Compare:

- I am implementing a security policy. (Present Continuous)
- Implementing a security policy is important. (Gerund as subject)

---

## 4. Useful Grammar: Articles and Plurals

Some mistakes in my answers involved missing articles and incorrect singular/plural forms.

Examples:

Incorrect:
- Prevent attacker from gaining access.

Correct:
- Prevent an attacker from gaining access.
- Prevent attackers from gaining access.

Incorrect:
- Gain access to resource.

Correct:
- Gain access to the resource.
- Gain access to resources.

Remember:
- Use `a/an` with singular countable nouns when introducing them.
- Use `the` when referring to a specific noun.
- Use plural nouns when discussing things generally.

---

## 5. Useful Technical Vocabulary

| Vocabulary | Meaning |
|---|---|
| Attack surface | All possible points where an attacker might attempt to enter or compromise a system. |
| Vulnerability | A weakness that could be exploited. |
| Exploit | To take advantage of a vulnerability. |
| Unauthorized access | Access without proper permission. |
| Compromised credentials | Credentials that have been stolen or exposed. |
| Lateral movement | Moving between systems after gaining initial access. |
| Containment | Limiting the spread or impact of an attack. |
| Remediation | Fixing an identified security weakness. |
| Eavesdropping | Secretly listening to or monitoring communication. |
| Interception | Capturing data while it is being transmitted. |
| Misconfiguration | An incorrect or insecure system configuration. |
| Hardening | Reducing vulnerabilities and strengthening system security. |
| Confidentiality | Ensuring information is accessible only to authorized parties. |
| Integrity | Protecting information against unauthorized modification. |
| Authentication | Verifying the identity of a user or system. |
| Defense in depth | Using multiple layers of security to protect an environment. |

---

## 6. Useful Sentence Patterns for Technical Writing

These sentence structures can be reused in future cybersecurity reports and exercises.

### Explaining how a technique works

`[Technique] helps [achieve an objective] by [explaining the mechanism].`

Example:

> Network segmentation helps contain security breaches by restricting communication between network segments.

### Explaining risk reduction

`By [V-ing], organizations can reduce the risk of [potential threat].`

Example:

> By disabling unnecessary services, organizations can reduce the risk of attackers exploiting exposed applications.

### Explaining prevention

`[Security control] prevents [someone] from [V-ing].`

Example:

> Port filtering prevents unauthorized users from accessing restricted services.

### Explaining consequences

`This helps [achieve an outcome], reducing the likelihood of [security risk].`

Example:

> This helps limit unauthorized access, reducing the likelihood of sensitive data exposure.

### Explaining multiple security controls

`Together, these techniques [describe the combined security outcome].`

Example:

> Together, these techniques strengthen the overall security posture and reduce the impact of potential attacks.

---

# Part 5: Personal Learning Takeaways

## Cybersecurity Concepts

The most important concepts I learned from this exercise:

1. **Attack Surface Reduction:** Reduce unnecessary entry points by removing unused services, restricting ports, and applying security configurations.
2. **Least Privilege:** Give users and applications only the permissions they need.
3. **Encryption:** Protect data confidentiality, especially when transmitting information or storing it on potentially lost devices.
4. **Network Segmentation:** Separate network environments to limit unauthorized communication and lateral movement.
5. **Detection and Prevention:** Use IDPS to identify suspicious behavior and automatically respond to potential threats.
6. **Security Assessment:** Use audits and penetration testing to identify security gaps before attackers exploit them.
7. **Defense in Depth:** Combine multiple security controls to create a comprehensive security strategy.

## English Improvement

My main English-learning takeaways:

1. Learn verb patterns instead of memorizing translations alone.
2. Pay attention to articles (`a`, `an`, `the`) and singular/plural nouns.
3. Use precise technical vocabulary rather than informal or ambiguous expressions.
4. Explain security techniques using a consistent structure: technique, mechanism, and outcome.
5. Avoid absolute statements such as "eliminates all risks." Prefer "reduces the risk" or "helps prevent."
6. Distinguish between an attack attempt and a successful attack.

## Final Reflection

This exercise helped me understand that cybersecurity hardening is not about relying on a single security tool. It requires multiple controls working together to prevent attacks, detect suspicious activities, and contain potential breaches.

It also helped me practice explaining technical concepts in English. My goal is to become more precise, natural, and confident when writing technical documentation and communicating security-related findings.

---

**Topics covered:** OS Hardening, Network Security, Cloud Security, Port Filtering, Network Segmentation, IDPS, Secure Protocols, AWS Security Groups, Security Audits, Penetration Testing, and Defense in Depth.
