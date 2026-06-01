# Binance Futures Testnet Trading Bot

A clean, production-style Python CLI application for placing orders on the **Binance USDT-M Futures Testnet**.

---

## Project Structure

```
trading_bot/
├── bot/
│   ├── __init__.py          # Package marker
│   ├── client.py            # Binance REST API client (HMAC-SHA256 auth)
│   ├── orders.py            # Order placement logic + formatted output
│   ├── validators.py        # Input validation helpers
│   ├── logging_config.py    # Structured rotating-file + console logging
│   └── cli.py               # argparse CLI entry point
├── logs/                    # Auto-created log directory
├── README.md
└── requirements.txt
```

---

## Setup

### 1. Prerequisites

- Python 3.8 or higher
- pip

### 2. Clone / unzip

```bash
# If you cloned or unzipped, enter the project directory:
cd trading_bot
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Only one external library is required: **`requests`**. No Binance SDK needed.

### 4. Get Binance Futures Testnet credentials

1. Go to <https://testnet.binancefuture.com> and log in (or create an account).
2. Navigate to **API Management** → **Create API Key**.
3. Copy your **API Key** and **Secret Key**.

### 5. Set credentials

**Option A — Environment variables (recommended):**

```bash
export BINANCE_API_KEY="your_api_key_here"
export BINANCE_API_SECRET="your_api_secret_here"
```

**Option B — Interactive prompt:**  
If the env vars are not set, the bot will prompt you at startup.

---

## How to Run

All commands follow this pattern:

```bash
python -m bot.cli [--log-level LEVEL] [--log-dir DIR] <command> [options]
```

### Place a MARKET BUY order

```bash
python -m bot.cli place --symbol BTCUSDT --side BUY --type MARKET --qty 0.001
```

### Place a LIMIT SELL order

```bash
python -m bot.cli place --symbol ETHUSDT --side SELL --type LIMIT --qty 0.01 --price 3500
```

### Place a STOP_MARKET BUY order (bonus: third order type)

```bash
python -m bot.cli place --symbol BTCUSDT --side BUY --type STOP_MARKET --qty 0.001 --stop-price 108000
```

### Get raw JSON response (add `--json` flag)

```bash
python -m bot.cli place --symbol BTCUSDT --side BUY --type MARKET --qty 0.001 --json
```

### View account info

```bash
python -m bot.cli account
```

### List open orders

```bash
python -m bot.cli open-orders
python -m bot.cli open-orders --symbol BTCUSDT
```

### Check Binance server time

```bash
python -m bot.cli server-time
```

### Enable DEBUG logging

```bash
python -m bot.cli --log-level DEBUG place --symbol BTCUSDT --side BUY --type MARKET --qty 0.001
```

---

## Example Output

```
  ____  _                            _         ____        _
 | __ )(_)_ __   __ _ _ __   ___ ___| |_ ___  | __ )  ___ | |_
 ...
        Binance Futures Testnet (USDT-M) — Trading Bot v1.0

┌─────────────────────────────────────────┐
│           ORDER REQUEST SUMMARY          │
├─────────────────────────────────────────┤
│  Symbol     : BTCUSDT                    │
│  Side       : BUY                        │
│  Type       : MARKET                     │
│  Quantity   : 0.001                      │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│           ORDER RESPONSE DETAILS         │
├─────────────────────────────────────────┤
│  Order ID    : 3851234567                │
│  Symbol      : BTCUSDT                   │
│  Side        : BUY                       │
│  Type        : MARKET                    │
│  Status      : FILLED                    │
│  Orig Qty    : 0.001                     │
│  Executed Qty: 0.001                     │
│  Avg Price   : 105312.50                 │
└─────────────────────────────────────────┘

✅  ORDER PLACED SUCCESSFULLY
```

---

## Log Files

Logs are written to `logs/trading_bot_YYYYMMDD.log` (rotating, max 5 MB, 5 backups kept).

Every run appends to the daily log. File handler captures `DEBUG` and above; console shows `INFO` and above.

Log entries include:
- All API request parameters (signature redacted)
- Full API response bodies (DEBUG level)
- Order validation results
- Errors with full context

---

## Assumptions

1. **Testnet only.** The base URL is hardcoded to `https://testnet.binancefuture.com`. To use mainnet, set `BINANCE_BASE_URL` or modify `TESTNET_BASE_URL` in `client.py`.
2. **USDT-M Futures.** Only USDT-margined perpetual contracts are targeted (`/fapi/` endpoints).
3. **`timeInForce` defaults to `GTC`** for LIMIT orders. Override by editing `client.py` if needed.
4. **Quantities and prices** are passed as strings to preserve decimal precision and avoid floating-point issues.
5. **No position management.** The bot places orders only; it does not track or close positions automatically.
6. **Credentials are never logged.** API key and secret are excluded from all log output.

---

## Requirements

```
requests>=2.31.0
```
