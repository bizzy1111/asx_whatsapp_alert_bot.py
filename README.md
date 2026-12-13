"""
ASX Real-Time Buy/Sell & Downtrend WhatsApp Alert Bot
=====================================================
Monitors ASX stocks on a configurable interval (e.g., every 15–60 seconds)
and sends instant WhatsApp alerts for:
  - BUY NOW (entering/breaking out of target Buy Zone on upward momentum)
  - RAISE STOP TO BREAKEVEN (+3% gain from entry)
  - SELL NOW (TAKE PROFIT) (hitting target or >+10% intraday spike)
  - SELL NOW (STOP-LOSS / DOWNTREND) (breaking hard stop or sharp drop from peak)

Quick Setup (Free CallMeBot WhatsApp — 2 minutes):
  1. Install dependencies:
       pip install yfinance requests pytz
  2. On your phone, add +34 644 71 98 38 to WhatsApp contacts as "CallMeBot"
     and send the message: "I allow callmebot to send me messages"
     You'll receive a personal API key via WhatsApp.
  3. Set environment variables (or edit CONFIG below):
       export WHATSAPP_PROVIDER="callmebot"
       export CALLMEBOT_PHONE="+614XXXXXXXX"
       export CALLMEBOT_APIKEY="your_api_key_here"
  4. Test WhatsApp delivery:
       python3 asx_whatsapp_alert_bot.py --test
  5. Run live monitor:
       python3 asx_whatsapp_alert_bot.py

Optional Production WhatsApp (Twilio):
  Set WHATSAPP_PROVIDER="twilio", TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN,
  TWILIO_WHATSAPP_FROM="whatsapp:+14155238886", TWILIO_WHATSAPP_TO="whatsapp:+614XXXXXXXX".

Note on Data Latency:
  yfinance provides free ASX quotes (~15–20 min delayed on ASX). For true
  second-by-second exchange ticks, replace `fetch_latest_price()` with your
  broker's live API (e.g., Interactive Brokers `ib_insync` or IG Markets REST/Stream API).
"""

import argparse
import os
import time
import urllib.parse
from dataclasses import dataclass, field
from datetime import datetime
from typing import Dict, Optional, Set, Tuple

import pytz
import requests
import yfinance as yf


# =============================================================================
# 1. CONFIGURATION
# =============================================================================

POLL_INTERVAL_SECONDS = 30          # Check every 30 seconds (set 15–60)
ONLY_ASX_HOURS = True               # Monitor Mon–Fri, 10:00 AM – 4:15 PM Sydney/Melbourne
DOWNTREND_PULLBACK_PCT = 0.025      # Alert if a stock drops >= 2.5% from its intraday high
SPIKE_TAKE_PROFIT_PCT = 0.10        # Alert to lock in profit on >= +10% intraday spike

# WhatsApp settings (reads from env vars, or fill in your details directly)
WHATSAPP_PROVIDER = os.getenv("WHATSAPP_PROVIDER", "callmebot").lower()  # "callmebot" or "twilio"
CALLMEBOT_PHONE = os.getenv("CALLMEBOT_PHONE", "+614XXXXXXXX")
CALLMEBOT_APIKEY = os.getenv("CALLMEBOT_APIKEY", "YOUR_CALLMEBOT_API_KEY")

TWILIO_ACCOUNT_SID = os.getenv("TWILIO_ACCOUNT_SID", "")
TWILIO_AUTH_TOKEN = os.getenv("TWILIO_AUTH_TOKEN", "")
TWILIO_WHATSAPP_FROM = os.getenv("TWILIO_WHATSAPP_FROM", "whatsapp:+14155238886")
TWILIO_WHATSAPP_TO = os.getenv("TWILIO_WHATSAPP_TO", "whatsapp:+614XXXXXXXX")


# =============================================================================
# 2. WATCHLIST (PRE-LOADED WITH YOUR 3 TEST-RUN TRADES — 14 DEC 2026)
# =============================================================================

@dataclass
class TradeConfig:
    ticker: str
    name: str
    prev_close: float
    buy_low: float
    buy_high: float
    breakeven_trigger: float
    profit_target: float
    stop_loss: float
    intraday_high: float = 0.0
    sent_alerts: Set[str] = field(default_factory=set)


