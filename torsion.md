# Torsion

- **Category:** Misc (Reverse Engineering / Esoteric Languages)
- **Event:** Shaastra CTF
- **Solves / Points:** 8 solves / 378 points
- **Flag:** `Shaastra{s3lf_r3wr1t1ng_0pc0d3s}`

## Challenge Description
> A flag checker written in Befunge-93, running on an 80x25 torus. The reference interpreter is included.  
> `python3 befunge.py torsion.bf`, type your guess, press Enter. It says `Correct!` or `Nope`.  
> Patching it is up to you. It might not like that.  
> Flag format: `Shaastra{...}` (case-sensitive)

## Summary
`torsion.bf` is a self-modifying Befunge-93 flag checker that reads a 32-character input, applies 4 in-place reversible passes (128 steps total) modulo 251 while rewriting its own opcodes on each step, and compares the result against 32 target bytes stored in the playfield. Because the multiplier is never a multiple of 251 and the running state is input-independent, every step can be inverted backwards to recover the flag.

## Analysis

### 1. Input & Target Encoding
- The program reads 32 characters into **row 1** of the 80×25 grid.
- The target output is stored as 32 bytes encoded as letter pairs across **rows 2–3**, using `A`–`P` as nibbles:
  $$\text{byte} = 16 \cdot \text{hi} + \text{lo}$$

### 2. Transformation Loop (128 Steps)
- The checker runs **4 in-place passes** over the 32 bytes (4 × 32 = 128 steps).
- On each step, the byte at position `k` is updated using its two neighbouring bytes and a running state, all **mod 251**.
- The running state is completely **independent of the input**—it is identical for every run.
- Each step also reads a character directly from the program text itself (**rows 6, 7, and 9**), effectively using the source code as a lookup table.

### 3. Self-Modifying Code (Anti-Patching)
- On every step, the program modifies its own code at two coordinates:
  - `(8, 10)`: rewrites a digit, setting the **multiplier** for the next step.
  - `(4, 11)`: rewrites a `+`/`-` instruction, setting the **operator** for the next step.
- Because the program relies on both its own bytes as a lookup table and live self-modification, patching the checker breaks its logic.

## Solution
Since the transformation is bijective at every step:
1. Extract the 32 target bytes from rows 2–3 (`16 * hi + lo`).
2. Precompute or replay the input-independent running state across all 128 steps.
3. Because the multiplier is never a multiple of 251, it always has a modular inverse mod 251.
4. Invert the 128 steps in reverse order (from step 128 down to step 1), pulling each step's multiplier and operator from the neighbouring byte (mirroring the self-modifying behavior at `(8, 10)` and `(4, 11)`).
5. Verify the recovered string against the reference interpreter:
   ```bash
   python3 befunge.py torsion.bf
   # Input: Shaastra{s3lf_r3wr1t1ng_0pc0d3s}
   # Output: Correct!