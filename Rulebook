How to use:

The system is fully systematic. Do not deviate. Do not skip signals. Do not improvise. That's how we get clean test data.

🎯 Section 1 — Setup (Once, Before You Start)
1.1 Chart configuration
Only test these verified symbol × timeframe combinations:

Symbol	Verified TFs	Backtest PF
CME_MINI:MNQ1!	15m, 1H, 4H	1.42 / 1.47 / 1.73
CME_MINI:ES1!	1H, 4H	1.48 / 1.61
NYMEX:CL1!	4H only	1.83
❌ Do NOT trade: any 5m, GC on any TF, CL on 1H or below. They tested unprofitable.

1.2 Indicator inputs — leave defaults
Auto-adapt is ON. Don't touch any setting unless instructed. The indicator handles per-TF adjustments.

1.3 Account & sizing (mandatory)
Pick one risk-per-trade rule and stick with it for the entire week:

Risk % per trade	What it means
0.5% (Recommended for week 1)	If wrong on 10 trades in a row you lose 5% — fully recoverable
1.0%	Standard — 10 wrong = 10% loss
Never go above 1.0% per trade during testing.

⚡ Section 2 — When a Signal Fires (Per-Trade Flow)
A signal = a lime BUY triangle or red SELL triangle appearing on a closed (confirmed) bar.

2.1 Acceptance rules — ALL must be true
✅ The arrow is on a closed bar (not still forming)
✅ Symbol + TF is in the verified list above
✅ You are NOT already in a position on this symbol
✅ It is NOT within 30 minutes before or after scheduled high-impact news (FOMC, NFP, CPI, ISM PMI)
✅ It is NOT inside a US market holiday week (Thanksgiving, Christmas-Jan 2)

If all ✅, take the trade. No exceptions. No "I don't like this one" overrides.

2.2 Entry price — exact rule
Entry = the close of the signal bar.

If you cannot place the order before the next bar opens, use market order at next bar's open. Note slippage in your journal.

2.3 Stop loss — exact rule (NEVER deviate)
Direction	Stop Price
BUY (long)	signal bar's LOW minus 2 ticks
SELL (short)	signal bar's HIGH plus 2 ticks
MNQ tick = 0.25 points = $0.50/contract → 2 ticks = 0.50 points = $1/contract buffer.

The indicator draws this as a red horizontal line extending right from the signal bar. Use that exact level.

2.4 Take profit — depends on the setup tag in the alert
The indicator labels each signal with one of six tags: TrendL, TrendS, MR-L, MR-S, POC-L, POC-S. The TP rule changes per tag:

Step 1 — Calculate your 1R (initial risk)
1R = |entry − stop|
Step 2 — Apply the right TP rule
Tag	TP Rule	Example (entry 29540, stop 29499.50, 1R = 40.50)
TrendL / TrendS	Entry ± (1.5R) on 5m/15m/1H
Entry ± (2.0R) on 4H	1H long: TP = 29540 + (40.50 × 1.5) = 29601.00
POC-L / POC-S	Same as Trend (1.5R / 2R)	Same as above
MR-L / MR-S	TP = previous-session POC (magenta line on chart) IF it's in the right direction. Otherwise fall back to 1.5R (5m/15m/1H) or 2R (4H).	If prev POC = 29620 (above entry, valid for long): TP = 29620.00
The indicator draws the TP as a green horizontal line extending right. Use that exact level.

2.5 Order placement (recommended structure)
Place this as a bracket order (OCO — One-Cancels-Other):

Market BUY/SELL 1 contract at signal bar close
Stop-loss limit at the computed stop price
Take-profit limit at the computed target price
Bracket auto-cancels whichever leg doesn't fill
If your broker doesn't support OCO, place all three orders manually and cancel the other leg yourself when one fills.

