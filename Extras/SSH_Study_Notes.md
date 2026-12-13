# SSH (Secure Shell) - Complete Study Notes (Extended Edition)

**Self-study guide - from first principles to advanced real-world use**  
**Prepared from:** standard references - OpenSSH documentation and man pages, IETF RFC 4251-4254 (SSH-2), RFC 4253/4252/4254 layer specs, cloud-provider documentation (AWS/GCP/Azure), and the official Raspberry Pi documentation.

---

## 0. How to use these notes

1. Sections 1-3 are the **theory core** - what SSH is, the full handshake, and **how the cryptography actually works** (Section 2.4-2.6 is the depth most guides skip).
2. Sections 4-6 are the **daily-driver skills**: keys (including per-key restrictions), commands, connection recipes.
3. Section 7 is now a **full sshd_config and client-config reference** (including Match blocks and connection multiplexing).
4. Sections 8-10 add **sshfs, git-over-SSH, tunneling patterns, jump hosts, and hardening with verification**.
5. Section 11 is the **troubleshooting table + how to read `ssh -v` output** - keep it open whenever something breaks.
6. Revise with Sections 13-14 and test yourself with Section 15 (20 MCQs, 10 short, 10 long).

---

## 1. What SSH is

### 1.1 Definition

**SSH (Secure Shell)** is a **cryptographic network protocol** for operating network services **securely over an unsecured network**. Its best-known use is **remote command-line login** to another machine (a "secure remote shell"), plus secure file transfer and port forwarding. Everything - including the password exchange - travels **encrypted**.

### 1.2 History (short but interview-friendly)

| Year | Event |
|---|---|
| 1995 | **Tatu Ylonen** creates SSH (SSH-1) at **Helsinki University of Technology** after a password-sniffing attack on the university network |
| 1995-1999 | SSH-1 widely adopted; security flaws found over time |
| 1997+ | **SSH-2** protocol designed - a complete rewrite, far more secure |
| 1999 | **OpenSSH** born inside the **OpenBSD** project - the free, most widely used SSH implementation today |
| 2006 | IETF standardizes SSH-2 as **RFC 4251-4254**; SSH-1 is now obsolete |

### 1.3 SSH-1 vs SSH-2 (know the difference)

| Aspect | SSH-1 | SSH-2 |
|---|---|---|
| Design | Single monolithic protocol | Clean layering (TRANS/USERAUTH/CONNECT) |
| Integrity | Weak CRC32 check | **HMAC / AEAD** |
| Key exchange | Server-authenticated RSA exchange | **Diffie-Hellman families** (incl. curve25519) |
| Ciphers | Old (3DES, single-DES, Blowfish) | Modern (AES-GCM, ChaCha20-Poly1305) |
| Man-in-the-middle resistance | Weak | Strong (host-key + negotiated KEX) |
| Status | **Obsolete - do not enable** | Current standard (RFC 4251-4254) |

### 1.4 SSH vs Telnet (the classic comparison)

| Aspect | Telnet | SSH |
|---|---|---|
| Data transfer | **Plaintext** - passwords readable by anyone sniffing | Fully **encrypted** |
| Authentication | Password (plaintext) | Password, **public-key**, certificates, 2FA |
| Integrity | None | **HMAC** message authentication |
| Server identity | No verification | **Host keys** + known_hosts verification |
| Default port | 23 | **22** |
| Verdict | Legacy only - do not use | The standard for remote administration |

---

## 2. How SSH works (architecture and encryption)

### 2.1 The model

- SSH is a **client-server protocol**: the machine you sit at runs an **SSH client** (`ssh`); the remote machine runs the **SSH server/daemon** (`sshd`) listening on **TCP port 22** by default.
- The client and server **negotiate algorithms**, authenticate each other, and then open an **encrypted session** that can carry terminals, files, and forwarded ports.

### 2.2 The three protocol layers (SSH-2, RFC 4251-4254)

| Layer | RFC | Job |
|---|---|---|
| **Transport (SSH-TRANS)** | RFC 4253 | Algorithm negotiation, **key exchange**, server host authentication, **symmetric encryption**, integrity (HMAC/AEAD), optional compression, **rekeying** |
| **User authentication (SSH-USERAUTH)** | RFC 4252 | Proves the **user's** identity to the server (publickey, password, keyboard-interactive, host-based) |
| **Connection (SSH-CONNECT)** | RFC 4254 | **Multiplexes the single secure connection into channels**: interactive shells, exec requests, X11, port forwarding, SFTP subsystem |

### 2.3 The handshake - step by step

1. **TCP connection** to port 22; client and server exchange **protocol version strings** (e.g., `SSH-2.0-OpenSSH_9.6`).
2. **Algorithm negotiation (KEXINIT):** each side sends its supported key-exchange, host-key, cipher, MAC, and compression lists; they pick the strongest common set.
3. **Key exchange (Diffie-Hellman / ECDH, typically curve25519-sha256):** both sides derive a **shared secret** that never travels on the wire. The server signs the exchange hash with its **host key** - the client checks the fingerprint against `known_hosts` to confirm the server's identity (defeats man-in-the-middle attacks).
4. **NEWKEYS:** both sides switch to the negotiated **symmetric session keys**, derived from the DH shared secret plus the exchange hash (separate keys and IVs for each direction).
5. **User authentication** happens over this encrypted channel (so passwords never cross the network in readable form).
6. Channels open: your shell, SFTP, forwarded ports - all multiplexed over the one TCP connection.

### 2.4 The cryptography in detail

**a) Key exchange - the Diffie-Hellman idea.** DH lets two parties build a shared secret over a public wire:

- Public numbers: a large prime `p` and a generator `g`.
- Alice picks secret `a`, sends `A = g^a mod p`. Bob picks secret `b`, sends `B = g^b mod p`.
- Alice computes `B^a mod p`, Bob computes `A^b mod p` - both equal `g^(ab) mod p`.
- An eavesdropper sees `p, g, A, B` but cannot feasibly compute the shared secret (the **discrete logarithm problem**).

**Worked toy example (p = 23, g = 5):**

```text
Alice secret a = 6 :  A = 5^6 mod 23  = 8
Bob   secret b = 15:  B = 5^15 mod 23 = 19
Alice computes 19^6  mod 23 = 2
Bob   computes 8^15  mod 23 = 2     -> shared secret = 2
(Real SSH uses 2048/3072-bit groups or Curve25519 - same principle,
 much bigger numbers, elliptic-curve math for speed and security.)
```

**b) Symmetric ciphers (the bulk encryption).**

| Cipher | Nature | Notes |
|---|---|---|
| **AES-128/256-CTR** | Block cipher in counter mode | Needs a separate MAC |
| **AES-128/256-GCM** | **AEAD** (authenticated encryption) | Encryption + integrity in one pass |
| **ChaCha20-Poly1305** | Stream cipher + Poly1305 MAC (AEAD) | Fast on CPUs without AES hardware; OpenSSH favourite |

**c) Integrity.**

- **HMAC-SHA2 family** (hmac-sha2-256/512) with **encrypt-then-MAC (EtM)** ordering.
- **AEAD ciphers** (GCM, ChaCha20-Poly1305) need no separate MAC - integrity is built in.

**d) Key derivation and rekeying.**

- From the DH shared secret + exchange hash, SSH derives **separate symmetric keys and IVs for each direction** (client->server and server->client).
- Sessions **rekey automatically** (OpenSSH default `RekeyLimit` is **1 GB of data or 1 hour**) - long sessions get fresh keys without reconnecting.

**e) Host-key algorithms.** The server signs with one of `ssh-ed25519`, `rsa-sha2-256`/`rsa-sha2-512` (SHA-1 RSA signatures are deprecated), or `ecdsa-sha2-nistp256`. The client's `known_hosts` entry must match the host key type used.

