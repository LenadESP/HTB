# HTB - Stream

---
## General Info
- OS: Linux
- Open ports: 22, 80, 8081, 39743
- Running services: OpenSSH:22(9.6p1), nginx:80(1.24.0), Uvicorn:8081
- Endpoints:
- VHosts: api.htb-airport.htb, db.htb-airport.htb
- Auth:
- Pwnd date:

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

-  

---
## PrivEsc

-  

---
## Rabbit holes

 - 

---
## Attack chain

- 

---
## Learnt

- 
---
## Notes  
- Machine rating:
  
