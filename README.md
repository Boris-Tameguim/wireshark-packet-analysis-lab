# Wireshark Packet Analysis Lab

## Overview

Hands-on network traffic analysis and SOC investigation lab covering packet inspection, protocol behavior, connectivity troubleshooting, encryption and controlled port scan detection.

**Status:** Completed - December 2026

## Environment and tools

- macOS host with UTM virtual machines
- Kali Linux analysis workstation and Windows target
- Wireshark, Nmap, curl, OpenSSL, dnsmasq and Linux networking utilities
- Isolated virtual networking and macOS PF rules
- Loopback interface for controlled DNS, HTTP and TLS tests

## Lab workflow

Capture traffic → Apply display filters → Inspect protocol fields → Correlate requests and responses → Investigate anomalies → Document evidence.

## Implementation and findings

### 1. Packet capture and ICMP analysis

Captured traffic on the lab interface and inspected IPv4 and ICMP headers, including echo requests and replies. Correlated source and destination addresses to understand connectivity.

![ 02 wireshark icmp packet capture ](screenshots/02-wireshark-icmp-packet-capture.png)

![ 03 wireshark ipv4 header analysis ](screenshots/03-wireshark-ipv4-header-analysis.png)

![ 05 wireshark icmp echo reply analysis ](screenshots/05-wireshark-icmp-echo-reply-analysis.png)

### 2. DNS analysis and troubleshooting

Inspected DNS queries, responses, record types and TTL. A query to 192.168.160.1 on UDP port 53 returned ICMP Destination Unreachable (type 3, code 3). The routing table also showed no default route, explaining why external DNS servers were unreachable. To validate successful resolution without changing network isolation, I used a temporary local dnsmasq server on 127.0.0.1 and queried the A record for soc.test, which returned 192.168.160.1. This was a local test, not proof of restored internet access.

![ 08 wireshark dns ttl analysis ](screenshots/08-wireshark-dns-ttl-analysis.png)

![ wireshark dns icmp port unreachable ](screenshots/wireshark-dns-icmp-port-unreachable.png)

![ dns successful query response ](screenshots/dns-successful-query-response.png)

### 3. TCP connection establishment

Examined the SYN, SYN-ACK and ACK packets that establish a TCP connection. Used packet details to distinguish connection initiation from acknowledgment.

![ 09 wireshark tcp handshake capture ](screenshots/09-wireshark-tcp-handshake-capture.png)

![ 11 wireshark tcp syn ack analysis ](screenshots/11-wireshark-tcp-syn-ack-analysis.png)

### 4. HTTP and TLS traffic analysis

Inspected HTTP GET requests and 200 OK responses, then reconstructed a plaintext conversation using Follow TCP Stream. Compared this with a local TLS 1.3 session using OpenSSL, identifying Client Hello, Server Hello and encrypted application data. The HTTP payload was readable; the TLS application payload was not readable without session secrets. The local TLS server used a temporary self-signed certificate for testing, not production trust validation.

![ 13 wireshark http get request ](screenshots/13-wireshark-http-get-request.png)

![ 14 wireshark http response analysis ](screenshots/14-wireshark-http-response-analysis.png)

![ 17 wireshark tls client hello ](screenshots/17-wireshark-tls-client-hello.png)

![ 18 wireshark tls server hello ](screenshots/18-wireshark-tls-server-hello.png)

![ http vs https comparison ](screenshots/http-vs-https-comparison.png)

![ https encrypted stream ](screenshots/https-encrypted-stream.png)

### 5. Network isolation and routing investigation

Reviewed macOS PF isolation rules, the network isolation table and ICMP routing behavior while troubleshooting communication between lab systems. Kept testing within the controlled lab environment.

![ macos pf isolation rule analysis ](screenshots/macos-pf-isolation-rule-analysis.png)

![ icmp routing troubleshooting ](screenshots/icmp-routing-troubleshooting.png)

### 6. TCP port scan detection

Generated controlled TCP scan traffic within the lab and analyzed SYN requests, RST/ACK responses from closed ports and TCP conversations. Wireshark I/O Graphs showed a burst of approximately 1,000 SYN packets and 1,000 reset packets in a one-second interval, consistent with the controlled scan. In a real investigation, this pattern would warrant correlation with source, destination, ports and authorized activity rather than proving malicious intent on its own.

![ wireshark tcp syn port scan ](screenshots/wireshark-tcp-syn-port-scan.png)

![ wireshark tcp rst ack closed ports ](screenshots/wireshark-tcp-rst-ack-closed-ports.png)

![ wireshark tcp port scan conversations ](screenshots/wireshark-tcp-port-scan-conversations.png)

![ wireshark tcp syn scan io graph ](screenshots/wireshark-tcp-syn-scan-io-graph.png)

## Useful display filters

| Filter | Purpose |
|---|---|
| `icmp` | Inspect ICMP traffic |
| `dns` | Inspect DNS messages |
| `dns || icmp` | Correlate DNS failures with ICMP errors |
| `dns.qry.name == "soc.test" && dns.qry.type == 1` | Isolate local IPv4 DNS resolution |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Identify initial SYN requests |
| `tcp.flags.reset == 1` | Identify TCP resets |
| `http || tls` | Compare HTTP and TLS traffic |

## Key takeaways

- Packet-level evidence helps distinguish routing failures, unavailable services and successful protocol exchanges.
- TCP flags, conversation statistics and traffic graphs provide complementary evidence for scan investigation.
- TLS protects application payloads but does not hide all connection metadata.
- Security findings require context; a traffic pattern alone does not establish malicious intent.

## Evidence

The [screenshots directory](screenshots/) contains 34 captures documenting the lab. Selected images are embedded above to keep the write-up focused.

---

Part of my hands-on cybersecurity home-lab portfolio.
