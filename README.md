<div align="center">

# 🏢 Virtual SCADA Dashboard for Smart Building

![Node-RED](https://img.shields.io/badge/Node--RED-v5.0.10-8F0000?style=for-the-badge&logo=node-red&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SCADA](https://img.shields.io/badge/SCADA-Simulation-blue?style=for-the-badge)
![Energy](https://img.shields.io/badge/Energy-Management-green?style=for-the-badge)

<br/>

**A real-time Building Automation & Energy Monitoring dashboard built with Node-RED.**
*Simulates industrial sensors to display live temperature, historical trends, and control status.*

</div>

---

## 📸 Dashboard Preview

<div align="center">
  <img src="scada-dashboard.PNG" alt="SCADA Dashboard Preview" width="850" style="border-radius: 10px; box-shadow: 0 4px 8px 0 rgba(0,0,0,0.2);"/>
</div>

---

## 🚀 Key Features

- 🌡️ **Live Gauge:** Displays real-time simulated temperature (°C).
- 📈 **Trend Chart:** Visualizes historical data for performance analysis.
- 🎛️ **Control Switch:** Simulates AC/Heating status (ON/OFF).
- 🔌 **Industrial Protocol Ready:** Designed to be easily connected to Modbus/BACnet simulators.
- 🎨 **Responsive UI:** Clean and modern dashboard interface.

---

## 🛠️ Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Platform** | Node.js, Node-RED |
| **UI Framework** | Node-RED Dashboard (Angular) |
| **Protocols** | Modbus (Planned), HTTP |
| **Version Control** | Git, GitHub |

---

## ⚙️ How to Run This Project Locally

*(Note: Follow these steps if you want to run this project on your own machine)*

1. **Install Node-RED:**
   ```bash
   npm install -g --unsafe-perm node-red
Start the Node-RED server:

bash
node-red
Import the Flow:

Open your browser and go to http://localhost:1880

Click on the Menu (☰) in the top right corner.

Select Import.

Copy and paste the code from the .json file located in this repository.

Click Deploy (the red button).

View the Dashboard:

Navigate to http://localhost:1880/ui in your browser to see the live dashboard.

🗺️ Roadmap / Next Steps
☑ Build virtual sensor simulation (Random Data).
☑ Add Gauge, Chart, and Control Switch.
□ Connect to a real Modbus TCP simulator (e.g., Modbus Slave).
□ Integrate Grafana for advanced analytics.
□ Add an alarm/notification system.
🤝 Connect with Me
Hamza Rasheed
Junior Building Automation & SCADA Engineer | CS & Energy Automation Background

https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white
https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white

<div align="center"> <i>⭐ If you found this project helpful, please give it a star!</i> </div> ```
