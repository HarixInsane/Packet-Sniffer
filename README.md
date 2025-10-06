# Network Packet Sniffer and Intrusion Detector

## 1. Project Overview
The **Network Packet Sniffer and Intrusion Detector** is a security monitoring tool designed to provide real-time defense against common Denial-of-Service (DoS) attacks on a local network. Built on Python and Scapy, the application uses a graphical user interface (GUI) to simplify network traffic analysis and provides immediate, non-blocking email alerts upon threat detection.

**Primary Function:** Monitors network traffic and detects ICMP Ping Floods and TCP SYN Floods.  
**Key Security Feature:** Uses OTP (One-Time Password) sent via email for authentication to secure access to system logs and controls.  
**Platform:** Developed for Windows and Linux (Kali/Ubuntu).

---

## 2. Features
- **Live Attack Alerting:** Displays real-time alerts in the GUI when a flood threshold is crossed.  
- **Asynchronous Notifications:** Sends email alerts in a separate thread, ensuring the core sniffing process never freezes or misses packets.  
- **Protocol Filtering:** Allows users to apply Berkeley Packet Filters (BPF) at the start of capture (e.g., `tcp port 80`) to conserve resources.  
- **In-Memory Logging:** Stores all captured packets and action logs in memory for session review via authenticated windows.  
- **Secure Authentication:** Access to logs and controls is protected by a session-specific OTP sent to the administrator's email.

---

## 3. Prerequisites

### A. Core Software
- **Python 3.7+**  
- **Npcap (for Windows):** Essential driver for raw packet capture. Download and install it from the official Nmap site.

### B. Python Libraries
Install all necessary Python packages using pip:

```bash
pip install scapy
```
> Note: `tkinter`, `threading`, and `queue` are included with Python.

---

## 4. Installation & Setup

### A. Project Structure
Ensure your file structure matches the following (all files in the same directory):

```
Project/
├── main_sniffer.py     # Main application and GUI
├── sniffer_core.py     # Sniffing logic, thread spawning
├── detector.py         # Flood detection thresholds
├── notifier.py         # Email sending logic
└── security.py         # OTP generation and authentication
```

### B. Email Configuration
You must configure your Gmail credentials in the `notifier.py` file.

Steps:
1. Enable 2FA: Turn on 2-Step Verification for your Gmail account.  
2. Generate App Password: Generate a unique App Password from your Google Security Settings.  
3. Update `notifier.py`: Replace the placeholders with your actual details:

```python
# notifier.py
SMTP_SERVER = 'smtp.gmail.com'
SENDER_EMAIL = 'YOUR_GMAIL_ADDRESS'     # <-- Update This
EMAIL_PASSWORD = 'YOUR_APP_PASSWORD'    # <-- Update This (16-character App Password)
```

---

## 5. Usage & Testing

### A. Running the Application
Due to the use of raw sockets (Scapy), the application must be run with elevated privileges:

**On Windows** (Run Command Prompt/PowerShell as Administrator first):
```bash
python main_sniffer.py
```

**On Linux (Kali):**
```bash
sudo python3 main_sniffer.py
```

### B. Testing Attack Detection
The detector is configured to look for ICMP Ping Floods (Count > 20) and SYN Floods (Count > 50) within a time window.

| Attack Type | Command |
|--------------|----------|
| ICMP Ping Flood | `ping -i 0.20 <ip>` |
| SYN Flood | `hping3 -S --flood <ip>` |

---

## 6. File Structure

| File | Purpose |
|------|----------|
| `main_sniffer.py` | Initializes GUI (Tkinter), handles user interactions, runs the main event loop, and manages the alert queue display. |
| `sniffer_core.py` | Contains adapter retrieval, the log_packet_to_memory utility, and the start_capture_thread logic (`Scapy sniff()`). |
| `detector.py` | Implements the Stateful Rate-Limiting Algorithm using `defaultdict` to detect floods. |
| `notifier.py` | Handles all asynchronous email communication (OTP and Alerts) via the SMTP server. |
| `security.py` | Implements the OTP generation and the authenticate_action logic. |

---
