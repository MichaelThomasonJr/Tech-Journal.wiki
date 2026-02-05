# Stage 1
Access the following web pages and find what version of Apache each company is using and if it's current
## http://192.168.2.103/index.html
At the bottom of the page it lists the Apache server as Apache/2.4.49
The current Version of Apache is 2.4.66 so this site is not using the current version.

# Stage 2
Path Traversal & Remote Code Execution (RCE)
CVE-2021-41773 
is associated with this version of Apache.
Path traversal allows attackers to access unauthorized files by manipulating input parameters

# Stage 3
The MITRE ATT&CK Technique ID is T1190

# Stage 4
The open ports are:
21/tcp FTP
22/tcp SSH
88/tcp Kerberos

SSH can be used to access the VM remotely
# Stage 5
The usernames of the privileged accounts are kali1, luna, lpatnode, arodriguez

# Stage 6
The decrypted password is Think-collect-practical-best-gift after a caesar cipher shift of 17

# Stage 7
The password works for arodriguez