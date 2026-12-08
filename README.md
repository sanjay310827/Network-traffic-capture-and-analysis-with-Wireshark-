# Network-traffic-capture-and-analysis-with-Wireshark
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
Wireshark Packet Capture and Filter Usage

## OUTPUT:

<img width="1919" height="1017" alt="image" src="https://github.com/user-attachments/assets/e5a083d3-8317-445e-b4a4-9e1d007fe7ae" />

<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/77fa14c8-74f8-4fa3-ba33-5d7e0448789d" />

<img width="1919" height="1016" alt="image" src="https://github.com/user-attachments/assets/d6aea440-2d06-4c65-938a-c094d3e0af8a" />

<img width="1915" height="1026" alt="image" src="https://github.com/user-attachments/assets/cf6cc2e6-f327-47bb-8289-c14f3a75abf7" />

## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
