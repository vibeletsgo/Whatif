# Whatif

WhatIF is a trade replay and simulation tool that helps traders understand how different exit decisions would have changed their outcomes.

The goal is simple
Help traders learn from past exits and make better decisions on current trades without risking real money.

This project is built in public as part of the BNB Chain Good Vibes Only hackathon.

⸻

Why WhatIF

Most traders focus on entries.
Most losses happen at exits.

WhatIF visualizes regret, missed upside, and alternative outcomes so traders can reflect and improve decision making.

No wallets.
No execution.
No tokens.

Pure learning.

⸻

Features

Mode 1: Past Trade Replay (Spot)
Replay completed trades and see what would have happened if you exited differently.

Supported assets:
	•	BTC
	•	BNB
	•	GOLD

Inputs:
	•	Buy price
	•	Sell price
	•	Quantity

Outputs:
	•	Actual profit or loss
	•	Outcome if held until now
	•	Best possible exit outcome
	•	Regret score
	•	Price chart with entry, exit, and alternate exits

⸻

Mode 2: Live Trade Simulator
Simulate current open trades to compare different exit decisions.

Supported modes:
	•	Spot
	•	Leverage

Inputs:
	•	Entry price
	•	Quantity
	•	Optional target and stop
	•	Leverage and direction for leveraged trades

Outputs:
	•	PnL if exit now
	•	PnL at target
	•	PnL at stop loss
	•	Liquidation price for leveraged trades

This mode does not connect to any exchange and does not place trades.

⸻

Tech Stack
	•	Frontend: Next.js
	•	Charts: TradingView or Chart.js
	•	Market data: Public price APIs
	•	No authentication
	•	No wallets
	•	No exchange connections

Roadmap
	•	Finish Mode 1 chart and regret score
	•	Add BTC and BNB first, then GOLD
	•	Implement Live Trade Simulator
	•	UI polish and demo video

Disclaimer

WhatIF is an educational and visualization tool only.
It does not provide financial advice and does not execute trades.
