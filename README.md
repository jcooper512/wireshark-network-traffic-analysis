# wireshark-network-traffic-analysis
Network Traffic Analysis with Wireshark
Project Overview
This project involved using Wireshark to capture, filter, and analyze network traffic generated while browsing the internet.
The objective was to develop foundational network analysis skills by examining packet details, identifying network protocols, investigating TCP connections, and locating server information within a TLS handshake.
Tools & Technologies
	•	Wireshark
	•	macOS
	•	TCP/IP
	•	IPv4
	•	Ethernet II
	•	TCP
	•	TLS / HTTPS
Project Objectives
	•	Capture live network traffic using a Wi-Fi interface.
	•	Apply display filters to isolate specific network protocols.
	•	Identify source and destination IP addresses.
	•	Examine TCP source and destination ports.
	•	Investigate TLS handshakes.
	•	Identify Server Name Indication (SNI) information.
Methodology
1. Capturing Network Traffic
Selected the Wi-Fi network interface in Wireshark and initiated a packet capture while visiting websites.
2. Applying Display Filters
Applied display filters to isolate network traffic.
Filters used:
	•	http
	•	tls
	•	tls.handshake
The HTTP filter returned no results for the captured browsing session, so TLS was used to investigate encrypted web traffic.
3. Analyzing Packet Details
Selected individual packets and examined their protocol information.
Identified:
	•	Frame information and packet size.
	•	Ethernet II framing.
	•	Source IP address: 192.168.1.178
	•	Destination IP address: 172.67.209.202 (from the initial packet examined).
	•	TCP source port: 61675
	•	TCP destination port: 443
Port 443 is commonly associated with HTTPS traffic.
4. Investigating the TLS Handshake
Applied the tls.handshake display filter and located a Client Hello packet.
Expanded the following packet details:
	•	Transport Layer Security
	•	Handshake Protocol: Client Hello
	•	Extension: server_name
Identified the Server Name Indication (SNI) hostname:
dt.adsafeprotected.com
This demonstrated how hostname information can be observed in a TLS Client Hello when SNI is available and visible.
Key Findings & Skills Developed
	•	Understanding basic packet structure.
	•	Differentiating private and public IPv4 addresses.
	•	Understanding TCP source and destination ports.
	•	Recognizing HTTPS traffic.
	•	Applying Wireshark display filters.
	•	Examining TLS handshake information.
	•	Identifying hostnames through SNI.
Project Outcome
Successfully captured and analyzed live network traffic using Wireshark.
Identified an HTTPS connection, examined its TCP and IPv4 information, and extracted the server hostname from a TLS Client Hello packet.
This exercise provided practical experience with network traffic inspection and foundational cybersecurity analysis.
Future Improvements
	•	Investigate DNS queries and responses.
	•	Compare TCP and UDP traffic.
	•	Explore additional TLS handshake fields.
	•	Examine TCP connection establishment and termination.
	•	Investigate suspicious or unusual network traffic.

