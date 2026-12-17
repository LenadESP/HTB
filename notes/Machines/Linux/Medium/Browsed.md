# HTB - Browsed

---
## General Info
- OS: Linux
- Open ports: 22, 80
- Running services: OpenSSH:22(9.6p1), Nginx:80(1.24.0), Gitea:3000(1.24.5)
- Endpoints: -
- VHosts: browsedinternals.htb
- Auth: lol
- Pwnd date:

---
## Enumeration  

- Ok right now's Lenad is already in the lateral part, but I think I need to write this, so summing up fast:
- Basically, in port 80, you can send a chrome extension and the backend, using chrome-for-testing, headless, executes it. This also gives us a bunch of info, but lemme skip all the enumeration that I really don't care about tbh: There's a vhost, browsedinternals.htb. My first guess is that it was public, but claude (mf) was soooo convincing that I didn't check it and instead tried to manipulate that bot to send the info to the service. It was indeed public, running [[Gitea]], vulnerable to [[CVE-2025-68937]], so I executed it and I got a shell as git. Starting lateral.w

> Technical nerdy details: basically, when you upload the extension, you get the full chrome execution log. That's where you find about the vhost, which I'm assuming is the intended thing to do in the machine, aka, it's a stub that gives you info, not a foothold. Interesting design, ngl.

---
## Lateral movement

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
  
  