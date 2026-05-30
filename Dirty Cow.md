**Overview**
- privilege escalation vulnerability in the Linux kernel

**Exploit**
- Exploits a race condition in the memory management system (Copy-on-Write, COW)
- Allows attackers to gain root privileges by modifying read-only files
	- Map a read-only file into memory
	- Trigger a race condition to modify memory contents
	- Escalate privileges to root

**Impact**
- Affected almost all major Linux distributions (Debian, Ubuntu, Red Hat, CentOS, etc.)
- Allowed local attackers to escalate privileges and bypass permissions
- Used in real-world exploits, including Android device rooting

**Mitigation**
- Upgrade Linux Kernel to patched versions 4.8.3+, 4.7.9+, 4.4.26+, or 3.16.36+
- Apply security patches from OS vendors
- Monitor system logs for unusual privilege escalations