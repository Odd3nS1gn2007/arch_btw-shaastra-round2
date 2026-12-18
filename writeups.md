# Shaastra CTF – Challenge Writeups

## 1. Bananino

### Challenge Overview
The challenge provided a stripped 64-bit ELF executable. The objective was to understand its input validation logic and identify the correct key required to make the program reveal the flag.

### Solution Steps

1. **Identify the binary**
   - Inspected the provided executable.
   - Confirmed that it was a 64-bit ELF binary.
   - Noted that the binary was stripped, meaning normal function names and debugging symbols were unavailable.

2. **Analyze the input validation**
   - Examined the executable's validation logic.
   - Identified that the expected input was a 12-character string.
   - The accepted characters were uppercase letters and digits.
   - The validation also involved equations between adjacent character pairs.

3. **Understand the XOR operation**
   - Found that the validation logic used XOR with the constant `0x09`.
   - Used this constraint along with the character-pair conditions to understand the expected key.

4. **Recover the key**
   - Reconstructed the valid input from the validation constraints.
   - The recovered key was:

   ```text
   R3V3RS3M4NGO
   ```

5. **Retrieve the flag**
   - Supplied the recovered key to the executable.
   - The validation succeeded, and the program revealed the flag.

### Key Takeaways
- Stripped binaries can still be analyzed through disassembly and program behavior.
- Input validation often reveals the conditions needed to reconstruct a secret key.
- XOR constraints can be reversed because XOR is a reversible operation.

---

## 2. Crypto – Quorum

### Challenge Overview
The challenge involved a secret-sharing system based on Shamir Secret Sharing. The objective was to recover the original encryption key using the available share information and decrypt the protected vault.

### Solution Steps

1. **Inspect the challenge files**
   - Extracted and examined the provided challenge archive.
   - Identified the secret-sharing data and the encrypted vault.
   - Studied how the shares were generated and what information was available.

2. **Identify the cryptographic scheme**
   - Recognized that the challenge used Shamir Secret Sharing.
   - The scheme was configured as a 3-of-5 threshold system.
   - This meant that three valid shares were sufficient to reconstruct the secret.

3. **Understand the finite field**
   - Identified that the shares operated over \(GF(2^8)\).
   - The field used the AES irreducible polynomial.
   - Each byte of the secret was handled as an element of this finite field.

4. **Use the available share information**
   - Focused on the known shares associated with Meera and Kabir.
   - Their corresponding x-coordinates were:
     - Meera: \(x=2\)
     - Kabir: \(x=5\)
   - Used the known information to constrain the possible polynomial coefficients.

5. **Apply the coefficient constraints**
   - The challenge imposed a nonzero-coefficient condition on each byte.
   - Enumerated the valid possibilities under these constraints.
   - The initial constraints left **1,080 possible deals**.

6. **Intersect the constraints**
   - Combined the information from the available shares.
   - Eliminated candidates that did not satisfy all the conditions.
   - Continued until a unique 32-byte encryption key remained.

7. **Recover the encryption key**

   The recovered key was:

   ```text
   26974403911edd1dd5a2bbbe529716838a31412a8ecc058df622e15d4d327a23
   ```

8. **Decrypt the vault**
   - Used the recovered 32-byte key to decrypt the encrypted vault.
   - Retrieved the plaintext contents.
   - The decrypted content contained the challenge flag.

### Key Takeaways
- Shamir Secret Sharing distributes a secret using polynomial interpolation over a finite field.
- A 3-of-5 threshold means that three valid shares can reconstruct the secret.
- Finite-field arithmetic differs from ordinary integer arithmetic.
- Additional constraints can significantly reduce the number of possible secret-sharing configurations.
- Combining independent constraints can reveal a unique encryption key.

---

## Final Summary

| Challenge | Main Technique | Important Finding |
|---|---|---|
| Bananino | ELF reverse engineering | Key: `R3V3RS3M4NGO` |
| Crypto – Quorum | Shamir Secret Sharing | Recovered a unique 32-byte key |

Both challenges were solved by analyzing the underlying implementation rather than guessing the final answers.