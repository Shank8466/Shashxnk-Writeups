
---
# 1. Overview

```
- Platform - Tryhackme
- Difficulty - Easy
- Operating System - Linux
- Skills Learned - 
```

---

# 2. Reconnaissance

```
- Lets start the recon with nmap scan

nmap -sC -sV -A -O -T4 10.48.129.13
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-30 23:54 IST
Nmap scan report for 10.48.129.13
Host is up (0.015s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.14 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 25:42:16:da:e9:42:0c:6d:c1:a8:0e:89:fd:63:df:bd (ECDSA)
|_  256 e1:6b:3a:00:3a:53:86:a2:8f:78:bc:e2:ac:04:04:fc (ED25519)
5000/tcp open  http    Werkzeug httpd 3.0.1 (Python 3.12.3)
|_http-title: TryHeartMe \xE2\x80\x94 Shop
|_http-server-header: Werkzeug/3.0.1 Python/3.12.3
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.95%E=4%D=12/30%OT=22%CT=1%CU=40566%PV=Y%DS=3%DC=T%G=Y%TM=6B354C
OS:71%P=x86_64-pc-linux-gnu)SEQ(SP=101%GCD=1%ISR=108%TI=Z%CI=Z%II=I%TS=A)SE
OS:Q(SP=101%GCD=1%ISR=109%TI=Z%CI=Z%II=I%TS=A)SEQ(SP=102%GCD=1%ISR=10C%TI=Z
OS:%CI=Z%TS=A)SEQ(SP=103%GCD=1%ISR=109%TI=Z%CI=Z%TS=A)SEQ(SP=104%GCD=1%ISR=
OS:10B%TI=Z%CI=Z%II=I%TS=A)OPS(O1=M4E8ST11NW7%O2=M4E8ST11NW7%O3=M4E8NNT11NW
OS:7%O4=M4E8ST11NW7%O5=M4E8ST11NW7%O6=M4E8ST11)WIN(W1=F4B3%W2=F4B3%W3=F4B3%
OS:W4=F4B3%W5=F4B3%W6=F4B3)ECN(R=Y%DF=Y%T=40%W=F507%O=M4E8NNSNW7%CC=Y%Q=)T1
OS:(R=Y%DF=Y%T=40%S=O%A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%
OS:S=A%A=Z%F=R%O=%RD=0%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(
OS:R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F
OS:=AR%O=%RD=0%Q=)U1(R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G
OS:%RUD=G)IE(R=Y%DFI=N%T=40%CD=S)

Network Distance: 3 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE (using port 199/tcp)
HOP RTT     ADDRESS
1   6.63 ms 192.168.128.1
2   ...
3   6.79 ms 10.48.129.13

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 22.03 seconds  

```

```
- The website is hosted on 5000 port so lets visit it.
  
- I saw this interface so first thing i did is to login and do some manual recon so that burpsuite can capture all the request in http history.
  
- After some recon i saw a interesting thing while buying a product.
```

![Pasted image 20261231000944.png](Pasted%20image%2020261231000944.png)

![Pasted image 20261231001301.png](Pasted%20image%2020261231001301.png)

```
- There is a jwt token so i decoded it using a website.
```

![Pasted image 20261231001447.png](Pasted%20image%2020261231001447.png)

```
- Here we can see we are just a user and we cant but anything because dont have credits so lets change role from "user" to "admin" and encode it but first send the request to repeater.
```

![Pasted image 20261231001750.png](Pasted%20image%2020261231001750.png)

![Pasted image 20261231001728.png](Pasted%20image%2020261231001728.png)

```
- Now we are admin and we can buy anything.
  Hence its Pwned.
```

![Pasted image 20261231001859.png](Pasted%20image%2020261231001859.png)

![Pasted image 20261231001934.png](Pasted%20image%2020261231001934.png)

---
