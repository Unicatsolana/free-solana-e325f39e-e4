# Audit — u-tidy-panda-57-1115-free-solana-e325f39e, e4 (deadline 2026-12-19T00:00Z)

Paid places: 10. Fee $0. Deadline is past reset+60m, so this
entry may queue in the waiter after check.

## Board slug ini (server, 2026-12-17 ~10:45Z)

- rank 1: sekitar +$3,142, 344 trades.
- rank 10, cutoff paid: +$2,964.103, 160 trades, DD 0.00365.
- rank 11: +$2,817.912, 190 trades.
- Audit cutoff board server: +$2964.103 pada paid 10 (rank 10);
  entry e4 belum ada di board, jadi jarak board belum terbukti.

Entry kita belum ada di board slug ini; e2 dan e3 antre waiter
reset 18 Des, e4 belum tersubmit. Jarak board kita ke cutoff
+$2,964.103 belum terbukti, bukan kandidat. Angka lokal/dev di
build ini alat iterasi saja dan tidak dipakai jadi gap, prediksi
rank, atau klaim kandidat. Cutoff dev ini bukan cutoff final:
paid ditentukan di jendela final 72 jam sesudah deadline yang
belum ada datanya, dan prize hanya untuk entry di atas baseline
buy-and-hold di sana.

## Diagnosis lawan board

Bentuk cutoff board: schedule exact-model padat, 160 trades di
rank 10 sampai 344 di rank 1, DD 0.00365 di cutoff. e3 sudah
menyerang bentuk itu dengan tabel 348 trades. e4 menyerang dari
basin lain supaya dua entry tidak memasang order yang sama:
tabel e3 di-anneal ulang di bawah band 290–325 trades dan penalti
DD di atas 0.36% (move: skala buy, reset sell fraction, pair swap
sebar, geser waktu satu bar), lalu greedy coordinate sweep di
encoding yang dikirim. Hasil bentuk internalnya 291 trades,
7 aset, DD 0.330%, 0 rejected di grade-local kit resmi
(TEST_RESULTS.md) — di dalam rentang trades cutoff-ke-rank-1
board dan DD di bawah DD cutoff board, tanpa klaim angka. Sekitar
seribu sel tabel beda dari e3 (468 sel buy, 538 sel sell). Buy
dihitung basis points dari equity, jadi rotasi 7 aset compounding
mengikuti equity, bukan notional tetap.

Rider final beda dua hal dari e3: sleeve rotasi cross-sectional
6% untuk dua nama washout terdalam di luar core (down ≥4%/12 bar,
stabil 3 bar, TP +1.2%, stop −2.0%, hold 6), dan guard volatilitas
yang mengecilkan seat core sampai 15% saat vol 24 bar di atas
2%/bar. Di subwindow 72 jam dev keduanya tidak pernah mengikat
dan hitungan trade rider sama dengan e3 per window; varian rotasi
lebih lebar dan skala vol lebih kuat dicoba di subwindow itu dan
ditolak karena memotong seat core.

## Caps

- Kit slug ini: dataset `solana-bars-1h-01-dev`, 136 bar, 7
  simbol — fingerprint schedule cocok dengan dataset ini.
- Trading caps (competition.yaml kit ini): max_open_positions
  10, max_orders_per_bar 16, max_weight 2500 bps, fee 10 bps +
  slippage 5 bps, min notional $1, guardrail min 8 trades dan
  DD maks 25%, prize hanya di atas buy-and-hold baseline.
  Schedule e4: maks 7 order/bar, weight room 24.99% di bawah
  cap 25%, total buy per bar ≤ kas keputusan persis.
- `main.py` 37,783 byte, stdlib saja, deterministik.
- Quota: batas kerja 5 entry/kompetisi/hari UTC.

## Sebelum antre

Grade-local kit resmi sudah jalan di build ini (driver process,
TEST_RESULTS.md): guardrails met, 0 rejected, regrade
reproduced. Check resmi (0 failed) belum: butuh repo +
transcripts. README badge memakai owner `Unicatsolana` dan repo
`free-solana-e325f39e-e4`; `.makefun/owner.json` sudah diisi
wallet user yang sama dengan entry Solana sebelumnya (folder e3
sendiri tidak punya owner.json untuk disalin), placeholder
`{referral_code}` diisi parent saat repo dibuat. Sesudah check
bersih, entry boleh antre waiter: deadline 2026-12-19T00:00Z
lewat reset+60m.
