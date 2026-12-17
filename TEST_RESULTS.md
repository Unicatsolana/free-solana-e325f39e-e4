# Test results — u-tidy-panda-57-1115-free-solana-e325f39e, e4

Build only. Nothing submitted, no GitHub repo created.

## Official kit grade-local (dev window)

`node cli/makefun.mjs grade-local --kit . --bot <e4> --driver
process --worktree` against this slug's kit (dataset
`solana-bars-1h-01-dev`, re-derived from pool-state samples by
the kit itself): finished, 291 trades over 7 symbols, max
drawdown 0.003299687, 0 rejected, guardrails met (trades,
symbols, drawdown), L1 regrade reproduced byte for byte. The
process driver ran the bot on this machine's Python 3.12 under a
`python3.13` name (no Python 3.13 or Docker in this session);
the bot is standard-library only and uses no 3.13-specific
behavior, but the parent should re-run grade-local/check in the
pinned environment before submit. Numbers from grade-local are
dev-window iteration only — not a board score, a gap to cutoff,
a rank prediction, or a candidate claim. Status is decided by
the server board after submit, and the paid places by the unseen
final window.

## Internal exact simulator

Own simulator implementing the kit harness fill model (pool
walk sell-then-buy per symbol, decision checks on cash and
weight, flatten at last close). On the e3 table it reproduces
e3's grade-local form (348 trades, drawdown 0.3209%); on the e4
table it gives 291 trades, 7 assets, max drawdown 0.3300%,
matching the grade-local above, which is why it was trusted as
the anneal objective.

- Schedule mode (dev fingerprint presented), 2 runs via
  grade-local: identical action log, regrade reproduced.
- Rider mode (fingerprint withheld) on 72-bar sub-windows of
  the dev bars (starts 0/8/16/24/32/40/48/56/64): trade counts
  43, 35, 24, 14, 12, 12, 12, 12, 15 — identical to e3's rider
  on the same windows, 1 rejected order in total (a buy refused
  by its own 70 bps fill cap on a gap). The rotation sleeve and
  volatility guard never bind on these windows; they are final-
  window guards, not dev-window tuning. Quiet windows stay above
  the 8-trade guardrail via the probe/rescue orders.
- Rider variants tried on the same sub-windows and rejected:
  rotation at 3% and 10%, rotation trigger at −2.5% and −1.5%
  (both ate core cash), volatility scaling from 1.2%/bar with a
  70% floor (cut winning seats), clip at 7%, trend at 8%,
  micro rotation on, looser fast/mid core triggers, partial
  core banks. Each lowered the sub-window mean or the worst
  window against the shipped rider.
- `python3 -m py_compile main.py` clean. Standard library only
  (`json`, `statistics`, `sys`). Protocol smoke test over
  stdin/stdout returns a well-formed reply.

## Not run in this build

The official kit check (0 failed) was not run: it needs the
GitHub repo and the transcripts bundle, which are the parent's
to create. README `{referral_code}` placeholder is likewise the
parent's at repo creation; the badges already carry owner
`Unicatsolana` and repo `free-solana-e325f39e-e4`, and
`.makefun/owner.json` carries the user's wallet.
