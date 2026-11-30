# HTB - Stream

---
## General Info
- OS: Linux
- Open ports: 22, 80, 8081, 39743
- Running services: OpenSSH:22(9.6p1), nginx:80(1.24.0), Uvicorn:8081
- Endpoints:
- VHosts: api.htb-airport.htb, db.htb-airport.htb
- Auth:
- Pwnd date: 30/11/2026

---
## Enumeration  

- Ran nmap.... you know this shit, let's get into what's interesting lmfao.
- Ok, the machine has been so interesting that I haven't written anything, so this is the full dump of the enumeration basically lol. 

> Obviously, as far as I know

- So first, what are those services. I have, in port 80, a page that doesn't really say much, doesn't really give much back... until I found /actuator/heapdump. (A pain in the ass to find, I had claude write me a custom wordlist). That's a heap dump of ClickHouse, now you'll understand what I mean by that.
- There's a service, in port 80, that's ClickHouse. Connected to a db we yet don't know much about, and it asks for credentials, constantly, like obssesively. You barely can do something without them. So, the heap dump is basically a Java memory dump of that service, which I'm actively hunting for credentials.
 - The other half of the machine is the port 8081, which is an ingest that takes AIDX XML, which is an airport standard for flights and all of that. So far, I haven't been able to exploit it, after trying [[XXE (XML External Entity Injection)|XXE]] for quite some time. Actually, I don't know. This was a blind [[XXE (XML External Entity Injection)|XXE]] probe. Which is gonna be interesting in about 3 lines.

- So now, summing up, I'm trying to read the heap and find the credentials to see if I get a foothold.
- Gotcha, motherfucker. *svc_events:Yl4aCgh4y2PnU*. Let's see if I get a foothold, or something at all lol.
- Yep. Exactly as I thought. This DB is where my posts go to, the airline DB basically. So now I can test [[XXE (XML External Entity Injection)|XXE]] without going in blindly, nice. Let's see if I get anything working. 
- Soooooo. My [[XXE (XML External Entity Injection)|XXE]] isn't being parsed at all LMFAO. No [[XXE (XML External Entity Injection)|XXE]] then, I guess.
  
---
## Exploitation  

> I read a writeup. I know I know, long time without doing it, but I GENUINELY couldn't get shit to work and I had almost exhausted all my ideas. I tried EVERYTHING, but couldn't get it working. Well, guess what. Yeah. [[XXE (XML External Entity Injection)|XXE]]. I SWEAR TO FUCKING GOD HTB I FUCKING HATE YOU. 
> Don't ask me what flavour, listen to claude: Ok this is longer LMFAO. Basically, 1, I was reading through the wrong path (the one that only had the line, but not the answers) and I was inserting into the wrong path. nice.

> Did various things wrong, looking back. 1st, I let myself be directed by claude, when the instinct should've come from me. Honestly, I was tired, and I genuinelly don't understand the AIDX XML thing yet (shit, I barely understand XML LMFAO). Second, didn't realize that Kafka (a prefix widely found in the DB), referred to a service. I still don't know which tbh, I'll research it rn, but it's a service, which made it an appropiate target for an OOB-read, an [[XXE (XML External Entity Injection)|XXE]] or whatever. Also, it is probably the backend parser, so I could've found the [[XXE (XML External Entity Injection)|XXE]] with that. Idk, a lot of things went wrong.

- Enough crying. The writeup basically reads a Kafka config file and it contains credentials. As I've seen (spoiled sadly, but kinda obvious), those creds work in [[SSH (Secure Shell)|SSH]]. `svc_infra:Ny2hdpme$bwT3`

>Nice trick (I didn't catch it): The ssh credentials contain special caracters, so you have to send it this way (because $ is taken as a variable in bash):
>  `sshpass -p 'Ny2hdpme$bwT3' ssh -o StrictHostKeyChecking=no svc-infra@10.129.247.123`

- Got a SSH terminal as *svc-user*. Let's see what this has got.

---
# This. machine. is. a piece. of. shit.
## Lateral
- Literally brute forcing the password of *martin-cole*. No fucking joke. *martin_cole:tinkerbell*.
- Yeah. In rockyou.txt. Hate this shit. I had to search the writeup, no joke. Ok, privesc, I guess.

Gonna paste the user flag out of pure fucking spite.
10bddb976ad6b5e3ffe2a8bcfd15f971

- Got user flag.

---
## PrivEsc

-  Ok this is interesting. Long story short, I have a kopia backup that has logs from ClickHouse, and the error's one is leaking a credential in the DB, *default:N3v3rs33nD4T4*. Let's see what I can do with this user.
- Ok the privesc was actually kinda nice, but I was fucking mad so I literally just kinda copied the privesc. Basically, easily, once you use those creds, you get arbitrary file r/w. With that, piecing it together with a custom, root script in /opt, which runs another script (that we can write with the DB thingie)... See where this is going?
- `os.popen("chmod +s /bin/bash")`, and I got root.
- Got root flag

---
## Rabbit holes

 - Quite some, because this machine has been created with the tip of the dic-

---
## Attack chain

- /actuator/heapdump leak → ClickHouse creds (svc_events)
- Second-order XXE via Kafka → arbitrary file read
- Read server.properties → SASL cred svc_infra
- Password reuse → SSH as svc-infra
- su brute-force (rockyou) → martin_cole:tinkerbell
- Got user flag
- Kopia backup → ch-logs err.log → ClickHouse default password
- ClickHouse default (FILE priv) → file() overwrites root formatter script
- Kafka DLQ msg triggers aidx-dlq-drainer (root) → SUID /bin/bash
- Got root flag

---
## Learnt

- I hate HTB
---
## Notes  
- Machine rating: easy ish, a pain in the ass.
  
