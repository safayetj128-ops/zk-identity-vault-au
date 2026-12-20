# Zero-Knowledge Identity Vault — Australia Edition

An interactive, browser-based prototype demonstrating how Australian businesses, banks, and government agencies can verify identity claims (e.g., `18+` or valid credential) **without storing raw personal data (PII)**.

## Live Demo
👉 **Try it live:** https://safayetj128-ops.github.io/zk-identity-vault-au/

## How It Works
- **Local Vault (Prover):** Keeps sensitive fields (name, DOB, driver's licence number) strictly inside the user's browser/wallet.
- **SHA-256 Proof Generation:** Uses the built-in **Web Crypto API (SHA-256)** with a random salt and session nonce to generate a verification proof token locally.
- **Zero-Storage Verifier:** The receiving database stores only the verification status and cryptographic proof—never the user's raw ID documents.
- **Hacker Breach Simulation:** Click **Simulate Hacker Breach** in the demo to see that dumping the verifier's database exposes zero usable personal data.

## Context
Built as an open-source public prototype aligned with data-minimization principles for Australia's expanding Digital ID ecosystem (AGDIS) and local sectors (retail, real estate, banking, and mining/METS).

> **Note:** This is an educational/demonstration prototype illustrating data minimization and SHA-256 commitment flows, not a production-accredited identity provider.

## License
Released under the **MIT License** — free to inspect, test, and build upon.