WATCHLIST: Dict[str, TradeConfig] = {
    "NXT.AX": TradeConfig(
        ticker="NXT.AX",
        name="NextDC",
        prev_close=12.10,
        buy_low=12.00,
        buy_high=12.25,
        breakeven_trigger=12.46,
        profit_target=13.50,
        stop_loss=11.55,
    ),
    "PRU.AX": TradeConfig(
        ticker="PRU.AX",
        name="Perseus Mining",
        prev_close=6.66,
        buy_low=6.65,
        buy_high=6.80,
        breakeven_trigger=6.86,
        profit_target=7.35,
        stop_loss=6.38,
    ),
    "QAN.AX": TradeConfig(
        ticker="QAN.AX",
        name="Qantas Airways",
        prev_close=9.57,
        buy_low=9.60,
        buy_high=9.75,
        breakeven_trigger=9.86,
        profit_target=10.45,
        stop_loss=9.20,
    ),
}


# =============================================================================
# 3. WHATSAPP NOTIFICATION SENDERS
# =============================================================================

def send_whatsapp(message: str) -> bool:
    """Send a WhatsApp alert via CallMeBot (free) or Twilio."""
    print(f"\n[WHATSAPP ALERT]\n{message}\n")

    if WHATSAPP_PROVIDER == "callmebot":
        if "YOUR_CALLMEBOT_API_KEY" in CALLMEBOT_APIKEY or "XXXX" in CALLMEBOT_PHONE:
            print("[WARN] CallMeBot credentials not set. Set CALLMEBOT_PHONE & CALLMEBOT_APIKEY.")
            return False
        encoded_msg = urllib.parse.quote(message)
        url = (
            f"https://api.callmebot.com/whatsapp.php"
            f"?phone={urllib.parse.quote(CALLMEBOT_PHONE)}"
            f"&text={encoded_msg}"
            f"&apikey={urllib.parse.quote(CALLMEBOT_APIKEY)}"
        )
        try:
            resp = requests.get(url, timeout=15)
            resp.raise_for_status()
            return True
        except requests.RequestException as exc:
            print(f"[ERROR] CallMeBot send failed: {exc}")
            return False

    elif WHATSAPP_PROVIDER == "twilio":
        if not TWILIO_ACCOUNT_SID or not TWILIO_AUTH_TOKEN:
            print("[WARN] Twilio credentials not set.")
            return False
        url = f"https://api.twilio.com/2010-04-01/Accounts/{TWILIO_ACCOUNT_SID}/Messages.json"
        payload = {
            "From": TWILIO_WHATSAPP_FROM,
            "To": TWILIO_WHATSAPP_TO,
            "Body": message,
        }
        try:
            resp = requests.post(url, data=payload, auth=(TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN), timeout=15)
            resp.raise_for_status()
            return True
        except requests.RequestException as exc:
            print(f"[ERROR] Twilio send failed: {exc}")
            return False

    else:
        print(f"[ERROR] Unsupported WHATSAPP_PROVIDER: {WHATSAPP_PROVIDER}")
        return False


# =============================================================================
# 4. MARKET DATA & TREND ENGINE
# =============================================================================

def is_asx_market_open() -> bool:
    """Return True during ASX trading hours (Mon–Fri, 10:00–16:15 AEDT/AEST)."""
    tz = pytz.timezone("Australia/Melbourne")
    now = datetime.now(tz)
    if now.weekday() >= 5:  # Saturday=5, Sunday=6
        return False
    market_open = now.replace(hour=10, minute=0, second=0, microsecond=0)
    market_close = now.replace(hour=16, minute=15, second=0, microsecond=0)
    return market_open <= now <= market_close


def fetch_latest_price(ticker: str) -> Optional[Tuple[float, float, float]]:
    """
    Fetch latest price, intraday high, and short-term 5-bar EMA (1-minute bars).
    Returns (current_price, day_high, ema5) or None on failure.

    To upgrade to 0-second live ASX ticks, swap this function to query
    Interactive Brokers (ib_insync) or IG Markets API.
    """
    try:
        df = yf.Ticker(ticker).history(period="1d", interval="1m")
        if df.empty:
            return None
        current_price = float(df["Close"].iloc[-1])
        day_high = float(df["High"].max())
        ema5 = float(df["Close"].ewm(span=5, adjust=False).mean().iloc[-1])
        return current_price, day_high, ema5
    except Exception as exc:
        print(f"[ERROR] Data fetch failed for {ticker}: {exc}")
        return None


