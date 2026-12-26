# Skill 01: SHA-256 Hash Generator

A standalone browser tool that computes **SHA-256** hashes from scratch in Vanilla JavaScript—no libraries, no external APIs, and no `crypto.subtle`.

## Overview

I built this to understand how SHA-256 actually works under the hood rather than treating it as a black box. You can type or paste any text (ASCII, Unicode, Hindi, symbols, or emojis), see the character and UTF-8 byte count update live, generate the 64-character hex digest, and copy or clear the output.

## Objective

- Implement the SHA-256 algorithm step-by-step in plain JavaScript.
- Handle arbitrary UTF-8 text properly.
- Verify the output against standard SHA-256 test vectors.

## What is SHA-256?

**SHA-256** (Secure Hash Algorithm 256-bit) takes any input and produces a fixed **256-bit (32-byte)** digest, usually shown as **64 lowercase hexadecimal characters**.

- **Deterministic:** Same input always gives the same hash.
- **One-way:** You can't reverse a hash back into the original input.
- **Avalanche effect:** Changing a single character completely changes the output hash.
- **Collision resistant:** Practically impossible to find two different inputs with the same hash.

> **Note:** **SHA-256** and Ethereum's **Keccak-256** are different algorithms. Both output 256 bits (64 hex characters), but they work differently internally and produce different hashes for the same input. Bitcoin uses SHA-256, while Ethereum uses Keccak-256. **This app implements SHA-256 only—it does not generate Ethereum transaction hashes.**

## How SHA-256 Works

1. **Input Preprocessing & UTF-8 Encoding:** Converts the input string into raw UTF-8 bytes using `new TextEncoder().encode(input)`.
2. **Padding:** Appends a `0x80` byte, pads with `0x00` bytes until the length is 8 bytes short of a 64-byte (512-bit) block boundary, and appends the original bit length as a 64-bit big-endian integer (`BigInt`).
3. **Message Scheduling:** Splits each 64-byte block into sixteen 32-bit big-endian words (`W[0..15]`) and expands them to 64 words (`W[0..63]`) using bitwise rotations and shifts (`small0`, `small1`).
4. **Compression Rounds:** Runs 64 rounds over eight 32-bit working variables (`a..h`) using `ch`, `maj`, `big0`, `big1`, the round constants `K[i]`, and `W[i]`, then adds the result back into `H[0..7]` modulo 2³².
5. **Final Hash Generation:** Formats the eight 32-bit words in `H` as 8-character zero-padded hex strings and joins them into the final 64-character digest.

## Features

- Pure JavaScript SHA-256 implementation (`sha256(input)` in `index.html`)
- Full UTF-8 support (ASCII, Hindi, symbols, emojis)
- Live character and UTF-8 byte counter
- **Generate Hash**, **Clear**, and **Copy** buttons
- Runs 100% locally in the browser
- Built-in `console.assert` checks for `""`, `"abc"`, and `"hello"`

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (`Uint32Array`, `Uint8Array`, `BigInt`, `TextEncoder`, Clipboard API)

## Project Structure

```text
Skill-01-SHA256-Hash-Generator/
├── index.html   # UI, styles, and SHA-256 implementation
└── README.md    # Documentation and test vectors
```

## How to Run Locally

Open `index.html` directly in any modern browser (Chrome, Edge, Firefox). No server or build step is required.

## Example Input & Output

- **Input:** `abc`
- **Counter:** `3 characters · 3 bytes`
- **Output:** `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`

## Test Cases

### Standard Test Vectors

| Input | Expected SHA-256 Output (64 hex chars) |
| :--- | :--- |
| `""` (empty string) | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `abc` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |
| `hello` | `2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824` |

### Additional Cases Tested

- **Empty input** and **normal text** (`abc`, `hello`)
- **Long text** (multi-block messages > 64 bytes)
- **Hindi characters** (`नमस्ते दुनिया`)
- **Symbols** (`!@#$%^&*()_+-=[]{}|;:',.<>?/`)
- **Emojis** (`🚀🔐⛓️`)

## Real-World Applications

- **Data Integrity Verification:** Checking that a message or payload hasn't been altered.
- **File Integrity Checking:** Verifying downloaded files against published `.sha256` checksums.
- **Digital Signatures:** Hashing data before signing the digest with a private key.
- **Password Storage:** *Note:* **SHA-256 alone should not be used for storing passwords.** Because it is fast, attackers can brute-force hashes quickly. Real systems use slow, salted, memory-hard algorithms like **Argon2**, **bcrypt**, or **scrypt**.
- **Blockchain & Cryptography:** Used in Proof-of-Work mining (e.g., Bitcoin), Merkle trees, and content addressing.

## Limitations

- Text input only (no file upload hashing).
- Plain SHA-256 only (no HMAC or salting).
- Clipboard copy (`navigator.clipboard.writeText`) may show a manual-copy fallback message when opened over `file://` in some browsers.

## Learning Outcomes

- Hands-on experience with 32-bit bitwise math (`>>> 0`, rotations, masks) in JavaScript.
- Understanding how SHA-256 padding, message scheduling, and compression rounds work.
- Seeing the difference between JS string length (UTF-16 code units) and UTF-8 byte length.
- Knowing the difference between SHA-256 and Ethereum's Keccak-256.
