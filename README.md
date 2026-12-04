<div align="center">

# 🏢 Virtual SCADA Dashboard for Smart Building

![Node-RED](https://img.shields.io/badge/Node--RED-v5.0.10-8F0000?style=for-the-badge&logo=node-red&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SCADA](https://img.shields.io/badge/SCADA-Simulation-blue?style=for-the-badge)
![Energy](https://img.shields.io/badge/Energy-Management-green?style=for-the-badge)

<br/>

**A real-time Building Automation & Energy Monitoring dashboard built with Node-RED.**
*Simulates industrial sensors to display live temperature, historical trends, and closed-loop HVAC control.*

</div>

---

## 📸 Dashboard Preview

<div align="center">
  <img src="scada-dashboard.PNG" alt="SCADA Dashboard Preview" width="850"/>
</div>

---

## 🚀 Key Features

- 🌡️ **Live Gauge:** Displays real-time simulated temperature (°C).
- 📈 **Trend Chart:** Visualizes historical data for performance analysis.
- 🎛️ **Control Switch:** Simulates AC/Heating status (ON/OFF).
- 🔌 **Modbus TCP Integration:** Reads and writes data using FC3 & FC6 protocols.
- 🚨 **Dynamic Alarm System:** Triggers a UI alert when temperature exceeds 27°C.
- ❄️ **Closed-Loop HVAC Control:** Simulates auto-cooling until it reaches the 21°C efficiency limit.

---

## 🛠️ Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Platform** | Node.js, Node-RED |
| **UI Framework** | Node-RED Dashboard (Angular) |
| **Protocols** | Modbus TCP |
| **Version Control** | Git, GitHub |

---

## ⚙️ How to Run This Project Locally

*(Note: Follow these steps if you want to run this project on your own machine)*

1.  **Install Node-RED:** Open your terminal and run: `npm install -g --unsafe-perm node-red`
2.  **Start the Node-RED server:** In the same terminal, run: `node-red`
3.  **Import the Flow:** Open your browser, go to `http://localhost:1880`, click the Menu (☰), select Import, and paste the JSON code from the `flows/` folder.
4.  **View the Dashboard:** Go to `http://localhost:1880/ui` to see the live dashboard.

---

## 🗺️ Roadmap / Next Steps

- [x] Build virtual sensor simulation (Random Data).
- [x] Add Gauge, Chart, and Control Switch.
- [x] Connect to a real **Modbus TCP** simulator (Server/Client).
- [x] Add an alarm/notification system.
- [x] Implement Closed-Loop HVAC Control with Finnish standards (27°C Alarm, 21°C Cooling Limit).
- [ ] Integrate **Grafana** for advanced analytics.
- [ ] Add Cloud Integration (AWS/Azure IoT).

---

## 🤝 Connect with Me

**Hamza Rasheed**  
*Junior Building Automation & SCADA Engineer | CS & Energy Automation Background*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hamzeeyy/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Hamzeeyy)

---

<div align="center">
  <i>⭐ If you found this project helpful, please give it a star!</i>
</div>
