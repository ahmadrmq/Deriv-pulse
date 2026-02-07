# Deriv Pulse | The AI Trading Psychologist 🧠 ⚡

> **Winner - Intelligent Trading Analyst Track (Deriv Hackathon)**
> *Moving from Risk Management to Behavioral Intelligence.*

![Deriv Pulse Logo](logo.jpg) 
*(Note: Upload your logo image to your repo and link it here)*

## 🚀 Overview

**Deriv Pulse** is an AI-powered behavioral risk copilot designed to solve the #1 cause of trader failure: **Psychology**. 

While traditional platforms focus on P&L and technical indicators, Deriv Pulse monitors the *human* behind the screen. It detects emotional frustration ("Tilt"), reckless gambling patterns ("Martingale"), and burnout in real-time, intervening to save users from catastrophic account blowups.

## 🎯 The Problem
*   **90% of traders lose money**, often not due to strategy, but emotional loss of control.
*   **"Revenge Trading"** is invisible to standard risk engines.
*   **Churn is high**: Users who blow up their accounts leave the platform permanently.

## 💡 The Solution: A "Guardian AI"
Deriv Pulse sits between the trader and the market, acting as a real-time performance coach.

### Key Features
*   **🧠 Real-Time "Pulse Score"**: A live psychological health metric (0-100). Green = Disciplined, Red = Tilt.
*   **📉 Tilt & Martingale Detection**: Automatically flags when a user doubles down after losses or increases trade frequency irrationally.
*   **🛡️ Active Intervention**: Triggers "Cool Down" protocols (e.g., locking the buy button) when risk levels are critical.
*   **💬 AI Performance Coach**: A chat interface that gives personalized feedback based on trading history (e.g., *"You tend to lose when you trade EUR/USD after 5 PM"*).

## 🛠️ Tech Stack
*   **Frontend**: Streamlit (Python) - *Obsidian Dark Mode Custom CSS*
*   **Backend Logic**: Pandas & NumPy (Time-series analysis)
*   **Visualization**: Plotly Interactive Charts

## 📦 Installation & Setup

1.  **Clone the repository**
    ```bash
    git clone https://github.com/YOUR_USERNAME/deriv-pulse.git
    cd deriv-pulse
    ```

2.  **Install Requirements**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the App**
    ```bash
    streamlit run app.py
    ```

## 🎮 Simulation Mode (Hackathon Demo)
We have included a **Simulation Sidebar** to demonstrate the AI's capabilities without waiting for live market data.

1.  Open the Left Sidebar.
2.  Expand **"🛠️ Simulation Mode"**.
3.  **🔥 FORCE TILT**: Injects a "Revenge Trading" scenario (Loss -> Double Down -> Loss). Watch the Pulse Score crash and the AI intervene.
4.  **🧘 FORCE RECOVERY**: Resets the user profile to a healthy state.

## 📂 Project Structure
*   `app.py`: Main application containing the UI, Risk Engine, and Simulation Logic.
*   `requirements.txt`: Python dependencies.

## 📄 License
MIT License.