### 2.5 The two-idea summary (a favourite interview line)

- **Asymmetric cryptography** (host keys + user key pairs) proves **identities** - server and user.
- **Symmetric cryptography** (session cipher) protects the **data** - fast bulk encryption.

---

## 3. Authentication methods

### 3.1 The methods

| Method | How it works | Notes |
|---|---|---|
| **Password** | User types the account password over the encrypted channel | Easy, but brute-forceable - disable on public servers |
| **Public-key (recommended)** | Client proves possession of a **private key**; server checks the matching **public key** in `authorized_keys` | No password on the wire; the default for hardened servers |
| **Keyboard-interactive** | Server-driven prompts (e.g., OTP codes via PAM) | The natural path to 2FA |
| **Host-based** | Trusted hosts authenticate their users | Rare, LAN-only legacy |
| **GSSAPI** | Kerberos-based enterprise SSO | Corporate environments |
| **Certificate (CA) based** | Keys signed by a **SSH certificate authority** | Scales to fleets; no authorized_keys edits per user |

### 3.2 How public-key login works (the exam answer)

1. You generate a **key pair**: the **private key** (never leaves your machine, protected by a passphrase) and the **public key** (freely shared).
2. The **public key is appended** to the server account's `~/.ssh/authorized_keys` file.
3. On login, the server sends a challenge; the client **signs it with the private key**.
4. The server verifies the signature with the stored public key - if it matches, you are in. The private key itself is **never transmitted**.

### 3.3 Key algorithms

| Algorithm | Type | Notes |
|---|---|---|
| **Ed25519** | Elliptic curve (Edwards) | **Modern default recommendation** - fast, small, strong |
| **RSA** | Integer factorization | Still common; use **3072/4096-bit** keys; never below 2048; sign with SHA-2 |
| **ECDSA** | NIST curves (P-256/384/521) | Fine, but tied to NIST curves; Ed25519 preferred |
| **DSA** | Legacy | **Deprecated/disabled in modern OpenSSH** - do not generate |
| **ed25519-sk / ecdsa-sk** | FIDO2 **hardware security keys** | Touch/YubiKey-required keys - the strongest consumer 2FA story |

### 3.4 SSH certificates (CA-based authentication) - how organizations scale

The problem with plain keys at scale: every new user key must be appended to every server's `authorized_keys`. Certificates fix that:

1. The org creates a **Certificate Authority (CA)** key pair: `ssh-keygen -t ed25519 -f user_ca`.
2. A user's public key is **signed** by the CA:
   `ssh-keygen -s user_ca -I "user-alice" -n alice,deploy -V +52w id_ed25519.pub`
   - `-I` key identity, `-n` **principals** (allowed usernames), `-V` validity window. Output: a short-lived certificate `id_ed25519-cert.pub`.
3. Servers trust the CA once: `TrustedUserCAKeys /etc/ssh/user_ca.pub` in sshd_config.
4. Login: the client presents key + certificate; the server checks the **CA signature, principals, and validity window** - no per-server key edits, and certificates **expire automatically** (great for contractors and CI).

Host certificates work the same way in reverse (CA-signed host keys remove the TOFU prompt for clients via `HostCertificate` / `@cert-authority` in known_hosts).

### 3.5 Two-factor authentication (2FA) with SSH

- **FIDO2 hardware keys:** generate `ssh-keygen -t ed25519-sk` - login requires **touching** the security key (YubiKey etc.); phishing-resistant.
- **TOTP via keyboard-interactive:** PAM modules (e.g., google-authenticator) prompt for a 6-digit code after the key/password step.
- **Best practice:** key + second factor; certificates with short validity for automation.

---

## 4. Key management in practice

### 4.1 ssh-keygen - the options worth knowing

| Command | Purpose |
|---|---|
| `ssh-keygen -t ed25519 -C "comment"` | Generate modern key pair with a comment |
| `ssh-keygen -t rsa -b 4096` | Generate RSA at 4096 bits |
| `ssh-keygen -t ed25519-sk` | Hardware (FIDO2) key pair |
| `ssh-keygen -l -f ~/.ssh/id_ed25519.pub` | Show the **fingerprint** of a key |
| `ssh-keygen -p -f ~/.ssh/id_ed25519` | Change the **passphrase** |
| `ssh-keygen -c -f ~/.ssh/id_ed25519` | Change the comment |
| `ssh-keygen -y -f ~/.ssh/id_ed25519` | Re-derive the **public key from the private key** |
| `ssh-keygen -R hostname` | Remove a host from known_hosts (stale fingerprint fix) |
| `ssh-keygen -A` | Generate all **server host keys** on a fresh box |
| `ssh-keygen -s ca_key -I id -n principals pub` | Sign a key into a **certificate** (Section 3.4) |

You will be asked where to save it (default `~/.ssh/id_ed25519`) and for a **passphrase** - always set one; it encrypts the private key at rest. Output: `id_ed25519` (**private**, stays with you) and `id_ed25519.pub` (**public**, goes to servers).

### 4.2 Installing the public key on a server

```bash
ssh-copy-id user@server.example.com   # easiest way - appends to authorized_keys
```

Manual alternative:

```bash
cat ~/.ssh/id_ed25519.pub | ssh user@server \
  "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### 4.3 Server host keys (the other half of the key story)

- `sshd` has its own key pair(s) - stored at `/etc/ssh/ssh_host_ed25519_key`, `ssh_host_rsa_key`, etc. This is the **host key** the server signs the KEX with.
- On a fresh machine: `sudo ssh-keygen -A` generates all missing host keys.
- To fetch a server's public host key non-interactively: `ssh-keyscan hostname` (pipe it into known_hosts for scripts - after verifying it out-of-band).

### 4.4 Permissions that matter (a wrong permission is the #1 beginner bug)

| Path | Permission | Meaning |
|---|---|---|
| `~/.ssh/` | **700** | Only you may enter |
| Private key (`id_ed25519`) | **600** | Only you may read it |
| `authorized_keys` | **600** | Only the account owner may read |
| `.pub` / `known_hosts` | 644 | Public data |
| AWS `.pem` | **400** | Cloud-enforced minimum |

OpenSSH **refuses** a private key that others can read ("Permissions 0644 ... are too open, this private key will be ignored"). The server also runs **StrictModes**: if `~/.ssh` or `authorized_keys` are group/world-writable, key login is refused.

### 4.5 Per-key restrictions in authorized_keys (advanced, high-value)

Each line of `authorized_keys` may carry **options before the key** - powerful for automation and restricted accounts:

```text
restrict,command="/usr/local/bin/backup.sh" ssh-ed25519 AAAA... backup-key
from="10.0.0.*,192.168.1.*" ssh-ed25519 AAAA... office-only
no-port-forwarding,no-agent-forwarding,no-X11-forwarding ssh-ed25519 AAAA... kiosk
```

| Option | Effect |
|---|---|
| `command="..."` | The key can only run that one command (regardless of what the client asks) |
| `from="pattern"` | Accept the key only from listed source IPs |
| `no-pty` | No interactive terminal - command execution only |
| `no-port-forwarding` / `no-agent-forwarding` / `no-X11-forwarding` | Disable the corresponding feature for this key |
| `restrict` | **All** of the above limitations at once (add back what you need) |

This is how you make a key that can only run backups, or a key that only works from the office network.

### 4.6 The agent and known_hosts

- **ssh-agent** holds your decrypted key in memory for the session; **ssh-add** loads keys into it - type the passphrase once, not per login. `ssh-add -l` lists loaded keys; `ssh-add -D` drops them all.
- **known_hosts** (`~/.ssh/known_hosts`) stores each server's **host-key fingerprint**. First connection shows the fingerprint and asks to trust it (**TOFU** - trust on first use). If a server's key later changes, SSH **refuses to connect** with a loud "REMOTE HOST IDENTIFICATION HAS CHANGED" warning - either the server was rebuilt or something is impersonating it.

---

## 5. Everyday SSH commands

```bash
ssh user@server.example.com            # login
ssh -p 2222 user@host                  # custom port
ssh -i ~/.ssh/id_ed25519 user@host     # explicit identity file
ssh -v user@host                       # verbose - your best debugging friend
ssh user@host 'df -h'                  # run ONE command and exit (no shell)
ssh user@host 'uptime && free -m'      # chained remote commands
exit                                   # or Ctrl+D to close the session
```

**Moving data through the pipe (no scp needed):**

```bash
# stream a backup straight to the server:
tar czf - ./project | ssh user@server "tar xzf - -C ~/backups"
# pull a remote file through a pipe:
ssh user@server "cat /var/log/app.log" > local-copy.log
```

**Mount a remote folder as a local drive (sshfs):**

```bash
sshfs user@server:/var/www ~/www        # mount
fusermount -u ~/www                     # unmount (macOS: umount ~/www)
```

**Client escape sequences** (press Enter first, then the tilde command):

| Sequence | Effect |
|---|---|
| `~.` | Force-disconnect the session immediately (unfreezes a hung SSH) |
| `~?` | List all escapes |
| `~C` | Open the client command line (add a port forward on the fly) |
| `~V` | Print client version |
| `~#` | List open forwarded connections |

