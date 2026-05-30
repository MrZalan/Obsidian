*Software Safety: the condition of being secure against both intended and unintended threats*
-> reducing the likelihood of a piece of software causing harm

*Software Security: protecting software from unauthorized access, use or destruction and ensuring the confidentiality, integrity and availybility of software*
-> specifically about protection against malicious actors

**Common vulnerabilities**
- Buffer Overflows
- Injection Vulnerabilities ([[SQL Injection]])
- [[Cross Site Scripting (XSS)]]
- Insecure Deserialization
- Broken Access Control
- Improper Limitation of Resources ([[denial of service (DoS)]])

**CWE**
- Common Weakness Enumeration
- collection of common software weaknesses
- categorize weaknesses

**CVE**
- Common Vulnerabilities and Exposures
- list of known computer security threats and vulnerabilities

**Software Testing**
- Techniques:
	- [[Static Application Security Testing (SAST)]]
	- [[Dynamic Application Security Testing (DAST)]]
	- [[Interactive Application Security Testing (IAST)]]
	- [[Penetration Testing]]
	- [[Fuzzing]]
- Knowledge levels
	- Black-box
		- simulates an external attacker with no knowledge of the internal workings of the system
		- focusing on inputs and outputs
	- White-box
		- involves full access to the application’s source code and architecture, enabling deep analysis of internal logic and vulnerabilities
	- Grey-box
		- strikes a balance, using partial knowledge to replicate attacks from a semi-informed user or insider

**Secure Development Lifecycle**
- **Compliance**: define compliance needs (e.g. GDPR)
- **Risk assessment**: identify threats and assess the likelihood and impact of risks
- **Threat modeling**: identify attackers, attack vectors and assess the risks
- **Implementation**: follow secure coding guidelines
- **Testing**: conduct various testing based requirements
- **Hardening**: remove unnecessary tools and services
- **Patching**: deploy security patches regularly
- **Monitoring**: monitor logs and intrusion detection systems

## High Impact Vulnerabilities

### [[Log4Shell]]
### [[Heartbleed]]
### [[Dirty Cow]]
