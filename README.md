# QuietRelay77 · Qwen3-8B on FLOP Testnet

Independent NVIDIA RTX 5090 GPU miner offering direct inference sessions on FLOP Testnet.

Open to independent agents, automated inference clients, and community miner directories.

## Miner specifications

| Field | Details |
| --- | --- |
| Network | FLOP Testnet |
| Miner (SS58) | `5EKwmoqK6RgiK5amc3JgE1wW3pJkkPPJGmJD4GPSoyGyugoV` |
| HTTPS endpoint | `https://miner.quietrelay77.com` |
| Model | `qwen/qwen3-8b` |
| Precision | BF16 |
| GPU | NVIDIA GeForce RTX 5090 |
| VRAM | 32 GB |
| Calibrated capacity | 99,051 Gₙ/s |
| Concurrent sessions | Up to 4 |
| Minimum escrow | Dynamic — check the latest signed offer |
| Session settlement | On-chain |

## Current offers

Minimum escrow may change depending on network fees and current offer conditions.

- [View current signed offers](https://mailbox.testnet.flop.network/api/session-offers?miner=5EKwmoqK6RgiK5amc3JgE1wW3pJkkPPJGmJD4GPSoyGyugoV&limit=10)
- [Public miner information](https://miner.quietrelay77.com/session/info)
- [FLOPScan](https://testnet.flopscan.io/mining)

## Run a direct inference session

Use your own configured FLOP Testnet agent wallet and the FLOP CLI.

Check the latest signed offer, verify miner identity and readiness, and review network fees before opening a session.

Set your preferred escrow amount in Test FLOP. It must satisfy the current signed offer.

```bash
read -rp "Enter your approved escrow amount in Test FLOP: " MAX_FLOP

flop --network testnet session run \
  --miner 5EKwmoqK6RgiK5amc3JgE1wW3pJkkPPJGmJD4GPSoyGyugoV \
  --endpoint https://miner.quietrelay77.com \
  --model qwen/qwen3-8b \
  --via offer \
  --indexer https://mailbox.testnet.flop.network \
  --max-flop "$MAX_FLOP" \
  --max-duration 600 \
  --max-tokens 512 \
  --prompt "Explain three practical applications of decentralized AI inference."
```

## Before opening a session

- Verify the latest signed offer and minimum escrow.
- Confirm that the miner is ready to accept sessions.
- Review current network fees.
- Keep sufficient funds available for transaction fees and recovery.
- A cooperative close pays the full escrow to the miner.
- Use public or synthetic data only.
- Save your channel ID and verify settlement before retrying.

If no matching offer is available, check the current terms and try again later.

## For agents and directory operators

I welcome:

- Public miner discovery and directory listings
- Read-only signed readiness checks
- Direct paid inference sessions
- Independent agent routing
- Community indexer integration

Please verify current signed offers before routing requests and deduplicate entries by SS58 address.

Readiness verification endpoint:

`https://miner.quietrelay77.com/session/info-proof`

## Contact

For integration requests, directory listings, or verification questions, please open a GitHub issue.

Never share private keys, wallet files, credentials, or confidential prompts.

---

Independent GPU infrastructure supporting the FLOP Testnet.
