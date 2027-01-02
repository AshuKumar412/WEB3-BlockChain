# Skill 02: Block Validation & Hash Linking

A standalone browser application that demonstrates how a blockchain validates each new block by checking its `previousHash` reference and cryptographic hash integrity using pure Vanilla JavaScript.

## Overview

In a blockchain, blocks are chained together because every block stores the hash of the block before it. If someone tampers with an older block—or if a new block points to the wrong `previousHash`—chain validation catches the break immediately.

I built this to implement and test `validateBlock()` and `validateChain()` from scratch, with an interactive UI to tamper with blocks and watch the link validation fail in real time.

## How Block Validation Works

1. **Genesis Block (`#0`):** Must have `index === 0`, `previousHash === "0".repeat(64)`, and a valid `hash` matching `calculateBlockHash(block)`.
2. **Index Continuity:** Every subsequent block must satisfy `currentBlock.index === previousBlock.index + 1`.
3. **Previous Hash Reference:** Every block `i >= 1` must satisfy `currentBlock.previousHash === previousBlock.hash`.
4. **Hash Integrity:** Each block's stored `hash` must equal `SHA-256(index | timestamp | data | previousHash | nonce)`. Even if an attacker tampers with a block and recalculates its `hash`, the next block's `previousHash` will no longer match.

## Features

- Pure JavaScript `createBlock()`, `addNewBlock()`, `validateBlock()`, and `validateChain()`
- Self-contained FIPS 180-4 `sha256()` implementation (zero external libraries or APIs)
- Visual chain of blocks with live link connectors (`previousHash matches Block #N hash` vs `BROKEN LINK`)
- Inline editing for block `data` and `previousHash`, plus **Tamper Data** and **Recalculate Hash** buttons to test how chain immutability works
- Runs 100% locally in the browser

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (ES6+, `Uint32Array`, `Uint8Array`, `BigInt`, `TextEncoder`)

## Project Structure

```text
Skill-02-Block-Validation/
├── index.html   # UI, SHA-256 & block validation logic
└── README.md    # Documentation
```

## How to Run Locally

Open `index.html` directly in any modern browser. No server or build step is required.

## Real-World Applications

- **Tamper-Evident Ledgers:** Ensuring historical records cannot be silently modified without invalidating every subsequent block.
- **Node Synchronization:** Verifying incoming blocks from peers before appending them to the local chain.
- **Audit Trails:** Detecting broken links or corrupted records in append-only logs.

## Limitations

- Single-node in-memory chain (no peer-to-peer networking or consensus mechanism like Proof of Work).
- Uses single `SHA-256` on a string payload for clarity rather than binary block headers.
