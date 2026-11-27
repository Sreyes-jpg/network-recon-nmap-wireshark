# Network Reconnaissance & Port Scan Detection (Nmap + Wireshark)

A hands-on lab that does two things. First, I acted as an attacker and mapped a target's exposed services with **Nmap**. Then I acted as a defender (SOC analyst) and looked at the same scan in **Wireshark** to see what it looks like on the network and how to detect it.

> ⚠️ **Authorized target only.** All scans were run against `scanme.nmap.org`. The Nmap Project provides this host and explicitly allows people to scan it for learning. Never scan systems you don't own or have written permission to test.

---

## 🧰 Lab Setup

| Item | Details |
|---|---|
| Attacker machine | Kali Linux (ARM64) virtual machine in VirtualBox on macOS |
| Attacker IP | `172.20.10.4` (private) |
| Target | `scanme.nmap.org` → `45.33.32.156` |
| Tools | Nmap 7.95, Wireshark 4.4.7 |
| Date | 28 November 2026 |

---

## 🔍 Part 1: Reconnaissance with Nmap

### 1. Basic port scan
```bash
nmap scanme.nmap.org
```
Nmap checks the 1,000 most common TCP ports. 996 were closed and 4 were open.

### 2. Service and version detection
```bash
nmap -sV -oN scan_report.txt scanme.nmap.org
```
- `-sV` connects to each open port to find out which software and version is running.
- `-oN` saves the results to a report file ([`scan_report.txt`](scan_report.txt)).

### 3. SYN ("half-open") scan, used for the Wireshark analysis
```bash
sudo nmap -sS scanme.nmap.org
```
`-sS` sends only the first packet of the TCP handshake (SYN) and never completes the connection. It is faster and quieter than a full connect scan. It needs root privileges.

### Findings

![Nmap service version scan](screenshots/nmap_version_scan.png)

| Port | State | Service | Version | Risk notes |
|---|---|---|---|---|
| 21/tcp | open | tcpwrapped | – | Without `-sV` this was labeled "ftp" based only on the port number. A version scan showed the connection is accepted and then closed right away, which suggests access control such as TCP Wrappers or a firewall rule. |
| 22/tcp | open | ssh | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 | **Outdated (2014).** Affected by publicly known issues such as CVE-2018-15473 (username enumeration), which affects OpenSSH through 7.7. |
| 80/tcp | open | http | Apache httpd 2.4.7 (Ubuntu) | **Outdated (2013).** Many Apache security fixes have been released since this version. |
| 9929/tcp | open | nping-echo | Nping echo | Nmap's own test service. |

**OS detected:** Linux (Ubuntu)

**Key lesson:** Nmap's default service names are only guesses based on the port number. Port 21 *looked* like FTP, but version detection showed something different. Always confirm with `-sV` before you report a finding.

---

## 🦈 Part 2: Detecting the Scan with Wireshark (Blue Team view)

1. Started a capture on the active interface (`eth1`, the one showing live traffic; `eth0` was idle in this VM).
2. Ran the SYN scan from a second terminal.
3. Used display filters to separate the scan from normal background traffic.

### Filter 1: Outgoing scan probes (SYN without ACK)
```
tcp.flags.syn==1 && tcp.flags.ack==0
```
**Result:** about **1,000 SYN packets** from `172.20.10.4` to `45.33.32.156`, each to a different destination port, all within about **3 seconds**.

![SYN scan packets](screenshots/syn_packets.png)

### Filter 2: Target replies from open ports (SYN-ACK)
```
tcp.flags.syn==1 && tcp.flags.ack==1
```
**Result:** the target `45.33.32.156` sent back exactly **4 SYN-ACK replies**, from ports **22, 21, 80 and 9929**. These are the same four ports Nmap reported as open. The other rows (port 443 from other IPs) are unrelated background HTTPS traffic from the VM.

![SYN-ACK replies from open ports](screenshots/syn_ack_replies.png)

To remove that background noise and keep only the target's replies, filter on the source address too:
```
tcp.flags.syn==1 && tcp.flags.ack==1 && ip.src==45.33.32.156
```

### How this works
| Target response to a SYN | Nmap conclusion |
|---|---|
| SYN-ACK | **open** |
| RST (reset) | **closed** |
| No response | **filtered** |

Wireshark confirmed this directly. The only ports that answered SYN-ACK were the ones Nmap marked as open.

The capture file is in [`syn_scan.pcapng`](syn_scan.pcapng).

---

## 🚨 SOC Detection Notes

**Indicator of a port scan:** one source IP sends SYN packets to **many different destination ports** on the same host within a **short time**, and most of them get RST replies or no reply.

**Example detection logic (SIEM-style pseudocode):**
```
count distinct destination_port
  by source_ip, destination_ip
  over 60 seconds
where tcp_flags = SYN only
alert if distinct_ports > 100
```

**Recommended response:** identify the source IP, check whether it is an approved scanner, look for follow-up activity (login attempts or exploit traffic against the open ports), and block it or escalate according to policy.

---

## 🛡️ Recommendations for the Target (if it were a real asset)

1. **Upgrade OpenSSH and Apache** to currently supported versions. Both are more than 10 years old.
2. **Reduce exposed services.** Close any port that does not have a business need.
3. **Hide version banners** (for example `ServerTokens Prod` in Apache) so attackers cannot fingerprint versions easily.
4. **Monitor for scanning** with an IDS or SIEM rule like the one above.

---

## 🧯 Troubleshooting Notes (problems I hit and fixed)

- **`apt update` failed with "Not live until …" signature errors.** The VM had been restored from a saved state, so its clock was about a month behind. Package signatures looked "not yet valid." I fixed it by syncing the system time (`sudo date -s …`). Lesson: time is security-critical, because certificate and signature checks depend on it.
- **`dpkg` lock error.** Another `apt` process was already running in a different terminal. I closed it and retried.
- **No packets on `eth0`.** The live interface in this VM was `eth1`. I picked the interface that showed traffic in Wireshark.

---

## 🎓 Skills Demonstrated
Network reconnaissance · TCP/IP and the 3-way handshake · Nmap (SYN scan, service and version detection, report output) · Wireshark packet capture and display filters · Port-scan detection logic · Vulnerability identification from service versions · Linux command line · Technical documentation

## 📁 Repository Contents
| File | Description |
|---|---|
| `README.md` | This report |
| `scan_report.txt` | Nmap service and version scan output |
| `syn_scan.pcapng` | Wireshark capture of the SYN scan |
| `screenshots/` | Evidence screenshots |