**First-connection flow:** fingerprint prompt -> type `yes` -> host key saved to known_hosts -> password or key auth -> remote shell. The prompt changes to the remote machine's - every command you type now runs **on the remote host**.

---

## 6. Real-world connection recipes

### 6.1 A Linux VPS (DigitalOcean, Linode, Hetzner, Oracle free tier...)

1. The provider emails/prints the **root password** or asks you to paste a **public key** at creation - always prefer the key.
2. First login: `ssh root@<server-ip>` - then create a normal user, add your key, and disable root password login (Section 10).

### 6.2 AWS EC2 (the corporate/interview classic)

1. At instance launch, AWS creates a **key pair** and downloads `mykey.pem` - **this is the private key**; AWS holds the public half.
2. **Permission is enforced:** `chmod 400 mykey.pem` (AWS refuses anything looser).
3. Connect: `ssh -i mykey.pem ec2-user@<public-ip>` (user is `ec2-user` on Amazon Linux, `ubuntu` on Ubuntu AMIs, `admin` on Debian).
4. Cloud firewalls matter too: the **security group** must allow inbound TCP 22 from your IP - if SSH times out, check the security group first.

### 6.3 Google Cloud / Azure

- Add your **public key** via the console/CLI (gcloud: `gcloud compute os-login ssh-keys add`); connect as your OS Login username; Azure VMs accept keys at creation like AWS.

### 6.4 Raspberry Pi (the most popular learning device)

```bash
sudo raspi-config                # Interfacing Options -> SSH -> Enable
sudo systemctl enable --now ssh
# headless (no monitor): flash the OS, then create an empty file named
# 'ssh' (no extension) in the SD card's boot partition - SSH starts on
# first boot. The Raspberry Pi Imager can also pre-enable SSH + your key.
hostname -I                      # find the Pi's IP
ssh pi@192.168.1.42              # older images: user pi / password raspberry
ssh pi@raspberrypi.local         # mDNS name - no IP needed
```

Change the default password immediately (`passwd`) and install your key with ssh-copy-id.

### 6.5 From Windows

- **Windows 10/11 ships an OpenSSH client** - open PowerShell and use `ssh`, `scp` directly (enable it under Optional Features if missing).
- GUI options: **PuTTY** (terminal; uses `.ppk` keys - convert with PuTTYgen), **WinSCP** (file transfer), **Termius** / **Windows Terminal + ssh** (modern setup).

### 6.6 Git over SSH (every developer uses this)

```bash
ssh -T git@github.com            # test: "Hi <username>! You've successfully authenticated"
git remote add origin git@github.com:you/repo.git   # SSH remote instead of HTTPS
```

- Upload your public key in GitHub/GitLab settings once; push/pull never asks for a password again.
- **Deploy keys:** a repo-scoped key pair on a server that can read (or write) just that repository - usually with a `command=`/`restrict` line so the key can do nothing else.

### 6.7 SSH vs VNC

| | SSH | VNC |
|---|---|---|
| Gives you | **Command line** | Full **graphical desktop** |
| Bandwidth | Tiny | Heavy |
| Use when | Servers, coding, admin | You truly need the GUI |
| Encryption | Always | Not by default - tunnel it (`ssh -L`) |

---

## 7. Configuration files (full reference)

### 7.1 Server side - /etc/ssh/sshd_config

**The directives worth knowing:**

| Directive | Typical value | Purpose |
|---|---|---|
| `Port` | 22 (or 2222) | Listening port |
| `ListenAddress` | 0.0.0.0 | Which interface(s) to bind |
| `PermitRootLogin` | **no** (or `prohibit-password`) | Block direct root logins |
| `PasswordAuthentication` | **no** (after keys work) | Force key-only login |
| `PubkeyAuthentication` | yes | Enable key auth |
| `PermitEmptyPasswords` | no | Never allow empty passwords |
| `MaxAuthTries` | 6 (default) | Attempts per connection before disconnect |
| `LoginGraceTime` | 120 (default, seconds) | Time to complete authentication |
| `ClientAliveInterval` / `ClientAliveCountMax` | e.g. 300 / 2 | Server-side keep-alive / kick dead clients |
| `AllowUsers` / `AllowGroups` / `DenyUsers` | youruser | Restrict who may log in |
| `AllowTcpForwarding` | yes (or no on pure-shell boxes) | Permit port forwarding |
| `GatewayPorts` | no | Whether remote forwards bind non-localhost |
| `X11Forwarding` | yes/no | Allow remote GUI apps |
| `StrictModes` | yes | Refuse loose permissions on keys/configs |
| `UsePAM` | yes | PAM integration (incl. 2FA modules) |
| `UseDNS` | no | Skip reverse-DNS lookups (faster logins) |
| `Subsystem sftp` | internal-sftp | The SFTP implementation |
| `Banner` | /etc/issue.net | Pre-login legal/warning text |
| `AuthorizedKeysFile` | .ssh/authorized_keys | Where public keys live |
| `TrustedUserCAKeys` | path | CA public key for certificate logins |
| `RekeyLimit` | 1G 1h (default) | Rekey after data/time |
| `Ciphers` / `MACs` / `KexAlgorithms` | allowlists | Pin strong algorithms only |

**Match blocks - conditional settings:**

```text
Match User git
    PasswordAuthentication no
    AllowTcpForwarding no
    X11Forwarding no

Match Address 192.168.1.0/24
    PermitRootLogin prohibit-password
```

Everything after a `Match` line applies only to the matched connections - perfect for kiosk accounts or trusted-LAN relaxations.

**Apply + verify:**

```bash
sudo sshd -t                      # test config syntax BEFORE restarting
sudo systemctl restart ssh        # (sshd on RHEL/Fedora families)
```

### 7.2 Client side - ~/.ssh/config

```text
Host myserver
    HostName 203.0.113.10
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host pi
    HostName 192.168.1.42
    User pi

Host bastion
    HostName bastion.example.com

Host db-internal
    HostName 10.0.0.5
    User admin
    ProxyJump bastion              # hop through the bastion automatically

Host *.lab
    User pi
    StrictHostKeyChecking accept-new

Host *
    ServerAliveInterval 60         # keep-alive against idle NAT drops
    ServerAliveCountMax 3
    ControlMaster auto             # connection multiplexing (see below)
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m
    IdentitiesOnly yes
```

