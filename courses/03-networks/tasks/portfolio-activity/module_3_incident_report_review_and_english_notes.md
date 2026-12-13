# Module 3 --- Incident Report Analysis: Review Notes

## 1. Overall assessment

The report has a solid structure and follows the five NIST Cybersecurity
Framework (CSF) functions:

-   **Identify** --- find security weaknesses and vulnerabilities.
-   **Protect** --- implement safeguards to reduce cybersecurity risks.
-   **Detect** --- monitor systems and identify suspicious activity.
-   **Respond** --- contain and handle an active security incident.
-   **Recover** --- restore affected systems and services to normal
    operation.

A strength of the report is that it connects a technical incident to a
business impact: an authentication service becomes unavailable,
preventing customers from logging in.

The main areas to improve are:

1.  Grammar and sentence construction.
2.  Technical accuracy and terminology.
3.  Clear separation between actions already completed and future
    recommendations.
4.  Concise, objective language appropriate for an incident report.

## 2. Section-by-section review

### Summary

**Original:**

> This morning, field agents reported to the IT department that several
> customers were unable to login into the mobile app.

**Improved:**

> The IT department received reports that several customers were unable
> to log in to the mobile application.

**Notes:**

-   **Log in** is a verb; **login** is a noun or adjective.
    -   Verb: Customers cannot log in.
    -   Noun: Customers entered their login credentials.
-   "Received reports" is a natural, formal expression for an incident
    report.
-   "This morning" should be included only when the incident timeline
    supports it.
-   The original scenario does not mention field agents, customers, a
    mobile app, or microservices. These can be used as hypothetical
    context, but should not be presented as facts from the scenario.

**Original:**

> Network traffic logs indicate that the server has multiple ping
> requests at the same time originate from one same source.

**Improved:**

> Network traffic logs indicate that the server received a large volume
> of ICMP echo requests within a short period, originating from the same
> source IP address.

**Notes:**

-   "A large volume of ICMP echo requests" is more precise than
    "multiple ping requests."
-   "Within a short period" is more natural in this context than "at the
    same time."
-   "Originating from the same source IP address" is a clearer
    construction than "originate from one same source."
-   Only claim that requests came from one source IP if the logs support
    that conclusion. A DoS attack can also originate from multiple
    sources.

**Original:**

> We believed a malicious actor has performed a Denial of Service attack
> by flooding the system with ICMP protocol. This resulted in few
> microservices went offline. One of the services affected is the auth
> service which resulted in the mobile app was unable process the login
> action.

**Improved:**

> The investigation indicates that a malicious actor likely performed a
> Denial of Service (DoS) attack by flooding the network with ICMP
> packets. As a result, several microservices went offline. One of the
> affected services was the authentication service, which left the
> mobile application unable to process login requests.

**Notes:**

-   "The investigation indicates" sounds more objective than "We
    believed."
-   Use **ICMP packets**, rather than "ICMP protocol," when describing
    the traffic being sent.
-   "Several microservices" is appropriate if more than two were
    affected. "A few microservices" is also possible.
-   "As a result" introduces the consequence clearly.
-   "Which left the mobile application unable to process login requests"
    uses the pattern **leave + object + adjective**.

### Identify

**Original:**

> The incident management team audited the systems and devices to
> identify any deficiency in security. The team found that the new
> recently installed firewall device is bridging connection from the
> internet into the critical system hasn't been properly configured,
> thus making the firewall was unable to take action by blocking this
> unusual connection request.

**Improved:**

> The incident management team audited the network infrastructure,
> systems, and devices to identify potential security vulnerabilities.
> The team discovered that the newly installed firewall, which connects
> the internet to the internal network, had not been properly
> configured. As a result, it failed to filter incoming ICMP traffic,
> allowing the malicious actor to overwhelm the network.

**Notes:**

-   "Potential security vulnerabilities" is more natural and specific
    than "any deficiency in security."
