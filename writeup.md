# Laggy Tetris — Solution Writeup

**Challenge:** Shaastra CTF "web/Laggy Tetris" (417 pts)
**Cabinet:** http://34.100.195.217:8081
**Flag:** `Shaastra{n3v3r_g0nn4_g1v3_y0u_4n_I_p13c3}`

## The game

The server (`server/src/main.rs` + `engine/src/lib.rs`) implements a deterministic Tetris:

- Seed = HMAC(token_secret, `"seed|" + nonce + "." + issued_ms`) — 128 bits, secret.
- Piece stream: **xorshift128+** (Vigna), 7-bag randomizer.
- Goal: clear **50 lines** within **15 windows** of 2 seconds each (`MAX_ACTIONS_PER_WINDOW = 64`).
- A garbage row with one random hole is pushed every 2nd window.
- You never see the board live: each window is a string of actions (`L R X Z D H`) replayed
  from the seed, so a winning run must be planned blind.

## The vulnerability

`/api/start` returns a "high-score table":

```rust
let scores: Vec<u64> = (0..LEAKED_SCORES).map(|_| rng.next() >> 12).collect();
```

That is the **top 52 bits of the first 4 outputs of the xorshift128+ stream** — 208 bits of
output from a 128-bit state. The xorshift128+ transition is GF(2)-linear (shifts/xors);
only the 64-bit additions in the output `s1' + s0` introduce carries, so the truncated
outputs can be inverted with a SAT/SMT solver.

## The attack

1. **State recovery** (`recover_sat.py`): hand-bitblast 4 rounds of `next()` into CNF
   (shift/xor = wire ops, addition = ripple-carry with majority gates), pin the 52 known
   bits per output, solve with CaDiCaL. Solves in **~0.01–0.06 s** (z3 also works: 5–20 s).
   The 128-bit pre-state is verified by regenerating the 42-piece opening `deal` byte-exact.

2. **Plan everything offline** (`planner.c`): an exact C transcription of the Rust engine
   (SRS kicks, 7-bag, garbage holes — all driven by the recovered RNG) plus a beam search:
   - state = board + RNG + queue + current piece + window/act counters;
   - transitions = minimal-action placements (BFS over L/R/X/Z with kick tables) + `H`,
     with forced window closes when the 64-action budget is exhausted;
   - evaluation = lines cleared, landing height, holes, aggregate height, bumpiness,
     row/column transitions, wells, action cost;
   - beam width 1600 finds a 50-line win in ~5–10 s.

3. **Verify** (`crosscheck.py`, `engine.py`): the C engine was first cross-checked against an
   independent Python transcription of the Rust engine on 120 random seeds/sequences
   (120/120 exact board match). The winning plan is re-simulated in Python before submission.

4. **Submit** (`solve.py`): windows are uploaded in chunks (the server only accepts window
   *k* once `k*2s - 500ms` has elapsed), and after each chunk the server's returned board /
   current piece / counters are diffed against the local simulation. On the live run:
   chunk 1 (4 windows) matched exactly (22 lines), then all 9 windows → `status: "won"`.

   Live run: 117 pieces locked, 4 garbage rows absorbed, 538 actions across 9 windows —
   finished ~19 s after `/api/start`, well inside the 45 s session lifetime.

## Result

```
[*] state recovered: s0=0xbc14749a5a746b85 s1=0x7feae26790eb918a
[*] planner: WIN lines=50 windows=8 pieces=117 garbage=4 acts=538
[*] chunk 1..4 verified (rtt 0.18s) lines=22
[*] status=WON after 9 windows
[*] FLAG: Shaastra{n3v3r_g0nn4_g1v3_y0u_4n_I_p13c3}
```

## Files

| File | Purpose |
| --- | --- |
| `engine.py` | Exact Python transcription of `engine/src/lib.rs` (with Rust test vectors) |
| `recover_sat.py` | xorshift128+ state recovery from 4 truncated outputs (SAT/CaDiCaL) |
| `recover.py` | z3 fallback for state recovery |
| `planner.c` | Beam-search planner with full engine transcription (`gcc -O2 -o planner planner.c`) |
| `crosscheck.py` | C-vs-Python engine differential test |
| `solve.py` | Orchestrator: start → recover → plan → verify → chunked submit → flag |
| `solve_log.txt` | Transcript of the winning live run |