**Connection multiplexing (ControlMaster):** the first connection to a host becomes a **master**; further `ssh`/`scp`/`sftp` to the same host reuse it **instantly - no new handshake, no repeated auth** (`ControlPersist 10m` keeps it alive 10 minutes after the last session). Huge speed win for git-push-heavy or rsync-heavy workflows.

**Jump hosts:** `ssh -J bastion db-internal` (or the `ProxyJump` line above) tunnels through a bastion in one command - the standard pattern for reaching private-subnet machines.

---

## 8. Secure file transfer over SSH

```bash
# scp - copy a file TO the server:
scp report.pdf user@server:~/
# copy a file FROM the server:
scp user@server:~/data.json .
# copy a whole folder (-r) - note scp uses capital -P for port:
scp -r ./project user@server:~/
scp -P 2222 file.txt user@host:~/

# sftp - interactive FTP-like session over SSH:
sftp user@server            # then: put/get/ls/lls/cd/lcd/bye

# rsync - efficient sync (only changed blocks travel):
rsync -avz -e ssh ./project/ user@server:~/project/
rsync -avz --delete -e "ssh -p 2222" ./site/ user@server:/var/www/
```

**When to use which:** one-shot copy = scp; interactive browsing = sftp; repeated backups/large trees = rsync; a mounted folder = sshfs (Section 5).

---

## 9. Port forwarding / tunneling (SSH superpower)

| Type | Flag | Direction | Typical use |
|---|---|---|---|
| **Local** | `-L` | Remote service -> your machine | Reach a database or admin panel that only listens on the server |
| **Remote** | `-R` | Your machine's service -> remote side | Expose a local dev server to the internet via your VPS |
| **Dynamic** | `-D` | SOCKS proxy | Route browser traffic through the server |
| **X11** | `-X` / `-Y` | GUI apps | Run a remote graphical app on your screen |

```bash
# Local: the DB listens on the server's localhost only - view it locally at 3307
ssh -L 3307:localhost:3306 user@server

# Local: open a private admin panel (server's port 80) at http://localhost:8080
ssh -L 8080:localhost:80 user@server

# Remote: share your local dev server (port 3000) with a teammate via your VPS
ssh -R 3000:localhost:3000 user@vps.example.com

# Dynamic SOCKS proxy on port 1080 - point your browser at localhost:1080
ssh -D 1080 user@server

# X11: run the remote GUI editor on your screen
ssh -X user@server

# Multiple forwards + background (no shell, stay running):
ssh -N -f -L 8080:localhost:80 -L 3307:localhost:3306 user@server

# Through a jump host:
ssh -J bastion -L 5433:db-private:5432 user@db-internal
```

**Reading a local forward:** `-L 8080:localhost:80` means *"listen on MY port 8080; send traffic to `localhost:80` AS SEEN FROM THE SERVER"*. The middle host can even be a third machine reachable from the server (`-L 5433:db-private:5432`).

All tunnel traffic rides inside the SSH encryption - this is how you reach "localhost-only" services (databases, dashboards) without exposing them to the network. `GatewayPorts no` (default) keeps remote-forward listeners bound to the server's localhost only.

---

## 10. Hardening an SSH server (checklist with verification)

1. **Use key authentication** - set `PasswordAuthentication no` once keys are verified. Verify: `ssh -o PubkeyAuthentication=yes -o PasswordAuthentication=no user@host` still works.
2. **Disable root login** - `PermitRootLogin no`; log in as a normal user and `sudo`.
3. **Restrict users** - `AllowUsers youruser` (or AllowGroups).
4. **Keep the server updated** - `sudo apt update && sudo apt upgrade`.
5. **Consider a non-standard port** (e.g., 2222) - stops most automated scans; note it is only obscurity, not security.
6. **Install fail2ban** - auto-bans IPs that repeatedly fail login (`sudo apt install fail2ban`; jails watch `sshd` by default on Debian/Ubuntu).
7. **Protect your private key** - strong passphrase, permission 600, never copy it to shared machines; FIDO2 keys (`ed25519-sk`) for high-value targets.
8. **Watch the logs** - `sudo journalctl -u ssh -f` or `/var/log/auth.log` for brute-force patterns.
9. **Disable unused auth methods** (host-based, GSSAPI) in sshd_config.
10. **Pin strong algorithms** - allowlist `KexAlgorithms`, `Ciphers`, `MACs` to modern sets; test with `sshd -T | grep -E 'cipher|mac|kex'`.
11. **Cloud extra:** restrict the security-group/firewall rule for port 22 to your own IP.
12. **Golden rule:** always keep ONE working session open while changing sshd_config, and run `sudo sshd -t` before restarting - a typo can lock you out.

---

## 11. Troubleshooting

### 11.1 Quick table

| Symptom | Usual cause | Fix |
|---|---|---|
| **Connection refused** | sshd not running, or wrong port | `sudo systemctl status ssh`; enable it; check the port |
| **Connection timed out** | Wrong IP, different network, firewall/security group | Ping first; check the cloud security group allows TCP 22 |
| **Permission denied (publickey)** | Key not installed / wrong identity file | Re-run `ssh-copy-id`; try `ssh -i ~/.ssh/id_ed25519`; then `ssh -v` |
| **Permission denied (password)** | Wrong password or password auth disabled | Reset password; use keys |
| **AWS "unprotected private key file"** | .pem permissions too loose | `chmod 400 mykey.pem` |
| **"REMOTE HOST IDENTIFICATION HAS CHANGED"** | Server rebuilt / IP reused | Confirm genuine, then `ssh-keygen -R <host>` and reconnect |
| **"Permissions 0644 ... are too open"** | Private key readable by others | `chmod 600 ~/.ssh/id_ed25519` |
| **Key login refused, permissions fine** | Loose perms on server's ~/.ssh (StrictModes) | `chmod 700 ~/.ssh; chmod 600 authorized_keys` on the server |
| **"Too many authentication failures"** | Agent offers many keys | `ssh -i <key> -o IdentitiesOnly=yes user@host` |
| **Login slow (30+ s)** | DNS reverse lookup on the server | Set `UseDNS no` in sshd_config |
| **Session drops on idle** | NAT/firewall timeout | `ServerAliveInterval 60` in ~/.ssh/config |
| **Port forward not listening** | Remote port taken / GatewayPorts | Check `ss -tlnp`; use another port; GatewayPorts setting |

### 11.2 Reading `ssh -v` output (debug1 lines)

```text
debug1: Connecting to 203.0.113.10 port 22.          -> TCP reachable?
debug1: Connection established.                       -> network OK
debug1: SSH2_MSG_KEXINIT sent / received              -> negotiating algorithms
debug1: kex: algorithm: curve25519-sha256             -> chosen KEX
debug1: kex: host key algorithm: ssh-ed25519          -> host key type
debug1: Server host key: ssh-ed25519 SHA256:xxxx      -> fingerprint check
debug1: Authentications that can continue: publickey  -> server's allowed methods
debug1: Offering public key: id_ed25519               -> your key was offered
debug1: Authentication succeeded (publickey).         -> in!
```

Read it top-down: the **last line before failure** is the stage that broke - connection, KEX, or auth. `Authentications that can continue` tells you exactly which methods the server allows.

---

## 12. Common mistakes

