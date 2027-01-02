# Skill 03: Merkle Tree for Transactions

A standalone browser application that builds a **SHA-256 Merkle Tree** from a list of transactions, visualizes every level of the tree, and generates/verifies **Merkle inclusion proofs**—implemented in pure Vanilla JavaScript with zero external dependencies.

## Overview

Blockchains use Merkle Trees to summarize all transactions in a block into a single fixed-size **Merkle Root**. This lets light clients verify whether a specific transaction is included in a block without downloading every transaction.

I built this to implement the full Merkle Tree construction and proof-verification flow from scratch, paired with an interactive visual tree.

## How It Works

1. **Leaf Hashing (Level 0):** Each transaction string is hashed with `sha256(tx)` to produce its 64-character hex leaf hash.
2. **Odd-Node Handling:** If a level has an odd number of nodes (greater than 1), the last node is duplicated (marked with a `DUP` badge in the UI) so every node has a pair.
3. **Pairwise Parent Hashing:** Adjacent pairs `(left, right)` are concatenated and hashed as `sha256(left.hash + right.hash)` to form the next level up.
4. **Merkle Root:** Repeating this bottom-up produces a single 64-character **Merkle Root** at the top of the tree.
5. **Merkle Proof & Verification:** Clicking any leaf node highlights its sibling hashes (`Proof Sibling`) and the computed path up to the root (`Computed Path`), then verifies that re-hashing along the proof matches the Merkle Root.

## Features

- Pure JavaScript `buildMerkleTree()`, `getMerkleProof()`, and `verifyMerkleProof()` using a self-contained FIPS 180-4 `sha256()` implementation
- Dynamic transaction list (add, edit, remove, clear, or load a 5-transaction odd sample)
- Interactive SVG + HTML tree visualization showing Root, Internal Nodes, Leaves, and `DUP` nodes
- Click-to-inspect Merkle Proof path highlighting and step-by-step verification
- One-click **Copy Root** button
- Runs 100% locally in the browser

## Technologies Used

- HTML5
- CSS3 (Grid, Flexbox, SVG edges)
- Vanilla JavaScript (ES6+, `Uint32Array`, `Uint8Array`, `BigInt`, `TextEncoder`, Clipboard API)

## Project Structure

```text
Skill-03-Merkle-Tree-Generator/
├── index.html   # UI, SVG tree visualization, SHA-256 & Merkle Tree logic
└── README.md    # Documentation
```

## How to Run Locally

Open `index.html` directly in any modern browser. No server, build step, or external packages are required.

## Real-World Applications

- **SPV / Light Clients:** Verifying a transaction's inclusion in a block using only the block header (Merkle Root) and a small logarithmic proof.
- **Data Synchronization:** Efficiently detecting which chunks of a large dataset differ between peers.
- **Airdrops & Allowlists:** Proving an address is part of a large set on-chain by submitting only a Merkle proof.

## Limitations

- Uses single `SHA-256` on UTF-8 transaction strings (Bitcoin block headers use double `SHA-256` on raw serialized transactions; Ethereum uses Keccak-256 / Merkle Patricia Trie).
- Very large transaction lists will require horizontal scrolling in the tree viewport.
