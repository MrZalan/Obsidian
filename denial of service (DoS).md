A **Denial of Service (DoS) attack** is a cyberattack aimed at making a server, service, website, or network infrastructure unavailable to its intended users.

Unlike data breaches, where the goal is to steal data, the primary objective of a DoS attack is **disruption**. It targets the **Availability** pillar of the [[CIA Triad]] by overwhelming the system's resources until it crashes, freezes, or slows down so drastically that legitimate users cannot access it.

---

### DoS vs. DDoS: What's the Difference?

While the core objective is the same, the execution method splits these attacks into two main categories:

- **DoS (Denial of Service):** The attack originates from a **single source** (one computer and one internet connection). These are relatively easy to detect and mitigate because a defender can simply block that specific IP address.
    
- **DDoS (Distributed Denial of Service):** The attack originates from **thousands of distributed sources** simultaneously. The attacker typically uses a **botnet**—a network of malware-infected computers, smart TVs, routers, and IoT devices controlled remotely. Because the traffic comes from everywhere at once, it is incredibly difficult to separate the malicious traffic from legitimate visitors.
    

---

### Common Types of Denial of Service Attacks

Attackers exploit different weaknesses in how networks function to achieve a denial of service. These generally fall into three categories:

#### 1. Volumetric Attacks (Flood Attacks)

The goal here is brute force: consume all the available bandwidth between the target network and the rest of the internet. The attacker floods the target with massive amounts of junk data packets until the network pipe fills up completely.

- **Example (UDP Flood):** The attacker sends random UDP packets to random ports on the target. The target server is forced to check for applications listening at those ports and reply with an "ICMP Destination Unreachable" packet, rapidly draining its resources.
    

#### 2. Protocol Attacks (State-Exhaustion)

These attacks exploit flaws or limits in the underlying network protocols (Layers 3 and 4 of the OSI model). Instead of filling the internet pipe, they consume the processing resources of network hardware like firewalls, routers, and load balancers.

- **Example (SYN Flood):** This exploits the standard TCP "Three-Way Handshake". The attacker sends thousands of connection requests (`SYN`), but never completes the handshake by sending the final confirmation (`ACK`). The server leaves these connections open, waiting for a response, until its connection queue fills up completely and it can no longer accept new connections.
    

#### 3. Application Layer Attacks (Layer 7 Attacks)

These are the most sophisticated and stealthy attacks. They target the application running on the server (Layer 7), mimicking legitimate user behavior. Because they don't require massive bandwidth, they can easily slip past standard volumetric defenses.

- **Example (HTTP Flood / Slowloris):** The attacker opens multiple connections to a web server and sends HTTP requests incredibly slowly—just one fragment at a time. The server must keep these connections open to receive the rest of the request. By opening hundreds of these slow connections, the attacker ties up all available server threads, preventing real users from loading the website.
    

---

### Motivation: Why Do Attackers Do This?

Because DoS attacks don't directly steal data, their motivations usually involve:

- **Extortion/Ransom:** Attacking a company's website and demanding a cryptocurrency payment to stop the attack.
    
- **Hacktivism:** Disrupting a government or corporate entity to make a political or ideological statement.
    
- **Business Sabotage:** Disrupting a competitor's e-commerce platform during a high-traffic sales event (like Black Friday) to cause financial and reputational damage.
    
- **Smokescreening:** Launching a loud DDoS attack to distract the target's security team while the attacker quietly executes a separate, targeted data breach elsewhere on the network.
    

### Mitigation: How Are They Stopped?

Defending against modern, massive DDoS attacks requires specialized infrastructure, often provided by Content Delivery Networks (CDNs) or cloud security providers (like Cloudflare or Akamai). Key defenses include:

- **Anycast Network Routing:** Distributing incoming traffic across a massive global network of servers to dilute the impact of a volumetric flood.
    
- **Rate Limiting:** Restricting the number of requests a single IP address or user agent can make within a specific timeframe.
    
- **Web Application Firewalls (WAF):** Analyzing Layer 7 traffic to filter out malicious HTTP requests based on suspicious patterns.
    
- **Behavioral Analysis (Scrubbing Centers):** Routing all incoming traffic through a filtering system that uses machine learning to identify and drop malicious packets while letting legitimate user traffic pass through seamlessly.