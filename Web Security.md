## OWASP TOP 10
*list of the most critical security risks to web applications*

**- Broken Access Control**
    - improper enforcement of permissions
    - php parameter overwrite in url
**- Security Misconfigurattion**
**- Software Supply Chain Failures**
    - breakdowns in the process of building, distributing, updating software
**- Cryptographic failures**
**- Injection (pl. SQL injection)**
**- Insecure Design**
    - password reset link is sent to both email adresses
**- Authentication Failures**
    - default login credentials
**- Software or Data Integrity Failures**
    - insufficient validation of software updates
    - data integrity exposes systems to compromise
**- Security Logging and Alerting Failures**
**- Mishandling of Exceptional Conditions**

## Most Common Web Vulnerabilities

**- [[SQL Injection]]**
    - interfere with queries a web application makes to its database
    - by injecting malicious SQL statements
    - execute unauthorized actions
    - In-band injections
        - attackers retrieve data using the same channel used to send the injection
    - Out-of-Band injections
    - Second-order injections
        - payload is stored safely in the app
        - injection occurs at the later processing state
    - Mitigations
        - use parameterized queries, prepared statements
        - apply least privilege
        - avoid storing raw user input
    - Major types
        - Error-based
            - use database error messages to extract information
        - Union-based
            - combines results of multiple queries to extract data from other tables
        - Boolean-based (blind)
            - exploits true or false conditions in queries
        - Time-based (blind)
            - executes queries that cause delays when a condition is true
            - attackers infer information by measuring response time
    - Sqlmap tool
    
**- [[Cross Site Scripting (XSS)]]**
    - allows an attacker to inject malicious scripts into trusted websites
    - typically by Javascript
    - Steal sensitive information
        - capture user cookies, session tokens
    - Impersonate Users
        - by stolen session data (session hijacking)
    - Deface Web Pages
    - Phishing Attacks
        - create fake input forms
    - Types
        - Reflected XSS
            - not a persistent attack → need to do for each victim
            - payload is included in the HTTP response
        - Stored XSS
            - persistent attack → payload is permanently stored
            - payload script through comment section
        - DOM-based XSS
            - happens entirely in the browser
            - server never sees the payload
    - removing <script_> patterns is not enough
    - Mitigation
        - Data sanitization: removing unwanted bits from the data
        - Output escaping: pl. htmlspecialchars()
    - Countermeasures
        - escape special characters in HTML
        - leverage web application firewalls (WAFs)
        - disable inline Javascript execution using CSP
- **[[Directory traversal]]**
    - using ../
    - %00 NULL byte character in PHP
    - predefined list of permissible file types
    - realpath() and basename()