# Automated Stock Trading Bot — Starter Repository

This canvas contains a complete starter repo you can copy/paste and run locally. It includes:

- a recommended project structure
- requirements.txt
- a robust, production-minded Python implementation (SMA crossover example) with:
  - data ingestion (yfinance)
  - vectorized backtesting (vectorbt)
  - live/paper execution adapter (Alpaca)
  - risk & position sizing module
  - logging, config, and basic monitoring
  - Dockerfile and basic CI (GitHub Actions) workflow

---

## How to use
1. Copy the files into a git repo (or download this canvas as a markdown file).
2. Create a Python virtualenv and `pip install -r requirements.txt`.
3. Fill `config/.env` with your Alpaca paper keys (do **not** paste secrets into Git).
4. Run `python -m src.backtest.run_backtest` to run the backtest.
5. Run `python -m src.live.run_live_bot` to run the live/paper trading loop (it will do a *single* check-run by default).

---

## File tree

```
automated_trading_bot/
├── README.md
├── requirements.txt
├── config/
│   └── .env.example
├── docker/
│   └── Dockerfile
├── .github/workflows/ci.yml
├── src/
│   ├── __init__.py
│   ├── backtest/
│   │   ├── __init__.py
│   │   └── run_backtest.py
│   ├── live/
│   │   ├── __init__.py
│   │   └── run_live_bot.py
│   ├── data/
│   │   ├── __init__.py
│   │   └── data_loader.py
│   ├── strategy/
│   │   ├── __init__.py
│   │   └── sma_crossover.py
│   ├── broker/
│   │   ├── __init__.py
│   │   └── alpaca_adapter.py
│   ├── risk/
│   │   ├── __init__.py
│   │   └── position_sizing.py
│   ├── utils/
│   │   ├── __init__.py
│   │   └── logger.py
│   └── config.py
└── tests/
    └── test_sma.py
```

---

## requirements.txt

```
python-dotenv>=1.0.0
pandas>=2.0
numpy>=1.24
yfinance>=0.2
vectorbt>=0.25
alpaca-trade-api>=4.0
requests>=2.28
pytest>=7.0
```

---

## config/.env.example

```
# Copy to config/.env and fill
APCA_API_KEY_ID=YOUR_ALPACA_KEY
APCA_API_SECRET_KEY=YOUR_ALPACA_SECRET
APCA_API_BASE_URL=https://paper-api.alpaca.markets
DEFAULT_SYMBOL=AAPL
CASH_PER_TRADE=1000
LOG_LEVEL=INFO
```

---

## docker/Dockerfile

```
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . /app
CMD ["python", "-m", "src.live.run_live_bot"]
```

---

## .github/workflows/ci.yml

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest -q
```

---

## src/config.py

```python
from dotenv import load_dotenv
import os
from pathlib import Path

load_dotenv(Path(__file__).resolve().parents[1] / 'config' / '.env')

APCA_API_KEY_ID = os.getenv('APCA_API_KEY_ID')
APCA_API_SECRET_KEY = os.getenv('APCA_API_SECRET_KEY')
APCA_API_BASE_URL = os.getenv('APCA_API_BASE_URL', 'https://paper-api.alpaca.markets')
DEFAULT_SYMBOL = os.getenv('DEFAULT_SYMBOL', 'AAPL')
CASH_PER_TRADE = float(os.getenv('CASH_PER_TRADE', 1000))
LOG_LEVEL = os.getenv('LOG_LEVEL', 'INFO')
```

---

## src/utils/logger.py

```python
import logging
from src.config import LOG_LEVEL

def get_logger(name=__name__):
    logger = logging.getLogger(name)
    if not logger.handlers:
        ch = logging.StreamHandler()
        fmt = logging.Formatter('%(asctime)s %(levelname)s [%(name)s] %(message)s')
        ch.setFormatter(fmt)
        logger.addHandler(ch)
    logger.setLevel(LOG_LEVEL)
    return logger
```

---

## src/data/data_loader.py

```python
import yfinance as yf
import pandas as pd
from src.utils.logger import get_logger

logger = get_logger('data_loader')

def fetch_history(symbol: str, period: str = '1y', interval: str = '1d') -> pd.DataFrame:
    logger.info(f'Fetching {symbol} {period} {interval}')
    df = yf.download(symbol, period=period, interval=interval, progress=False)
    if df.empty:
        raise ValueError('No data returned for %s' % symbol)
    df = df[['Open', 'High', 'Low', 'Close', 'Volume']]
    return df
```

---

## src/strategy/sma_crossover.py

```python
import pandas as pd

class SMACrossover:
    def __init__(self, fast=10, slow=50):
        if fast >= slow:
            raise ValueError('fast must be < slow')
        self.fast = fast
        self.slow = slow

    def generate_signals(self, price: pd.Series) -> pd.DataFrame:
        ma_fast = price.rolling(self.fast).mean()
        ma_slow = price.rolling(self.slow).mean()
        entries = (ma_fast > ma_slow) & (ma_fast.shift(1) <= ma_slow.shift(1))
        exits = (ma_fast < ma_slow) & (ma_fast.shift(1) >= ma_slow.shift(1))
        signals = pd.DataFrame({'price': price, 'ma_fast': ma_fast, 'ma_slow': ma_slow, 'entry': entries, 'exit': exits})
        return signals
