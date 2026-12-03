<h1 align="center">Cryptohopper Pro - Automated Crypto Trading Bot for Windows 10/11</h1>

<p align="center"><i>Cryptohopper Pro is a Windows desktop application that runs automated crypto trading strategies against exchange accounts, using configurable technical triggers and risk controls. It is aimed at active retail traders who already understand markets and want their rules executed without sitting in front of a chart all day.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Cryptohopper Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://michaelsite536.github.io/cryptohopper-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cryptohopper Pro

Cryptohopper Pro is an automated crypto trading bot from Cryptohopper, a vendor that has offered cloud-based trading automation for several years; the Pro desktop build puts strategy execution, backtesting, and portfolio management on the user's own Windows machine rather than relying entirely on a remote server. What separates it from a plain exchange order panel or a hand-rolled script is the combination of a browsable strategy marketplace, indicator-driven entry and exit conditions, and built-in position protection that stays active while the app runs.

The program was built for people who trade across more than one exchange and more than one strategy at a time, and who want those strategies to share a single view of their holdings. On Windows it keeps its own local database of candles, trades, and configuration profiles, so charts and backtests load quickly without hammering exchange APIs for historical data. It sits alongside a browser for exchange accounts and a spreadsheet for record keeping, but replaces both for day-to-day order management.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, version 1903 or later) | Windows 11 (64-bit, latest build) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Stable 5 Mbps connection | Wired or stable broadband, 20 Mbps or faster |
| Storage | 500 MB free for installation | 2 GB free SSD space for candle history and logs |
| Exchange access | Read-only API key with trading permission | Dedicated API key per exchange with IP allowlisting |

## What It Does

* Connects to supported crypto exchanges through API keys and places buy and sell orders according to the strategy you activate.
* Evaluates technical indicators such as moving averages, RSI, MACD, and Bollinger Bands on live candle data and fires trades when your configured conditions are met.
* Applies trailing stop-loss and take-profit rules to open positions so gains are locked in and losses are capped without manual intervention.
* Rebalances a portfolio back to your target percentage allocations across coins when drift exceeds a threshold you set.
* Downloads and runs strategies from the marketplace, letting you inspect the entry and exit logic before anything is connected to real funds.
* Backtests a strategy against stored historical candles so you can see how it would have performed before committing money.
* Records every order, fill, and triggered condition in a local trade log you can export for tax or performance review.

## Why It's Useful

Crypto markets run around the clock, and most people cannot watch a screen at three in the morning. A trailing stop that only exists in your head is not a stop at all. Running the bot means the exit rule you decided on at a calm moment gets executed at an anxious one, exactly as written, without you second-guessing it.

Trading a handful of coins across two or three exchanges quickly becomes bookkeeping chaos. Positions get forgotten, allocations drift, and it becomes hard to say what your actual exposure is. The portfolio rebalancing and the unified position view solve that by treating everything you hold as one account, whatever exchange it lives on.

The marketplace matters more than it might first appear. Rather than writing your own rules from scratch, you can start from a strategy someone else published, read its logic, backtest it on your own data, and only then decide whether it deserves real capital. That lowers the cost of trying an idea from a weekend of scripting to an afternoon of reading.

## Getting Started

1. Download the installer from the vendor site, run it, and accept the default installation path so future updates apply cleanly.
2. Launch Cryptohopper Pro and sign in with your Cryptohopper account, or create one if you have not used the cloud product before.
3. Open Settings > Exchange and add an API key from your exchange, starting with read-only permissions so the bot can load balances without trading.
4. Pick one strategy from the marketplace, open its details pane, and run a backtest over the last six months before changing anything.
5. Move to the Dashboard, start the strategy in paper trading mode, and confirm that it registers signals and fills simulated orders before you enable trading permissions on your API key.

## Common Tasks

**Set up a trailing stop on an open position.** Open the Positions tab, select the holding, and click Edit Protection. Enter the trailing distance as a percentage, save, and the bot will follow the price upward while holding the exit line behind it.

**Run a backtest on a marketplace strategy.** Go to Strategy > Marketplace, pick a strategy, and choose Backtest from its action menu. Select the exchange, the pair, and the date range, then press Run to see the simulated equity curve.

**Rebalance your portfolio to target allocations.** Open Portfolio > Rebalancing, set the percentage you want in each coin, and choose the drift threshold that triggers a rebalance. Enable it and the bot will place the adjusting orders during the next eligible window.

**Pause all trading without closing positions.** Click the Pause button in the top toolbar. Open orders and protective stops remain active, but no new entries will be generated until you resume.

## FAQ

### Can I run Cryptohopper Pro with a read-only API key?

Yes. A read-only key lets the bot load balances, candles, and order history, which is enough for backtesting and paper trading. Trading permissions are only needed once you want live orders placed.

### Does the bot keep running when I close the application?

No. Cryptohopper Pro executes on your Windows machine, so strategies stop firing when the app is closed. Open positions and any stop orders already placed on the exchange remain in place, but no new signals are acted on.

### How does the strategy marketplace handle paid strategies?

Some listings are free and others require a subscription before you can run them. You can read the logic and run a backtest on most listings before purchasing, and paid strategies are tied to your Cryptohopper account rather than the machine.

### Can I connect more than one exchange at the same time?

Yes, you can add multiple exchange accounts and the bot will treat them as separate connections feeding one portfolio view. Each exchange needs its own API key, and permissions are set per key.

## Notes

Cryptohopper and Cryptohopper Pro are trademarks of Cryptohopper B.V. This page describes the Windows desktop edition only; feature availability may differ on other platforms. Cryptocurrency trading carries risk of loss, and past backtest results do not guarantee future performance.