-   "Newly installed" avoids repeating the meaning of "new" and
    "recently."
-   **Had not been properly configured** is past perfect passive. It
    describes a configuration problem that existed before it was
    discovered during the investigation.
-   "Allowing the malicious actor to overwhelm the network" explains the
    consequence of the firewall misconfiguration.
-   Avoid saying the firewall failed to block a particular type of
    request unless that is supported by the scenario or evidence.

### Protect

**Original:**

> The team has implemented proper firewall configuration to this new
> firewall. Limiting only a few request of ICMP at interval of time and
> disabling requests to certain ports.

**Improved:**

> The team implemented additional firewall rules to limit the rate of
> incoming ICMP packets. The team also configured source IP address
> verification to identify potentially spoofed IP addresses and deployed
> IDS/IPS capabilities to filter suspicious network traffic.

**Notes:**

-   "Configured the firewall" or "implemented additional firewall rules"
    is more natural than "implemented proper firewall configuration to
    this firewall."
-   The technical term for controlling how frequently ICMP packets are
    accepted is **ICMP rate limiting**.
-   Source IP address verification helps identify potentially spoofed
    source addresses.
-   Include controls that were actually implemented, rather than adding
    measures that are not supported by the scenario.

### Detect

**Original:**

> To detect any future server overwhelming, the team will use an IPS to
> monitor and automatically take action to block any suspicious activity
> to prevent any system damage or from being unable to be accessed
> again.

**Improved:**

> The team will deploy network monitoring software to detect abnormal
> traffic patterns and identify potential DoS attacks. Additionally, an
> IDS/IPS system will monitor suspicious network traffic and
> automatically block malicious packets to reduce the risk of future
> service disruptions.

**Notes:**

-   "Server overwhelming" is not a natural technical expression. Use
    **server overload**, **network congestion**, or **service
    disruption**, depending on the intended meaning.
-   "Deploy" is a useful verb when describing the implementation of a
    security tool.
-   An **IDS** detects suspicious activity and generates alerts. An
    **IPS** can actively block suspicious traffic.
-   "To prevent future service disruptions" is clearer and more concise
    than "to prevent any system damage or from being unable to be
    accessed again."

### Respond

**Original:**

> The team has blocked the source IP address of the adversary. We also
> configured the firewall to limit ICMP requests for an interval of
> time. Management will also need to inform law enforcement and other
> organizations as required by local laws.

**Improved:**

> The incident response team contained the attack by blocking incoming
> ICMP traffic and temporarily disabling non-critical network services.
> The team also restored critical network services to minimize business
> disruption. Management should notify law enforcement and relevant
> organizations if required by applicable laws and regulations.

**Notes:**

-   **Contain the attack** is a common cybersecurity expression.
-   "Temporarily disabling" describes one of the containment actions in
    the scenario.
-   "Should notify" communicates a recommendation.
-   "Applicable laws and regulations" is more formal than "local laws."
-   The scenario says incoming ICMP packets were blocked. It does not
    explicitly say that a particular adversary source IP was blocked. Do
    not state that as a confirmed action without evidence.

### Recover

**Original:**

> The team will restore any loss of data made during the attack which
> some few microservices also affected by.

**Improved:**

> The team will verify the integrity and availability of affected
> systems, restore any disrupted network services, and recover data if
> any data loss or corruption is identified.

**Notes:**

-   We restore **lost data**, not "a loss of data."
-   A DoS attack primarily affects **availability**. It does not
    necessarily delete or corrupt data.
-   Recovery should focus on restoring services and verifying that
    affected systems are functioning normally.
-   Do not assume data loss unless the investigation identifies it.

## 3. Recommended consolidated version

The following version preserves the hypothetical mobile application and
microservices context while improving grammar, clarity, and technical
wording.

### Summary

The IT department received reports that several customers were unable to
log in to the mobile application.

