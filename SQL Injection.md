**SQL Injection (SQLi)** is a highly common and dangerous cyberattack where an attacker manipulates a website's input forms or URLs to interfere with the queries the application makes to its backend database.

It occurs when user-supplied input is directly concatenated into a Structured Query Language (SQL) statement without being properly sanitized or filtered. This allows the attacker to trick the database into executing malicious SQL commands that they were never supposed to run.

---

### How It Works: The Concept

Imagine a login page with a standard username and password field. Behind the scenes, the web application takes what the user types and constructs a backend database query that looks something like this:

SQL

```
SELECT * FROM users WHERE username = 'USER_INPUT' AND password = 'PASSWORD_INPUT';
```

If a legitimate user enters `zalan` as the username, the database searches specifically for that string.

However, if an attacker inputs specialized SQL characters—like a single quote (`'`), which tells SQL where a text string ends—they can break out of the intended query logic.

#### The Classic Bypass Example

Instead of a normal username, an attacker types the following into the username box:

`' OR '1'='1`

When the application builds the query, the string becomes:

SQL

```
SELECT * FROM users WHERE username = '' OR '1'='1' AND password = '...';
```

Because `'1'='1'` is **always true**, the database evaluates the entire `WHERE` clause as true, bypassing the password check entirely. The database will return the first record in the table (which is usually the administrator account), logging the attacker right in.

---

### Types of SQL Injection

SQLi attacks are generally broken down into three main categories based on how the attacker receives the data from the database:

#### 1. In-band SQLi (Classic)

The simplest and most efficient type. The attacker uses the exact same communication channel to launch the attack and gather the results.

- **Error-based SQLi:** The attacker intentionally inputs garbage data to force the database to throw an error message. If the web app is poorly configured, it might display the raw database error on the screen, revealing valuable information about the database structure, table names, or column types.
    
- **UNION-based SQLi:** The attacker leverages the `UNION` operator to combine the results of the original application query with an entirely separate query of their own design, forcing the webpage to display sensitive data from other tables on the screen.
    

#### 2. Inferential SQLi (Blind)

The database does not display any data or error messages directly on the webpage. The attacker cannot see the results of their injection, so they must "ask" the database a series of true/false questions to reconstruct the data piece by piece.

- **Boolean-based:** The attacker sends a query that evaluates to true or false. They look at how the page reacts (e.g., if it loads normally, the answer was true; if it returns a 404 or a slight layout change, the answer was false).
    
- **Time-based:** The attacker injects a command that tells the database to pause (e.g., `WAITFOR DELAY '0:0:10'`) if a certain condition is true. If the webpage takes exactly 10 seconds longer than usual to load, the attacker knows their hypothesis was correct.
    

#### 3. Out-of-Band SQLi

The rarest type. Used when the attacker cannot use the same channel to launch the attack and gather info, and the server is too unstable for inferential blind attacks. It forces the database to trigger a network connection (like a DNS or HTTP request) to an external server controlled by the attacker, sending the sensitive data along with it.

---

### The Consequences of SQLi

A successful SQL injection attack can completely compromise an organization because the database is where the crown jewels live. Attackers can:

- **Steal Sensitive Data:** Read user records, passwords, credit card information, and intellectual property.
    
- **Modify Data:** Alter balances in a banking app, change grades in a university registry, or delete entire databases (wiping out backups).
    
- **Bypass Authentication:** Log into administrative dashboards without needing credentials.
    
- **Gain OS-Level Access:** In some severe configurations (like an improperly locked down Microsoft SQL Server), an attacker can use database functions to execute commands directly on the underlying server operating system, completely taking over the host network.
    

---

### How to Prevent SQL Injection

SQLi is entirely preventable. The gold standard for defense is ensuring that data input is never treated as executable code.

- **Parameterized Queries (Prepared Statements):** This is the ultimate fix. Instead of building SQL strings dynamically via concatenation, programmers define the query structure first with placeholders (`?`), and then pass the user input as parameters. The database treats the input strictly as literal values, never as executable SQL commands.
    
- **Input Validation & Sanitization:** Using allow-lists to ensure that input matches expected formats (e.g., ensuring a phone number field only contains integers) and stripping out suspicious characters like quotes or semicolons.
    
- **Principle of Least Privilege:** Ensure the database user account used by the web application has only the minimum necessary permissions. For example, the web app should not be running as `sa` (System Administrator) or `root`; it shouldn't have the right to drop tables if it only needs to read them.