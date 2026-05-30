**Cross-Site Scripting (XSS)** is a major web security vulnerability that allows an attacker to inject malicious client-side scripts (usually JavaScript) into a trusted website.

While **SQL Injection** targets the application's _backend database_, **XSS** targets the website's _frontend users_. The attacker uses the vulnerable website as a delivery vehicle to execute malicious code right inside the browser of an unsuspecting victim.

---

### How It Works: The Core Concept

Browsers trust the code sent to them by a website. If a website takes user input and reflects it back onto the page without checking it or cleaning it up, an attacker can input `<script>` tags instead of normal text.

When the victim's browser loads that page, it assumes the script was written by the website owners and executes it automatically.

Once the malicious script runs in the victim's browser, the attacker can:

- Steal session tokens and cookies (allowing them to hijack the user's account).
    
- Log keystrokes (capturing passwords or credit card details).
    
- Redirect the user to a phishing page.
    
- Arbitrarily rewrite the contents of the page to trick the user.
    

---

### The 3 Main Types of XSS

XSS attacks are broadly categorized into three types based on how the malicious payload is delivered.

#### 1. Stored XSS (Persistent)

This is the most damaging type of XSS. The malicious script is permanently saved (stored) on the target server (e.g., in a database, a comment section, a forum post, or a user profile description).

- **The Scenario:** An attacker writes a malicious script into a comment on a blog post.
    
- **The Impact:** Every single user who visits that blog post in the future will have their browser download and execute the script from the database, turning it into a widespread attack.
    

#### 2. Reflected XSS (Non-Persistent)

The malicious script is not saved on the server. Instead, it is part of a crafted URL or form submission that is immediately "reflected" off the web server back to the user's browser.

- **The Scenario:** A website has a search feature where typing a query displays `"You searched for: [QUERY]"`. If the site doesn't sanitize the input, an attacker can create a link like:
    
    `[http://example.com/search?q=](http://example.com/search?q=)<script>malicious_code_here</script>`
    
- **The Impact:** The attacker sends this link to a specific target via a phishing email. When the victim clicks the link, the website reflects the script into the page, and the script runs—but _only_ for the user who clicked that specific link.
    

#### 3. DOM-Based XSS

Unlike Stored and Reflected XSS, where the malicious code goes to the server first, DOM-Based XSS happens entirely within the victim's browser. It occurs when the website's legitimate JavaScript takes data from a source controllable by the user (like the URL hash or `window.name`) and unsafe-handles it to update the Document Object Model (DOM).

- **The Scenario:** A webpage uses client-side JavaScript to grab a username from the URL anchor (`[example.com/welcome#user=Zalan](https://example.com/welcome#user=Zalan)`) and write it to the page using an unsafe method like `element.innerHTML`.
    
- **The Impact:** The server never sees the payload because anchors (`#`) aren't sent to the server. The execution happens strictly client-side within the browser engine.
    

---

### Real-World Impact: Account Hijacking

The most frequent goal of an XSS attack is **Session Hijacking**.

Websites use "Session Cookies" to remember that you are logged in so you don't have to enter your password on every page click. If an attacker can inject a script, they can use the JavaScript command `document.cookie` to read your private login cookie and silently send it back to their own server.

With your cookie in hand, the attacker can paste it into their own browser and instantly access your account without ever needing to guess your password or bypass your Multi-Factor Authentication (MFA).

---

### How to Prevent Cross-Site Scripting

Securing an application against XSS requires a defense-in-depth approach on the frontend:

- **Context-Aware Output Encoding:** This is the most crucial defense. Before displaying user-submitted data on a page, encode it so the browser treats it as plain text rather than executable code. For example, converting `<script>` into `&lt;script&gt;` forces the browser to literally display the characters on the screen instead of running them as a program.
    
- **Input Validation & Sanitization:** If your application _must_ accept HTML (like a rich-text editor for blog posts), use a heavily vetted sanitization library (like DOMPurify) to strip out dangerous tags (`<script>`, `<iframe>`) and attributes (`onload=`, `onerror=`) while letting safe HTML pass through.
    
- **The HttpOnly Cookie Flag:** To protect against session hijacking, developers can set the `HttpOnly` flag on sensitive session cookies. This instructs the browser that the cookie should _never_ be accessible via client-side JavaScript (`document.cookie` will return blank), completely neutralizing cookie-stealing XSS attacks.
    
- **Content Security Policy (CSP):** A powerful HTTP header that lets site administrators restrict where scripts can be loaded and executed from. For instance, a strong CSP can forbid the execution of inline scripts entirely, meaning even if an attacker successfully injects a `<script>` tag, the browser will refuse to run it.