# Fyers Algo Trading System

This is an algorithmic trading system using the `fyers-apiv3` library. 
It ports a custom momentum-based strategy (NIFTYBEES vs GOLDBEES) using 21-day rolling normalized returns.

## Setup Instructions

1. Clone the repository.
2. Create a virtual environment: `python -m venv venv`
3. Activate the virtual environment:
   - Windows: `venv\Scripts\activate`
   - Linux/Mac: `source venv/bin/activate`
4. Install requirements: `pip install -r requirements.txt`
5. Copy `.env.example` to `.env` and fill in your Fyers API credentials.

## Components
- `core/`: Authentication and configuration.
- `data/`: Market data retrieval and WebSocket handlers.
- `execution/`: Order placement wrapper for Fyers.
- `strategy/`: Momentum strategy engine.
