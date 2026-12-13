# Hardening Verification Log — Ubuntu 24.04 LTS (Azure)

## 1. Environment & Baseline ("Before")

### Server Specs
* **OS:** Ubuntu Server 24.04 LTS x64
* **VM Size:** Azure Standard_B1s (1 vCPU, 1 GiB RAM)
* **Region:** India South Central

### Baseline Listening Ports (`sudo ss -tulpn`)
```text
Netid              State               Recv-Q              Send-Q                             Local Address:Port                           Peer Address:Port             Process                                                              
udp                UNCONN              0                   0                                      127.0.0.1:323                                 0.0.0.0:*                 users:(("chronyd",pid=8938,fd=6))                                   
udp                UNCONN              0                   0                                     127.0.0.54:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=16))                          
udp                UNCONN              0                   0                                  127.0.0.53%lo:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=14))                          
udp                UNCONN              0                   0                                172.16.0.4%eth0:68                                  0.0.0.0:*                 users:(("systemd-network",pid=8953,fd=22))                          
udp                UNCONN              0                   0                                          [::1]:323                                    [::]:*                 users:(("chronyd",pid=8938,fd=7))                                   
tcp                LISTEN              0                   4096                               127.0.0.53%lo:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=15))                          
tcp                LISTEN              0                   4096                                  127.0.0.54:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=17))                          
tcp                LISTEN              0                   4096                                     0.0.0.0:22                                  0.0.0.0:*                 users:(("sshd",pid=8900,fd=3),("systemd",pid=1,fd=147))             
tcp                LISTEN              0                   4096                                        [::]:22                                     [::]:*                 users:(("sshd",pid=8900,fd=4),("systemd",pid=1,fd=148))       
```
### Baseline SSH Bot Activity (`sudo journalctl -u ssh --no-pager | tail -n 50`)
```text
Dec 13 09:50:46 practiceVPS systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Dec 13 09:50:46 practiceVPS sshd[917]: Server listening on 0.0.0.0 port 22.
Dec 13 09:50:46 practiceVPS sshd[917]: Server listening on :: port 22.
Dec 13 09:50:46 practiceVPS systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
Dec 13 09:52:30 practiceVPS sshd[1150]: Connection closed by 143.244.178.70 port 34734
Dec 13 09:52:44 practiceVPS sshd[1151]: Invalid user _ from 107.170.47.40 port 37628
Dec 13 09:52:44 practiceVPS sshd[1151]: Received disconnect from 107.170.47.40 port 37628:11:  [preauth]
Dec 13 09:52:44 practiceVPS sshd[1151]: Disconnected from invalid user _ 107.170.47.40 port 37628 [preauth]
Dec 13 09:52:45 practiceVPS sshd[1153]: Received disconnect from 107.170.47.40 port 39530:11:  [preauth]
Dec 13 09:52:45 practiceVPS sshd[1153]: Disconnected from invalid user _ 107.170.47.40 port 39530 [preauth]
Dec 13 09:52:46 practiceVPS sshd[1155]: Received disconnect from 107.170.47.40 port 39546:11:  [preauth]
Dec 13 09:52:46 practiceVPS sshd[1155]: Disconnected from invalid user _ 107.170.47.40 port 39546 [preauth]
Dec 13 09:55:18 practiceVPS sshd[1160]: Accepted publickey for <USERNAME> from <MY_IP> port 49337 ssh2: ED25519 SHA256:<KEY_FINGERPRINT>
Dec 13 09:55:18 practiceVPS sshd[1160]: pam_unix(sshd:session): session opened for user <USERNAME>(uid=1000) by <USERNAME>(uid=0)
Dec 13 10:03:14 practiceVPS sshd[8900]: Server listening on 0.0.0.0 port 22.
Dec 13 10:03:14 practiceVPS systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
Dec 13 10:03:14 practiceVPS sshd[8900]: Server listening on :: port 22.
Dec 13 10:05:01 practiceVPS sshd[9163]: Invalid user admin from 35.210.158.251 port 42754
Dec 13 10:05:01 practiceVPS sshd[9163]: Connection closed by invalid user admin 35.210.158.251 port 42754 [preauth]
Dec 13 10:05:01 practiceVPS sshd[9161]: Connection closed by 35.210.158.251 port 42742 [preauth]
Dec 13 10:05:02 practiceVPS sshd[9168]: Connection closed by 35.210.10.117 port 60072
Dec 13 10:05:03 practiceVPS sshd[9169]: error: Protocol major versions differ: 2 vs. 1
Dec 13 10:05:03 practiceVPS sshd[9169]: banner exchange: Connection from 35.210.10.117 port 60088: could not read protocol version
Dec 13 10:05:03 practiceVPS sshd[9170]: Unable to negotiate with 35.210.10.117 port 60082: no matching key exchange method found. Their offer: diffie-hellman-group1-sha1 [preauth]
Dec 13 10:05:03 practiceVPS sshd[9172]: Unable to negotiate with 35.210.10.117 port 60100: no matching host key type found. Their offer: ssh-dss [preauth]
Dec 13 10:05:04 practiceVPS sshd[9174]: Unable to negotiate with 35.210.10.117 port 60108: no matching host key type found. Their offer: ssh-rsa [preauth]
Dec 13 10:05:04 practiceVPS sshd[9176]: Connection closed by 35.210.10.117 port 60112 [preauth]
Dec 13 10:05:05 practiceVPS sshd[9178]: Unable to negotiate with 35.210.10.117 port 60128: no matching host key type found. Their offer: ecdsa-sha2-nistp384 [preauth]
Dec 13 10:05:05 practiceVPS sshd[9180]: Unable to negotiate with 35.210.10.117 port 60142: no matching host key type found. Their offer: ecdsa-sha2-nistp521 [preauth]
Dec 13 10:05:06 practiceVPS sshd[9182]: Connection closed by 35.210.10.117 port 60146 [preauth]
Dec 13 10:09:38 practiceVPS sshd[9791]: Connection reset by 198.235.24.120 port 64914 [preauth]
Dec 13 10:13:06 practiceVPS systemd[1]: Reloading ssh.service - OpenBSD Secure Shell server...
Dec 13 10:13:06 practiceVPS sshd[8900]: Received SIGHUP; restarting.
Dec 13 10:13:07 practiceVPS sshd[8900]: Server listening on 0.0.0.0 port 22.
Dec 13 10:13:07 practiceVPS sshd[8900]: Server listening on :: port 22.
Dec 13 10:13:07 practiceVPS systemd[1]: Reloaded ssh.service - OpenBSD Secure Shell server.
Dec 13 10:14:12 practiceVPS sshd[9833]: Accepted publickey for <USERNAME> from <MY_IP> port 49772 ssh2: ED25519 SHA256:<KEY_FINGERPRINT>
Dec 13 10:14:12 practiceVPS sshd[9833]: pam_unix(sshd:session): session opened for user <USERNAME>(uid=1000) by <USERNAME>(uid=0)
Dec 13 10:16:08 practiceVPS sshd[9957]: Accepted publickey for <USERNAME> from <MY_IP> port 49800 ssh2: ED25519 SHA256:<KEY_FINGERPRINT>
Dec 13 10:16:08 practiceVPS sshd[9957]: pam_unix(sshd:session): session opened for user <USERNAME>(uid=1000) by <USERNAME>(uid=0)
Dec 13 10:54:07 practiceVPS sshd[10818]: Invalid user  from 85.155.15.188 port 48594
Dec 13 10:54:16 practiceVPS sshd[10818]: Connection closed by invalid user  85.155.15.188 port 48594 [preauth]
Dec 13 10:55:03 practiceVPS sshd[10824]: Connection closed by 185.86.83.53 port 11391
Dec 13 10:58:11 practiceVPS sshd[10825]: User root from 43.173.30.248 not allowed because not listed in AllowUsers
Dec 13 10:58:11 practiceVPS sshd[10825]: Connection closed by invalid user root 43.173.30.248 port 46346 [preauth]
Dec 13 10:58:12 practiceVPS sshd[10827]: User root from 43.173.30.248 not allowed because not listed in AllowUsers
Dec 13 10:58:12 practiceVPS sshd[10827]: Connection closed by invalid user root 43.173.30.248 port 46458 [preauth]
Dec 13 10:58:12 practiceVPS sshd[10829]: User root from 43.173.30.248 not allowed because not listed in AllowUsers
Dec 13 10:58:12 practiceVPS sshd[10829]: Connection closed by invalid user root 43.173.30.248 port 46622 [preauth]
```

