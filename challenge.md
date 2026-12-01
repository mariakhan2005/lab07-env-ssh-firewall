# Lab 07 Challenge: Environment Audit and Ping Block

### 1. Environment Variables Audit
- **Commands:**
  ```bash
  printenv | grep '^PATH='
  printenv | grep '^LANG='
  printenv | grep '^PWD='
  ```
- **Values:**
  - `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/user`
  - `LANG=C.UTF-8`
  - `PWD=/home/user/lab07-env-ssh-firewall`

### 2. Temporary Student Variables (`export`)
- **Commands:**
  ```bash
  export STUDENT_NAME="Maria Khan"
  export STUDENT_ROLL_NUMBER="24-BSE-041"
  export STUDENT_SEMESTER="5th"
  printenv | grep '^STUDENT_'
  ```
- **Proof:** After logging out (`exit`) and opening a new session, `printenv | grep '^STUDENT_'` returned empty output because `export` variables are temporary.

### 3. Permanent Student Variables (`~/.bashrc`)
- **Commands:**
  ```bash
  echo 'export STUDENT_NAME="Maria Khan"' >> ~/.bashrc
  echo 'export STUDENT_ROLL_NUMBER="24-BSE-041"' >> ~/.bashrc
  echo 'export STUDENT_SEMESTER="5th"' >> ~/.bashrc
  source ~/.bashrc
  ```
- **Proof:** After starting a new session, `printenv | grep '^STUDENT_'` successfully displayed all three variables.

### 4. Block and Unblock Ping (ICMP)
- **Commands:**
  ```bash
  sudo cp /etc/ufw/before.rules ~/before.rules.backup
  sudo sed -i '/icmp-type echo-request/s/ACCEPT/DROP/' /etc/ufw/before.rules
  sudo ufw reload
  # Verified block: ping timed out / iptables rule showed -j DROP

  sudo sed -i '/icmp-type echo-request/s/DROP/ACCEPT/' /etc/ufw/before.rules
  sudo ufw reload
  # Verified restore: ping succeeded / iptables rule showed -j ACCEPT
  ```
