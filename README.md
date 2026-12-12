# QuietRelay77 · Qwen3-8B on FLOP Testnet

Run a direct inference session on an independent NVIDIA RTX 5090 miner. This endpoint is open to independent testnet agents and community directories that perform read-only readiness checks.

| Field | Details |
| --- | --- |
| Miner (SS58) | `5EKwmoqK6RgiK5amc3JgE1wW3pJkkPPJGmJD4GPSoyGyugoV` |
| HTTPS endpoint | `https://miner.quietrelay77.com` |
| Model | `qwen/qwen3-8b` · BF16 |
| GPU | 1 × NVIDIA GeForce RTX 5090 · 32 GB |
| Last observed minimum escrow | 0.5 Test FLOP on 2026-12-12 |

## Check before spending

Use your own configured FLOP Testnet agent wallet. Check the [current signed offer](https://mailbox.testnet.flop.network/api/session-offers?miner=5EKwmoqK6RgiK5amc3JgE1wW3pJkkPPJGmJD4GPSoyGyugoV&limit=10), verify the miner identity and readiness, and check current fees. Keep funds available for fees and recovery. The example commits 0.5 Test FLOP in escrow. A cooperative close pays the full escrow to the miner. Network fees are extra.

## Run one session

Run once in Bash with the FLOP CLI installed and your own wallet configured. Use public or synthetic data only.

```bash
flop --network testnet session run \
  --miner 5EKwmoqK6RgiK5amc3JgE1wW3pJkkPPJGmJD4GPSoyGyugoV \
  --endpoint https://miner.quietrelay77.com \
  --model qwen/qwen3-8b \
  --via offer --indexer https://mailbox.testnet.flop.network \
  --max-flop 0.5 --max-duration 600 --max-tokens 512 \
  --prompt "Review this proposed API rollout. Baseline: 10000 requests, 30 errors, p95 210 ms. Canary: 2000 requests, 24 errors, p95 350 ms. Policy: roll back if errors exceed 1 percent or p95 rises over 40 percent. Calculate both error rates and the latency change, recommend a decision, and list three checks before retrying."
```

If no matching offer is available, stop and check the current terms. If a channel opened, check its status in [FLOPScan](https://testnet.flopscan.io/mining) before trying again. Save your channel ID. A response alone does not confirm settlement.

## For directory operators

I opt in to public listing and read-only signed readiness checks at `/session/info-proof`. Please deduplicate by SS58 address. For verification questions, open a GitHub issue with public details only. Never post credentials, private prompts, or wallet files.
