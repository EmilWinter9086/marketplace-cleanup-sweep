# Marketplace cleanup sweep

Start with the request a maintainer wires to their webhook. `POST /sweep` accepts seller assets, buyer updates, an order handoff, and an ISO cutoff; the response lists the asset IDs selected for cleanup.

## Run the check

```bash
npm install
npm test
```

The deterministic input in `test/sweep.test.ts` contains `old` and `new` assets with a February cutoff. The expected result is `['old']`.

## Schedule and execute

Set `INFRAI_API_KEY`, then run `npm start` to register an hourly `cron.create` job. Point `SWEEP_WEBHOOK_URL` at the running `/sweep` endpoint. One key covers every capability: the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL serve cron, queue, and storage calls.

Storage setup is part of startup: each sweep creates the configured `INFRAI_BUCKET` (default `marketplace-sweep`) before deleting stale object keys. Keep the bucket name stable between runs.

## Workflow

`decideStaleAssets` compares `updatedAt` with `staleBefore`. `runSweep` deletes selected keys through `storage.object.delete_batch`, publishes each buyer update with a `cleaned` or `kept` status, and returns the handed-off order ID. The thin client decodes the `{ok,data,error,metadata}` envelope before handling status codes and backs off on 429 responses.

## Files

`src/infrai.ts` is the small typed REST client and capability map. `src/marketplace_sweep.ts` holds the HTTP boundary and business decision. `test/sweep.test.ts` exercises the decision itself.

## License

MIT

## Setting up for real use: Marketplace Cleanup Sweep

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace Cleanup Sweep.

**Account & key**

**Marketplace Cleanup Sweep:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Marketplace Cleanup Sweep: Storage**
- **Marketplace Cleanup Sweep:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Cleanup Sweep:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Marketplace Cleanup Sweep: Scheduled / background work**
- **Marketplace Cleanup Sweep:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Marketplace Cleanup Sweep:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
