# Lab 07 Home Task

### 1. Choosing Where to Set Environment Variables
- **(a) Quick Test:** I would use `export NAME=value` directly in the terminal because it applies immediately to the current session and disappears automatically when closed without altering system files.
- **(b) Setting Only for Me:** I would add `export NAME=value` to `~/.bashrc` because bash reads it on every login for my specific user account only, keeping my personal settings permanent.
- **(c) Setting for All Users:** I would add `NAME="value"` to `/etc/environment` because it is a system-wide configuration file loaded at login for every user on the server.

### 2. SSH Key Security vs. Passwords
An SSH key pair is much safer than a password because cryptographic keys (`ed25519`) are practically impossible to guess or brute-force, and the private key is never sent over the network. If someone steals my private key (`id_lab7`), they could log into any server holding my matching public key without a password. If that happens, I must immediately delete that public key from `~/.ssh/authorized_keys` on the server and generate a new key pair.