def evaluate_trade(trade: TradeConfig, price: float, day_high: float, ema5: float) -> None:
    """Check Buy, Breakeven, Profit-Take, Stop-Loss, and Downtrend rules."""
    trade.intraday_high = max(trade.intraday_high, day_high, price)
    day_chg_pct = (price - trade.prev_close) / trade.prev_close
    pullback_from_high = (trade.intraday_high - price) / trade.intraday_high if trade.intraday_high > 0 else 0.0

    # 1. HARD STOP-LOSS HIT (Urgent Sell)
    if price <= trade.stop_loss and "STOP_LOSS" not in trade.sent_alerts:
        trade.sent_alerts.add("STOP_LOSS")
        send_whatsapp(
            f"🔴 SELL NOW (STOP-LOSS) — {trade.name} ({trade.ticker})\n"
            f"Price: A${price:.2f} ({day_chg_pct*100:+.2f}%)\n"
            f"Broke hard stop-loss at A${trade.stop_loss:.2f}. Cut position to protect capital."
        )

    # 2. INTRADAY DOWNTREND WARNING (Sharp reversal from peak below short-term EMA)
    elif (
        pullback_from_high >= DOWNTREND_PULLBACK_PCT
        and price < ema5
        and "DOWNTREND" not in trade.sent_alerts
    ):
        trade.sent_alerts.add("DOWNTREND")
        send_whatsapp(
            f"⚠️ DOWNTREND ALERT — {trade.name} ({trade.ticker})\n"
            f"Price: A${price:.2f} (down {pullback_from_high*100:.1f}% from A${trade.intraday_high:.2f} high)\n"
            f"Trading below 5-min EMA (A${ema5:.2f}). Consider tightening stop or exiting."
        )

    # 3. PROFIT TARGET OR >+10% SPIKE (Take Profit)
    if (price >= trade.profit_target or day_chg_pct >= SPIKE_TAKE_PROFIT_PCT) and "TAKE_PROFIT" not in trade.sent_alerts:
        trade.sent_alerts.add("TAKE_PROFIT")
        send_whatsapp(
            f"💰 SELL / TAKE PROFIT — {trade.name} ({trade.ticker})\n"
            f"Price: A${price:.2f} ({day_chg_pct*100:+.2f}%)\n"
            f"Hit profit target (A${trade.profit_target:.2f}) or >+10% spike rule. Lock in gains."
        )

    # 4. RAISE STOP TO BREAKEVEN (+3% gain)
    elif price >= trade.breakeven_trigger and "BREAKEVEN" not in trade.sent_alerts:
        trade.sent_alerts.add("BREAKEVEN")
        send_whatsapp(
            f"🛡️ RAISE STOP TO BREAKEVEN — {trade.name} ({trade.ticker})\n"
            f"Price: A${price:.2f} ({day_chg_pct*100:+.2f}%)\n"
            f"Up +3%+. Move your broker stop-loss up to entry to lock in a risk-free trade."
        )

    # 5. BUY ZONE CONFIRMATION (Going Up above 5-min EMA)
    if trade.buy_low <= price <= trade.buy_high and price >= ema5 and "BUY_ZONE" not in trade.sent_alerts:
        trade.sent_alerts.add("BUY_ZONE")
        send_whatsapp(
            f"🟢 BUY SIGNAL — {trade.name} ({trade.ticker})\n"
            f"Price: A${price:.2f} ({day_chg_pct*100:+.2f}%) | Above 5-min EMA (A${ema5:.2f})\n"
            f"Target: A${trade.profit_target:.2f} | Hard Stop: A${trade.stop_loss:.2f}"
        )


# =============================================================================
# 5. MAIN LOOP
# =============================================================================

def run_bot() -> None:
    tz = pytz.timezone("Australia/Melbourne")
    print(f"Starting ASX WhatsApp Alert Bot (polling every {POLL_INTERVAL_SECONDS}s)...")
    print("Watching:", ", ".join(WATCHLIST.keys()))

    while True:
        now_str = datetime.now(tz).strftime("%H:%M:%S AEDT")
        if ONLY_ASX_HOURS and not is_asx_market_open():
            print(f"[{now_str}] Outside ASX hours (10:00–16:15 AEDT). Sleeping...")
            time.sleep(60)
            continue

        for ticker, trade in WATCHLIST.items():
            data = fetch_latest_price(ticker)
            if data is None:
                continue
            price, day_high, ema5 = data
            chg_pct = (price - trade.prev_close) / trade.prev_close * 100
            print(f"[{now_str}] {ticker}: A${price:.2f} ({chg_pct:+.2f}%) | High: A${day_high:.2f} | EMA5: A${ema5:.2f}")
            evaluate_trade(trade, price, day_high, ema5)

        time.sleep(POLL_INTERVAL_SECONDS)


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="ASX Real-Time Buy/Sell & Downtrend WhatsApp Bot")
    parser.add_argument("--test", action="store_true", help="Send a test WhatsApp message and exit")
    args = parser.parse_args()

    if args.test:
        send_whatsapp("✅ ASX Alert Bot connected! Monitoring NXT.AX, PRU.AX, and QAN.AX.")
    else:
        run_bot()
