**Overview**
- memory disclosure vulnerability in OpenSSL’s TLS heartbeat extension

**Exploit**
- Attackers exploit improper bounds checking in TLS heartbeat requests
- Allows reading up to 64 KB of server memory, leaking sensitive data

**Impact**
- Leaked private keys, passwords, and session tokens from vulnerable servers
- Affected major websites: Yahoo, GitHub, Cloudflare, LastPass, and thousands more
- Attackers could impersonate users and decrypt sensitive communications

**Mitigation**
- Upgrade OpenSSL to 1.0.1g or later
- Reissue SSL/TLS certificates to prevent stolen credentials from being reused
- Change and invalidate passwords that were leaked