🛑 Section 3 — Discipline Rules (Inviolable)
Rule	Why
❌ Never widen the stop	The whole edge depends on tight invalidation
❌ Never move TP further away once placed	Cherry-picking targets destroys the R:R math
❌ Never skip an arrow because you "don't feel it"	Subjective overrides invalidate the test
❌ Never add to a losing position	No pyramiding. Take the loss.
❌ Never trade against the HTF EMA (aqua line)	The indicator already filters this — but verify visually
❌ Never carry positions over weekend on 5m/15m	Sunday open gaps wreck stops
✅ DO close all open positions if your daily loss exceeds 2% of account	Hard daily stop
✅ DO take every signal that meets acceptance rules	Skipping cherry-picks the data
✅ DO follow the tag-based TP rule literally	The MR-L target = prev POC even if it looks "too close"
✅ DO record outcome on every trade	See Section 4
📋 Section 4 — Trade Journal Template
Track every signal — entered or skipped — in a spreadsheet. Required columns:

#	Date/Time	Symbol	TF	Setup Tag	Entry	Stop	Target	1R ($)	Outcome	Exit Price	P&L ($)	Notes
1	2026-05-26 10:15	MNQ1!	1H	TrendL	29540	29499.50	29601	$81	Win	29601	+$122	Clean target hit
2	2026-05-26 14:00	MNQ1!	1H	POC-S	29615	29635.50	29584.25	$41	Loss	29635.50	−$41	Stopped, no news
3	2026-05-26 15:00	MNQ1!	1H	—	—	—	—	—	SKIPPED	—	—	NFP was at 14:30, news window
The "Notes" column is only for context (news, broker issues, slippage). Never for second-guessing the signal logic.

📊 Section 5 — Success Criteria (After 5–10 Trading Days)
You're calibrating, not making money. The test passes if all of:

Metric	Target	Why
Trades taken vs. signals fired	≥ 95% taken	Confirms you can execute the system
Stop-loss respected	100% (no widening)	Discipline check
Win rate	35–55% (around 46% expected)	Match backtest baseline
Avg win / avg loss ratio	≥ 1.4	Confirms R:R math holding
Profit factor	≥ 1.2	Edge is real on live data
Max drawdown	≤ 3% of account	Risk control
If WR < 30% over ≥ 15 trades → stop trading immediately. Email me. Means something has shifted in the market regime or my execution is off.

🚨 Section 6 — Failure-Mode Awareness (Expect These, Don't Panic)
Situation	What to do
3 losses in a row	Normal. Backtest had streaks of 4. Keep going.
5 losses in a row	Pause for 30 min. Check if HTF EMA flipped or news happened. Resume.
Daily P&L hits −2%	Hard stop. Close all positions. Done for the day.
A signal fires but price gaps past your entry	Skip. Note it. Don't chase.
You miss the bar close by > 1 min	Use market order at next open. Note slippage.
The indicator goes silent for 4+ hours	Normal on 1H/4H. Backtest had 0.05–0.9 trades/day.
Discord/alert system goes down	Not critical. Watch chart manually. Don't trade signals you only see "after the fact" (i.e., 2+ bars old).
✅ Quick Daily Pre-Market Checklist
Before market open:

not done
Indicator loaded on one symbol × one TF you'll trade today
not done
Auto-adapt is ON in indicator settings
not done
Chart timezone set to America/New_York
not done
Bracket-order template ready in your broker
not done
Trade journal spreadsheet open
not done
Risk per trade calculated and written down on a sticky note
not done
Scheduled news today checked at ForexFactory or your broker calendar
not done
Daily loss limit (2%) set as automatic kill-switch if your broker supports it
TL;DR — One-Page Cheat Sheet
WHEN: Lime ▲ or Red ▼ on a CLOSED bar, verified symbol+TF, no news ±30min
DO:    Enter market at bar close
STOP:  bar LOW − 2 ticks (long) / bar HIGH + 2 ticks (short)
TP:    Trend/POC  → 1.5R (5m/15m/1H) or 2R (4H)
       MR        → prev session POC (magenta line)
SIZE:  contracts = floor( (account × 0.5%) / (1R_$) )
DAY HARDSTOP: −2% account loss → close everything
LOG:   every signal, entered or skipped
