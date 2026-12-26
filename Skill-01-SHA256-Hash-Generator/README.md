# Skill 01: SHA-256 Hash Generator

A standalone, zero-dependency web application that computes **SHA-256** cryptographic hashes entirely in the browser using a manual, from-scratch JavaScript implementation of the SHA-256 specification (FIPS 180-4).

---

## Overview

This project implements the SHA-256 (Secure Hash Algorithm 256-bit) hashing algorithm directly in client-side JavaScript without relying on external libraries, backend APIs, or `crypto.subtle`. Users can enter arbitrary text (including ASCII, Unicode, symbols, and emojis), inspect live character and UTF-8 byte counts, generate a 64-character hexadecimal digest, and copy or clear the result.

---

## Objective

- Understand how a cryptographic hash function transforms arbitrary-length input into a fixed-length 256-bit digest.
- Implement SHA-256 step-by-step—from UTF-8 encoding and bit padding to message scheduling and 64 compression rounds—using pure JavaScript.
- Verify correctness against standard NIST/FIPS SHA-256 test vectors.

---

## What is SHA-256?

**SHA-256** (Secure Hash Algorithm 256-bit) is a member of the SHA-2 family of cryptographic hash functions designed by the NSA and standardized by NIST (FIPS 180-4). It takes an input message of arbitrary length and produces a deterministic, fixed-size **256-bit (32-byte)** digest, commonly represented as **64 lowercase hexadecimal characters**.

Key properties of SHA-256:
- **Deterministic:** The same input always produces the exact same hash.
- **Pre-image resistant:** Computationally infeasible to recover the original input from its hash.
- **Avalanche effect:** Changing a single bit or character in the input drastically changes the resulting hash.
- **Collision resistant:** Computationally infeasible to find two distinct inputs that produce the same hash.

> **Important Note on Blockchain Algorithms:**
> **SHA-256** and Ethereum's **Keccak-256** are **different cryptographic algorithms**. While both produce 256-bit (64-hex-character) digests, they use completely different internal structures (Merkle–Damgård construction in SHA-256 vs. sponge construction in Keccak-256) and produce different outputs for the same input. Bitcoin uses SHA-256 (specifically double SHA-256 for block headers and transaction IDs), whereas Ethereum uses Keccak-256. **This application implements SHA-256 only and does not generate Ethereum transaction hashes.**

---

## How SHA-256 Works

The implementation in `index.html` follows the standard SHA-256 pipeline:

### 1. Input Preprocessing & UTF-8 Encoding
The input string is converted into a sequence of raw bytes using `new TextEncoder().encode(input)`. This ensures arbitrary Unicode characters—including multi-byte scripts (e.g., Hindi) and emojis—are consistently represented as UTF-8 byte arrays.

### 2. Padding
SHA-256 processes data in **512-bit (64-byte)** blocks. To ensure the message length is a multiple of 64 bytes:
- A single `1` bit followed by seven `0` bits (`0x80` byte) is appended immediately after the message bytes.
- Zero bytes (`0x00`) are added until the length is 8 bytes shy of a 64-byte boundary (`length ≡ 56 mod 64`).
- The original message length in **bits** (calculated using `BigInt(bytes.length) * 8n`) is appended as a **64-bit big-endian integer** in the final 8 bytes.

### 3. Message Scheduling
For each 64-byte (512-bit) chunk:
- The chunk is split into sixteen 32-bit big-endian words: `W[0]` through `W[15]`.
- These are expanded into 64 words (`W[0]` through `W[63]`) using bitwise rotations, right shifts, and XOR operations (`small0` / $\sigma_0$ and `small1` / $\sigma_1$):
  ```text
  W[i] = small1(W[i-2]) + W[i-7] + small0(W[i-15]) + W[i-16]   (mod 2^32)
  ```

### 4. Compression Rounds
Eight 32-bit working variables (`a, b, c, d, e, f, g, h`) are initialized from the current hash state `H[0..7]` (starting with the standard fractional-square-root constants `INITIAL`).
Over **64 rounds**, each round combines:
- Bitwise functions `ch` (Choose) and `maj` (Majority)
- Sigma functions `big0` ($\Sigma_0$) and `big1` ($\Sigma_1$)
- Round constant `K[i]` (first 32 bits of the fractional parts of the cube roots of the first 64 primes)
- Message schedule word `W[i]`

After all 64 rounds, `a..h` are added back to `H[0..7]` modulo $2^{32}$ (`>>> 0`).

### 5. Final Hash Generation
Once all 512-bit blocks have been processed, the eight 32-bit words in `H` are converted to 8-character zero-padded lowercase hexadecimal strings and concatenated to form the final **64-character** SHA-256 digest.

---

## Features