1. Saying SSH runs on UDP - it is **TCP port 22**.
2. Crediting the wrong inventor - **Tatu Ylonen, 1995** (OpenSSH came later, 1999, from OpenBSD).
3. Claiming SSH encrypts only the password - **the entire session** is encrypted (and integrity-protected).
4. Mixing the layers: transport = encryption/key-exchange, userauth = identity, connection = **channel multiplexing** (ports/X11/SFTP ride on it).
5. Saying the private key is sent to the server - it **never leaves your machine**; only a signature does.
6. Storing the public key in `authorized_keys` vs the client's `known_hosts` (that one holds **server host keys**).
7. Writing lowercase `-p` for scp's port - **scp uses capital `-P`**; ssh uses lowercase `-p`.
8. Believing a non-standard port makes SSH secure - it only reduces **noise**; real security = keys, no root login, updates, fail2ban.
9. Confusing **authorized_keys** (server side, who may log in) with **id_ed25519.pub** (your public half) and **known_hosts** (client side, server fingerprints).
10. Saying VNC and SSH do the same job - SSH = secure **shell**; VNC = **graphical desktop** (VNC itself is not encrypted by default; tunnel it over SSH).
11. Leaving 0644 on a private key - OpenSSH ignores it (the "too open" error); on AWS, .pem keys need **400**.
12. Copying private keys between machines or committing them to git - treat them like passwords; one key per device (or agent forwarding done carefully).
13. Disabling host-key checking (`StrictHostKeyChecking no`) in scripts "to fix" the warning - that removes the man-in-the-middle protection; fix `known_hosts` properly instead.
14. Editing sshd_config without `sshd -t` and without keeping an open session - a typo can **lock you out of your own server**.
15. Confusing **agent forwarding** (-A) with port forwarding - agent forwarding lets a *remote* host authenticate onward **using your local agent**; only use it with trusted machines (the remote root can use your agent).
16. Forgetting rekeying exists - sessions are not "one key forever"; defaults rekey at **1 GB / 1 hour**.

---

## 13. Rapid revision

### 13.1 One-line definitions

| Term | Definition |
|---|---|
| SSH | Cryptographic protocol (TCP 22) for secure remote login, file transfer, and port forwarding |
| OpenSSH | The dominant free SSH implementation (OpenBSD project, 1999) |
| sshd | The SSH server/daemon listening on the remote machine |
| SSH-TRANS / USERAUTH / CONNECT | Transport (encryption + key exchange) / user authentication / channel multiplexing layers |
| Diffie-Hellman | Key exchange deriving a shared secret without transmitting it |
| curve25519 | Modern elliptic-curve DH - the default KEX in OpenSSH |
| AEAD | Authenticated encryption (AES-GCM, ChaCha20-Poly1305) - cipher + integrity combined |
| EtM | Encrypt-then-MAC - integrity ordering used with HMAC ciphers |
| Rekeying | Automatic refresh of session keys (default 1 GB / 1 hour) |
| Host key | Server's identity key (files under /etc/ssh/ssh_host_*); fingerprint in known_hosts |
| known_hosts | Client-side file of trusted server fingerprints (TOFU model) |
| authorized_keys | Server-side file listing public keys allowed to log into that account |
| authorized_keys options | Per-key limits: command=, from=, no-pty, restrict |
| SSH certificate | Public key signed by a CA; validated via TrustedUserCAKeys + principals |
| ed25519-sk | FIDO2 hardware-security-key Ed25519 key (touch to authenticate) |
| ssh-keygen | Generates key pairs (`-t ed25519`, `-b 4096`), fingerprints (-l), signs certs (-s) |
| ssh-keyscan | Fetch a server's public host keys (for scripting known_hosts) |
| ssh-copy-id | Installs your public key into a server's authorized_keys |
| ssh-agent / ssh-add | Holds decrypted keys in memory for the session |
| Passphrase | Password that encrypts the private key at rest |
| Ed25519 | Recommended modern key algorithm |
| sshd -t | Test sshd_config syntax before restarting |
| sshd -T | Print the effective server configuration |
| scp / sftp | File copy / interactive file transfer over SSH |
| rsync -e ssh | Efficient incremental sync through an SSH pipe |
| sshfs | Mount a remote filesystem locally over SSH |
| Local forward (-L) | Open a remote-only service on your localhost |
| Remote forward (-R) | Publish your service outward through the SSH server |
| Dynamic forward (-D) | SOCKS proxy through SSH |
| X11 forwarding (-X) | Run remote GUI apps locally |
| ProxyJump (-J) | Reach internal hosts through a bastion in one command |
| ControlMaster / ControlPersist | Connection multiplexing - reuse the first connection for later ones |
| sshd_config | Server configuration (/etc/ssh/sshd_config) |
| ~/.ssh/config | Client aliases: Host/HostName/User/Port/IdentityFile/ProxyJump |
| Match block | Conditional sshd_config rules per user/address |
| fail2ban | Auto-bans brute-forcing IPs |
| Security group | Cloud firewall that must allow TCP 22 (AWS/GCP/Azure) |
| .pem | AWS EC2 private key file (chmod 400) |
| TOFU | Trust On First Use - the known_hosts acceptance model |
| MaxAuthTries | Server limit per connection (default 6) |
| LoginGraceTime | Time allowed to authenticate (default 120 s) |

### 13.2 Mnemonics

- Port party: **"Telnet 23, SSH 22, HTTP 80, DNS 53, HTTPS 443."**
- Layers: **"Transport Talks, Userauth Proves, Connect Connects."**
- Key files: **"Private stays, Public travels, Authorized admits, Known remembers."**
- Hardening: **"Keys On, Root Off, Users Limited, Updates On, fail2ban On."**
- Forward flags: **"L = Local in, R = Remote out, D = Dynamic proxy, X = X windows."**
- Cloud checklist: **"Key 400, port 22 open, right user (ec2-user/ubuntu)."**
- Key hygiene: **"One key per device, passphrase always, never in git."**
- KEX story: **"Negotiate, Exchange, Verify host, NEWKEYS, Authenticate."**

### 13.3 Quick reference

```text
Basics    : ssh user@host | -p port | -i key | -v debug | exit | ~. force-quit
One-liners: ssh host 'df -h' | tar czf - dir | ssh host 'tar xzf -'
Keys      : ssh-keygen -t ed25519 -C comment | passphrase ON
            | chmod 700 ~/.ssh | 600 private + authorized_keys | ssh-copy-id user@host
            | ssh-keygen -l -f pub (fingerprint) | -p (passphrase) | -y (pub from priv)
Restrict  : authorized_keys: command="cmd" | from="IPs" | no-pty | restrict
Certs     : ssh-keygen -s ca -I id -n principals -V +52w key.pub
            | server: TrustedUserCAKeys /etc/ssh/user_ca.pub
2FA       : ssh-keygen -t ed25519-sk (FIDO2 touch) | TOTP via keyboard-interactive/PAM
AWS       : chmod 400 mykey.pem | ssh -i mykey.pem ec2-user@<ip> | security group: TCP 22
Git       : ssh -T git@github.com | git@github.com:user/repo.git | deploy keys
Enable    : sudo systemctl enable --now ssh | raspi-config on a Pi
            | headless Pi: empty file named 'ssh' in boot partition
Server cfg: /etc/ssh/sshd_config | PermitRootLogin no | PasswordAuthentication no
            | AllowUsers you | MaxAuthTries 6 | ClientAliveInterval 300
            | Match User/Address blocks | sshd -t then restart
Client cfg: ~/.ssh/config | Host alias | ServerAliveInterval 60
            | ControlMaster auto + ControlPersist 10m | ProxyJump bastion
Transfer  : scp [-P port] file user@host:~ | sftp | rsync -avz -e ssh | sshfs mount
Tunnels   : -L 8080:localhost:80 | -R 3000:localhost:3000 | -D 1080 | -X
            | -N -f background | -J bastion
Fix       : refused -> status ssh | timeout -> IP/security group
            | pubkey -> ssh-copy-id + -v | key changed -> ssh-keygen -R host
            | too open -> chmod 600 (AWS .pem: chmod 400) | hang -> ~.
Harden    : keys only | no root | allowusers | updates | fail2ban | logs
            | algorithm allowlists | keep a session open while editing config
```

