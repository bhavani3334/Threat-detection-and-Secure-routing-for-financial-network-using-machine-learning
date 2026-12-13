# 🛡️ Threat Detection and Secure Routing for Financial Networks using Machine Learning

### An Intelligent Network Security System using Machine Learning, Software Defined Networking (SDN), and Honeypot Technology.

---

## 📌 Project Overview

The **Threat Detection and Secure Routing for Financial Networks using Machine Learning** project aims to improve the security and reliability of financial network communication.

The system uses Machine Learning (Isolation Forest) to identify abnormal network traffic and detect potential cyberattacks. Honeypot technology captures suspicious activities, while Software Defined Networking (SDN) dynamically manages network traffic by isolating malicious connections and rerouting legitimate traffic through secure alternative paths.

The main goal is to protect financial network infrastructure, reduce network disruptions, and ensure uninterrupted communication between financial services.

---

## 🎯 Objectives

- Detect malicious network traffic using Machine Learning.
- Identify DDoS attacks and suspicious network activities.
- Capture unauthorized activities using Honeypot Technology.
- Isolate malicious traffic to prevent further attacks.
- Dynamically reroute legitimate traffic using SDN.
- Improve network reliability and secure communication.

---

## 🌟 Key Features

- **Machine Learning-Based Detection:** Uses Isolation Forest to identify abnormal network traffic.
- **Honeypot Technology:** Captures suspicious connections and unauthorized access attempts.
- **SDN-Based Secure Routing:** Dynamically manages network traffic through an SDN controller.
- **Threat Isolation:** Blocks or isolates suspicious network flows.
- **Dynamic Rerouting:** Redirects legitimate traffic through alternative secure paths.
- **Network Monitoring Dashboard:** Displays network flows, threat alerts, routing information, and security logs.
- **Financial Network Simulation:** Simulates communication between customers, payment gateways, bank servers, attackers, and honeypots.

---

## 🏗️ System Architecture

The system follows a layered architecture:

1. **Network Traffic Generation:** Simulates normal and malicious traffic in a financial network using Mininet.
2. **Traffic Monitoring:** Captures and monitors network traffic.
3. **Threat Detection:** Isolation Forest identifies abnormal traffic patterns, while the honeypot captures suspicious connections.
4. **Threat Prevention:** The SDN controller manages suspicious network flows and isolates malicious traffic.
5. **Secure Routing:** Legitimate traffic is redirected through alternative secure paths.
6. **Dashboard:** Displays network activity, detected threats, and routing information.

---

## 🧠 Machine Learning Algorithm

**Isolation Forest**

Isolation Forest is an unsupervised Machine Learning algorithm used for anomaly detection.

It identifies unusual network traffic by isolating data points. Abnormal traffic generally requires fewer splits to isolate compared to normal traffic.

The algorithm helps identify:
- Abnormal network traffic.
- Potential DDoS attacks.
- Suspicious network activities.
- Unusual traffic patterns.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Machine Learning | Anomaly detection |
| Isolation Forest | Threat identification |
| Software Defined Networking (SDN) | Network traffic management |
| Ryu Controller | SDN-based routing and flow management |
| Mininet | Network topology simulation |
| Scapy | Network packet monitoring |
| Flask | Web dashboard |
| iPerf3 | Network traffic generation and testing |
| HTML & CSS | Dashboard interface |
| Pandas & NumPy | Dataset processing |
| Scikit-learn | Machine Learning implementation |

---

## 📂 Project Structure

```text
Threat-Detection/
│
├── controller/
│   ├── controller.py
│   ├── flow_manager.py
│   └── routing.py
│
├── dataset/
│   ├── Financial_Network_Traffic.csv
│   ├── generate_dataset.py
│   └── model.joblib
│
├── logs/
│
├── rules/
│
├── static/
│   └── style.css
│
├── templates/
│
├── app.py
├── dashboard.py
├── detector.py
├── honeypot.py
├── ml_detector.py
├── mininet_topology.py
├── preventer.py
├── ryu_controller.py
├── sniffer.py
├── utils.py
└── README.md
```

---

## ⚙️ Requirements

- Python 3.10 or above
- Ubuntu Linux / WSL
- Mininet
- Ryu SDN Controller
- Scapy
- Flask
- Scikit-learn
- Pandas
- NumPy
- iPerf3

---

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Nayanashreep/Threat-Detection.git
```

### 2. Navigate to the Project Directory

```bash
cd Threat-Detection
```

### 3. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 4. Activate the Virtual Environment

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install flask scapy scikit-learn pandas joblib numpy
```

### 6. Start the Application

```bash
python3 app.py
```

### 7. Open the Dashboard

Open your browser and visit:

```text
http://127.0.0.1:8855
```

**Note:** Mininet and SDN controller execution require additional Linux network configuration and appropriate permissions.

---

## 📊 Expected Results

The proposed system aims to:

- Identify abnormal network traffic.
- Detect suspicious connections and potential attacks.
- Capture unauthorized activities through the honeypot.
- Isolate malicious traffic.
- Reroute legitimate traffic through secure alternative paths.
- Maintain reliable financial network communication.

---

## 🔮 Future Enhancements

- Integration with advanced SIEM platforms.
- Improved real-time threat detection.
- Support for additional cyberattack detection techniques.
- Enhanced network visualization and analytics.
- Deployment in larger financial network environments.

---

## 👩‍💻 Project Team

**Department:** Information Science and Engineering  
**College:** Cambridge Institute of Technology

**Team Members:**
- Bhavani S
- Nayanashree P
- Priya P

**Project Guide:** Mr. Shivakumar

---

## 📜 Conclusion

This project demonstrates how Machine Learning, SDN, and Honeypot Technology can work together to improve financial network security. By identifying suspicious traffic, isolating threats, and dynamically rerouting legitimate communication, the system aims to provide a more secure, reliable, and uninterrupted network environment.

---

⭐ If you find this project interesting, consider giving this repository a star!

**Developed as a Final Year Engineering Project.**
