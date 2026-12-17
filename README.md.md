# Task 5: Capture and Analyze Network Traffic Using Wireshark

## Objective
Capture live network packets and identify basic protocols and traffic types.

## Tools
- Wireshark (free)
- Windows Wi-Fi interface, `ping` command, web browser

## Steps Performed
1. Installed Wireshark.
2. Started capturing on the active **Wi-Fi** interface.
3. Generated traffic by browsing websites and running `ping google.com`.
4. Stopped the capture after about a minute.
5. Applied display filters (`dns`, `icmp`, `tcp`, `tls`) to isolate each protocol.
6. Identified the protocols below.
7. Exported the capture as a `.pcap` file.

## Capture Summary
- Total packets captured: **21,784**
- Dropped packets: 0
- My PC: `192.168.1.8`
- Router / DNS server: `192.168.1.1`

## Protocols Identified

| Protocol | Filter | Packets | Purpose |
|----------|--------|---------|---------|
| DNS (UDP port 53) | `dns` | 502 | Resolves domain names to IP addresses |
| ICMP | `icmp` | 20 | Used by `ping` to test connectivity |
| TCP | `tcp` | [number] | Reliable connections (handshake, web traffic) |
| TLS | `tls` | [number] | Encrypted HTTPS traffic |

## Findings

### DNS
- My PC (192.168.1.8) sent queries to the router (192.168.1.1) over UDP, destination port 53.
- Record types seen: **A** (name to IPv4) and **HTTPS**.
- Domains seen include `assets.adobedtm.com`, `js.qualified.com` and `optimizationguide-pa.googleapis.com`. Many are background lookups from apps and websites.
- Each query has a matching response with the same transaction ID.

### ICMP
- 10 Echo (ping) requests (Type 8) from 192.168.1.8 to `142.250.134.101` (a Google server).
- 10 Echo replies (Type 0) came back, with checksum status Good.
- Response time was about 18 ms, so the connection was healthy.

### TCP
- [Describe: e.g. SYN, SYN-ACK, ACK three-way handshake, source and destination IPs, ports (usually 443)]

### TLS
- [Describe: e.g. Client Hello / Server Hello, TLS version, the data is encrypted so the payload is not readable]

## Screenshots
- `dns_filter.png`, `dns_packet_detail.png`
- `icmp_filter.png`, `icmp_detail.png`
- `tcp_filter.png`
- `tls_filter.png`

## Files in this Repository
- `capture.pcap`: the exported packet capture
- `screenshots/`: Wireshark screenshots
- `README.md`: this report

## Interview Questions

1. **What is Wireshark used for?** Capturing and analyzing network traffic for troubleshooting, security analysis and learning protocols.
2. **What is a packet?** A small unit of data sent over a network, made of headers (addresses, protocol info) and a payload.
3. **How to filter packets in Wireshark?** Type a display filter in the filter bar, such as `dns`, `tcp.port == 443` or `ip.addr == 192.168.1.8`. Capture filters (BPF) can be set before capturing.
4. **TCP vs UDP?** TCP is connection-oriented, reliable and ordered (handshake, retransmission). UDP is connectionless and faster but has no delivery guarantee. DNS usually uses UDP, and web browsing uses TCP.
5. **What is a DNS query packet?** A request, usually over UDP port 53, asking a DNS server to resolve a domain name to an IP address. The server replies with a response packet.
6. **How can packet capture help in troubleshooting?** It shows failed connections, slow responses, retransmissions, DNS failures and unexpected traffic.
7. **What is a protocol?** A set of rules that defines how devices format and exchange data.
8. **Can Wireshark decrypt encrypted traffic?** Not by default. It can decrypt TLS only if you provide the session keys (for example an SSLKEYLOGFILE) or the server's private key, in some setups.

## Conclusion
I captured live traffic and identified DNS, ICMP, TCP and TLS, using filters to inspect each one at packet level.