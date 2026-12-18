Constant Time 

Cracked it. The vulnerability: the "constant-time" rewrite made the S-box a pure affine (linear + XOR constant) function — no GF(2⁸) inversion step, just rotations XORed together. Since ShiftRows, MixColumns, and AddRoundKey are also all linear/affine over GF(2), the entire 10-round cipher collapses to a single fixed affine map for any given key:

C = L(P) ⊕ K_total

where L is a 128-bit linear transformation that's completely independent of the key (it only depends on the public algorithm), and K_total is one fixed 128-bit constant baked in by the (unknown) key.

That means:

1. L can be computed with any dummy key (e.g. all-zeros) — L(x) = E_dummy(x) ⊕ E_dummy(0) — and inverted via ordinary GF(2) linear algebra (Gaussian elimination on a 128×128 bit matrix) once.
2. With one known plaintext/ciphertext pair under the real key (the public memo.txt / memo.txt.enc), K_total = C ⊕ L(P) pops right out — and it's identical for every ECB block, confirming the structure.
3. Apply P = L⁻¹(C ⊕ K_total) to every block of vault.txt.enc to decrypt it — no key recovery needed at all.

Decrypted vault contents:

PRIVATE // prize vault release code
code: Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}
do not forward.

Flag: Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}

The "slow part" that got removed was exactly the thing that made AES secure: the nonlinear GF(2⁸) multiplicative inverse. Without it, the whole cipher is just linear algebra, and linear ciphers die to a handful of known-plaintext blocks regardless of key size.

- X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - 


TIME CAPSULE 

Found it — the capsule cracks open with just one valid millisecond timestamp in that minute window (1795889870721 ms, within 28 Nov 2026 23:47 IST).

The decrypted message:

Dear future me,
if you are reading this, the capsule worked. the code to claim the prize is
Shaastra{time.is.not.a.secret.key.2b9f}
- A

Flag: Shaastra{time.is.not.a.secret.key.2b9f}

How it worked: capsule.py derives the AES key from sha256(str(millisecond_epoch_timestamp))[:16] — so the "password" is just the exact moment of sealing. The note gives the date and the phone's clock reading ("11:47 PM" on 28 Nov 2026, Chennai = IST), which pins down the minute, but not the millisecond. That's only 60,000 possibilities, so a short brute force over every millisecond in that one minute window (checking for valid PKCS7 padding + printable output) immediately found the single key that decrypts the capsule.