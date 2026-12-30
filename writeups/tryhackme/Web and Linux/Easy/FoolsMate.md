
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
- Lets start the nmap recon but its not worth it.
  
- So lets visit the ip address.
  
- I got this chess site with one move to checkmate but when i move the rook it shows me a pop up.
  
- So lets capture the request in burpsuite.
```

![[Pasted image 20261230102511.png]]

![[Pasted image 20261230102628.png]]

```
- I captured the request by moving rook one step ahead.
  
- Lets send it to repeater.
```

![[Pasted image 20261230102954.png]]

```
- I changed the value from "a3" to "a8" and got the flag
```

![[Pasted image 20261230103124.png]]

```
- Hence we solved it.
```
