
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
- Lets start the recon with nmap.
  
nmap -sC -sV -A -O -T4 10.48.153.19      
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-12 13:15 IST
Nmap scan report for 10.48.153.19
Host is up (0.015s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
85/tcp open  http    Apache httpd 2.4.7 ((Ubuntu))
|_http-title: 0H N0! PWN3D 4G4IN
|_http-server-header: Apache/2.4.7 (Ubuntu)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.95%E=4%D=12/12%OT=85%CT=1%CU=39285%PV=Y%DS=3%DC=T%G=Y%TM=6B1CFB
OS:AD%P=x86_64-pc-linux-gnu)SEQ(SP=100%GCD=1%ISR=10D%TI=Z%CI=I%II=I%TS=8)SE
OS:Q(SP=104%GCD=1%ISR=10A%TI=Z%CI=I%II=I%TS=8)SEQ(SP=107%GCD=1%ISR=109%TI=Z
OS:%CI=I%II=I%TS=8)SEQ(SP=107%GCD=1%ISR=10B%TI=Z%CI=I%II=I%TS=8)SEQ(SP=F5%G
OS:CD=1%ISR=102%TI=Z%CI=I%II=I%TS=8)OPS(O1=M4E8ST11NW7%O2=M4E8ST11NW7%O3=M4
OS:E8NNT11NW7%O4=M4E8ST11NW7%O5=M4E8ST11NW7%O6=M4E8ST11)WIN(W1=68DF%W2=68DF
OS:%W3=68DF%W4=68DF%W5=68DF%W6=68DF)ECN(R=Y%DF=Y%T=40%W=6903%O=M4E8NNSNW7%C
OS:C=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%
OS:T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD
OS:=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S
OS:=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK
OS:=G%RUCK=G%RUD=G)IE(R=Y%DFI=N%T=40%CD=S)

Network Distance: 3 hops

TRACEROUTE (using port 80/tcp)
HOP RTT      ADDRESS
1   17.59 ms 192.168.128.1
2   ...
3   17.82 ms 10.48.153.19

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 23.23 seconds

- Hmm website is on port 85 thats interesting.
```

![Pasted image 20261212132903](../../../../Images/Pasted%20image%2020261212132903.png)

```
- This lead me to this website so i did some directory discovery using gobuster.
```

## - Gobuster result

```
gobuster dir -u "http://10.48.153.19:85/" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 50 -x js,php,txt,html,git

===============================================================
Gobuster v3.8
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.48.153.19:85/
[+] Method:                  GET
[+] Threads:                 50
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8
[+] Extensions:              js,php,txt,html,git
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/index.html           (Status: 200) [Size: 647]
/app                  (Status: 301) [Size: 312] [--> http://10.48.153.19:85/app/]
/server-status        (Status: 403) [Size: 292]
Progress: 1283924 / 1323348 (97.02%)[ERROR] error on word t7145.js: timeout occurred during the request
Progress: 1323348 / 1323348 (100.00%)
===============================================================
Finished
===============================================================

```

```
- The result helped us to find "/app" so i visited it and got this.
```

![Pasted image 20261212133337](../../../../Images/Pasted%20image%2020261212133337.png)

![Pasted image 20261212133402](../../../../Images/Pasted%20image%2020261212133402.png)

```
- A new website and login page.
```
# 3. Initial Access

![Pasted image 20261212133510](../../../../Images/Pasted%20image%2020261212133510.png)

```
- I tried some basic username and password such as admin and password and boom we in
```

![Pasted image 20261212134534](../../../../Images/Pasted%20image%2020261212134534.png)

```
- The next thing i did to check version of this concrete cms using wappalyzer and got the version so i searched it on google and got the hacker one report for rce using those steps i got the rce.
  
here is the link - https://hackerone.com/reports/768322
```

```
- After uploading shell php as shown in report i got the shell.
```

![Pasted image 20261212135656](../../../../Images/Pasted%20image%2020261212135656.png)

![Pasted image 20261212135807](../../../../Images/Pasted%20image%2020261212135807.png)

![Pasted image 20261212160905](../../../../Images/Pasted%20image%2020261212160905.png)

```
- There are 2 users in home directory but i cant access it so i did some manual recon instead of using linpeas and after some recon i found a file databas.php and from that i found credentials.
```

![Pasted image 20261212161056](../../../../Images/Pasted%20image%2020261212161056.png)

```
- So after getting credentials i changed the user to toad 
- toad gave me access of toad directory so i did some investigation there too and ".bashrc" file inside that file there was pwd token of environment variable which was base64 encoded so i converted 
```

![Pasted image 20261212163653](../../../../Images/Pasted%20image%2020261212163653.png)

![Pasted image 20261212163705](../../../../Images/Pasted%20image%2020261212163705.png)

```
- This password helped to change user to mario and because of that i got the first flag but only root can access it so its time to do privilege escalation
```

---
# 4. Privilege Escalation

```
- So, we can’t read the content of user.txt as mario. I ran linpeas again as mario, and found that /etc/hosts is writable.
```

![Pasted image 20261212165023](../../../../Images/Pasted%20image%2020261212165023.png)

```
- I ran ‘pspy’ to check all running processes and cron jobs without root access.
```

![Pasted image 20261212165108](../../../../Images/Pasted%20image%2020261212165108.png)

```
- So there’s a cron job which executes with root privilege every minute:

> **curl mkingdom.thm:85/app/castle/application/counter.sh**

- I modified the /etc/hosts file to add my **attacking machine IP** and **mkingdom.thm** as the corresponding hostname. Then I created the folder path /app/castle/application on my attacking machine and placed counter.sh there with a reverse shell payload.
```

![Pasted image 20261212165200](../../../../Images/Pasted%20image%2020261212165200.png)

```
- I started a python server at port 85, and a Netcat listener.
```

![Pasted image 20261212165237](../../../../Images/Pasted%20image%2020261212165237.png)

```
Now as root user, we can read both user.txt and root.txt.
```