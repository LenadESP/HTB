# HTB - Backfire

---
## General Info
- OS: Linux Debian
- Open ports: 22, 443, 8000
- Filtered ports: 5000, 7096
- Running services: OpenSSH:22(9.2p1), nginx:443:8000(1.22.1)
- Endpoints: -
- VHosts: -
- Auth: -
- Pwnd date: 1/12/2026

---
## Enumeration  

- THIS IS SO COOOOL
- Ok creds time
  `ilya:CobaltStr1keSuckz!`, `sergej:1w4nt2sw1tch2h4rdh4tc2`.
- OK OK OK sooo fast, there's a lot of ports open, and when you go to the port 8000, you have directory listing enabled, and it gives you two files: `disable_tls.patch`, a git diff showing how they disabled tls in a local service (we'll defo exploit this later), and `havoc.yaotl`, which, according to DeepSeek, is a config file for havoc, a C2 C&C software. Which. Ok this is so fucking cool. Ok sorry sorry XD. Basically, we're the red team attacking some bad actors. Love the thematics. Let's see how good their OPSEC is, because those creds were in the havoc file. 
- Ooookay so it forces [[SSH (Secure Shell)|SSH]] pubkeys. I genuinelly wonder what those creds can be for.

> Ok, I'mma note it here, since it's gonna be messy, but those files give me a lot of info. First, there's a local Teamserver running binded to 127.0.0.1, port 40056. That's the service TLS got disabled from. Also, there's another "listener" (idk wtf it is) binded to localhost on port 8443.

- Huhhh. I'm thinking about it, and I need a rubber duck, so ya'll will be it ok? So, I know there's a backend, exploitable probably, binded to 127.0.0.1, but I can't seem to get into it. Port 443, as far as I'm concerned, is empty. I've fuzzed the shiiit out of it: raft words, files and extensions, in it's large format. I have also tested it for subdomains, forcing backfire.htb as the domain name, and nothing. Then, port 8000 doesn't have much either tbh. Those files, which I have downloaded already. And port 22 asks for a pubkey, so that's not the path either. Which leaves me with almost no attack surface, as long as I don't get an [[SSH (Secure Shell)|SSH]] key... What. I'm sooo genuinely confused LMFAO. Ok, I don't like it, but time to use the guided mode a little bit. 
---
## Exploitation  

-  Ok I'm confused to say the least. I'll add the explanation here, but basically, I've ran a PoC and I have a shell.
> [INSERT EXPLANATION WHEN UNDERSTOOD LMFAOOOO]
- So, nice, we got a foothold as ilya. Let's see what this machine has to show me.
- Well. Lol. *ilya* IS the user. Got user flag

---
## PrivEsc

-  So, I'm *ilya* basically. Let's see what this machine is all about. 
- Okkkaaaay changing sections

---
## There's another one

- Yep. There's another C&C framework, running as sergej. Good thing: it's exploitable. Bad thing: [[SSH (Secure Shell)|SSH]] tunneling is fucking pranking me today. Bad thing: DeepSeek spoiled the whole fucking machine, sooo... yeah. I SWEAR TO-
- Ok, I'm chill now. Soooo basically, there's a service (HardHatC2) running locally on port 7096, and the thing is that in *ilya*'s home, there's a file saying that *sergej* installed that and didn't change the defaults. By default, the JWT signing key is the same. But, I have two issues with this: 1, I can't seem to be able to log in, since the tunnel is somehow broken. 2, I don't have a valid token, so I have to research the C2 to be able to forge a valid one. Step by step.
- ... wha. XDDDDDD OKK so this is... new??? AJAHAHHAHHAHA. Basically, firefox went bazinga on me and didn't wanna work and chrome did. I guess bro. Whatever, WE GOT RCE AS *sergej*. NOW we start privesc. Sad thing I know how to lol.

---
## PrivEsc
PSD: my pwnbox rebooted. Fuck HTB, fuck my life, fuck the moment I decided to get into cybersec :). I'm rooting this piece of shit out of pure spite. OH I REALLY HATE MY FUCK ASS LIFE. I HAD THE CVE ON /TMP. WITH MY PAYLOAD. WITH EVERYTHING. AGHHHHHHHHHHHHHHHHHHHHHHHHHHHHHH.

-  I got the shell. Again. After half a fucking hour. Ok, `sudo -l` time.

:)

```linux
sergej@backfire:~$ sudo -l
Matching Defaults entries for sergej on backfire:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin, use_pty

User sergej may run the following commands on backfire:
    (root) NOPASSWD: /usr/sbin/iptables
    (root) NOPASSWD: /usr/sbin/iptables-save
```

- Ooookay soooo remember [[Knowledge bases#GTFOBins|GTFOBins]]? yeah well this is where I'mma find my thing.
- Okay this is cool. I use iptables to drop the key in a multiline comment, since [[SSH (Secure Shell)|ssh]] just ignores those that are invalid, and then I use the save one to overwrite the root authorized keys ([[SSH key dropping]]).

```linux
(myenv) ┌─[eu-dedivip-3]─[10.10.15.210]─[lenadesp@htb-dhlef6zfpn]─[/tmp/CVE-2024-41570-Havoc-C2-RCE]
└──╼ [★]$ ssh root@10.129.97.17
Linux backfire 6.1.0-29-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.123-1 (2025-01-02) x86_64
root@backfire:~# 
```

### LOOK AT THAT BABYYYYYY AFTER SOO LOOOONG YESSSS.

- Got root flag.

---
## Rabbit holes

 - I plead the fifth.

---
## Attack chain

- Port 8000 directory listing → `havoc.yaotl` leaks `ilya` and `sergej` creds
- Port 22 wants a pubkey, so creds alone don't get [[SSH (Secure Shell)|SSH]] in
- Havoc C2 RCE PoC ([[CVE-2024-41570]]) → shell as *ilya*
- Got user flag
- Forge HardHatC2 JWT (default signing key) → RCE as *sergej*
- `sudo -l` → `iptables-save` as root
- [[Knowledge bases#GTFOBins|GTFOBins]] `iptables-save -f` file write → overwrite `/root/.ssh/authorized_keys` ([[SSH key dropping]])
- `ssh -i <key> root@10.129.97.17` → root
- Got root flag

---
## Learnt

- Honestly? Mostly just perfectioning techniques I already knew, over and over again. Memorizing some commands, etc. Also, half of when I read the writeup was bc I was desperate about now finding an attack surface (tbh I still don't understand the exploit, I'mma read the CVE now), half of it was just firefox being a pussy. Oh, and I shouldn't use DeepSeek often. Everytime I've mentioned anything about the stack, it just completely spoiled half the machine, and I tried not to look but I glanced at the `iptables` command, and instantly knew about [[Knowledge bases#GTFOBins|GFTOBins]] and `sudo -l`. Experience really fucked me up this time lmfao.
  
---
## Notes  
- Machine rating: Meh, hard to get it right, but kinda mid looking easy.
  
  