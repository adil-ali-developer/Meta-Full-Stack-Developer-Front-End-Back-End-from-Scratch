# Exploring Internet Protocols with the Ping Command

## Introduction

This hands-on lab introduces basic Internet protocols, with a focus on DNS resolution and packet transmission. You will use the `ping` command to see how a domain name such as `coursera.org` resolves to an IP address and to review packet transmission statistics, including latency and packet loss.

## Learning Goals

- Understand how DNS converts a domain name into an IP address.
- Observe packet transmission and response statistics.
- Interpret basic network information using command-line tools.

## Learning Objectives

By the end of this lab, you should be able to:

- Explain the purpose and basic output of the `ping` command.
- Resolve `coursera.org` to an associated IP address.
- Interpret round-trip time, packet loss, and related ping statistics.

## Prerequisites

- A terminal or command-line interface
- An active Internet connection
- Permission to send network requests

> Some virtual machines and networks block ICMP traffic. If the lab environment blocks `ping`, run the command on a local computer instead.

## Instructions

### Step 1: Open the Terminal

1. On the Linux Virtual Desktop, open **Applications**.
2. Select **Terminal Emulator**.
3. Confirm that a terminal window opens.

### Step 2: Send Ping Requests

In the terminal, enter one of the commands below.

For Linux or macOS:

```bash
ping -c 4 coursera.org
```

For Windows Command Prompt or PowerShell:

```powershell
ping -n 4 coursera.org
```

Each command sends four ICMP echo requests to `coursera.org`. Press `Ctrl+C` to stop `ping` early if it continues sending requests.

> If ICMP traffic is blocked by a virtual machine or firewall, run the command in the terminal on your local system.

### Step 3: Analyze the Output

#### DNS Resolution

The output may include a line similar to:

```text
coursera.org [54.192.171.22]
```

This means that DNS resolved the domain name `coursera.org` to the IP address `54.192.171.22`, which identifies one of Coursera's servers.

The resolved IP address may differ based on your location, DNS provider, CDN routing, and the time at which the lookup occurs.

#### ICMP Echo Replies

Each reply line contains information about an ICMP echo response. The exact formatting varies by operating system.

Common fields include:

- **Bytes:** The size of the packet sent or received.
- **Time or RTT:** The round-trip time in milliseconds required for a packet to travel to the destination and back.
- **TTL:** The Time-To-Live value. This value decreases as the packet passes through routers and provides only a rough indication of the network route.

#### Packet Statistics

The summary may look like this:

```text
4 packets transmitted, 4 received, 0% packet loss
```

- **Packets transmitted:** The number of echo requests sent.
- **Packets received:** The number of echo replies received.
- **Packet loss:** The percentage of requests that did not receive replies.

A packet loss value of `0%` means that all requests received a response.

#### Round-Trip Time

The summary may include minimum, maximum, and average round-trip times:

```text
Minimum = 8 ms
Maximum = 28 ms
Average = 14 ms
```

- **Minimum:** The fastest round trip.
- **Maximum:** The slowest round trip.
- **Average:** The average round-trip time across all responses.

## Key Takeaways

- `ping` is a basic tool for exploring connectivity and Internet protocols.
- DNS converts user-friendly domain names into numeric IP addresses.
- Packet statistics provide insight into network latency and reliability.

## Completion

Select **Mark as Completed** below the lab in the course interface.
