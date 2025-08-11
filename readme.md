# Task 4: Setup and Use a Firewall

## 🧰 Tools Used
- Windows Defender Firewall / Linux UFW

## 🎯 Objective
To configure and test firewall rules that block or allow traffic.

## 📋 Steps Taken
1. Listed current firewall rules.
2. Added rule to block TCP port 23 (Telnet).
3. Tested by attempting a connection – it failed as expected.
4. Allowed SSH port (22) for Linux case.
5. Removed test block rule to restore settings.

## 📷 Screenshots
See `/screenshots` folder for:
- Firewall rules listing
- Blocking port 23
- Failed telnet connection

## 🔒 Summary
Blocking unused or risky ports helps protect against attacks. Port 23 (Telnet) is insecure because it sends data unencrypted.

---

## 🧠 Interview Q&A
### 1. What is a firewall?
A network security system that filters incoming and outgoing traffic based on predefined rules.

### 2. Difference between stateful and stateless firewall?
- Stateful: Tracks connection state and allows packets based on it.
- Stateless: Examines each packet individually without context.

### 3. What are inbound and outbound rules?
- Inbound: Controls traffic entering your device/network.
- Outbound: Controls traffic leaving your device/network.

### 4. How does UFW simplify firewall management?
It provides simple CLI commands for iptables rules.

### 5. Why block port 23?
Telnet is insecure because it sends data in plain text, exposing credentials.

### 6. Common firewall mistakes?
Leaving unnecessary ports open, misconfigured rules blocking critical services, not monitoring logs.

### 7. How does a firewall improve security?
By blocking unauthorized access and limiting attack surface.

### 8. What is NAT in firewalls?
Network Address Translation – modifies IP address info in packet headers to route traffic securely.
