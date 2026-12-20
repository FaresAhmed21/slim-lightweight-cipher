# SLIM Lightweight Block Cipher

A Python implementation of a SLIM-style lightweight block cipher: a 16-round Feistel cipher on 16-bit blocks with a small key schedule, built for a CSE461 Computer Security team project (3 members).

Lightweight ciphers are the ones that fit where a full-strength algorithm does not: RFID tags, IoT sensors, wearables, health monitoring devices. They trade the heavy machinery of a standard block cipher for cheap operations (XOR, table lookups, bit permutations) while still producing confusion and diffusion.

## The problem

The brief was to implement SLIM - a lightweight block cipher designed for the Internet of Health Things - in Python, and to show it encrypting and decrypting ordinary text, not just binary test vectors. Input had to be usable by a person typing a message, and the round trip had to return the exact original text.

## How the cipher works

- **Block size:** 16 bits, split into an 8-bit left and 8-bit right half.
- **Rounds:** 16, in a Feistel structure, so the same round function serves encryption and decryption.
- **Round function:** XOR with the round key, then an S-box substitution, then a P-box permutation.
- **S-box:** each 8-bit half is cut into four 2-bit chunks and each chunk is substituted through the table `[1, 0, 3, 2]`, then the chunks are recombined.
- **P-box:** the byte is expanded to its 8 bits and permuted with the table `[5, 6, 7, 2, 3, 1, 4, 0]`, following the course lab sheet.
- **Key schedule:** the secret key is held as a 32-bit state; each round rotates that state, mixes in a round constant, and derives an 8-bit round key from it.
- **Decryption:** the same Feistel rounds with the round keys applied in reverse order.

## Plaintext handling

The program takes plaintext as text and a secret key from the user. The message is encoded as UTF-8, prefixed with a 2-byte length field, split into 16-bit blocks, and zero-padded when the last block is short. After decryption the stored length is used to strip the padding and recover the exact original message.

## Files

```
slim_cipher.py                        The implementation
docs/CSE461-slim-report.pdf           Project report (algorithm, design, test cases)
```

## Running it

```
python3 slim_cipher.py
```

The program opens a small menu:

1. Encrypt and decrypt a plaintext message - it asks for the message and a secret key, prints the plaintext blocks, the ciphertext blocks in hex, the recovered plaintext, and whether decryption matched.
2. Run the sample test cases and print their ciphertexts and recovered plaintexts.
3. Exit.

No dependencies beyond the Python standard library.

## Test vectors

| Plaintext | Key | Ciphertext (hex) | Recovered |
| --- | --- | --- | --- |
| `HELLO` | `health` | `14F0 5498 58D8 11BA` | `HELLO` |
| `CSE461` | `cse461` | `42EC 179F 70B3 75C0` | `CSE461` |
| `12345` | `slim` | `FD62 CA49 C94D F852` | `12345` |
| `IoHT security!` | `security` | `7CB7 18D2 268D 01EA 11BF 05BE 06A1 5384` | `IoHT security!` |
| `CSE461! 123` | `secret` | `14B7 4C81 2BAD 2EDE 3AD8 28DA 1AC2` | `CSE461! 123` |

## Result

Every test case decrypts back to exactly the plaintext it started from, for letters, digits, symbols and spaces alike, which confirms the encryption and decryption paths are inverse operations of each other.

## Status

Coursework from CSE461 Computer Security, a team project of 3 members. This is an educational implementation of the course brief, not a cipher to protect real data with.
