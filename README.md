# DNS Traffic Analysis Lab

## Project Overview

This lab documents DNS troubleshooting and packet analysis concepts used in IT support, help desk, networking, and systems administration environments. The goal of this project is to show how DNS works in a practical support scenario, how to test name resolution, how to observe DNS behavior, and how to explain findings clearly through technical documentation.

This project is part of my IT support portfolio and connects directly to real-world troubleshooting tasks such as verifying connectivity, checking DNS configuration, flushing DNS cache, testing hostname resolution, and using tools like Wireshark to inspect traffic.

## Lab Objectives

- Understand how DNS translates domain names into IP addresses
- Capture and observe DNS traffic using Wireshark
- Test DNS name resolution from a Windows machine
- Use command-line tools to troubleshoot DNS behavior
- Identify the difference between successful and failed DNS lookups
- Practice documenting technical findings in a clear, repeatable format
- Build interview-ready understanding of DNS troubleshooting

## Technologies Used

- Windows 10/11
- Command Prompt
- PowerShell
- Wireshark
- DNS
- ICMP
- TCP/IP
- ipconfig
- nslookup
- ping

## Key Concepts Covered

### DNS

DNS, or Domain Name System, is the service that translates human-readable names, such as `google.com`, into IP addresses that computers use to communicate across a network.

### DNS Lookup

A DNS lookup happens when a device asks a DNS server to resolve a domain name into an IP address.

### DNS Cache

A DNS cache stores recently resolved domain names locally on the computer. This helps speed up repeated lookups because the computer does not always need to ask the DNS server again.

### DNS Flush

The command below clears the local DNS resolver cache:

```bash
ipconfig /flushdns
```

This is useful when a device is holding onto old or incorrect DNS records.

### nslookup

The `nslookup` command is used to manually query DNS records and verify whether a domain name resolves properly.

Example:

```bash
nslookup google.com
```

### ping

The `ping` command can be used to test whether a hostname resolves to an IP address and whether that destination responds to ICMP traffic.

Example:

```bash
ping google.com
```

## Lab Workflow

### 1. Verify Current Network Configuration

Run:

```bash
ipconfig /all
```

Review:

- IP address
- Subnet mask
- Default gateway
- DNS server
- Network adapter status

This helps confirm whether the machine has the proper network configuration before troubleshooting DNS.

### 2. Test Basic Connectivity

Run:

```bash
ping 8.8.8.8
```

If this works, the device has network connectivity to an external IP address.

If this fails, the issue may not be DNS. It may be related to:

- Local network configuration
- Default gateway
- Firewall rules
- Internet access
- Network adapter issues

### 3. Test DNS Resolution

Run:

```bash
ping google.com
```

If `ping 8.8.8.8` works but `ping google.com` fails, that points toward a DNS resolution issue.

### 4. Query DNS Directly

Run:

```bash
nslookup google.com
```

This shows which DNS server is being used and whether the domain resolves correctly.

### 5. Flush DNS Cache

Run:

```bash
ipconfig /flushdns
```

Then test name resolution again:

```bash
nslookup google.com
ping google.com
```

### 6. Capture DNS Traffic in Wireshark

Open Wireshark and use this filter:

```bash
dns
```

Then run:

```bash
nslookup google.com
```

Observe:

- DNS query
- DNS response
- Source IP address
- Destination IP address
- Queried domain name
- Returned IP address

## Troubleshooting Logic

### Scenario 1: IP Ping Works, Domain Ping Fails

Example:

```bash
ping 8.8.8.8
ping google.com
```

If the IP address works but the domain name fails, the likely issue is DNS.

Possible causes:

- Incorrect DNS server
- DNS server unavailable
- Local DNS cache issue
- VPN or firewall affecting DNS
- Misconfigured network adapter settings

### Scenario 2: Both IP Ping and Domain Ping Fail

If both fail, the issue is likely broader than DNS.

Possible causes:

- No network connection
- Default gateway issue
- Firewall blocking traffic
- Incorrect IP configuration
- Network adapter disabled
- Router, switch, or access point issue

### Scenario 3: DNS Works in nslookup but Browser Fails

If `nslookup` works but the browser still cannot load websites, the issue may be related to:

- Browser cache
- Proxy settings
- Firewall/security software
- VPN configuration
- Incorrect system time
- Application-specific issue

## Example Documentation Format

| Step | Test Performed | Result | Interpretation |
|---|---|---|---|
| 1 | Checked IP configuration with `ipconfig /all` | Device had valid IP, gateway, and DNS server | Basic network settings appeared correct |
| 2 | Pinged external IP `8.8.8.8` | Successful replies | Internet connectivity by IP was working |
| 3 | Pinged `google.com` | Failed to resolve hostname | DNS issue suspected |
| 4 | Ran `nslookup google.com` | DNS server did not respond | DNS server/configuration issue confirmed |
| 5 | Flushed DNS cache | Cache cleared successfully | Removed stale local DNS entries |
| 6 | Retested DNS lookup | Domain resolved successfully | DNS resolution restored |

## What I Learned

Through this lab, I practiced how to isolate DNS issues from general network connectivity problems. I learned how to use command-line tools to test DNS resolution, how to interpret DNS traffic in Wireshark, and how to document troubleshooting steps in a way that would be useful for a help desk, service desk, or IT support environment.

## IT Support Relevance

DNS is one of the most important troubleshooting areas in IT support because many user-facing issues can look like “the internet is down” when the real issue is name resolution. Understanding DNS helps with troubleshooting:

- Website access issues
- Internal application access
- Domain joined device communication
- File share access by hostname
- VPN connectivity
- Microsoft 365 and cloud application access
- Printer or server access by name

## Skills Demonstrated

- DNS troubleshooting
- Network troubleshooting
- Command-line diagnostics
- Wireshark packet analysis
- Technical documentation
- Root cause analysis
- Help desk troubleshooting workflow
- Clear communication of technical findings

## Author

**Hector Enriquez Orellana**  
Bilingual IT Analyst & IT Support Specialist

- LinkedIn: [Hector Enriquez](https://www.linkedin.com/in/hector-enriquez-orellana-2a63a8218/)
- Portfolio: [hecti12.github.io](https://hecti12.github.io)
- Email: [enriq.jobs@outlook.com](mailto:enriq.jobs@outlook.com)
