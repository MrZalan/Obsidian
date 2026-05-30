The **CIA Triad** is a foundational model used in information security to guide policies and security procedures within an organization. It breaks down information security into three core principles: **Confidentiality**, **Integrity**, and **Availability**.

The ultimate goal of any Information Security Management System (like the ISO 27000 family) is to balance and maintain these three pillars.

---

### 1. Confidentiality

Confidentiality ensures that sensitive data is only accessed by authorized individuals and kept hidden from everyone else. It is all about **privacy and access control**.

- **Common Breaches:** Data leaks, insider threats, shoulder surfing, or sniffing unencrypted network traffic.
    
- **Key Countermeasures:**
    
    - Data encryption (both at rest and in transit).
        
    - Multi-Factor Authentication (MFA).
        
    - Strict Access Control Lists (ACLs) and implementing the Principle of Least Privilege (giving users only the access they strictly need to do their job).
        

### 2. Integrity

Integrity ensures that data is trustworthy, accurate, and has not been altered or tampered with by unauthorized parties—either accidentally or maliciously—throughout its entire lifecycle.

- **Common Breaches:** Man-in-the-middle attacks changing data in transit, accidental file deletion, or unauthorized database edits.
    
- **Key Countermeasures:**
    
    - Cryptographic hashing (e.g., SHA-256) to verify file consistency.
        
    - Digital signatures and certificates.
        
    - Strict version control, database constraints, and audit logs to track who changed what.
        

### 3. Availability

Availability ensures that authorized users have reliable and timely access to data, systems, and resources whenever they need them. Security is pointless if the legitimate users can't actually do their work.

- **Common Breaches:** Distributed Denial of Service (DDoS) attacks, hardware failures, power outages, or ransomware locking up systems.
    
- **Key Countermeasures:**
    
    - Redundant hardware setups and failover clusters.
        
    - Regular, securely stored data backups.
        
    - Load balancing and robust disaster recovery plans.
        

---

### The Balancing Act

The CIA Triad is often a game of trade-offs. Increasing one element can sometimes weaken another.

> **Example:** Requiring a user to go through three-step multi-factor authentication and complete a biometric scan drastically increases **Confidentiality**, but it slows down access speed, which negatively impacts **Availability**.