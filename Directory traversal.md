**Directory Traversal** (also known as **File Path Traversal**) is a web security vulnerability that allows an attacker to trick a web application into reading or writing arbitrary files on the underlying server.

This typically includes sensitive operating system configuration files, application source code, database credentials, or critical system binaries. By breaking out of the website's intended root folder, the attacker can traverse the server's entire file system.

---

### How It Works: The Core Concept

Web applications often need to load files dynamically based on user input—for example, displaying an image, loading a template, or reading a specific language file.

Imagine a URL that fetches a profile picture like this:

`[https://example.com/view_image?file=user123.jpg](https://example.com/view_image?file=user123.jpg)`

Behind the scenes, the server takes that filename and appends it to a base directory path in the code:

Plaintext

```
/var/www/app/public/images/user123.jpg
```

If the application doesn't validate or sanitize the `file` input, an attacker can exploit the standard filesystem notation for navigating up a directory: **`../`** (dot-dot-slash), which means "go up one folder level."

#### The Classic Attack Payload

Instead of a simple filename, the attacker inputs a string containing multiple traversal sequences to climb all the way to the root directory, and then specifies a known system file:

`[https://example.com/view_image?file=../../../../etc/passwd](https://example.com/view_image?file=../../../../etc/passwd)`

When the server processes this path dynamically, it evaluates to:

Plaintext

```
/var/www/app/public/images/../../../../etc/passwd
```

Each `../` cancels out a directory level, stepping backward through `images`, `public`, `app`, and `www`, eventually hitting the root directory (`/`). The operating system then resolves the path to `/etc/passwd`, a standard Linux file containing user account information, and displays its contents on the screen.

---

### Common Traversal Obstacles & Attacker Bypasses

In the real world, developers often try to implement basic filters to stop these attacks. However, attackers frequently find clever ways to bypass weak validation:

- **Absolute Paths:** If the application checks for `../` but doesn't check the beginning of the string, an attacker might bypass it entirely by using an absolute file path directly: `file=/etc/passwd` or `file=C:\Windows\win.ini`.
    
- **Nested Traversal Sequences:** If the developer writes code that strips out `../` recursively but only does it once (e.g., replacing `../` with an empty string), an attacker can nest the sequence: `....//`. When the inner `../` is stripped out, the remaining characters collapse back together to form a valid `../`.
    
- **URL Encoding:** Web servers decode URLs before processing them. An attacker can obfuscate the dot and slash characters using standard URL encoding (`%2e%2e%2f`) or double URL encoding (`%252e%252e%252f`) to sneak past basic firewall filters.
    
- **Null Byte Injection (Older Systems):** In older web frameworks (such as PHP versions older than 5.3.4), an application might append a strict extension to the end of the input (e.g., adding `.jpg` to force `user123.jpg`). Attackers used a null byte character (`%00`) to tell the file system API to stop reading the string right there, effectively cutting off the forced extension: `../../../../etc/passwd%00.jpg`.
    

---

### The Consequences of Directory Traversal

Depending on the configuration of the server and the permissions of the web application user, a successful path traversal can lead to:

1. **Information Disclosure:** Reading configuration files containing API keys, database passwords, or application source code (which can reveal further security vulnerabilities).
    
2. **Complete Server Takeover (RCE):** If the directory traversal allows file _writing_ as well as reading, an attacker can overwrite system scripts, upload a malicious web shell, or inject code into an environment file to execute arbitrary commands on the server.
    

---

### How to Prevent Directory Traversal

The absolute best way to prevent directory traversal is to avoid passing user-controlled input directly to filesystem APIs altogether. If that isn't an option, use a multi-layered defense:

- **Use an Allow-list / Indirect File Identifiers:** Instead of letting users specify filenames, store files using unique IDs or indexes in a database (e.g., `?file_id=42`). The application looks up index 42 in the database, grabs the strictly mapped file path securely on the backend, and serves it.
    
- **Input Validation:** Ensure user input contains only alphanumeric characters or strictly permitted formats. Reject any input containing paths, slashes, or dots outright.
    
- **Path Canonicalization:** Before opening a file, use the operating system's built-in path resolution tools (like `os.path.abspath` in Python, `java.io.File.getCanonicalPath` in Java, or `realpath()` in C/PHP) to resolve all relative paths and symlinks. Once resolved, explicitly verify that the canonical path still starts with the designated, safe base directory.
    
    Python
    
    ```
    # Conceptual Python Defense
    import os
    
    SAFE_DIR = os.path.abspath("/var/www/app/public/images/")
    user_input = "../../../../etc/passwd"
    
    # Combine and resolve the true path
    requested_path = os.path.abspath(os.path.join(SAFE_DIR, user_input))
    
    # Verify the requested path stays inside the boundaries of SAFE_DIR
    if requested_path.startswith(SAFE_DIR):
        # Proceed safely
        pass
    else:
        raise PermissionError("Access Denied: Path Traversal Detected")
    ```
    
- **Principle of Least Privilege:** Run the web server process under a heavily restricted user account (like `www-data`) that does not have read or write permissions to critical operating system directories like `/etc/` or `C:\Windows\`.