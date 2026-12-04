<div align="center">

# 🏢 Virtual SCADA Dashboard for Smart Building

![Node-RED](https://img.shields.io/badge/Node--RED-v5.0.10-8F0000?style=for-the-badge&logo=node-red&logoColor=white)
![InfluxDB](https://img.shields.io/badge/InfluxDB-22ADF6?style=for-the-badge&logo=influxdb&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Modbus](https://img.shields.io/badge/Modbus_TCP-Implemented-blue?style=for-the-badge)

<br/>

**A real-time Building Automation & Energy Monitoring system built with Node-RED, InfluxDB, and Grafana.**
*Simulates industrial sensors, implements closed-loop HVAC control, stores time-series data, and visualizes it on advanced Grafana dashboards.*

</div>

---

## 📸 Dashboard Previews

**Node-RED SCADA Dashboard:**
<div align="center">
  <img src="scada-dashboard.PNG" alt="SCADA Dashboard Preview" width="850"/>
</div>

**Grafana Analytics Dashboard:**
<div align="center">
  <img src="grafana-dashboard.png" alt="Grafana Dashboard" width="850"/>
</div>

---

## 🚀 Key Features

- 🌡️ **Live Gauge & Trend Chart:** Displays real-time temperature and historical data.
- 🔌 **Modbus TCP Integration:** Full Client/Server setup using FC3 & FC6 protocols.
- 🚨 **Dynamic Alarm System:** Triggers a UI alert when temperature exceeds 27°C.
- ❄️ **Closed-Loop HVAC Control:** Simulates auto-cooling until it reaches the 21°C efficiency limit.
- 💾 **Time-Series Database:** Logs all Modbus data into **InfluxDB**.
- 📊 **Advanced Visualization:** Connects InfluxDB to **Grafana** for professional industrial monitoring.

---

## 🛠️ Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Platform** | Node.js, Node-RED |
| **Protocols** | Modbus TCP |
| **Database** | InfluxDB (v2 - Flux) |
| **Visualization** | Grafana, Node-RED Dashboard |
| **Version Control** | Git, GitHub |

---

## ⚙️ Architecture Data Flow

1. **Data Generation:** Node-RED acts as a Modbus Server & Client.
2. **Logic:** Node-RED processes the temperature, manages HVAC cooling, and triggers alarms.
3. **Storage:** Node-RED pushes the data into an InfluxDB bucket (`scada_data`).
4. **Visualization:** Grafana queries InfluxDB using Flux language to display Time-Series and Gauge panels.

---

## ⚙️ How to Run This Project Locally

*(Note: Follow these steps if you want to run this project on your own machine)*

1.  **Install Node-RED:** Open your terminal and run: `npm install -g --unsafe-perm node-red`
2.  **Start the Node-RED server:** In the same terminal, run: `node-red`
3.  **Import the Flow:** Open your browser, go to `http://localhost:1880`, click the Menu (☰), select Import, and paste the JSON code from the `flows/` folder.
4.  **View the Dashboard:** Go to `http://localhost:1880/ui` to see the live dashboard.

---

## 🗺️ Roadmap / Next Steps

- [x] Build virtual sensor simulation.
- [x] Connect to a real **Modbus TCP** simulator (Server/Client).
- [x] Add an alarm/notification system.
- [x] Implement Closed-Loop HVAC Control (27°C Alarm, 21°C Cooling Limit).
- [x] Integrate **InfluxDB** for time-series data storage.
- [x] Integrate **Grafana** for advanced industrial analytics.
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
