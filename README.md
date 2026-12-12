# Wireshark TCP RST & Port Scan Analysis (Real-World SOC Approach)

## Overview
This project demonstrates a **victim-side network forensics and port scan detection workflow** modeled on real-world Security Operations Center (SOC) practices. Instead of installing heavy graphical analysis tools directly on production servers, packet capture is performed on the target host using `tcpdump` and transferred for deep-dive inspection in Wireshark.

The lab focuses on identifying a **TCP SYN stealth scan (`-sS`)** by correlating outbound `[SYN]` probes, inbound `[SYN, ACK]` responses on listening/open ports, and `[RST, ACK]` / `[RST]` packets associated with closed ports and half-open connection teardowns.

---

## Lab Topology & Environment
* **Attacker / Scanner Host:** Kali Linux (`192.168.1.101/24`, interface `eth0`, MAC `00:0c:29:67:1d:91`)
* **Target / Victim Host:** Ubuntu Linux (`192.168.1.100`, capture interface `ens33`, MAC `00:0c:29:a3:03:13`)
* **Scanner Tool:** Nmap (`7.991`) with TCP SYN scan (`-sS --top-ports 100`)
* **Packet Capture & Analysis:** Victim-side `tcpdump` (`.pcapng`) analyzed in Wireshark (`4.6.4`)

---

## Real-World SOC Methodology
1. **Verify Target Interface:** Confirm the active network interface (`ens33`) and IP address on the Ubuntu target.
2. **Start Victim-Side Capture:** Record raw packets on `ens33` into a `.pcapng` file using `tcpdump`.
3. **Execute Reconnaissance Scan:** Run a TCP SYN scan from Kali Linux against the top 100 ports of `192.168.1.100`.
4. **Stop Capture & Transfer Artifact:** Terminate `tcpdump` cleanly and move the `.pcapng` file to the analyst workstation.
5. **Forensic Triage in Wireshark:** Filter TCP flags (`SYN`, `SYN-ACK`, `RST`) to map open vs. closed ports, verify scan timing, and separate scan noise from unrelated traffic.

---

## Step-by-Step Execution

### 1. Victim-Side Packet Capture (`tcpdump`)
On the Ubuntu target (`192.168.1.100`), verify `ens33` is `UP` and start capturing traffic:

```bash
ip -br a
sudo tcpdump -i ens33 -w portscan_capture.pcapng
