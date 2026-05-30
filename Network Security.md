*focuses on the protection of data in transit*

**Network attacks**

- **eavesdropping**
    - data in transit is read by an unauthorized party
    - attack on confidentiality
**- man-in-the-middle**
    - data in transit can be altered by an unauthorized party
    - attack on integrity
**- [[denial of service (DoS)]]**
    - network service is made unavailable by an attacker
    - when utilizes a large number of attacking hosts → distributed denial of servie (DDoS)

**Transport encryption**

**- [[SSl, TLS]]**
    - Transport Layer Security
    - Secure Socket Layer
    - provide authenticity by ensuring the identity of the server

**Network segmentation**

- dividing a larger network into smaller, isolated sub-networks
- segments can be made based on functionality
    - grouping hosts into one segment with similar needs
- based on efficiency
    - creating a network layout where hosts that communicate with each other a lot are close
- based on security needs
    - isolating critical systems from others

**Local Area Network**

- connects devices within a limited geographical area
- fast, low-cost networks with high bandwidth
- technologies: Ethernet, Wi-Fi

**Metropolitan Area Network**

- covers a larger geographical area than a LAN, such as a city
- connect multiple LANs within a city
- technologies: Fiber optics, DSL, cable

**Wide Area Network**

- covers a vast geographical area such as a country
- connect multiple LANs and MANs
- technologies: MPLS, VPN, leased lines, satellite links
- lower bandwidth

**TTL**
- Time To Leave
- how many hops a packet can make before being discarded
- prevents packets from circulating indefinitely
- can be used for information gathering
- Traceroute
- TTL Analysis
    - can identify operating system
    - different os set different TTL by default

**Firewalls**
- monitor and filter incoming and outgoing network traffic based on predefined security rules
- deep packet inspection firewalls: can analyze the contents of the packet
- Allow Rules:
    - which trafiic is permitted to pass the firewall
- Deny Rules:
    - block specific traffic from passing through the firewall
- Default Rules:
    - can be either allow or deny rules

**VPN**
- creates a private, logical and virtual tunnel between the user’s device and the remote network
- utilizes tunneling protocols and encryption methods to encapsulate and protect data traffic
- protocols: IPSec, L2TP, SSL/TLS

**IDS**
- monitors system activities for malicious activity or policy violations

**IPS**
- goes a step further than IDS by actively preventing or blocking malicious activities in real-time once detected

**Host based vs. Network based**
- monitors either all traffic on a network or just focuses on an individual host
- Snort: NIDS
- Suricata: NIDS, HIDS, IPS
- NGFW: combines IPS with other security features

**SIEM**

- Security Information and Event Management
- approach that combines real-time monitoring, event management and data analysis to detect, analyze and respond to security incidents
- used by larger organizations
- key features:
    - Real-time Monitoring
    - Event Correlation
    - Log Management
    - Incident Response
    - Reporting and Dashboards

**Zero Trust Model**

- Principle: never trust, always verify
- key components:
    - Verify identity
    - Least-Privilege Access
        - minimize exposure to sensitive data
    - Micro-Segmentation
        - limit the spread of potential breaches
    - Continuous Monitoring
- Assume breach: focus on minimizing damage and containing threats quickly, as breaches are inevitable