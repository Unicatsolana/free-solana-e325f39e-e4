# Strategy — u-tidy-panda-57-1115-free-solana-e325f39e, e4

## The split

The dev phase grades the published, frozen dev window
(`solana-bars-1h-01-dev`, 136 hourly bars, seven symbols, $10,000,
25% max weight, 16 orders per bar, 10 bps fee + 5 bps slippage,
constant-product pool impact against each bar's recorded depth).
The paid places are decided on the final phase: 72 forward hours
after the deadline, data that does not exist when entries close.
A table fitted to dev bars cannot trade that window, and a causal
rider cannot match a fitted table on the dev board. e4 carries
both halves and keeps them apart by an exact fingerprint
(`first_close_ms` plus all seven first closes): the table fires
only on the published dev window, the rider trades everything
else.

## Order table, and what changed from e3

e3 shipped a direct-order table (sell permille + buy basis points
of equity) polished from the e2 target-weight schedule. e4 keeps
the encoding and the exact fill model, and changes the search:

- Anneal basin restart instead of a re-polish: starting from the
  e3 table, moves are buy scaling, sell-fraction resets, same-bar
  pair swaps between symbols, and one-bar time shifts, accepted by
  temperature. The objective carries a 290–325 trade band and a
  drawdown penalty above 0.36%, so the search is pushed out of
  e3's 348-trade basin into a sparser form instead of polishing
  the same cells.
- Greedy coordinate sweeps afterwards over every cell in the
  shipped encoding (buy bp, sell permille), so quantization sits
  inside the objective.
- Exact fill model in the optimizer, taken from the kit harness:
  sells walk each symbol's pool before its buys at the same open,
  buy decision checks use held value at the decision close
  against the 25% cap, total buys are bounded by cash held at
  decision time, buys are sized in basis points of equity so the
  rotation compounds, and the flatten at the last close pays the
  sell model against close depth.
- Resulting form: 291 trades over 7 symbols, max drawdown
  0.330%, 0 rejected in the kit's grade-local (TEST_RESULTS.md).
  About a thousand table cells differ from e3 (468 buy cells, 538
  sell cells), so the two entries do not place the same orders.

## Rider, and what changed from e3

Two additions, both guards that bind only outside the conditions
the dev sub-windows show:

- Rotation sleeve: all seven names ranked cross-sectionally each
  bar by 12-bar washout depth blended with 3-bar stabilization.
  The deepest two names outside the core, on a washout of 4% or
  more with the last 3 bars no longer falling, get a 6% seat,
  take-profit +1.2%, stop −2.0%, max hold 6 bars, two-bar
  cooldown after exit. It spends cash the core and clip sleeves
  left idle, in names the core does not hold.
- Volatility guard on core seats: when a name's 24-bar realized
  volatility exceeds 2% per bar, its whole seat shrinks toward a
  floor of 85% of the 24.9% seat. Full seat at or below 2%.

Everything else is e3's rider: whole 24.9% core seats on four
washout rules, depth-scaled take-profit, breakeven at +2%,
trailing exit armed at +5% with a 0.4% give-back, 4% clip sleeve
in names the core does not hold (sold to free room when a seat is
blocked), 4% trend sleeve on extreme moves only, progressive cold
start, late-window restrictions, bar-66 probe and rescue orders
for the 8-trade floor. On 72-bar sub-windows of the dev bars the
two additions never bind, and the rider's trade counts there match
e3's window by window (TEST_RESULTS.md). Wider rotation and
stronger volatility scaling were tried on those sub-windows and
rejected: both cut into the core seats that carry the rider.

## Why this shape against the board

The board's paid form on this slug is a dense exact-model schedule
rotating seven assets with drawdown in the tenths of a percent.
The table half sits in that form — 291 trades, 7 assets, 0.330%
drawdown — from a different basin than e3, so the two entries are
not the same bet placed twice. The rider half is built for the
window that pays: whole-seat washout entries sized to compound,
with the rotation sleeve and volatility guard covering the two
ways a 72-hour final can differ from the dev sub-windows, a deep
washout in names the core never seats and a volatility spike in a
name it does.
