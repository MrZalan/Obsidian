
SSL (Secure Sockets Layer) and its modern successor, TLS (Transport Layer Security), are cryptographic protocols designed to provide secure, encrypted communication over a computer network.

Whenever you visit a website and see the padlock icon in your browser's address bar, or notice the URL starts with **https://** instead of http://, your connection is being protected by TLS.

---

### 1. The Core Purpose of SSL/TLS

Just like the cybersecurity frameworks we've discussed, SSL/TLS is designed to protect specific pillars of data security during **transmission (data in transit)**:

- **Encryption (Confidentiality):** It hides the data being sent between the client (your browser) and the server (the website) so eavesdroppers cannot read your passwords, credit card numbers, or messages.
    
- **Authentication:** It ensures that you are actually talking to the website you think you are talking to, preventing attackers from misdirecting your traffic to a fake site.
    
- **Data Integrity:** It ensures that the data cannot be altered or corrupted during transit without detection.
    

---

### 2. The Difference Between SSL and TLS

People often use the terms interchangeably, but they are not the same thing:

- **SSL (Secure Sockets Layer):** Developed by Netscape in the mid-1990s (SSL 2.0 and 3.0). It is **deprecated and completely insecure** today due to known cryptographic vulnerabilities.
    
- **TLS (Transport Layer Security):** The modern, upgraded version of SSL. TLS 1.0 was released in 1999 as a replacement for SSL 3.0.
    

> **Current Status:** Today, older versions like TLS 1.0 and 1.1 are also deprecated. Modern secure systems strictly use **TLS 1.2** and **TLS 1.3**. Even though we are entirely using TLS now, the industry still colloquially refers to it as "SSL" or "SSL/TLS."

---

### 3. How It Works: The TLS Handshake

Before a client and a server can exchange secure data, they must establish an encrypted connection through a process called the **TLS Handshake**.

Here is a simplified breakdown of how a TLS 1.2/1.3 handshake unfolds:

1. **The Client Hello:** Your browser contacts the server and says, _"I want to establish a secure connection. Here are the versions of TLS I support and the encryption algorithms (cipher suites) I know how to use."_
    
2. **The Server Hello:** The server responds, chooses the best mutually supported TLS version and cipher suite, and sends over its **SSL/TLS Certificate**.
    
3. **Authentication & Verification:** Your browser checks the server’s certificate against a trusted list of Certificate Authorities (like Let's Encrypt or DigiCert) built into your operating system. This proves the website is legitimate.
    
4. **Key Exchange:** The client and server use asymmetric encryption (public/private key pairs) to securely agree upon a unique, temporary **session key** without letting anyone else on the network intercept it.
    
5. **Symmetric Encryption:** Once the handshake is complete, both sides switch to using that shared session key (symmetric encryption) to encrypt all further web traffic (HTTP requests, HTML data, images, etc.). Symmetric encryption is used here because it is significantly faster than asymmetric encryption.
    

---

### What is an SSL/TLS Certificate?

For SSL/TLS to work, a website owner must install a certificate on their server. This certificate is issued by a trusted third party and acts like a digital ID card. It binds a cryptographic public key to the specific domain name of the organization, allowing browsers to verify its identity during the handshake.