---

## 14. Scenario frameworks

### 14.1 "How does SSH secure a session?" (interview answer)

```text
1. Client-server on TCP 22; version exchange; algorithm negotiation.
2. Diffie-Hellman (curve25519) key exchange -> shared session secret that
   never crosses the wire; server signs with its host key -> identity check
   against known_hosts.
3. Session encrypted with a symmetric cipher (AES / ChaCha20) + HMAC
   integrity (or AEAD ciphers combining both); auto-rekey 1 GB / 1 h.
4. User authentication (public-key signature, certificate, or password)
   inside the encrypted channel.
5. Channels multiplexed: shell, SFTP, port forwards (RFC 4254).
```

### 14.2 "Set up SSH on a fresh server" (the standard runbook)

```text
1. Generate a key pair locally (ssh-keygen -t ed25519) with a passphrase.
2. First login with the provided credentials (root password or cloud .pem).
3. Install your public key: ssh-copy-id user@server.
4. Create a normal sudo user; test key login in a SECOND terminal.
5. Harden sshd_config: PasswordAuthentication no, PermitRootLogin no,
   AllowUsers you; run sshd -t, keep one session open, restart ssh.
6. Restrict the firewall/security group to your IP; install fail2ban.
7. Add a Host alias in ~/.ssh/config for daily use.
```

### 14.3 "Deploy key-based auth for 50 developers across 30 servers" (certificate answer)

```text
1. Stand up an SSH CA (offline or secrets-protected key).
2. Servers trust it once: TrustedUserCAKeys + (host cert for clients).
3. Developers get keys signed by the CA with principals=their-username
   and short validity (-V); revocation = expiry (or KRL for emergencies).
4. No authorized_keys edits on 30 servers; CI runners get scoped,
   short-lived certificates too.
5. Optional: login automation reads principals; audit via cert key IDs.
```

### 14.4 "SSH vs VNC / Telnet / VPN" answer

```text
SSH vs Telnet: encryption + integrity + server verification vs plaintext;
port 22 vs 23; key-based auth.
SSH vs VNC: secure command line vs full graphical desktop; SSH is light on
bandwidth; VNC needs tunneling (ssh -L) to be secure.
SSH vs VPN: SSH forwards specific ports/channels per user (app-scoped);
a VPN encrypts whole networks at the system level (network-scoped).
```

---

## 15. Practice questions

### 15.1 MCQs

1. SSH listens by default on:
   - A) TCP port 23
   - B) TCP port 22
   - C) UDP port 22
   - D) TCP port 5353

2. SSH was created in 1995 by:
   - A) Linus Torvalds
   - B) Tatu Ylonen
   - C) David Mills
   - D) Theo de Raadt

3. Which SSH-2 layer multiplexes channels for shells, X11, and forwarded ports?
   - A) SSH-TRANS
   - B) SSH-USERAUTH
   - C) SSH-CONNECT
   - D) SSH-SFTP

4. The SSH session key is established using:
   - A) RSA signatures only
   - B) Diffie-Hellman key exchange
   - C) plaintext negotiation
   - D) the login password

5. Which key algorithm is the current recommendation?
   - A) DSA
   - B) RSA-1024
   - C) Ed25519
   - D) SSH-RSA-1

6. The file listing public keys allowed to log into a server account is:
   - A) known_hosts
   - B) authorized_keys
   - C) id_ed25519
   - D) sshd_config

7. The recommended permission for your private key is:
   - A) 777
   - B) 644
   - C) 600
   - D) 700 only on the folder

8. Which command installs your public key on a server?
   - A) ssh-add user@host
   - B) ssh-copy-id user@host
   - C) ssh-keygen -p user@host
   - D) scp key user@host

9. On AWS EC2, the downloaded key pair file must be protected with:
   - A) chmod 777
   - B) chmod 644
   - C) chmod 400
   - D) chown root

10. The default SSH username on an Ubuntu EC2 instance is:
    - A) root
    - B) ec2-user
    - C) ubuntu
    - D) admin

11. scp's port flag is:
    - A) -p
    - B) -P
    - C) --port
    - D) scp cannot change ports

12. "WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!" is fixed (after verifying the server) by:
    - A) deleting authorized_keys
    - B) ssh-keygen -R <host>
    - C) reinstalling OpenSSH
    - D) ssh -f

13. Which directive hardens sshd_config against password brute-forcing?
    - A) X11Forwarding yes
    - B) PermitRootLogin yes
    - C) PasswordAuthentication no
    - D) Port 22

14. Which forward exposes a local dev server to teammates through your VPS?
    - A) -L (local)
    - B) -R (remote)
    - C) -D (dynamic)
    - D) -X (X11)

15. A SOCKS proxy through SSH is created with:
    - A) -L 1080
    - B) -D 1080
    - C) -R 1080
    - D) -N 1080

16. ControlMaster/ControlPersist provides:
    - A) port forwarding
    - B) connection multiplexing - later sessions reuse the first connection
    - C) compression
    - D) certificate signing

17. The authorized_keys option `command="/usr/bin/backup.sh"` makes the key:
    - A) run that command only, no matter what the client requests
    - B) faster
    - C) valid from any IP
    - D) password-protected

18. Before restarting sshd after editing its config, you should run:
    - A) ssh -V
    - B) sudo sshd -t
    - C) ssh-keyscan
    - D) fail2ban-client status

19. To reach an internal host automatically through a bastion, use:
    - A) -X
    - B) -J (ProxyJump)
    - C) -C
    - D) -q

20. Certificate-based SSH login works because servers trust:
    - A) every public key in authorized_keys
    - B) the CA public key (TrustedUserCAKeys) and check cert principals/validity
    - C) the client's known_hosts
    - D) the password database

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | TCP 22 (Telnet is 23) |
| 2 | B | Tatu Ylonen, Helsinki University of Technology |
| 3 | C | SSH-CONNECT opens channels |
| 4 | B | DH/ECDH derives the shared session secret |
| 5 | C | Ed25519 - fast, modern, strong |
| 6 | B | authorized_keys on the server |
| 7 | C | 600 - only the owner reads it |
| 8 | B | ssh-copy-id appends to authorized_keys |
| 9 | C | AWS refuses .pem files looser than 400 |
| 10 | C | ec2-user on Amazon Linux, ubuntu on Ubuntu AMIs |
| 11 | B | scp uses capital -P |
| 12 | B | Remove the stale known_hosts entry |
| 13 | C | Key-only login |
| 14 | B | -R publishes outward through the VPS |
| 15 | B | -D opens a dynamic SOCKS proxy |
| 16 | B | Multiplexing - no new handshake per session |
| 17 | A | command= forces the fixed command |
| 18 | B | sshd -t validates syntax before restart |
| 19 | B | -J = ProxyJump through the bastion |
| 20 | B | CA signature + principals + validity window |

---

### 15.2 Short-answer questions

**Q1. What is SSH and why is it preferred over Telnet?**

**Answer:** SSH (Secure Shell) is a cryptographic protocol (TCP port 22) providing encrypted remote login, file transfer, and port forwarding. Unlike Telnet - which sends everything, including passwords, in plaintext with no server verification - SSH encrypts the entire session, protects integrity with HMACs/AEAD, authenticates the server via host keys, and supports key-based user authentication.

---

**Q2. Name the three SSH-2 protocol layers and their jobs.**

**Answer:** SSH-TRANS (RFC 4253): algorithm negotiation, key exchange, server host authentication, symmetric encryption, integrity, compression, rekeying. SSH-USERAUTH (RFC 4252): proves the user's identity (publickey, password, keyboard-interactive, host-based). SSH-CONNECT (RFC 4254): multiplexes the secure connection into channels - shells, X11, port forwarding, SFTP.

