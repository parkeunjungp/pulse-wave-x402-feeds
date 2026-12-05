# Pulse Wave x402 Feeds (XAU/USD & BTC/USD)

Machine-readable Elliott Wave directional bias, key structural levels, and conditional AI execution feeds served over the **x402 v2** protocol (`0.01 USDC` per request on **Base** `eip155:8453` and **Solana** `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`).

## Active x402 Feeds

### 1. Pulse Wave Gold (XAU/USD)
- **x402scan Listing:** `https://www.x402scan.com` (Pulse Wave Gold / `pulse-wave-gold`)
- **Base Worker URL:** `https://pulse-wave-gold.eunjung908070.workers.dev`
- **Endpoints:** `GET /weekly`, `GET /h4`
- **Focus:** Weekly (`1W`) and 4-Hour (`4H`) XAU/USD wave bias, support/resistance zones, and invalidation levels.

### 2. Pulse Wave BTC (BTC/USD)
- **x402scan Listing:** `https://www.x402scan.com/server/0be137c8-f0b2-4970-bbad-4959b97b36d1`
- **Base Worker URL:** `https://pulse-wave-btc.eunjung908070.workers.dev`
- **Endpoints:** `GET /weekly`, `GET /h4`
- **Focus:** Weekly (`1W`) directional wave structure (`$34,000-$34,320` primary support zone) and 4-Hour (`4H`) momentum/breakdown triggers (`$40,000` level), anchored to `America/New_York`.

## Protocol & Payment Flow
1. Send a `GET` request to `/weekly` or `/h4` on either service.
2. Unpaid requests receive HTTP `402 Payment Required` with x402 v2 payment details (`0.01 USDC` on Base or Solana) and OpenAPI/schema metadata.
3. Retry with a valid payment signature header (`PAYMENT-SIGNATURE` or `X-PAYMENT`) to receive the JSON feed payload.
