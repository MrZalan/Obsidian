**Cybersecurity**

- protection of information assets from harm that may result in unauthorized disclosure of information, corruption of data or disruption of services
    - information assets: devices, data, networks, etc.
    - threats: cyber threats, human error, technical faults, natural events
- critical infrastructure relies on IT systems

**Information security (ISO 27000)**

- preservation of confidelaty, integrity and availability of information → CIA triad
- additional properties → security controls:
    - authenticity
    - accountability
    - non-repudiation
    - reliability
- we also want to defend the resources

**[[CIA Triad]]**

- **Confidentially**: preventing unauthorized disclosure of info.
    - general threats:
        - data theft (external actor)
        - data leakage (internal actor, if intentional it’s insider threat)
- **Integrity**: preventing unauthorized modification of info., ensuring correctness and trustworthiness
    - general threats:
        - corruption by external or internal actors
        - unauthorized deletion, creation or modification of data
        - insider threats (accidental or intentional changes)
- **Availability**: ensuring systems and data are accessible to authorized users when needed
    - threats:
        - DoS and DDoS
        - obstruction of legitimate access
        - delays in time-critical functions

**Access Control (AAA):**

- **Authentication**: verifies a user’s identity to prevent unauthorized access
- **Authorization**: determines which resources users can access, along with the operations that users can perform.
- **Accounting**: keeps track of what users do, including what they access, the amount of time they access resources and any chamges made

**Ensuring Data Integrity:**

- Authentication & Access Control
- Cryptographic measures
- Data backups
- Physical security

**Ensuring Availability:**

- filtering harmful traffic (firewalls, IDS/IPS)
- redundancy
- backups
- incident response capabilities

**Deepfakes and AI**

- Maintaining authenticity
    - digital signatures and watermarking
    - provenance tracking to confirm content’s chain of custody
    - AI-driven detection tools that identify manipulated or synthetic media

**Non-Repudiation**

- ensures that a party in a communication or transactoin cannot deny the authenticity of their signature or the sending of a message
- digital signatures
- timestamps and logging
- accountability

**Reliability**

- ensures that systems or services consistently perform their intended functions with minimal errors

**Cybersecurity Cube**

- Dimension 1: [[CIA Triad]]
- Dimension 2: States of Data
- Dimension 3: Cybersecurity

![[Pasted image 20260517114956.png]]

**Countermeasures**

- **technology**
    - hardware and software solutions to prevent, detect or correct security issues
    - OS and db. hardening
    - endpoint security
    - intrusion detection systems
**- *policies* & *practices***
    - policies, standards, guidelines and procedures that define how to operate securely
    - sec. policy: high level document defining security objectives
    - standards: specify consistent configurations
- **people**
    - awareness, skills and culture
    - sec. awareness training
    - human error

**States of Data**

**- Data at rest**
    - stored data not actively being used
    - DAS, NAS
    - threats: unaut. access, physical damage
**- Data in Transit**
    - data actively moving across a network or between devices
    - threats: eavesdropping, tampering, denial of service
    - protections: encryption, secure protocols, firewalls or IDS/IPS to filter malicious traffic
**- Data in Process**
    - data being created, updated or computed

**Threats, Vulnerabilities, Incidents and Impacts**

- **threat actor**: an active entity that can trigger or execute a threat scenario
- **threat scenario**: a sequence of steps controlled by the threat actor
- **vulnerability**: a weakness that allows a step in the threat scenario to succeed
- **incident**: a breach of confidentiality, integrity or availability that results in a negative impact
- **impact**: the resulting harm or loss following an incident (pl: financial, reputation)
- **risk**: a combination of a threat exploiting a vulnerability, leading to an incident with some impact

**Risk**

- a combinatoin of the likelihood that a threat scenario will occur and the magnitude of the impact
- more controls often mean higher cost or reduced usability
- must balance risk reduction with business objectives

**Hacker hat classifications**

- **black**: malicious criminal, motivated by personal gain, disregarding the law
- **white**: ethical professional working within the law to find and fix vulnerabilities
- **gray**: not necessarily malicious, but may ignore legal boundaries
- **blue**: sometimes refers to an amateur seeking revenge, but can also mean an external security professional tesing prior to release
- **red**: fight black hats using aggressive or possibly ilegal tactics
- **green**: an enthusiastic beginner, eager to learn but may cause accidental harm
![[Pasted image 20260517115457.png]]

**Types of threat actors**

- **script kiddies**: teenagers or inexperienced threat actors
- **vulnerability brokers**: hackers who discover exploits and report them to vendors
- **hackivists**: grey hats who rally and protest against political or social issues
- **cybercriminals**: black hats who are self-employed or work for large cybercrime organizations
- **state-sponsored hackers**: threat actors supported by a nation-state to steal secrets, gather intelligence or sabotage networks of foreign governments, organizations or corporations

**Threat actor motivations**

- hactivism
- crime
- insider
- espionage
- terrorism
- warfare