---

**Q3. Explain public-key authentication in SSH.**

**Answer:** The user generates a key pair; the public key is stored in the account's ~/.ssh/authorized_keys on the server; at login the server sends a challenge, the client signs it with the private key, and the server verifies the signature with the stored public key. The private key never leaves the client, so nothing secret crosses the network. Keys are Ed25519 (recommended) or RSA 3072/4096.

---

**Q4. How do you connect to an AWS EC2 instance over SSH?**

**Answer:** At launch, create/download the key pair (.pem). Protect it: `chmod 400 mykey.pem`. Connect: `ssh -i mykey.pem ec2-user@<public-ip>` (ubuntu@ for Ubuntu AMIs). Ensure the instance's **security group** allows inbound TCP 22 from your IP. Best practice: add your own public key to authorized_keys, then disable password/root login.

---

**Q5. Differentiate local, remote, and dynamic port forwarding.**

**Answer:** Local (`-L 8080:localhost:80`) opens a remote-only service on your own machine's port. Remote (`-R 3000:localhost:3000`) publishes a service from the SSH client's side outward through the SSH server. Dynamic (`-D 1080`) creates a SOCKS proxy routing traffic through SSH. All ride inside the encrypted tunnel.

---

**Q6. List five SSH hardening measures.**

**Answer:** Key-only login (PasswordAuthentication no); PermitRootLogin no; AllowUsers restriction; keep OpenSSH updated; fail2ban against brute force; non-standard port for scan-noise reduction; strong private-key passphrase with 600 permissions; restrict the cloud firewall/security group to your IP; pin strong KEX/cipher/MAC allowlists.

---

**Q7. What are known_hosts and authorized_keys?**

**Answer:** known_hosts (client side) stores fingerprints of servers you have trusted - SSH warns if a server's key changes, catching impersonation. authorized_keys (server side) lists the public keys permitted to log into that account. One remembers servers; the other admits users.

---

**Q8. What do the authorized_keys options command= and restrict= do?**

**Answer:** `command="/path"` makes the key usable **only** to run that fixed command - the shell requested by the client is ignored (ideal for backup or git-only keys). `restrict` disables pty, port/agent/X11 forwarding, and exec-limiting features all at once; you then selectively re-enable. Combined with `from="IP-list"` you can bind a key to specific source addresses.

---

**Q9. What is rekeying in SSH?**

**Answer:** During a session, SSH periodically derives **fresh symmetric session keys** - OpenSSH's default RekeyLimit is 1 GB of data or 1 hour, whichever first. It limits the data exposed under any single key and happens transparently (no reconnect).

---

**Q10. What does `ssh -T git@github.com` do, and why is it used?**

**Answer:** It authenticates against GitHub without requesting a shell - GitHub replies "Hi \<username\>!" if your key is correctly associated. It's the standard test that **git-over-SSH** (git@github.com:user/repo.git remotes, deploy keys) is working.

---

### 15.3 Long-answer questions

**Q1. Describe the complete SSH connection setup: handshake, encryption, and authentication.**

**Answer:** TCP connect to port 22; version exchange; algorithm negotiation (KEX, cipher, MAC, compression); Diffie-Hellman/curve25519 key exchange producing a shared secret that never travels, with the server signing the exchange via its host key verified against known_hosts; key derivation (separate keys/IVs per direction); symmetric session encryption (AES-CTR/GCM or ChaCha20-Poly1305) + HMAC integrity or AEAD; user authentication (public-key signature challenge, certificate, or password) inside the encrypted channel; then RFC 4254 channels: interactive shell, exec, X11, SFTP, forwarded ports; auto-rekey at 1 GB/1 h. Include the asymmetric-identity vs symmetric-data summary.

---

**Q2. Explain the Diffie-Hellman key exchange with a worked example, and why SSH pairs it with host keys.**

**Answer:** DH principle (g^a, g^b over public p,g -> shared g^ab via the discrete-log hardness); the toy example p=23, g=5, a=6, b=15 -> A=8, B=19 -> shared secret 2; scaling to 2048/3072-bit groups and Curve25519. Pairing with host keys: DH alone is anonymous (MITM can run its own exchange) - the server's host-key **signature over the exchange hash**, verified against known_hosts, binds the exchange to the real server.

---

**Q3. Explain SSH key management end to end, including per-key restrictions.**

**Answer:** ssh-keygen generation (Ed25519 default; RSA -b 4096 legacy; ed25519-sk hardware) with a passphrase; private key stays client-side at 600, public key distributed; ssh-copy-id (or manual append to authorized_keys with correct 700/600 permissions); ssh-agent + ssh-add for session caching; fingerprints and known_hosts TOFU model; host-key-change warning handling (ssh-keygen -R); **authorized_keys options**: command=, from=, no-pty, no-port-forwarding, restrict - build a backup-only or git-only key; StrictModes on the server; key rotation and one-key-per-device hygiene.

---

**Q4. Explain certificate-based SSH authentication and when to prefer it over plain keys.**

**Answer:** Problem at scale (per-server authorized_keys edits, no expiry); create CA; sign user keys with `ssh-keygen -s` (-I identity, -n principals, -V validity); server trusts once via TrustedUserCAKeys; login validates CA signature + principal + validity window; revocation via expiry/KRLs; host certificates mirror this for clients; prefer for fleets, contractors, and CI runners; plain keys remain fine for a handful of personal machines.

---

**Q5. Walk through the standard "new server" SSH setup runbook.**

**Answer:** Generate keys locally; first login with provider credentials (root password or cloud .pem with chmod 400); create a sudo user; ssh-copy-id for that user; verify key login from a second terminal; harden sshd_config (PasswordAuthentication no, PermitRootLogin no, AllowUsers); `sshd -t`, keep a session open, restart; restrict the firewall/security group to your IP; install fail2ban; add a ~/.ssh/config Host alias (and ControlMaster multiplexing for comfort).

---

**Q6. Compare file-transfer options over SSH.**

**Answer:** scp (simple one-shot copies, -r for folders, capital -P port, both directions); sftp (interactive session: put/get/ls, scripting, subsystem=internal-sftp); rsync over ssh (-avz, incremental block-level sync, --delete for mirrors, ideal for repeated backups); sshfs (mount the remote tree as a local filesystem); tar-over-ssh pipes for streaming archives; GUIs (WinSCP, Termius); and note all ride the SSH encryption. Include one command example each.

---

**Q7. Explain SSH tunneling with a use case for each type, plus jump-host access.**

**Answer:** Why tunnel (reach localhost-only services securely); local forward (`-L 3307:localhost:3306` to reach a DB that listens only on the server; `-L 8080:localhost:80` for a private admin panel; the middle host can be a third machine); remote forward (`-R 3000:localhost:3000` to share a local dev server through a public VPS; GatewayPorts caveat); dynamic SOCKS (`-D 1080` to browse through the server); X11 (`-X` for remote GUI apps); `-N -f` for background-only tunnels; `ProxyJump`/`-J` through a bastion to reach private-subnet hosts; security notes (keep services firewalled otherwise).

---

**Q8. Present a troubleshooting methodology for "cannot SSH into my server".**

**Answer:** Ordered checks: is the host reachable (ping, correct IP)? is sshd running (systemctl status ssh)? is the port/firewall/security-group open? auth errors (password vs publickey; `ssh -v` read bottom-up; re-run ssh-copy-id; IdentitiesOnly)? permission errors (chmod 600 / 400; StrictModes on the server side)? host-key warnings (ssh-keygen -R after verification)? config broken (sshd -t; keep an old session open)? Then the full table from Section 11.1 and the debug1 line-by-line reading guide.

---

