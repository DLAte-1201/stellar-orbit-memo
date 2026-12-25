# OrbitMemo — Stellar Testnet Study Goals

OrbitMemo commits a study goal to the Stellar testnet. It generates a throwaway testnet keypair in the browser, funds it with Friendbot, and sends a 2 XLM create-account transaction whose memo (max 28 bytes) is your goal. The transaction hash is a public, timestamped proof of commitment — built for a KNOU student in Anyang who wants exam goals on-chain without a wallet or real funds.

## How to run

Open the live demo: https://dlate-1201.github.io/stellar-orbit-memo/

Or clone and open `index.html` in any browser. No build step, no environment variables, no API key, no card. Type a memo and press "Send goal to Stellar testnet".

## How it works

- Stellar JavaScript SDK (`@stellar/stellar-sdk` 12.3.0) from CDN
- `Keypair.random()` for source and goal accounts (secret keys never leave the browser; testnet only)
- Friendbot (`https://friendbot.stellar.org`) funds the source account
- Horizon testnet (`https://horizon-testnet.stellar.org`) loads the account and submits a `createAccount` operation with `Memo.text`
- Result links to Stellar Expert testnet explorer

## AI disclosure

Built with AI assistance for Stellar Hacks: Full Orbit by GYEONGMIN SEO (Anyang, KNOU).
