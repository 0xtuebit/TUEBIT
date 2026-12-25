<p align="center">
  <a href="https://tuebit.com/"><img src="assets/tuebit-banner.png" alt="TUEBIT: Tactical Unified Execution" width="720"></a>
</p>

<h3 align="center">Copy the signal. Stay the owner.</h3>

<p align="center">
  <a href="https://tuebit.com/">Website</a> ·
  <a href="https://tuebit.com/what-is-tuebit/">What is TUEBIT?</a> ·
  <a href="https://www.youtube.com/watch?v=FQ6lEUjw8gk">Film (2:39)</a> ·
  <a href="mailto:support@tuebit.com">Support</a>
</p>

TUEBIT is a trading assistant for crypto futures. It publishes signals for Bybit USDT perpetuals, and each one arrives as a full trade plan: entry, stop, targets and expiry. You can trade the plan by hand, or have TUEbot copy it in your own Bybit or Binance account under limits you set.

TUEBIT is not an exchange. Your money stays in your exchange account, and an API key that can withdraw or transfer funds is refused.

> **Status:** opening soon. Leave your email at [tuebit.com](https://tuebit.com/) and you get one message on the day it opens.

**Contents:** [Why TUEBIT](#why-tuebit) · [The engine](#the-tuebit-engine) · [The T-Line](#the-t-line) · [Web](#tuebit-on-the-web) · [Android](#tuebit-on-android) · [Safety](#safety-and-control) · [Plans](#plans) · [FAQ](#faq) · [Risk notice](#risk-notice)

## Why TUEBIT

Our founder once copied a trader who had perfect reviews. Three days later, the money was gone. TUEBIT is built around what was missing that day.

| What usually goes wrong | What TUEBIT does |
| --- | --- |
| You find out the risk after you enter | The stop is on the card before you enter |
| Losing trades quietly disappear | Beta and Verified results are published, losses included |
| You hand your account to someone else | You copy a plan into your own account, and can change or stop it |
| The provider earns more when you risk more | The price is flat, with no share of your profit |

## The TUEBIT engine

The engine is rule-based. It does not sell an AI price prediction. It checks the market every 15 minutes, applies fixed rules on the 15m, 30m, 1H, 4H and 1D timeframes, and publishes a signal only when a candle closes and the rules are met.

### What makes it different

- **It looks at more than price.** Depending on the strategy, the rules use trend, volatility, volume, funding, long/short crowding and the state of Bitcoin.
- **It knows when to sit out.** Many strategies rest in Bitcoin conditions where they have not worked. A day with no signals can be the engine doing its job.
- **It avoids known trouble.** It issues no signal for a coin with important recent news such as a delisting notice, and it skips stablecoins and trades whose stop would be too far away.
- **The backtest and the live signals share one rulebook.** Both run the same signal code, so the backtest tests the signal rules that are actually in use.
- **It is watched after release.** Each strategy's recent results are compared with its own six-year history, so the team can see when one is drifting.

### Three levels of proof

| Label | What it means |
| --- | --- |
| **Beta** | The strategy is still being tested. |
| **Verified** | The strategy was backtested on six years of data and passed our tests. One test removes its biggest winners and checks that the backtest still shows a profit. |
| **TUEBIT** | A trade picked by our trading desk, which keeps managing it while it is open. |

### Six-year backtest of Verified signals

| Trades | Closed in profit | Largest drawdown |
| :---: | :---: | :---: |
| 8,545 | 53.0% | −21.2% (Jan–Mar 2024) |

January 2021 to November 2026, with a $10,000 starting balance and $1,000 margin at 2× per signal.

**Please read this with the numbers.** This is a backtest, not a live record. Fees and funding are included; slippage and delisted coins are not. The rules were chosen using this same data, so real results are likely to be worse, and can be a loss. The backtest has no limit on open positions, so an account using TUEbot's limits would have taken fewer trades. It does not cover signals from the trading desk. Live results are recorded separately.

## The T-Line

**The T-Line is the one line that price is following right now.**

Most charts let you draw many moving averages and leave you to guess which one matters. On one coin, price may keep turning at a fast average. On another, it ignores the fast one and respects a slow one. The answer also changes between the 15-minute and the daily chart. TUEBIT checks the candidates for you and marks the line that price has respected most on the chart you have open.

### What "following" means

When price comes back to a line, one of two things happens:

- **It turns.** Price reaches the line and moves away again. Traders were reacting at that level.
- **It breaks.** Price closes through the line and keeps going. The level did not hold.

TUEBIT compares several moving averages, from fast to slow, and looks at how price behaved each time it reached one. The line price has respected most becomes the T-Line. If no line has enough evidence, none is chosen.

**An example.** Suppose a coin is rising on the 4H chart. It cuts through a fast average again and again, but each deeper pullback turns near a slower one. The fast average is closer to price, yet it tells you little. The slower one is where the market has been reacting, so that is the line worth watching. (This is an illustration, not a real trade.)

### How to read it

| What you see | What it tells you |
| --- | --- |
| Price is above the T-Line | The line sits below price, where it may act as support |
| Price is below the T-Line | The line sits above price, where it may act as resistance |
| The T-Line is a fast average | Price has been moving close to a short-term trend |
| The T-Line is a slow average | Price has been respecting a longer-term trend |
| The T-Line moves to another average | The line that price respects has changed |
| Different T-Lines on 1H and 4H | Each timeframe has its own rhythm, so each gets its own line |

### How traders can use it

- **Get context quickly.** See which level the market has been reacting to before you look at anything else.
- **Check a signal.** Compare the entry and stop with the line price has been following.
- **Compare timeframes.** Switch between them to see whether price is on the same side of the T-Line on each.
- **Keep the chart clean.** One meaningful line can replace a stack of indicators.

**What it is not:** the T-Line describes what price has done so far. It does not predict the next move, and price can break it at any time. It is not a buy or sell signal by itself.

Charts with the T-Line are included in every plan, Free too.

## TUEBIT on the web

The web app is the complete TUEBIT, from the first signal to the finished trade.

| Tool | How it helps |
| --- | --- |
| **Signal Center** | Entry, stop, targets, progress and time left on one card, with the reasons and warnings behind the signal. Results are net of fees and funding, and live and backtest counts are shown apart. |
| **Charts** | T-Line, indicators, signal levels and drawing tools, from trend lines to Fibonacci. Premium can set an alert on a line you draw. |
| **My levels** | Drag a signal's stop and targets to your own prices. Your result follows your levels, and the public record stays the same. |
| **Position size calculator** | Enter your account size and the loss you can accept. It works out the size for that signal's stop. |
| **Market Scanner** | Movers, volume surges, RSI, funding and open interest for USDT perpetuals, with a heatmap. Build your own scan and the server keeps watching when your browser is closed. |
| **Backtest** | Run the current rules on data since 2021. Premium can change balance, margin, leverage, strategies and period. |
| **News and key events** | Market news, exchange notices, and a countdown to events such as CPI and FOMC. |
| **Workspace** | A Copy desk and a Trade desk you arrange yourself. Move stop and target lines on the chart, and see the loss at your stop before you order. For desktop and tablet. |
| **Similar past cases** | Finds past moments that looked like the current chart and shows what came next. For reference, not a forecast. |
| **TUEbot** | Copies the signals you choose, by your rules, in paper mode or in your own account. A floating widget keeps balance, P&L and the on/off button in view, and can hide the amounts. |
| **Alerts** | Push and email, filtered by signal type, direction, timeframe, volume or watchlist. |
| **Guide** | A searchable help center inside the app. |
| **Community** | A room for each Beta and Verified signal. Profit cards are built from TUEBIT records, not typed in. |

The web app is available in English, 한국어, Español, Português, العربية, Tiếng Việt and Türkçe. It shows times in your own time zone and offers light and dark themes. With Premium, your settings follow you from one device to the next.

## TUEBIT on Android

The Android app puts a signal, its chart and your open positions in your pocket. It uses the same account and the same signals as the web. The app is in development.

### Understand a signal in seconds

- Each card shows the coin, the direction, the live result and where price stands between the stop and the target.
- Marks tell you when you can still enter, when it is late, when the first target was hit and when the stop has moved.
- Tap a caution mark to see the reason, such as a major economic event within two hours or overheated funding.
- Open a signal and tap the strategy name to read, in plain words, what it looks for and which conditions this signal carries.

### A real chart in your hand

- Live prices and the current candle come straight from Bybit's public feed.
- Switch Bollinger Bands, EMA 50/100/200 and volume on or off.
- Pan, pinch to zoom, hold for a crosshair, and double-tap to reset.
- Turn the phone sideways for a full-screen chart.
- On Beta and Verified signals, Premium and Elite members can drag the stop and target lines to their own levels. The signal's current levels stay visible as faint lines, and you can go back to them while the signal is open, unless you are managing a live position on it.

### Know the risk before you copy

Before you copy a signal, one sheet shows the margin, the leverage, the position size, the loss if the stop is hit, the reward compared with the risk, and whether liquidation could come before the stop.

### TUEbot follows your rules

- Choose for each signal type: **Off**, **Notify only**, **Approve first** or **Auto**.
- Set the margin and leverage for each type.
- Set limits on open positions, total margin, daily loss and stop-losses in a row.
- Pause new entries, turn the bot off or close everything yourself.
- See why the bot skipped a signal, or why it is not entering at the moment.

### Take over whenever you want

Close 25, 50 or 75% of a copied position, or all of it, at any time. You can also take over the position to move its stop and targets or set the stop to breakeven. From then on it is yours to manage, and that can't be undone. Adding to a position also makes it yours to manage.

### Everything around the trade

- **Alerts:** signals, TUEbot, account notices and the day's key events in one inbox, with push notifications for signals, TUEbot and your account.
- **Discussion rooms:** Beta and Verified signals get their own room with votes and comments once they are public.
- **News:** important stories stand out, and you can filter for the coins you watch.
- **Community:** members can share results as cards made from TUEBIT's own records. You can report posts and block people.

### Careful with real orders

- Copying a signal by hand with real money needs a long press, so a stray tap does nothing. In Auto mode, the bot orders without asking, within the rules you set.
- If the mode, exchange, margin or leverage changed since you opened the sheet, the app shows the new terms and asks again.
- If no clear answer comes back, the app checks your position first. It does not send the order again by itself.

### Private on your phone

- You can lock the app with your fingerprint, face or PIN.
- While the lock is on, screenshots and the recent-apps preview are blocked.
- App data is left out of cloud backups and phone-to-phone transfers.
- Two-factor sign-in is supported, and you can sign out your other devices from the app.

### Made for your phone and your language

- On wide screens, such as tablets and unfolded foldables, the list stays on the left and the open signal on the right.
- Dark, light and deep petrol themes, plus a custom theme with ten accent colors.
- Eight languages: English, 한국어, Español, Português, العربية, Tiếng Việt, Türkçe and Русский.

### Built and tested with care

The app is written in TypeScript with React Native and Expo. More than 1,500 automated tests cover it, and 23 scripted journeys run through the app on an emulator. Most calculations that involve money, such as risk, position size and order terms, are kept apart from the screens and tested separately.

### Web or Android?

| Best on the web | Best on Android |
| --- | --- |
| Charts with the T-Line and drawing tools | Alerts and quick checks |
| Market Scanner, Workspace and backtests | Managing an open position on the move |
| A full view of your trading rules | A quick change to a rule or limit |

For the Market Scanner, Workspace and backtests, the app opens the website.

## Safety and control

- **Trade-only keys.** Keys that can withdraw or transfer funds are refused. Accepted keys are stored encrypted.
- **Paper first.** TUEbot starts in paper mode. Real orders go out only after you turn them on with your password and a two-factor code.
- **Your choice for each signal type:** off, alerts only, approve first, or automatic.
- **Limits you set.** Margin, leverage, number of open positions, daily loss, and a pause after a run of stops.
- **Late-entry filter.** If price has already run too far from the entry, TUEbot skips the signal.
- **Liquidation guard.** If liquidation could come before the stop, TUEbot lowers the leverage for that entry.
- **Your own trades stay separate.** TUEbot does not enter a coin where you already have a position or an open order.
- **Take over any time.** Move the stop and targets, add size, close part, or close everything. Once you manage the stop and targets yourself, that position no longer follows the signal.
- **Stops and targets on the exchange.** For the signals it copies, TUEbot places the stop and take-profit orders on your exchange, so they don't depend on your phone or computer being on.

These tools limit risk. They don't remove it, and a fast market can fill an order at a worse price than your stop.

## Plans

| | Free | Premium | Elite |
| --- | :---: | :---: | :---: |
| **Price for 30 days** | 0 USDT | 49 USDT | 299 USDT |
| Beta and Verified signals | One candle later* | Instant | Instant |
| Beta and Verified results, losses included | ✓ | ✓ | ✓ |
| Charts with the T-Line | ✓ | ✓ | ✓ |
| Market Scanner, push and email alerts | ✓ | ✓ | ✓ |
| TUEBIT team signals | | ✓ | ✓ |
| Workspace, custom backtests, your own stop and targets | | ✓ | ✓ |
| TUEbot on a 10,000 USDT paper account | | First 30 days | ✓ |
| TUEbot in your own exchange account | | | ✓** |
| Similar past cases | | | ✓ |

\* A 1D signal is shown after 4 hours. The Premium paper trial ends with a report on how you traded: win rate, drawdown, results by strategy and what to improve. Plans are paid in USDT, 30 days at a time. Nothing renews by itself. Current prices are on [tuebit.com](https://tuebit.com/).

\*\* Not available in some countries. See the [FAQ](#faq).

## FAQ

<details>
<summary><b>Is this copy trading?</b></summary>
<br>
Not the kind where you hand your money to another trader. You copy a plan into your own account, and you can edit or stop it at any moment.
</details>

<details>
<summary><b>Do you guarantee profit?</b></summary>
<br>
No. Nobody can. Even in the backtest, almost half of the Verified signals did not close in profit.
</details>

<details>
<summary><b>Which exchanges are supported?</b></summary>
<br>
Signals are built from Bybit USDT perpetual prices. TUEbot can trade in a Bybit or a Binance account. You can connect both and choose which one receives new orders.
</details>

<details>
<summary><b>Is the T-Line a trading signal?</b></summary>
<br>
No. It shows which line price has respected so far. Use it as context for your own decision.
</details>

<details>
<summary><b>Can I use TUEBIT in my country?</b></summary>
<br>
Free and Premium have no country limits. They show signals and market information, and Premium's TUEbot trial runs on a paper account, so neither connects to an exchange.
<br><br>
Elite's exchange connection and real orders are not available to residents of the United States, Canada, the United Kingdom, the European Economic Area, Japan, Singapore, Hong Kong or mainland China, or where the exchange does not offer futures. The rest of Elite still works there. Check Article 4 of the Terms before you pay for Elite.
<br><br>
People under international sanctions, and residents of sanctioned regions, cannot use any plan.
</details>

## Risk notice

Trading leveraged futures carries a high risk of loss, and you can lose your entire margin. TUEBIT signals are general information for all members, not personal investment advice. Past and backtested performance does not guarantee future results.

---

<p align="center">
  <a href="https://www.youtube.com/@tuebit_official">YouTube</a> ·
  <a href="https://www.linkedin.com/company/tuebit/">LinkedIn</a> ·
  <a href="https://www.facebook.com/tuebitlabs">Facebook</a> ·
  <a href="https://www.instagram.com/tuebitofficial/">Instagram</a>
</p>

<p align="center">© 2026 TUEBIT Labs</p>