```

---

## src/risk/position_sizing.py

```python
from src.config import CASH_PER_TRADE

def fixed_cash_position_size(price: float, cash_per_trade: float = CASH_PER_TRADE) -> int:
    # integer number of shares
    qty = int(cash_per_trade // price)
    return max(qty, 0)
```

---

## src/broker/alpaca_adapter.py

```python
from alpaca_trade_api.rest import REST
from src.config import APCA_API_KEY_ID, APCA_API_SECRET_KEY, APCA_API_BASE_URL
from src.utils.logger import get_logger

logger = get_logger('alpaca_adapter')

class AlpacaAdapter:
    def __init__(self):
        if not APCA_API_KEY_ID or not APCA_API_SECRET_KEY:
            raise RuntimeError('Alpaca API keys missing — set config/.env')
        self.client = REST(APCA_API_KEY_ID, APCA_API_SECRET_KEY, APCA_API_BASE_URL, api_version='v2')

    def get_position(self, symbol: str) -> int:
        try:
            p = self.client.get_position(symbol)
            return int(float(p.qty))
        except Exception:
            return 0

    def submit_buy(self, symbol: str, qty: int):
        logger.info(f'Submitting buy {qty} {symbol}')
        return self.client.submit_order(symbol=symbol, qty=qty, side='buy', type='market', time_in_force='gtc')

    def submit_sell(self, symbol: str, qty: int):
        logger.info(f'Submitting sell {qty} {symbol}')
        return self.client.submit_order(symbol=symbol, qty=qty, side='sell', type='market', time_in_force='gtc')
```

---

## src/backtest/run_backtest.py

```python
import vectorbt as vbt
from src.data.data_loader import fetch_history
from src.strategy.sma_crossover import SMACrossover
from src.utils.logger import get_logger

logger = get_logger('backtest')

def run_backtest(symbol='AAPL'):
    df = fetch_history(symbol, period='2y', interval='1d')
    close = df['Close']
    s = SMACrossover(fast=10, slow=50)
    signals = s.generate_signals(close)
    entries = signals['entry'].fillna(False)
    exits = signals['exit'].fillna(False)

    pf = vbt.Portfolio.from_signals(close, entries=entries, exits=exits, init_cash=10000, fees=0.001)
    stats = pf.stats()
    logger.info('Backtest stats:\n' + str(stats))
    return pf

if __name__ == '__main__':
    run_backtest()
```

---

## src/live/run_live_bot.py

```python
import time
from src.data.data_loader import fetch_history
from src.strategy.sma_crossover import SMACrossover
from src.broker.alpaca_adapter import AlpacaAdapter
from src.risk.position_sizing import fixed_cash_position_size
from src.utils.logger import get_logger
from src.config import DEFAULT_SYMBOL

logger = get_logger('live_bot')

def single_run(symbol=DEFAULT_SYMBOL):
    df = fetch_history(symbol, period='60d', interval='1d')
    close = df['Close']
    s = SMACrossover(fast=10, slow=50)
    signals = s.generate_signals(close)

    latest = signals.iloc[-1]
    adapter = AlpacaAdapter()
    pos_qty = adapter.get_position(symbol)
    current_price = latest['price']
    logger.info(f'Latest signal entry={latest.entry} exit={latest.exit} pos_qty={pos_qty} price={current_price}')

    if latest.entry and pos_qty == 0:
        qty = fixed_cash_position_size(current_price)
        if qty > 0:
            adapter.submit_buy(symbol, qty)
            logger.info('Buy order sent')
        else:
            logger.info('Calculated qty is 0, skipping buy')
    elif latest.exit and pos_qty > 0:
        adapter.submit_sell(symbol, abs(pos_qty))
        logger.info('Sell order sent')
    else:
        logger.info('No trading action taken')

if __name__ == '__main__':
    # Single-run safe mode (no infinite loop). To run continuously, wrap in a scheduler.
    single_run()
```

---

## tests/test_sma.py

```python
import pandas as pd
from src.strategy.sma_crossover import SMACrossover

def test_sma_signal_gen():
    prices = pd.Series([1,2,3,4,5,6,7,8,9,10,11,12,13,14,15])
    s = SMACrossover(fast=3, slow=5)
    sig = s.generate_signals(prices)
    assert 'entry' in sig.columns
    assert 'exit' in sig.columns
```

---

## README.md (summary)

Place this README in the repo root; it explains installation and usage. The purpose of this starter is to provide a safe, extensible base.

---

## Security & next steps (short)
- Keep API keys out of git. Use environment variables or secret store.
- Add unit & integration tests for broker interactions (mock Alpaca API).
- Improve backtest realism: slippage, variable fees, intraday fills
- Add monitoring: push metrics to a monitoring service, and add alerting (Slack/email)
- Implement richer strategies and risk controls before any live money is used.

---

If you want, I can now:
- (A) Convert this canvas into downloadable zip files (I can produce each file contents for you to copy).
- (B) Expand the strategy from SMA to ML (LSTM/Transformer) pipeline.
- (C) Add intraday support and a scheduler (APScheduler) + unit tests/mocks for Alpaca.

Pick A/B/C and I'll continue — I won't ask more questions and I'll deliver code right away.