- **Pure, From-Scratch SHA-256:** Manual implementation in Vanilla JavaScript (`sha256(input)`), with no external libraries or APIs.
- **Full UTF-8 Support:** Handles ASCII, empty input, long text, accented characters, Hindi/Devanagari script, symbols, and emojis via `TextEncoder`.
- **Live Character & Byte Counter:** Displays both UTF-16 code unit count (`characters`) and UTF-8 `bytes` in real time as you type.
- **Interactive Controls:**
  - **Generate Hash:** Computes and displays the 64-character hex digest.
  - **Clear:** Resets the input, counter, output placeholder, and status message.
  - **Copy:** Copies the generated digest to the clipboard using `navigator.clipboard.writeText` with graceful fallback feedback.
- **100% Local Execution:** All computation runs locally in the user's browser.
- **Built-in Self-Tests:** Includes `console.assert` checks on page load for standard test vectors (`""`, `"abc"`, `"hello"`).

---

## Technologies Used

- **HTML5** — Semantic structure (`header`, `main`, `footer`, form controls)
- **CSS3** — Clean, responsive layout with monospace hash display
- **Vanilla JavaScript (ES6+)** — `Uint32Array`, `Uint8Array`, `BigInt`, `TextEncoder`, Clipboard API

---

## Project Structure

```text
Skill-01-SHA256-Hash-Generator/
├── index.html   # Complete standalone application (UI, styles, and SHA-256 logic)
└── README.md    # Technical documentation and test vectors
```

---

## How to Run Locally

No installation, build step, or server is required:

1. Navigate to `Skill-01-SHA256-Hash-Generator/`.
2. Double-click `index.html` (or open it via **File → Open File...** in any modern web browser such as Chrome, Edge, or Firefox).
3. Type or paste any text into the input box and click **Generate Hash**.

---

## Example Input and Output

- **Input:** `abc`
- **Character / Byte Count:** `3 characters · 3 bytes`
- **SHA-256 Output:**
  ```text
  ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
  ```

---

## Test Cases & Standard Test Vectors

### Standard Test Vectors

| Input | UTF-8 Bytes | Expected SHA-256 Digest (64 hex chars) |
| :--- | :---: | :--- |
| `""` (empty string) | 0 | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `abc` | 3 | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |
| `hello` | 5 | `2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824` |

### Additional Edge-Case Test Inputs

| Category | Example Input | Purpose |
| :--- | :--- | :--- |
| Long text | Multi-block string (> 64 bytes) | Verifies multi-block padding and chaining across 512-bit chunks |
| Hindi (UTF-8) | `नमस्ते दुनिया` | Verifies multi-byte UTF-8 encoding (`TextEncoder`) |
| Symbols | `!@#$%^&*()_+-=[]{}|;:',.<>?/` | Verifies special ASCII symbol handling |
| Emojis (4-byte UTF-8) | `🚀🔐⛓️` | Verifies 4-byte UTF-8 sequences and surrogate pairs |

---

## Real-World Applications

- **Data Integrity Verification:** Comparing a computed hash against a published checksum to confirm data has not been corrupted or altered in transit.
- **File Integrity Checking:** Verifying downloaded software packages, ISO images, and release artifacts using `.sha256` checksums.
- **Digital Signatures:** Serving as the hashing step before signing a digest with an asymmetric private key (e.g., ECDSA or RSA).
- **Password-Storage Systems:** *Important:* **SHA-256 alone is NOT recommended for password storage.** Because SHA-256 is designed to be fast, attackers can brute-force unsalted or fast hashes using GPUs/ASICs. Production systems should use dedicated, memory-hard, salted password hashing algorithms such as **Argon2id**, **bcrypt**, or **scrypt**.
- **Blockchain and Cryptographic Applications:** Used in Proof-of-Work mining (e.g., Bitcoin), Merkle trees, commitment schemes, and content-addressed identifiers.

---

## Limitations

- **Text-only input:** Accepts text via `<textarea>` rather than binary file uploads.
- **No HMAC / Salt / Keyed hashing:** Implements plain SHA-256 only.
- **Not suitable for password hashing:** Fast general-purpose hashes lack work-factor/memory-hardness protections.
- **Clipboard API context:** `navigator.clipboard.writeText()` may require a secure context (`https://` or `localhost`) in some browsers; when opened via `file://`, the app displays a fallback message if clipboard access is restricted.
- **Algorithm scope:** Implements SHA-256 only (not SHA-512, SHA-3, or Ethereum's Keccak-256).

---

## Learning Outcomes

- Practical understanding of bitwise operations (`>>>`, `<<`, `&`, `^`, `~`) and 32-bit unsigned arithmetic (`>>> 0`) in JavaScript.
- Deep understanding of FIPS 180-4 SHA-256 padding, message scheduling, and compression rounds.
- Awareness of how UTF-8 byte length differs from JavaScript string `.length` for multi-byte characters and emojis.
- Clear distinction between SHA-256 and Ethereum's Keccak-256 in Web3 ecosystems.