---

## 2. Hardening Configurations Applied

### SSH Drop-In Config 
```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no 
X11Forwarding no
MaxAuthTries 3
AllowUsers <MY_USERNAME>
```

### Fail2ban SSH Jail 
```ini
[sshd]
enabled = true
backend = systemd
maxretry = 3
bantime = 1h
findtime = 10m
```

---

## 3. Hardened Verification ("After")

### Firewall Rules (`sudo ufw status verbose`)
```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere                  
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)             


```

### Fail2ban Jail Status (`sudo fail2ban-client status sshd`)
```text
Status for the jail: sshd
|- Filter
|  |- Currently failed:	0
|  |- Total failed:	4
|  `- Journal matches:	_SYSTEMD_UNIT=sshd.service + _COMM=sshd
`- Actions
   |- Currently banned:	1
   |- Total banned:	1
   `- Banned IP list:	43.173.30.248

```

### Post-Hardening Listening Ports
```text
Netid              State               Recv-Q              Send-Q                             Local Address:Port                           Peer Address:Port             Process                                                              
udp                UNCONN              0                   0                                      127.0.0.1:323                                 0.0.0.0:*                 users:(("chronyd",pid=8938,fd=6))                                   
udp                UNCONN              0                   0                                     127.0.0.54:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=16))                          
udp                UNCONN              0                   0                                  127.0.0.53%lo:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=14))                          
udp                UNCONN              0                   0                                172.16.0.4%eth0:68                                  0.0.0.0:*                 users:(("systemd-network",pid=8953,fd=22))                          
udp                UNCONN              0                   0                                          [::1]:323                                    [::]:*                 users:(("chronyd",pid=8938,fd=7))                                   
tcp                LISTEN              0                   4096                               127.0.0.53%lo:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=15))                          
tcp                LISTEN              0                   4096                                  127.0.0.54:53                                  0.0.0.0:*                 users:(("systemd-resolve",pid=8877,fd=17))                          
tcp                LISTEN              0                   4096                                     0.0.0.0:22                                  0.0.0.0:*                 users:(("sshd",pid=8900,fd=3),("systemd",pid=1,fd=147))             
tcp                LISTEN              0                   4096                                        [::]:22                                     [::]:*                 users:(("sshd",pid=8900,fd=4),("systemd",pid=1,fd=148))             
```
### SSH Drop-In Config 
```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no 
X11Forwarding no
MaxAuthTries 3
AllowUsers <USERNAME>
```
