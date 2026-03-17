# Passive Enumeration Techniques

![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)
![Topic](https://img.shields.io/badge/Focus-Network%20Traffic%20Analysis-orange)
![Technique](https://img.shields.io/badge/Technique-Passive%20Enumeration-red)

---

## Overview

This project demonstrates passive enumeration techniques through analysis of captured network traffic using Wireshark. Passive enumeration is a reconnaissance method where information about a network is gathered without actively interacting with or sending traffic to the target systems.

The analysis focuses on identifying network hosts, protocols, communication patterns, and potentially suspicious behaviour by examining packet capture data. Through inspection of DNS queries, HTTP communications, and network-level protocols, it is possible to build a detailed picture of the network environment and the services operating within it.

---

## Objectives

The main objectives of this analysis were:

* Identify active hosts present within the captured network traffic
* Determine the communication protocols used in the environment
* Analyse DNS queries and responses
* Observe HTTP traffic patterns and request behaviour
* Detect potential indicators of suspicious or malicious activity

---

## Methodology

The investigation was conducted by analysing a packet capture file using Wireshark and built-in analysis tools.

### 1. Host Enumeration

Wireshark endpoint statistics were used to identify all IPv4 addresses observed in the capture. After excluding broadcast traffic, multiple unique endpoints were identified, representing devices actively communicating on the network.

### 2. Protocol Identification

Protocol statistics were used to determine which application and network-layer protocols were present in the capture. Common protocols observed included DNS, DHCP, and HTTP.

### 3. DNS Analysis

DNS queries were inspected to determine which domains were being resolved and which hosts were performing the queries. DNS traffic often reveals valuable information about network behaviour and the services being accessed by users or applications.

### 4. HTTP Traffic Analysis

HTTP request and response messages were examined to identify interactions between client systems and web servers. By analysing HTTP headers and request methods, it is possible to understand how users interact with web applications.

### 5. Suspicious Activity Detection

During traffic inspection, certain HTTP requests were identified that contained patterns resembling SQL injection attempts. These requests triggered server error responses, indicating possible input validation weaknesses on the target web application.

---

## Key Findings

The packet capture analysis revealed several important observations:

* Multiple active IPv4 endpoints were identified in the network environment
* DNS traffic showed domain resolution behaviour across several hosts
* DHCP traffic indicated dynamic IP address assignment activity
* HTTP communications revealed interactions between client systems and a web server
* Some HTTP POST requests contained suspicious input patterns that resemble SQL injection attempts

These findings demonstrate how passive traffic analysis can reveal valuable information about network infrastructure, user behaviour, and potential security weaknesses.

---

## Tools Used

* Wireshark
* Packet capture analysis techniques
* Network protocol inspection

---

## Repository Structure

```
passive-enumeration-techniques/
│
└── docs/
    └── passive-enumeration-techniques.pdf
├── .gitignore
├── LICENSE
├── README.md

```

---

## Security Note

This project demonstrates passive reconnaissance and network traffic analysis techniques used in cybersecurity investigations. The techniques shown are intended for security research, defensive analysis, and authorised network monitoring.

---

## Author

Arka Paul
Cyber Security
