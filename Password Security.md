
- username:
    - unique identifier
    - distinguish one user from the other
    - public
- password:
    - secret combination of characters
    - security mechanism
    - private

**Password complexity**

- 12-16 characters long
- mix of uppercase, lowercase letters, numbers, special characters
- should avoid predictable patterns, dict. words, personal info.
- length is the main complexity factor

**Hash function**

- function that maps binary strings of arbitrary length to binary strings of some fixed length, called hash values
- plaintext passwords’ complexity becomes irrelevant
    - users may use the same passwords for other systems
- one-way: infeasible to invert
- cryptographic hash f.:
    - quick to compute
    - small change to a message should change the hash value extensively → uncorrelated with the old hash value → avalanche effect
    - infeasible to find two different messages with the same hash value
    - infeasible to generate a message from is hash value

**Cryptoanalysis attacks**

- pre-image resistance: given h hsh value, it should be dufficult to find any message m such that h = H(m)
- second pre-image resistance: given input m1, it should be difficult to find different input m2 such that H(m1) = H(m2)
- collision resistance: it should be diff. to find two different messages m1 and m2 such that H(m1) = H(m2)

**Birthday attack**

- exploits the birthday paradox

**MD5**

- crypt. hash f. producing a 128 but hash value
- it has several vulnerabilities (collisions)
- not secure

**SHA1**

- 1 known collision
- not secure

**Facts**

- SHA2, SHA3 secure
- for password hashing: PBKDF2, Bcrypt, Scrypt
- new standard algorithm for hashing: Argon2

**Hashcat**

- world’s fastest and most advanced GPGPU-based password recovery utility