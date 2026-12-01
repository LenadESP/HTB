# SSH KEY DROPPING

## What is it
Getting a shell over [[SSH (Secure Shell)|SSH]] without a password by writing your own public key into a target user's `~/.ssh/authorized_keys`. Once the key is there, `sshd` accepts your private key as that user.

---

## When it applies
- SSH accepts public key auth (it usually does) and you have **any write primitive** on the target user's `.ssh` folder or `authorized_keys`.
- Port 22 asks for a key and you have no password: that's exactly the case where this is the way in.

Write primitives that work:
- Direct write to the home directory (you're that user, or it's writable).
- A file-write binary you can run as root, e.g. [[Knowledge bases#GTFOBins|GTFOBins]] **File write** entries (`iptables-save -f`, `tee`, `cp`...).
- A writable share mounted in the home directory ([[NFS (network file system)]]).
- A script or service running as the target that writes a file where you choose ([[Jupiter]], `hostPath` in [[Kubernetes]]).

---

## Steps

```bash
# 1. Generate a key pair (no passphrase, so it works non-interactively)
ssh-keygen -t ed25519 -f ./pwn -N ""

# 2. Get the public key onto the target's authorized_keys
#    (method depends on the write primitive; see examples below)

# 3. Log in with the private key
ssh -i ./pwn root@<target>
```

---

## Permissions and format gotchas
- `~/.ssh` must be owned by the user and not group/world-writable (`700`); `authorized_keys` should be `600`. With `StrictModes` on (the default), `sshd` ignores the file if these are wrong and key login silently fails.
- The key must be a **single line** (`ssh-ed25519 AAAA... comment`). A key that wraps onto two lines won't parse.
- `sshd` skips lines that aren't valid keys and keeps reading the rest of the file. So junk around your key is tolerated, as long as your key line is intact.
- If the write creates a new file, check its owner. A root-owned `authorized_keys` written as root is fine for root; for another user it must be owned by that user.

---

## Examples

**[[Backfire]] (root via `iptables-save`):**
- `sudo -l` allowed `/usr/sbin/iptables-save` as root.
- Put the public key in an `iptables` rule **comment** that contains a newline, so the key lands on its own line in the saved output. The rule text on the other line is invalid, so `sshd` skips it.
- `iptables-save -f /root/.ssh/authorized_keys` overwrites root's keys with that output.
- `ssh -i ./pwn root@<target>` → root.

**[[Jupiter]] (jovian via Jupyter):**
- The Jupyter notebook ran as *jovian* and had a Python shell, so the key was written straight to `/home/jovian/.ssh/authorized_keys`, then SSH in.
- Same trick later for root through a root-run binary that copied a file into `/root/.ssh`.

---

## Why it works
SSH key auth is a trust relationship that lives in a plain text file. Whoever can write that file (or the directory above it) becomes a login for that account, which is why it's a go-to escalation: write access to `authorized_keys` as root is root.
