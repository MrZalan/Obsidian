**Overview**
- Log4j is a popular Java-based logging library used in many applications
- remote code execution (RCE) vulnerability was discovered

**Exploit**
- Log4j versions ¡= 2.14.1 allowed attackers to inject malicious JNDI (Java Naming and Directory Interface) lookups into log messages

**Impact**
- Millions of applications were vulnerable due to Log4j’s widespread use
- Attackers used it to deploy malware, ransomware, and crypto miners
- Affected major companies: AWS, Microsoft, Apple, Google, Cloudflare, VMware

**Mitigation**
- Upgrade Log4j to 2.17.1+
- Disable JNDI Lookups
- Apply Web Application Firewalls (WAFs) to block exploit patterns