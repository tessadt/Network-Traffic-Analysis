# Network Traffic Capture & Analysis with tcpdump

This project demonstrates the use of `tcpdump` for capturing and filtering network traffic on a Linux (Ubuntu) system.And analyzing using wireshark.

## 🛠 Tools Used
* **OS:** Ubuntu 22.04 LTS
* **Tool:** tcpdump (Command-line packet analyzer)
* **Interface:** `wlp1s0` (Wireless Interface)
* **Analysis:** Wireshark (for .pcap visualization)

This repository documents my practical application of `tcpdump` for network security and traffic monitoring.

## 🛠 Captured Commands & Scenarios

Below are the specific filters I used during the capture session on my Ubuntu system:

### 1. Network-Wide Monitoring
Capturing all traffic on the local subnet to identify active hosts:
`sudo tcpdump -i wlp1s0 -v net 192.168.1.0/24`

### 2. Protocol-Specific Filtering (TCP)
Narrowing the capture to only TCP packets across the entire network:
`sudo tcpdump -i wlp1s0 -v tcp and net 192.168.1.0/24`

### 3. Service Port Discovery (HTTP)
Monitoring unencrypted web traffic on the standard HTTP port:
`sudo tcpdump -i wlp1s0 -v port 80`

### 4. Targeted HTTPS Capture
Isolating encrypted traffic (Port 443) from a specific source to my local machine:
`sudo tcpdump -i wlp1s0 -v src port 443 and dst 192.168.1.107`

### 5. Writing to Persistent Storage (.pcap)
Saving the targeted HTTPS stream to a file for professional analysis in Wireshark:
`sudo tcpdump -w ~/traffic.pcap -i wlp1s0 -v src port 443 and dst 192.168.1.107`


## 💡 Key Technical Skills Demonstrated
* **CIDR Notation:** Used `/24` to define the network boundary.
* **Boolean Logic:** Combined `src`, `dst`, and `and` operators to create complex filters.
* **Verbose Output:** Used `-v` to inspect packet headers in real-time.
* **Traffic Persistence:** Utilized the `-w` flag to create binary capture files compatible with industry-standard tools.

> **Note:** This capture was performed on a private, authorized network for educational purposes.
