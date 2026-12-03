
# QuantumEdgeAI — Automated MetaTrader 5 Trading System

**QuantumEdgeAI** is an advanced algorithmic trading suite for **MetaTrader 5 (MT5)** combining multi-timeframe market structure analysis, Smart Money Concepts (SMC), Price Action, and automated risk management inside a real-time desktop GUI.


https://github.com/user-attachments/assets/f5f4dd31-378e-45b5-9da4-02eb4bd816a2


---

## Key Features

- **Multi-Timeframe Analysis Engine:** Synchronizes higher-timeframe directional bias with lower-timeframe entry triggers.
- **Smart Money Concepts (SMC) & Price Action:** Detects liquidity sweeps, order blocks, fair value gaps (FVG), and market structure shifts.
- **Multiple Execution Modes:** Supports standard automated trading, Scalping Mode, and high-momentum Beast Mode.
- **Dynamic Risk & Position Management:** Built-in lot sizing, trailing stops, break-even automation, and account drawdown protection.
- **Real-Time Desktop GUI:** Live watchlist monitoring, audio alerts (`a.mp3`), instant signal logs, and manual override controls.
- **Hardware-Locked Licensing (HWID):** Cloud-verified activation system locked to a single Windows machine per license key.

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Terminal:** MetaTrader 5 Desktop Terminal (installed and logged into your broker account)
- **Python:** Python 3.10+ (64-bit)
- **Connection:** Stable internet connection for MT5 market feeds and license verification

---

## Installation & Setup

### 1. Clone or Download the Repository
```bash
git clone [https://github.com/meh01/TradingBotAi.git]([https://github.com/YOUR_USERNAME/QuantumEdgeAI.git](https://github.com/meh01/TradingBotAi.git))
cd QuantumEdgeAI
2. Install Required Dependencies
Bash
pip install -r requirements.txt
(Core libraries include MetaTrader5, numpy, pandas, requests, and GUI dependencies.)

3. Configure MetaTrader 5
Open your MetaTrader 5 terminal.

Go to Tools → Options → Expert Advisors.

Enable Allow Algorithmic Trading.

4. Activate Your License
Obtain a valid activation key (1H Trial, 24H Pass, or 3M Full License).

Create a plain-text file named license.key in the root directory of the project (QuantumEdgeAI/license.key).

Paste your activation key inside license.key (single line, no extra spaces) and save the file.

Note: Each activation key is permanently bound to your PC's Hardware ID (HWID) upon first activation and cannot be shared across multiple machines.

Running the Bot
Launch the graphical interface from the project root directory:

Bash
python gui/main.py
Verify that your license status displays Active along with your remaining subscription time.

Select your desired pairs in watchlist.json or directly inside the GUI.

Click Start Engine to begin automated market scanning and execution.

Project Structure
Plaintext
QuantumEdgeAI/
├── gui/                  # Desktop user interface and real-time dashboard
├── analyzer.py           # Core multi-timeframe & SMC market analysis engine
├── execution.py          # Order routing and MT5 trade execution handler
├── position_manager.py   # Trailing stop, break-even, and risk management
├── license_check.py      # Protected HWID & cloud license verification module
├── watchlist.json        # Configurable trading pairs list
├── requirements.txt      # Python package dependencies
└── README.md             # Documentation
