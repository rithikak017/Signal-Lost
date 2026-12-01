
# SIGNAL-LOST
### Tactical Command Trainer for DDIL Environments

## 📌 About the Project

SIGNAL-LOST is an interactive, browser-based tactical command training platform designed to simulate military operations in **Denied, Degraded, Intermittent, and Limited (DDIL) communication environments**.

In real-world military operations, reliable communication plays a crucial role in situational awareness and decision-making. However, electronic warfare, network interference, communication delays, and packet loss can disrupt the flow of critical information. As a result, personnel may have to make important operational decisions using incomplete, outdated, delayed, or conflicting information.

SIGNAL-LOST addresses this challenge by creating a simulated tactical environment where users experience communication uncertainty and explore its impact on operational decision-making.

The platform consists of two interactive roles: **Commando** and **Disruption Operator**. While the Commando operates with limited tactical information, the Disruption Operator manages the simulation and configures communication disruption parameters. Both participants interact through a shared simulation room, creating an environment where users can observe how communication limitations affect the availability and reliability of information.

The platform also records tactical decisions and simulation events, providing a foundation for reviewing operational activities through an After-Action Review (AAR).

## ✨ Key Features

- **Dual-Role Simulation:** Separate interactive environments for Commando and Disruption Operator.
- **Tactical Minimap:** A synthetic battlefield grid representing the Commando and hostile positions.
- **Communication Disruption Controls:** Configuration of communication delay, packet loss, and outage conditions.
- **Role-Based Information Access:** Different tactical views for the Commando and Disruption Operator.
- **Tactical Decision Recording:** Captures selected decisions, supporting rationale, and available information snapshots.
- **After-Action Review (AAR):** Provides access to recorded simulation events, decisions, and communication metrics.
- **Real-Time Interaction:** Room-based communication and simulation synchronization using WebSockets.

## ⚙️ How It Works

1. **Room Creation:** The Commando creates a simulation room and receives a unique room code.
2. **Operator Connection:** The Disruption Operator joins the same room using the generated code.
3. **Simulation Initialization:** The system generates a synthetic tactical environment containing the Commando and hostile contacts.
4. **Communication Configuration:** The Operator configures the available communication disruption parameters.
5. **Tactical Decision-Making:** The Commando views the available tactical information and submits decisions with supporting reasoning.
6. **After-Action Review:** Simulation records and decision information can be retrieved for post-simulation analysis.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Styling | Tailwind CSS |
| Backend | Python, Flask |
| Real-Time Communication | Flask-SocketIO |
| WebSocket Support | simple-websocket |
| Testing | Pytest |

## 📂 Project Structure

```text
26248-sih-2026/
│
├── app.py
├── navigation.js
├── index.html
├── pdf.html
├── requirements.txt
│
├── simulation/
│   ├── __init__.py
│   └── engine.py
│
├── tests/
│   └── test_server.py
│
├── stitch files/
│   ├── stitch_signal_lost_command_trainer_landing/
│   ├── stitch_signal_lost_command_trainer_choosing/
│   ├── stitch_signal_lost_command_trainer_commando/
│   ├── stitch_signal_lost_command_trainer_disop/
│   └── stitch_signal_lost_command_trainer_aar/
│
└── 26248_overview.pdf
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later
- pip
- Modern web browser

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/siva-krithick/26248-sih-2026.git
cd 26248-sih-2026
```

**2. Create a virtual environment**

```bash
py -m venv .venv
```

**3. Activate the environment (Windows CMD)**

```cmd
.venv\Scripts\activate.bat
```

**4. Install dependencies**

```bash
py -m pip install -r requirements.txt
```

**5. Run the application**

```bash
py app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:8000
```

### Running Tests

Execute the following command to run the automated test suite:

```bash
py -m pytest -q
```

## 🔮 Future Enhancements

- More realistic network degradation and communication failure models.
- Dynamic tactical updates and improved information uncertainty representation.
- Enhanced situational awareness assessment.
- Advanced After-Action Review analytics and report generation.
- Persistent storage for simulation sessions and historical records.

## 🎯 Objective

SIGNAL-LOST aims to demonstrate the challenges of operating in communication-degraded environments and highlight the importance of situational awareness, information reliability, and effective decision-making when access to complete information is limited.

---

**Smart India Hackathon | Problem Statement ID: 26248**