**Q9. Contrast SSH with Telnet, VNC, and VPNs.**

**Answer:** Telnet: plaintext legacy, port 23, no integrity or server verification - replaced by SSH. VNC: graphical desktop sharing, heavy bandwidth, unencrypted by default (tunnel over SSH); SSH is the light, always-encrypted CLI. VPN: encrypts all traffic between networks at the system level; SSH forwards specific ports/channels per user - SSH is lighter and app-scoped, a VPN is network-wide. Related: mosh for flaky links, tmux/screen for persistent sessions across disconnects, and SSH's own keep-alive options.

---

**Q10. Where does SSH fit in a modern DevOps workflow?**

**Answer:** Baseline access to servers/VMs/container hosts; automation over SSH (**Ansible** executes its modules through SSH by default); secure CI/CD deploy hooks (git-over-SSH remotes and deploy keys); tunnels for private databases/dashboards during debugging; jump hosts (ProxyJump) for layered access; **certificates** for short-lived team/CI access; hardware keys and 2FA for humans; logging and auditing (auth logs, session recording tools like Teleport). SSH protects the **management plane** while application protocols (TLS etc.) protect the data plane.

---

## 16. Glossary

| Term | Meaning |
|---|---|
| Secure Shell (SSH) | Encrypted remote-administration protocol (TCP 22) |
| OpenSSH | The most widely used open-source SSH implementation |
| sshd | SSH daemon (server) |
| sshd_config | Server configuration file (/etc/ssh/sshd_config) |
| sshd -t / -T | Test config syntax / print effective configuration |
| ~/.ssh/config | Client alias/config file |
| SSH-TRANS / SSH-USERAUTH / SSH-CONNECT | The three SSH-2 protocol layers (RFC 4253/4252/4254) |
| KEX | Key exchange (Diffie-Hellman / curve25519) |
| KEXINIT | The algorithm-negotiation message of the handshake |
| NEWKEYS | The message where both sides switch to session keys |
| AEAD | Authenticated encryption (AES-GCM, ChaCha20-Poly1305) |
| EtM | Encrypt-then-MAC integrity ordering |
| RekeyLimit | Data/time limits after which session keys are refreshed (1G/1h default) |
| Discrete logarithm problem | The mathematical hardness behind DH |
| Host key | Server identity key pair; files under /etc/ssh/ssh_host_* |
| known_hosts | Client's trusted server fingerprint list |
| @cert-authority | known_hosts marker trusting a host CA |
| authorized_keys | Server's list of accepted user public keys |
| authorized_keys options | Per-key limits: command=, from=, no-pty, restrict |
| SSH certificate | Public key signed by a CA (principals + validity) |
| TrustedUserCAKeys | sshd directive naming the trusted user-CA public key |
| Principal | Username(s) a certificate is valid for |
| KRL | Key Revocation List (OpenSSH revocation format) |
| ed25519-sk / FIDO2 | Hardware-security-key-backed key (touch to use) |
| id_ed25519 / .pub | Private key / public key pair files |
| Passphrase | Encryption password protecting the private key at rest |
| ssh-agent / ssh-add | Key cache in memory / loader command |
| Agent forwarding (-A) | Letting a remote host use your local agent (use only with trusted hosts) |
| ssh-keygen | Key-pair generation, fingerprinting (-l), passphrase change (-p), cert signing (-s) |
| ssh-keyscan | Fetch a server's public host keys for scripting |
| ssh-copy-id | Installs a public key into a server account |
| TOFU | Trust On First Use - first-connection fingerprint acceptance |
| scp / sftp | Secure copy / SSH file transfer protocol |
| rsync | Incremental sync tool, commonly over SSH |
| sshfs | Mount a remote filesystem over SSH |
| -L / -R / -D / -X | Local / remote / dynamic (SOCKS) / X11 forwarding flags |
| -N / -f | No remote command / background after auth |
| ProxyJump (-J) | Route SSH through a jump host |
| ControlMaster / ControlPath / ControlPersist | Connection multiplexing options |
| Match | Conditional sshd_config block (per user/host/address) |
| AllowUsers / AllowGroups | Server-side login restrictions |
| MaxAuthTries / LoginGraceTime | Per-connection attempt limit (6) / auth time limit (120 s) |
| ClientAliveInterval / ServerAliveInterval | Server / client keep-alive options |
| StrictModes | Server refusal of loose permissions on key files |
| UseDNS / UsePAM | Reverse-DNS lookup toggle / PAM integration (2FA path) |
| fail2ban | Brute-force blocking daemon |
| PuTTY / PuTTYgen / WinSCP / Termius | Popular Windows/cross-platform SSH tools |
| .pem / chmod 400 | AWS EC2 private key file / its enforced permission |
| Security group | Cloud firewall (AWS/GCP/Azure) controlling port 22 access |
| Deploy key | Repository-scoped SSH key for automated pulls/pushes |
| VNC | Graphical remote desktop (contrast: SSH = CLI; tunnel VNC over SSH) |
| mosh | Mobile shell - SSH alternative tolerant of roaming/latency |
| Headless | Running a device with no monitor/keyboard - managed via SSH |
| Boot partition | SD-card partition where an empty `ssh` file enables first-boot SSH (Pi) |
| IdentitiesOnly | ssh option to force one specific key |
| ServerAliveInterval | Client keep-alive option against idle disconnects |
| UseDNS | sshd option whose reverse lookups can slow logins |
| ~. / ~C / ~? | Client escapes: force disconnect / open command line / list escapes |

---

## 17. SSH study checklist

- [ ] State what SSH is, TCP 22, Tatu Ylonen 1995, OpenSSH 1999, RFC 4251-4254.
- [ ] Recite the three layers (transport/userauth/connection) and what each carries.
- [ ] Walk the handshake: negotiation -> DH key exchange -> host-key verification -> NEWKEYS -> symmetric session -> auth.
- [ ] Explain Diffie-Hellman with the toy example and why host keys bind it to the real server.
- [ ] Name the modern ciphers (AES-GCM, ChaCha20-Poly1305) and integrity models (HMAC/EtM, AEAD); state the 1 GB/1 h rekey default.
- [ ] Explain public-key login: private key never travels; challenge-signature flow.
- [ ] Generate keys (ssh-keygen -t ed25519), set passphrase, know the 700/600 (AWS: 400) permission rules and StrictModes.
- [ ] Install a key on a server (ssh-copy-id) and explain authorized_keys vs known_hosts.
- [ ] Write restricted keys: command=, from=, no-pty, restrict.
- [ ] Describe certificate auth: CA signing (-s), principals, TrustedUserCAKeys, expiry.
- [ ] Describe 2FA: FIDO2 (ed25519-sk) and TOTP via keyboard-interactive.
- [ ] Connect to a VPS, an EC2 instance, and (if you have one) a Raspberry Pi; know ec2-user/ubuntu and git-over-SSH.
- [ ] Write sshd_config hardening: PasswordAuthentication no, PermitRootLogin no, AllowUsers, Match blocks; verify with sshd -t.
- [ ] Use client power-ups: ~/.ssh/config aliases, ControlMaster multiplexing, ProxyJump, ServerAliveInterval.
- [ ] Transfer files: scp (capital -P), sftp, rsync -e ssh, sshfs.
- [ ] Set up all four forward types: -L, -R, -D, -X with one use case each; read -L's three-part argument.
- [ ] Harden: keys only, no root, fail2ban, updates, algorithm allowlists, log monitoring, security-group limits.
- [ ] Troubleshoot: refused / timeout / permission denied / host-key changed / too-open key; read ssh -v output bottom-up.
- [ ] Contrast SSH with Telnet, VNC, and a VPN.
- [ ] Use the escapes: ~. to kill a hung session, ~C to add a forward live.
