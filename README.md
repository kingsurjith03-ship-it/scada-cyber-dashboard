# ⚡ SCADA Grid Guardian | Smart Grid Cyber-Attack & Intrusion Detector

An interactive, web-based **Operational Technology (OT) & Industrial Control System (ICS)** security simulation dashboard. This project bridges **Electrical & Electronics Engineering (EEE)** smart grid telemetry with **cybersecurity intrusion detection** by modeling real-time SCADA sensor streams, cyber-physical attack vectors, and automated blue-team anomaly responses.

![Domain](https://img.shields.io/badge/Domain-OT%2FICS%20Cybersecurity-red)
![Focus](https://img.shields.io/badge/Focus-Smart%20Grid%20%26%20SCADA-emerald)
![Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20TailwindCSS%20%7C%20JS-cyan)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

---

## 📌 Project Overview

Modern electric power distribution relies heavily on SCADA networks and industrial protocols like **Modbus TCP** and **IEC 61850**. However, legacy substation communication protocols often lack built-in cryptographic authentication, exposing critical infrastructure to potential cyber threats.

This project simulates a **Substation Alpha-09** control panel to demonstrate how cyber threats impact physical grid stability (voltage, grid frequency, active load, circuit breaker states) and how real-time Intrusion Detection Systems (IDS) detect and mitigate these exploits.

---

## ✨ Key Features

### 🔌 1. Real-Time Power Telemetry Monitoring
- **Live Signal Engine:** Simulates nominal grid frequency (50.00 Hz) and busbar voltage (230.0 kV) with realistic sensor noise and system inertia.
- **Substation Breaker Topology:** Visualizes physical feeder breaker states (`CB-101` through `CB-104`).
- **Dynamic Telemetry Visualization:** Live-updating multi-axis charts tracking telemetry stream stability in real time.

### 🔴 2. Red Team Cyber Attack Simulation Engine
- **False Data Injection Attack (FDIA):** Spoofs telemetry values to report fake voltage spikes (e.g., 320 kV), tricking safety relays into false tripping.
- **Unauthorized Modbus Command Injection:** Simulates an unauthenticated Function Code 05 (`Force Single Coil`) packet to force trip feeder breakers.
- **Telemetry Flooding (DoS):** Simulates a packet storm on Modbus TCP Port 502, causing telemetry lockup and sensor zeroing.

### 🔵 3. Blue Team IDS & Automated Mitigation
- **Real-Time Anomaly Scoring:** Uses statistical anomaly indexing to calculate real-time grid risk (0.00 to 1.00).
- **Security Audit Terminal:** Streams timestamped event logs flagging unverified packet signatures and unauthenticated IP connections.
- **One-Click Defense Response:** Simulates OT firewall ACL rules to block rogue IPs, re-authenticate Modbus sessions, and restore normal grid operations.

---

## 🛠️ Technology Stack

- **Frontend Core:** HTML5, JavaScript (ES6+ native asynchronous loops)
- **Styling:** Tailwind CSS
- **Data Visualization:** Chart.js
- **Iconography:** Lucide Icons

---

## 🚀 Quick Start / How to Run

Because this app is zero-dependency and purely client-side, it runs natively on **both mobile and desktop browsers**.

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/scada-cyber-dashboard.git](https://github.com/YOUR_USERNAME/scada-cyber-dashboard.git)
# scada-cyber-dashboard