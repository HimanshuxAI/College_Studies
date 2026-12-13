# SSH Foundations - Every Prerequisite and Term Explained

**Companion volume to `SSH_Study_Notes.pdf` (Extended Edition)**  
This volume assumes **zero background**: it explains every prerequisite concept and every term the main notes use - networking, cryptography, Linux, cloud, and all SSH vocabulary - in plain language, with an annotated login walkthrough at the end.

**How to read it:** Sections 1-5 are the foundations (computers, networks, crypto, Linux, cloud). Section 6 is the SSH dictionary A-Z. Section 7 ties everything together by annotating one real login command, step by step. Section 8 is a self-test. Read Sections 1-5 once, keep Section 6 as your dictionary, and re-read Section 7 after each SSH practice session.

---

## 1. Computing foundations

### 1.1 Computer vs server

- A **computer** is any machine that runs programs. A **server** is just a computer whose job is to *serve* - to listen for requests from other machines and answer them (a web server answers page requests; an SSH server answers login requests).
- Physically, a server is the same kind of hardware as your laptop. It usually has **no monitor, no keyboard** ("headless") - you manage it remotely, which is exactly why SSH exists.

### 1.2 Operating system (OS)

- The OS (Linux, Windows, macOS) is the **manager program** running on the hardware: it decides which programs get CPU and memory, organizes the disk into files, and enforces **user accounts and permissions**.
- **Linux** dominates servers (and the Raspberry Pi). Most SSH vocabulary (users, permissions, daemons, logs) comes from Linux, so this volume explains those terms.
- A **distribution ("distro")** is a packaged flavor of Linux: Ubuntu and Debian use the `apt` package manager; RHEL/Fedora use `dnf`. Raspberry Pi OS is Debian-based.

### 1.3 Terminal, shell, and the command line (CLI)

