
---
# 1. Overview

```
- Platform - Tryhackme
- Difficulty - Easy
- Operating System - Linux
- Skills Learned - Privilege Escalation
```

---
# 2. Reconnaissance

```
- The first step of recon is starting with nmap - 
  
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-07 15:22 IST
Nmap scan report for 10.48.155.208
Host is up (0.026s latency).
Not shown: 997 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.2p1 Debian 2+deb12u6 (protocol 2.0)
| ssh-hostkey: 
|   256 15:0c:fd:a9:37:a1:1f:cd:11:be:1d:f9:16:e6:6d:3d (ECDSA)
|_  256 db:46:02:5f:ef:78:12:0e:60:8f:12:44:f1:70:12:59 (ED25519)
80/tcp   open  http    Apache httpd 2.4.62 ((Debian))
| http-title:             MagnusBilling        
|_Requested resource was http://10.48.155.208/mbilling/
|_http-server-header: Apache/2.4.62 (Debian)
| http-robots.txt: 1 disallowed entry 
|_/mbilling/
3306/tcp open  mysql   MariaDB 10.3.23 or earlier (unauthorized)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.95%E=4%D=12/7%OT=22%CT=1%CU=32271%PV=Y%DS=3%DC=T%G=Y%TM=6B16820
OS:1%P=x86_64-pc-linux-gnu)SEQ(SP=100%GCD=1%ISR=110%TI=Z%CI=Z%II=I%TS=A)SEQ
OS:(SP=102%GCD=1%ISR=10B%TI=Z%CI=Z%II=I%TS=A)SEQ(SP=107%GCD=1%ISR=108%TI=Z%
OS:CI=Z%II=I%TS=A)SEQ(SP=108%GCD=1%ISR=10C%TI=Z%CI=Z%II=I%TS=A)SEQ(SP=108%G
OS:CD=2%ISR=10B%TI=Z%CI=Z%II=I%TS=A)OPS(O1=M4E8ST11NW7%O2=M4E8ST11NW7%O3=M4
OS:E8NNT11NW7%O4=M4E8ST11NW7%O5=M4E8ST11NW7%O6=M4E8ST11)WIN(W1=F4B3%W2=F4B3
OS:%W3=F4B3%W4=F4B3%W5=F4B3%W6=F4B3)ECN(R=Y%DF=Y%T=40%W=F507%O=M4E8NNSNW7%C
OS:C=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%
OS:T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD
OS:=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S
OS:=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK
OS:=G%RUCK=G%RUD=G)IE(R=Y%DFI=N%T=40%CD=S)

Network Distance: 3 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE (using port 53/tcp)
HOP RTT     ADDRESS
1   8.24 ms 192.168.128.1
2   ...
3   9.69 ms 10.48.155.208

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 26.42 seconds

- After visiting site i can see a login panel so lets try to penetrate it.
  
- once i got this site i tried sql injections but i didnt worked so next thing i tried i directory brute forcing
```

![Pasted image 20261207153330](../../../../Images/Pasted%20image%2020261207153330.png)

## - Dirsearch Result

```
dirsearch -u http://10.48.155.208/mbilling/ -x 403
/usr/lib/python3/dist-packages/dirsearch/dirsearch.py:23: DeprecationWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html
  from pkg_resources import DistributionNotFound, VersionConflict
/usr/lib/python3/dist-packages/dirsearch/lib/core/fuzzer.py:280: SyntaxWarning: 'break' in a 'finally' block
  break
/usr/lib/python3/dist-packages/pyparsing/core.py:5637: SyntaxWarning: 'return' in a 'finally' block
  return f"{type(self).__name__}: {retString}"

  _|. _ _  _  _  _ _|_    v0.4.3
 (_||| _) (/_(_|| (_| )

Extensions: php, aspx, jsp, html, js | HTTP method: GET | Threads: 25 | Wordlist size: 11460

Output File: /home/axchawkeye/reports/http_10.48.155.208/_mbilling__26-12-07_15-39-00.txt

Target: http://10.48.155.208/

[15:39:00] Starting: mbilling/
[15:39:19] 301 -  325B  - /mbilling/archive  ->  http://10.48.155.208/mbilling/archive/
[15:39:19] 200 -  413B  - /mbilling/assets/                                 
[15:39:19] 301 -  324B  - /mbilling/assets  ->  http://10.48.155.208/mbilling/assets/
[15:39:24] 200 -    4KB - /mbilling/CONTRIBUTING.md                         
[15:39:25] 200 -    0B  - /mbilling/cron.php                                
[15:39:31] 200 -  332B  - /mbilling/index.php                               
[15:39:31] 404 -    1KB - /mbilling/index.php/login/                        
[15:39:33] 301 -  321B  - /mbilling/lib  ->  http://10.48.155.208/mbilling/lib/
[15:39:34] 200 -    7KB - /mbilling/LICENSE                                 
[15:39:34] 200 -  600B  - /mbilling/lib/                                    
[15:39:37] 200 -    2KB - /mbilling/modern.json                             
[15:39:37] 200 -    2KB - /mbilling/modern.jsonp                            
[15:39:43] 200 -    2KB - /mbilling/README.md                               
[15:39:43] 301 -  327B  - /mbilling/resources  ->  http://10.48.155.208/mbilling/resources/
[15:39:44] 200 -    0B  - /mbilling/resources/                              
[15:39:49] 200 -  411B  - /mbilling/tmp/                                    
[15:39:49] 301 -  321B  - /mbilling/tmp  ->  http://10.48.155.208/mbilling/tmp/
                                                                             
Task Completed
```

```
- After visiting many directories i didnt found anything special but there was readme.md file which showed the version of magnus billing so i searched it on the internet for any known CVE.
  
- After i got the cve i searched it in msfconsole and found an rce.
```
# 3. Initial Access

![Pasted image 20261209140023](../../../../Images/Pasted%20image%2020261209140023.png)

```
- Once i set all the options i got the reverse shell.
```

![Pasted image 20261209140825](../../../../Images/Pasted%20image%2020261209140825.png)

```
- The reverse shell helped me to get the access of directories of the server so first i thing i did is to explore "home" directory because of this i found the first user flag.
```

![Pasted image 20261209141907](../../../../Images/Pasted%20image%2020261209141907.png)
# 4. Privilege Escalation

```
- Now its time for privilege escalation and get the root access.
- So the most basic thing i tried to get the reverse shell is to try "sudo  -l" and i got the command which i can run as a root 
```

![Pasted image 20261209162531](../../../../Images/Pasted%20image%2020261209162531.png)

```
- I searched this on google for privilege escalation and got the answer for PE.
```

![Pasted image 20261209162714](../../../../Images/Pasted%20image%2020261209162714.png)

```
- Following all commands helped me to get the root access.
```

![Pasted image 20261209163137](../../../../Images/Pasted%20image%2020261209163137.png)

```
- Hence i solved the lab.
```

