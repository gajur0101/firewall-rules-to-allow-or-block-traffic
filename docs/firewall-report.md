# Setup and Use a Firewall on Linux (UFW)

## Objective
Configure and test basic firewall rules to allow or block traffic.

## Steps Performed
1. Installed UFW and checked initial status.
2. Set default deny incoming / allow outgoing.
3. Enabled UFW.
4. Blocked inbound TCP on port 23 (Telnet).
5. Tested block using telnet.
6. Allowed SSH (port 22).
7. Removed Telnet block rule.
8. Exported final configuration.

## Commands Used
```bash
sudo apt update
sudo apt install ufw -y
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw deny 23/tcp
sudo apt install telnet -y
telnet 192.168.x.x 23
sudo ufw allow 22/tcp
sudo ufw status numbered
sudo ufw delete <rule_number>
sudo ufw status verbose > configs/ufw-final-config.txt
