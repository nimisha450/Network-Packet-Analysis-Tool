# Packet Analysis Tool

## Overview
This is a **Python-based packet analysis tool** to monitor and analyze network traffic for potential security threats.  
It captures packets, analyzes protocols (TCP, UDP, ICMP, DNS, HTTP), detects suspicious IPs/ports, logs detailed information, and generates **TXT, CSV, and PDF reports**.

---

## Features
- Capture live network traffic for a specified duration.
- Analyze packets: IP, TCP, UDP, ICMP, DNS, HTTP.
- Detect suspicious IPs and ports.
- Detect large packets (>1500 bytes).
- Generate reports:
  - `report.txt` → Detailed console-style logs
  - `packets.csv` → Structured CSV for analysis
  - `packets_report.pdf` → Formatted PDF report with all details
- GeoIP lookup for source and destination IPs (requires GeoLite2 database).

---

## Requirements
- active the virtualenv using command = **.\myenv\Scripts\activate**
- Python 3.9 or higher
- Packages: `scapy`, `pandas`, `fpdf`, `geoip2`
- Optional (Windows): **Npcap** for Layer 2 packet capture
- Optional: **GeoLite2 City Database** for GeoIP info

---

## Installation Steps
1. **Create a virtual environment** (optional but recommended):
   ```bash
   python -m venv myenv
   # Activate:
   # Windows
   myenv\Scripts\activate
   # Linux/macOS
   source myenv/bin/activate