- A **terminal** is the window where you type text commands. (Historically it was a physical screen+keyboard; today it's an app - Terminal.app, Windows Terminal, iTerm.)
- A **shell** is the program inside the terminal that **reads your command, executes it, and prints the result**. Common shells: `bash`, `zsh`, `sh`. The shell shows a **prompt** (like `user@host:~$`) meaning "I'm ready for your next command."
- **CLI (command-line interface)** = working by typing commands instead of clicking buttons (GUI). SSH gives you a **remote shell**: the terminal window on your machine, but every keystroke runs on the far machine.
- **stdin / stdout / stderr** are the three standard data streams of every program: standard input (what you type), standard output (normal results), standard error (error messages). When you run `ssh host 'df -h'`, the remote command's stdout travels back through the encrypted channel to your screen.

### 1.4 Files, directories, and the home directory

- **Directory** = folder. **Path** = its address, e.g. `/home/alice/projects`.
- `~` is shorthand for **your home directory** (`/home/alice` on Linux, `/Users/alice` on macOS). `~/.ssh` is the folder inside home holding SSH configuration - the leading **dot** makes it a **hidden file/folder** (won't show in plain `ls`; use `ls -a`).
- **root** is the all-powerful administrator account on Linux. **sudo** ("superuser do") runs one command as root - that's why setup commands start with `sudo`.

### 1.5 Processes and daemons

- A **process** is a running program. A **daemon** (pronounced "demon") is a process that runs **in the background with no terminal**, waiting for events. Linux tradition names daemons with a trailing `d`: `sshd` (SSH server), `httpd` (web server), `systemd` (the init system).
- **sshd** is the daemon you connect *to*. If it isn't running, you get "connection refused."
- **systemd** is the modern Linux **init system** - the first program that starts at boot, which also starts and supervises every service. `systemctl start|stop|restart|enable|status <name>` is how you control services like `ssh`. **Enabling** a service means "start it at every boot."

### 1.6 Logs

- **Logs** are timestamped records of events. Login attempts, successes, and failures are logged - that's how you detect brute-force attacks.
- On systemd systems you read them with `journalctl -u ssh` (the `-u ssh` filters to the ssh service); on Debian/Ubuntu the classic file is `/var/log/auth.log`.

---

## 2. Networking foundations

### 2.1 Network, internet, LAN

- A **network** is machines connected so they can exchange data. A **LAN** (local area network) is your home/office Wi-Fi bubble - devices share a router. The **internet** is the network of networks.
- Your devices reach each other **by address**, exactly like postal mail.

### 2.2 IP address

- An **IP address** is a machine's numeric address on a network. **IPv4** looks like `192.168.1.42` - four numbers 0-255 separated by dots (32 bits total, ~4.3 billion addresses).
- **Private ranges** (`192.168.x.x`, `10.x.x.x`, `172.16-31.x.x`) work only inside LANs. Your laptop and the Pi both have private IPs **at home**; the outside world sees one **public IP** belonging to your router (see NAT below). Servers on the internet (your VPS) have **public** IPs like `203.0.113.10`.
- **Special addresses:** `127.0.0.1` is **localhost** - "this same machine, talking to itself." `0.0.0.0` means "all network interfaces" (why sshd's `ListenAddress 0.0.0.0` listens on every network card).

### 2.3 Hostname, domain name, and DNS

- A **hostname** is a machine's human name (`raspberrypi`, `myserver`). A **domain name** (`example.com`) is an internet-wide name you can register.
- **DNS (Domain Name System)** is the internet's phone book: it **resolves** names to IP addresses, so `google.com` becomes an IP. Without DNS you must type IPs - that's why `ssh pi@raspberrypi.local` is convenient: **mDNS** (multicast DNS, Unit-level detail in your IoT notes) is a mini-DNS that works **inside a LAN without any DNS server**, resolving `.local` names to local devices. Your phone/laptop resolves `raspberrypi.local` by asking "who is called raspberrypi?" on the LAN.

### 2.4 Ports

- One IP address can run many services. A **port** is a numbered **door** on a machine (0-65535) that separates the conversations: web on one door, SSH on another.
- **Well-known ports** (0-1023) are standardized: 22 = SSH, 23 = Telnet, 80 = HTTP, 443 = HTTPS, 53 = DNS, 123 = NTP. When you run `ssh host`, your machine knocks on the host's **door 22**.
- The pair `IP:port` fully addresses a conversation: `203.0.113.10:22`.
- **NAT (Network Address Translation)** is the router trick letting a whole LAN share **one public IP**: outgoing connections are tracked so replies come back to the right device; incoming connections from outside **cannot reach** your devices unless you set up **port forwarding** on the router - which is why your home Pi is not reachable from the internet by default (a security feature).

### 2.5 TCP vs UDP

- Data travels as **packets** (small chunks). Two delivery styles:
  - **TCP** (Transmission Control Protocol): **connection-oriented and reliable** - a **three-way handshake** opens the conversation (client SYN "hello" -> server SYN-ACK "hello back" -> client ACK "confirmed"), then every packet is acknowledged, ordered, and retransmitted if lost. Interactive shells need this.
  - **UDP**: connectionless, fast, no delivery guarantee (used by video, gaming, DNS, NTP, mosh).
- **SSH runs on TCP.** That's why "SSH is TCP port 22, not UDP" is a correct-answer trap.

### 2.6 Firewall and security group

- A **firewall** is a filter standing between a machine/network and the internet, applying **rules**: allow or block by direction, source IP, and port. A strict firewall blocks port 22 from the internet - then even a running sshd is unreachable.
- A **security group** is the cloud's version of a firewall attached to your VM (AWS/GCP/Azure). If `ssh my-ec2` **times out** (rather than "refused"), the security group usually doesn't allow TCP 22 from your IP. Practical difference: **refused** = the door exists but nothing answers (sshd down / closed port); **timeout** = the packets never arrive (firewall, wrong IP, different network).

---

## 3. Cryptography foundations

### 3.1 The three jobs: confidentiality, integrity, authentication

- **Confidentiality**: nobody else can *read* the traffic -> **encryption**.
- **Integrity**: nobody can *alter* it unnoticed -> **MACs / AEAD**.
- **Authentication**: you can *prove* who is who (both server and user) -> **keys, signatures, certificates**.
- SSH needs all three; this section builds each from zero.

### 3.2 Plaintext, ciphertext, encryption

- **Plaintext** is readable data (what Telnet sends - your password travels as-is). **Ciphertext** is scrambled data. **Encryption** converts plaintext -> ciphertext using an **algorithm + a key**; **decryption** reverses it with the right key. Anyone intercepting ciphertext without the key sees noise.

### 3.3 Symmetric encryption (one shared key)

- Both sides use the **same secret key** to encrypt and decrypt - like two people sharing the only key to a padlock box. It's **fast**, good for bulk data.
- Problem: how do two strangers **share the key** over a public wire without an eavesdropper grabbing it? (Answer: the next two sections - key exchange.)
- Modern SSH session ciphers: **AES-128/256** (in CTR or GCM mode) and **ChaCha20-Poly1305**. **CTR mode** turns a block cipher into a stream; **GCM** and **Poly1305** add integrity in the same pass.

### 3.4 Asymmetric encryption (key pairs)

- Here the two keys are **different**: a **public key** you can post on a billboard, and a **private key** you never share. Whatever the public key encrypts, **only the private key can decrypt** - like an open padlock you hand out: anyone can snap it shut (encrypt to you), only you hold the key to open it.
- The math relies on **one-way functions**: easy to compute forward, practically impossible to reverse. **RSA** builds on the hardness of multiplying two huge primes vs factoring the product; **elliptic-curve cryptography (ECC)** - including **Ed25519** - builds on elliptic-curve math to get equal strength with much smaller, faster keys.
- Asymmetric crypto is **slow**, so SSH uses it only for identity and key agreement, then switches to fast symmetric encryption for the session. This **hybrid design** is the "two-idea summary" in your main notes.

### 3.5 Hashing (one-way digests)

- A **hash function** (e.g., SHA-256) digests any input into a **fixed-size fingerprint**. Properties: **one-way** (you cannot recover the input), **deterministic** (same input -> same output), **collision-resistant** (two different inputs almost never share an output).
- Hashing is **not encryption** - there is no key and no undo. SSH uses hashes for **fingerprints** (a short checkable identity of a long key) and inside signatures.

### 3.6 Digital signatures

- A **signature** proves *who* produced a message and that it wasn't altered:
  1. Hash the message.
  2. Encrypt that hash **with your private key** - that's the signature.
  3. Anyone with your **public key** decrypts it and compares with their own hash of the message. Match = authentic and unmodified.
- Only the private key can create the signature; the public key can only verify. This is exactly what happens when the **server signs the key exchange with its host key**, and when **your client signs the auth challenge with your user key**.

### 3.7 Diffie-Hellman: agreeing on a secret in public

- DH solves the shared-key problem: two parties perform public math (`g^a mod p`, `g^b mod p`) and both privately compute the same secret (`g^ab mod p`) which an eavesdropper **cannot** derive from what they saw (the discrete logarithm problem). The main notes carry the full worked toy example (p=23, g=5 -> shared secret 2).
- **curve25519** is the modern elliptic-curve version - smaller, faster, constant-time. SSH then feeds the DH secret into a **key derivation** step to produce the actual symmetric session keys (separate keys for each direction).
- **Perfect forward secrecy (PFS)**: because SSH generates a **fresh, ephemeral DH pair per connection**, stealing the server's long-term host key later does **not** decrypt yesterday's sessions. This is why the handshake runs on every login.

### 3.8 MAC, HMAC, and AEAD (integrity)

- A **MAC (message authentication code)** is a tag computed over a message **with a secret**. The receiver recomputes it; any alteration breaks the match.
- **HMAC** is the standard construction built from a hash function + shared key (SSH: HMAC-SHA2 family). With **encrypt-then-MAC (EtM)** the ciphertext is MACed - the safe ordering.
- **AEAD** ciphers (AES-GCM, ChaCha20-Poly1305) fuse encryption and authentication into one operation - no separate MAC needed. This is why modern SSH prefers them.

### 3.9 Fingerprints and trust on first use (TOFU)

- A **fingerprint** is the hash of a public key - a short, comparable identity (`SHA256:AbCd...`). Comparing fingerprints is how humans verify keys.
- When you first connect, SSH doesn't know the server. It shows the host-key fingerprint and asks you to trust it - **TOFU (Trust On First Use)**. The accepted fingerprint is saved in `known_hosts`; every later connection is compared automatically. A mismatch = the server's key changed (reinstall) **or someone is impersonating it** - the core defense against the attack below.

### 3.10 Man-in-the-middle (MITM) and brute force

- **MITM attack**: an attacker silently sits between you and the server, relaying (and possibly altering) traffic, impersonating the server to you and you to the server. SSH defeats MITM via **host-key verification** (the attacker cannot produce your server's private host key) and the signed key exchange.
- **Brute-force attack**: trying every possible password/key. Defenses: long random keys (huge search space), **passphrases** on private keys, disabling password auth, rate limits (MaxAuthTries), and **fail2ban** (bans repeat offenders at the firewall).
- **Passphrase vs password**: a *password* authenticates you to a server; a *passphrase* encrypts your **private key file at rest** - it never leaves your machine and never reaches the network.

### 3.11 Certificates and certificate authorities (CAs)

- A **certificate** binds an identity to a public key: an authority **signs** your public key together with your name and an expiry. Trusting the authority once means trusting everything it signed.
- A **Certificate Authority (CA)** is the signer. On the web, browsers trust big CAs; in SSH, **your organization runs its own tiny CA**, signs user keys, and servers trust that one CA (`TrustedUserCAKeys`) - no per-server `authorized_keys` edits, and certificates expire automatically.

---

## 4. Linux foundations (the terms behind the commands)

### 4.1 Users, groups, ownership

- Every file belongs to an **owner (user)** and a **group**. `chown pi:www-data file` sets owner to user `pi` and group to `www-data` - that's the command that lets the web server write to `/var/www/html`.
- **Groups** bundle users so permissions can apply to a set. Adding yourself to the `docker` group (`usermod -aG docker $USER`) grants Docker control; the change applies **after re-login** (`groups` verifies membership).

### 4.2 Permissions decoded (rwx and the octal numbers)

Every file carries nine permission bits in three trios: **owner / group / others**, each trio made of **r**ead (4), **w**rite (2), e**x**ecute (1). Add the bits per trio to get the octal digit:

| Digit | rwx | Meaning |
|---|---|---|
| 7 | rwx | read + write + execute |
| 6 | rw- | read + write, no execute |
| 5 | r-x | read + execute |
| 4 | r-- | read only |
| 0 | --- | nothing |

Decoding the numbers used in the SSH notes:

| Number | Breakdown | Why |
|---|---|---|
| **700** | owner rwx, group ---, others --- | `~/.ssh` folder: only you may enter |
| **600** | owner rw-, others nothing | private key / authorized_keys: only you may read |
| **400** | owner r-- | AWS .pem: read-only, even by you |
| **644** | owner rw-, group r--, others r-- | public data (.pub, known_hosts) |
| **770** | owner rwx, group rwx, others --- | `/var/www/html`: you and the web-server group write, nobody else |
| **0644 on a private key** | too open | OpenSSH **refuses** the key ("too open") |

`chmod 600 file` = **ch**ange **mod**e; `chmod -R 770 dir` applies it **R**ecursively.

### 4.3 Packages and services

- A **package manager** installs software with dependency handling: `apt install nginx` on Debian/Ubuntu. `apt update` refreshes the package index; `apt upgrade` installs newer versions - the "keep the server updated" hardening step.
- **Services** are long-running programs managed by systemd (`systemctl restart ssh`). `sshd -t` is SSH's own **config syntax check** - run it before restarting, because a bad config line can lock you out.

### 4.4 Shell power tools used in the notes

- **Pipes** (`|`) send one command's stdout into the next command's stdin: `tar czf - dir | ssh host "tar xzf -"` streams a compressed archive straight through the SSH pipe onto the server.
- **Redirection** (`>`) writes stdout to a file: `ssh host "cat log" > copy.log`.
- **tar** bundles files; `czf` = compress + create + filename; `xzf` = extract.
- **tmux / screen** are **terminal multiplexers**: they keep a session alive **on the server** after you disconnect - reconnect and your running job is still there. (Useful partner to SSH's idle-disconnect problem.)
- **mosh** (mobile shell) is an SSH alternative built on **UDP** that survives roaming, IP changes, and flaky links.

---

## 5. Cloud foundations

| Term | Plain meaning |
|---|---|
| **VM (virtual machine)** | A software computer running on shared physical hardware; you get "a whole machine" in seconds |
| **Instance** | A running VM in cloud-speak (an EC2 *instance*) |
| **VPS (Virtual Private Server)** | The non-cloud-brand name for a rented VM (DigitalOcean "droplet", Hetzner, Linode) |
| **Region / availability** | Physical location of the datacenter holding your VM |
| **Public / private IP (cloud)** | Your VM gets a private LAN IP inside the cloud network plus an optional public IP for outside access |
| **Security group** | Cloud firewall attached to the instance - must allow TCP 22 from your IP |
| **Key pair (.pem)** | The cloud generates the key pair at VM creation: you download the **private half** (`.pem`, chmod 400); the cloud installs the public half into the VM |
| **Bastion / jump host** | The single hardened server exposed to the internet; everything else stays in the private network and you hop through the bastion (ProxyJump) |
| **Cloud-init / user data** | First-boot scripts clouds run - one way to auto-install your public key |

---

## 6. SSH dictionary (every term, explained)

**Protocol layer**

- **SSH (Secure Shell)** - the cryptographic protocol (TCP 22) for secure remote login, command execution, file transfer, and port forwarding.
- **SSH-1 / SSH-2** - protocol generations; SSH-1 (1995) is obsolete; SSH-2 (RFC 4251-4254, 2006) is current.
- **SSH-TRANS / SSH-USERAUTH / SSH-CONNECT** - the three SSH-2 layers: encryption+integrity+key exchange / proving the user's identity / multiplexing channels (shells, forwards, SFTP).
- **KEX (key exchange)** - the handshake phase that produces session keys; **KEXINIT** is the algorithm-negotiation message; **NEWKEYS** is the message where both sides switch to the new keys.
- **Rekeying** - transparently deriving fresh session keys mid-session (default after 1 GB or 1 hour).
- **Cipher / MAC / AEAD** - the symmetric encryption algorithm / the integrity tag / encryption+integrity fused (GCM, ChaCha20-Poly1305).
- **EtM (encrypt-then-MAC)** - the safe ordering: encrypt first, then authenticate the ciphertext.

**Machines and programs**

- **Client** - the `ssh` program on *your* machine that initiates the connection.
- **Server / daemon (sshd)** - the background program on the *remote* machine listening on port 22.
- **sshd_config** - the server's rulebook (`/etc/ssh/sshd_config`): port, root login, auth methods, allowlists, Match blocks.
- **`sshd -t` / `sshd -T`** - test the config for syntax errors / print the effective final configuration.
- **Match block** - conditional server rules ("for user git, disable forwarding").
- **Subsystem (sftp)** - a named service the server offers over the SSH channel (the SFTP file-transfer service).
- **UsePAM / UseDNS** - server toggles: plug in PAM modules (2FA) / skip slow reverse-DNS lookups.
- **StrictModes** - server refuses key login if your remote `~/.ssh` permissions are too loose.

**Identity: keys and certificates**

- **Key pair** - private key (stays with you) + public key (installed on servers).
- **Private key** (`id_ed25519`, AWS `.pem`) - your identity file; whoever holds it *is* you. Protected by a passphrase and 600/400 permissions.
- **Public key** (`id_ed25519.pub`) - safe to share; the lock your private key opens.
- **Passphrase** - the password that encrypts the private key file itself.
- **Key comment** - the trailing label (`-C "you@example.com"`); purely for humans.
- **Fingerprint** - the hash of a public key (`SHA256:...`); short identity for humans to compare.
- **Host key** - the *server's* identity key pair (`/etc/ssh/ssh_host_*`); it signs the key exchange so you know you reached the real machine.
- **known_hosts** - the client's memory of trusted host-key fingerprints; mismatch = warning.
- **TOFU** - trust on first use: accept the fingerprint the first time, verify changes later.
- **StrictHostKeyChecking** - client option controlling how strictly host keys are checked; disabling it silently accepts any key (dangerous).
- **authorized_keys** - the server-side file listing the public keys allowed into that account; one key per line, each line may carry restriction options.
- **`command=` / `from=` / `no-pty` / `restrict`** - per-key handcuffs: force one command / limit source IPs / no interactive terminal / all limits at once.
- **SSH certificate** - your public key signed by an SSH CA, carrying **principals** (allowed usernames) and a **validity window**; the server trusts the CA once (`TrustedUserCAKeys`).
- **Principal** - the identity name inside a certificate that must match your server username.
- **KRL (Key Revocation List)** - OpenSSH's revocation file for killing compromised keys/certs before expiry.
- **ed25519-sk / FIDO2** - key generation requiring a **hardware security key touch** at login (phishing-resistant 2FA).
- **Agent (ssh-agent) / ssh-add** - memory cache holding your decrypted key after one passphrase entry; `ssh-add -l` lists, `-D` drops.
- **Agent forwarding (-A)** - lets a *further* hop use your local agent to authenticate; only with trusted machines (root there can use your agent too).
- **IdentitiesOnly yes** - force the client to offer only the configured key (fixes "too many authentication failures").

**Connection lifecycle**

- **Session** - one authenticated, encrypted SSH conversation.
- **Channel** - one logical stream inside a session (your shell is a channel; so is each forwarded port; SFTP rides its own channel). Multiplexing = many channels over one TCP connection.
- **ControlMaster / ControlPath / ControlPersist** - client multiplexing: reuse the first connection (master) for later ssh/scp/sftp - no repeated handshakes.
- **Keep-alive (ServerAliveInterval / ClientAliveInterval)** - periodic "still there?" messages so idle NAT connections don't die.
- **Escape sequences (`~.` `~C` `~?`)** - client-side controls typed after Enter inside a session: force-disconnect, add forwards live, show help.
- **ProxyJump (-J) / bastion** - chain through a jump server to reach private machines.
- **mosh / tmux** - roaming-tolerant UDP shell / server-side session persistence (companions, not parts of SSH proper).

**Moving data and ports**

- **scp** - one-shot file copy over SSH (`-r` folders, capital `-P` port).
- **sftp** - interactive FTP-like transfer over the SSH SFTP subsystem.
- **rsync** - delta-sync tool; `-e ssh` rides SSH; only changed blocks travel.
- **sshfs** - mount a remote directory as a local drive over SSH (FUSE-based).
- **Local forward (-L)** - listen on *your* port; deliver to a service reachable *from the server* (`-L 8080:localhost:80`). The middle part (`localhost:80`) is interpreted **from the server's side**.
- **Remote forward (-R)** - listen on the *server's* port; deliver back to your side (`-R 3000:localhost:3000` shares your dev server through a VPS).
- **Dynamic forward (-D)** - a SOCKS proxy on your machine; the server decides destinations per connection.
- **X11 forward (-X)** - run remote GUI apps on your screen.
- **-N / -f** - no remote shell (pure tunnel) / go to background after auth.
- **GatewayPorts** - server switch controlling whether `-R` listeners may bind beyond the server's localhost.

**Server operation and defense**

- **MaxAuthTries (6) / LoginGraceTime (120 s)** - attempts allowed / seconds allowed to authenticate before disconnect.
- **PermitRootLogin / PasswordAuthentication / PubkeyAuthentication / AllowUsers** - the hardening quartet: no root, no passwords, yes keys, restrict who.
- **Banner** - text shown before login (legal warnings).
- **fail2ban** - reads auth logs, bans repeat offenders at the firewall.
- **journalctl -u ssh / /var/log/auth.log** - where login events live.
- **Security group** - cloud firewall that must permit TCP 22 to your VM.
- **VPS / instance / .pem** - rented VM / a running cloud VM / the downloaded private key (chmod 400).
- **Deploy key** - repository-scoped SSH key for automated code pulls/pushes (read-only by default on GitHub).
- **`ssh -T git@github.com`** - the "who am I on GitHub?" test for git-over-SSH.

---

## 7. One login, fully annotated

Command:

```bash
ssh -i ~/.ssh/id_ed25519 -p 22 ubuntu@203.0.113.10
```

What happens, term by term:

1. **Terminal + shell**: you typed this in your terminal; your local shell launches the `ssh` client.
2. **DNS / IP**: `203.0.113.10` is already an IP (no DNS needed); with a name like `myserver.example.com`, DNS would resolve it first. In a LAN, `raspberrypi.local` would be resolved by **mDNS**.
3. **TCP + port**: the client opens a **TCP** connection to port **22** - the three-way handshake (SYN, SYN-ACK, ACK) succeeds. If a **firewall/security group** blocked it you would see a **timeout**; if sshd were down you would see **connection refused**.
4. **Version exchange**: both sides announce protocol versions (`SSH-2.0-OpenSSH_9.6`).
5. **KEXINIT**: the client and server **negotiate algorithms** - key exchange `curve25519-sha256`, host-key type `ssh-ed25519`, cipher `chacha20-poly1305@openssh.com` (an **AEAD**, so no separate HMAC needed).
6. **Diffie-Hellman**: both sides run the ephemeral DH exchange (perfect forward secrecy) and derive the **symmetric session keys**; the server **signs** the exchange with its **host key**.
7. **Host-key verification**: your client hashes the server's host key and compares the **fingerprint** against **known_hosts**. First time = the **TOFU** prompt ("fingerprint... are you sure? yes"); a mismatch would raise the "REMOTE HOST IDENTIFICATION HAS CHANGED" alarm - the MITM defense.
8. **NEWKEYS**: both sides switch on the negotiated encryption - everything from now is ciphertext with integrity protection.
9. **User authentication (SSH-USERAUTH)**: the server (having allowed `pubkey` only) sends a challenge; your client **signs it with your private key** `id_ed25519` (loaded with the passphrase you typed, possibly cached by **ssh-agent**). The server verifies the signature against your line in **authorized_keys** - over StrictModes-checked permissions. The private key never crossed the wire.
10. **Channel open (SSH-CONNECT)**: a **channel** for an interactive shell opens inside the same TCP connection - that's **multiplexing**.
11. **Your remote shell**: the **bash** prompt of the *server* appears (`ubuntu@myserver:~$`). Your `sudo`, `systemctl`, `apt`, `chmod` commands now run **on the server**; its **stdout** streams back encrypted to your terminal. Your keystrokes go out encrypted.
12. **Leaving**: `exit` closes the channel and the session; or `~.` force-kills it instantly from your side. With **ControlPersist**, the master connection may linger for quick reconnections.

Every term in this volume appears in those twelve steps - that's the whole of SSH in one page.

---

## 8. Self-test (explain each out loud, one sentence each)

**Networking:** IP address, private vs public IP, localhost/127.0.0.1, port, TCP vs UDP, DNS vs mDNS, firewall vs security group, refused vs timeout.

**Crypto:** encryption vs hashing, symmetric vs asymmetric, one-way function, public/private key pair, hash/digest, fingerprint, digital signature, DH key exchange, perfect forward secrecy, MAC/HMAC, AEAD, passphrase, MITM, brute force, TOFU, certificate + CA.

**Linux/OS:** shell vs terminal, daemon, systemd/systemctl, root/sudo, home directory + dotfiles, rwx bits, 600/700/400/644, chown, apt, journalctl, pipe.

**SSH:** client vs sshd, handshake, KEXINIT/NEWKEYS, host key, known_hosts vs authorized_keys, private key never travels, channel/multiplexing, ControlMaster, -L vs -R vs -D vs -X, ProxyJump/bastion, agent forwarding risk, MaxAuthTries/LoginGraceTime, fail2ban, deploy key, `~.`.

If you can do all four groups without peeking, you know SSH deeper than most working engineers.

---

## 9. Foundations checklist

- [ ] I can define IP address, port, and the well-known ports (22/23/80/443/53/123).
- [ ] I can explain TCP (handshake, reliability) and why SSH uses it.
- [ ] I can explain refused vs timeout and name the causes of each.
- [ ] I can explain encryption vs hashing vs signing with one analogy each.
- [ ] I can decode 600/700/400/644/770 into rwx bits.
- [ ] I can explain private key, public key, passphrase, and authorized_keys in one breath.
- [ ] I can explain host key, fingerprint, known_hosts, and TOFU - and the MITM they prevent.
- [ ] I can walk through the 12-step annotated login from memory.
- [ ] I can explain what ControlMaster, ProxyJump, -L/-R/-D/-X, and `~.` do.
- [ ] I can say what systemctl, sshd -t, journalctl, and fail2ban do.
