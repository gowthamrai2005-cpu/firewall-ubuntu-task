# Firewall Task on Ubuntu

## Objective
The objective of this task is to configure and test basic firewall rules on Ubuntu using UFW (Uncomplicated Firewall). The task demonstrates how to allow or block network traffic and helps understand how firewalls filter network traffic to improve system security.

---

## Commands Executed
```bash
sudo apt update
sudo apt install ufw openssh-server -y
sudo ufw enable
sudo ufw allow 22/tcp
sudo ufw deny 23/tcp
sudo ufw status verbose
ssh localhost
telnet localhost 23
sudo ufw delete deny 23/tcp

#Testing Steps and Outcomes
SSH Test

Command: ssh localhost

Outcome: Connection successful , able to log in to the Ubuntu system.

Telnet Test

Command: telnet localhost 23

Outcome: Connection refused, port 23 successfully blocked.

Firewall Rules Verification

Command: sudo ufw status verbose

Outcome: SSH (port 22) allowed, Telnet (port 23) denied. Firewall is active.

#Key Concepts Learned
Inbound vs Outbound Rules: Inbound rules control incoming connections, outbound rules control outgoing connections.

Ports: Specific numbers used by services (e.g., SSH = 22, Telnet = 23).

Firewall Filtering: UFW filters network traffic based on rules, allowing or denying traffic on specific ports.

Stateful vs Stateless Firewall: Stateful firewalls track the state of connections; stateless firewalls check each packet individually.

NAT (Network Address Translation): Hides internal IP addresses from external networks to enhance security.

#Screenshot References
SSH Connection Successful - screenshots/ssh_connection.png

Telnet Connection Blocked - screenshots/telnet_blocked.png

Firewall Rules Status - screenshots/ufw_status.png