Network traffic logs indicate that the server received a large volume of
ICMP echo requests within a short period, originating from the same
source IP address. The investigation indicates that a malicious actor
likely performed a Denial of Service (DoS) attack by flooding the
network with ICMP packets. As a result, several microservices went
offline. One of the affected services was the authentication service,
which left the mobile application unable to process login requests.

### Identify

The incident management team audited the network infrastructure,
systems, and devices to identify potential security vulnerabilities. The
team discovered that the newly installed firewall, which connects the
internet to the internal network, had not been properly configured. As a
result, it failed to filter incoming ICMP traffic, allowing the
malicious actor to overwhelm the network.

### Protect

The team implemented additional firewall rules to limit the rate of
incoming ICMP packets. The team also configured source IP address
verification to identify potentially spoofed IP addresses and deployed
IDS/IPS capabilities to filter suspicious network traffic.

### Detect

The team will deploy network monitoring software to detect abnormal
traffic patterns and identify potential DoS attacks. Additionally, an
IDS/IPS system will monitor suspicious network traffic and automatically
block malicious packets to reduce the risk of future service
disruptions.

### Respond

The incident response team contained the attack by blocking incoming
ICMP traffic and temporarily disabling non-critical network services.
The team also restored critical network services to minimize business
disruption. Management should notify law enforcement and relevant
organizations if required by applicable laws and regulations.

### Recover

The team will verify the integrity and availability of affected systems,
restore any disrupted network services, and recover data if any data
loss or corruption is identified.

## 4. English learning notes

These are the most useful grammar patterns and expressions from this
exercise.

### 4.1 Result in + noun / gerund

Use **result in** to explain an outcome. When followed by a verb, use
the gerund (-ing) form.

-   The attack resulted in service disruption.
-   The misconfiguration resulted in exposing sensitive data.
-   The outage resulted in several services becoming unavailable.

Avoid:

-   The attack resulted in services went offline.

Why? "Resulted in" is a prepositional expression. A noun or gerund can
follow it, not a complete clause with a subject and finite verb.

### 4.2 Allow + object + to + verb

Use this pattern to explain how a weakness makes an action possible.

-   The vulnerability allowed attackers to access the network.
-   The misconfiguration allowed malicious traffic to enter the network.
-   Weak access controls allowed unauthorized users to retrieve
    sensitive records.

### 4.3 Leave + object + adjective

Use this pattern to describe the resulting condition of a person,
system, or service.

-   The attack left the server unavailable.
-   The outage left customers unable to access their accounts.
-   The misconfiguration left the network exposed.

### 4.4 Had been + past participle

This is the **past perfect passive** structure.

Use it when an action or condition happened before another past event or
discovery.

-   The firewall had not been properly configured.
-   Security patches had not been applied.
-   The affected systems had been isolated before the investigation
    began.

Structure:

**Subject + had been + past participle**

### 4.5 To prevent + noun / gerund

Use this structure to explain the purpose of a security control.

-   To prevent future attacks.
-   To prevent unauthorized access.
-   To prevent attackers from accessing sensitive information.
-   The team implemented rate limiting to prevent network overload.

### 4.6 Passive voice

Passive voice is useful when the affected system or action is more
important than the person performing it.

-   Customer data was exposed.
-   The firewall was misconfigured.
-   Incoming ICMP packets were blocked.
-   Critical network services were restored.

Structure:

**Subject + be + past participle**

The form of **be** changes depending on tense:

-   Present: The traffic is monitored.
-   Past: The traffic was blocked.
-   Future: The traffic will be monitored.
-   Past perfect: The firewall had been configured.

### 4.7 Present simple vs. simple past in reports

Choose tense based on the time perspective, not simply on whether the
subject is a person or a system.

**Present simple** often presents current findings, established facts,
or what evidence shows:

-   Access logs indicate suspicious activity.
-   The report shows that the firewall is misconfigured.
-   The evidence suggests a DoS attack.

**Simple past** often describes completed events or statements made
earlier:

-   The intern reported a suspicious email.
-   The team blocked incoming ICMP packets.
-   The investigation identified a firewall misconfiguration.

Both tenses can be used for evidence or witness statements, depending on
the reporting context.

### 4.8 Parallel structure

Items connected by words such as **and**, **or**, and **but** should
have compatible grammatical structures.

For example:

-   The team detected suspicious traffic and blocked the malicious
    packets.
-   The attack affected service availability and increased network
    congestion.

However, parallel structure does not always require identical word
forms. For example:

> Several records are either missing or contain incorrect data.

Here, **are missing** describes a condition, while **contain** is a
stative verb describing what the records hold.

Do not force both expressions into the same form just to make them look
alike.

## 5. Useful cybersecurity vocabulary and collocations

  -----------------------------------------------------------------------
  Expression                          Meaning / use
  ----------------------------------- -----------------------------------
  Receive reports                     Obtain reports about an incident

  A large volume of traffic           A high amount of network traffic

  ICMP echo request                   A packet used by the ping utility

  Originate from an IP address        Come from a particular source
                                      address

  Overwhelm the network               Exceed the network's capacity to
                                      handle traffic

  Security vulnerability              A weakness that could be exploited

  Firewall misconfiguration           Incorrect or incomplete firewall
                                      settings

  Filter incoming traffic             Inspect and allow or block incoming
                                      traffic

  Limit the rate of packets           Control how frequently packets are
                                      accepted

  Spoofed IP address                  An IP source address that has been
                                      falsified

  Abnormal traffic patterns           Network behavior that deviates from
                                      expected activity

  Contain an attack                   Limit an incident and prevent it
                                      from spreading or continuing

  Service disruption                  Interruption of normal service

  Restore critical services           Return essential services to
                                      operation

  Verify data integrity               Check that data has not been
                                      improperly altered or corrupted

  Recover lost data                   Restore data that is no longer
                                      available
  -----------------------------------------------------------------------

## 6. Key lessons for future incident reports

When writing cybersecurity incident reports:

1.  **Be objective.** Distinguish confirmed findings from assumptions or
    hypotheses. Use terms such as "indicates," "suggests," "likely," and
    "confirmed" carefully.
2.  **Be technically precise.** Use terms such as ICMP packets, rate
    limiting, source IP verification, and service availability where
    appropriate.
3.  **Keep the timeline clear.** Use past tense for completed incident
    actions, present tense for current findings, and future tense for
    planned improvements.
4.  **Separate NIST CSF functions.** Identify describes risks, Protect
    introduces safeguards, Detect monitors for incidents, Respond
    contains and handles incidents, and Recover restores operations.
5.  **Prefer concise sentences.** A short, accurate sentence is better
    than a complicated sentence that obscures the technical meaning.
6.  **Do not invent evidence.** Only report source IP addresses, data
    loss, affected services, or completed response actions when the
    scenario or investigation supports them.

## 7. Priority areas to practice

  -----------------------------------------------------------------------
  Area                    Recurring issue         Practice focus
  ----------------------- ----------------------- -----------------------
  Verb patterns           "Resulted in services   Verb + preposition +
                          went offline"           noun/gerund

  Articles                "A few request"         A / an / the and
                                                  countable nouns

  Prepositions            "Configuration to this  Common verb and noun
                          firewall"               collocations

  Sentence structure      "Making the firewall    Participial
                          was unable..."          constructions

  Technical vocabulary    "Server overwhelming"   Natural technical
                                                  collocations

  Parallel structure      Mixing incompatible     Coordinating
                          forms                   conjunctions

  Tense consistency       Switching between past  Timeline and reporting
                          and present             perspective
  -----------------------------------------------------------------------

**Writing principle to remember:**

> Don't aim to write complicated English. Aim to communicate complicated
> technical ideas using simple, accurate English.

For cybersecurity documentation, prioritize writing that is concise,
objective, technically accurate, and easy for another analyst to
understand.
