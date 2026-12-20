# ytdb Research Kit (Open-Core + Pro)

Zero-dependency local YouTube research engine built on Node's native `node:sqlite` FTS5. Index transcripts locally, jump to exact timestamps in milliseconds, and upgrade to **Pro** only when you need multi-channel sweeps, Map-Reduce synthesis schemas, FX normalization, bilingual digest packs, and an MCP wrapper for AI coding agents.

## Why Developers Keep It Installed

- **Zero external npm dependencies** — runs on built-in Node `v22+` / `v26+` APIs (`node:sqlite`, `node:crypto`, `node:fs`, `fetch`).
- **Tiny footprint** — transcripts compress to `~6.5 KB` per video inside a single local SQLite file.
- **Fast local ingestion & search** — benchmarked at `53` videos indexed with `0` failures and `~264 ms` for a `5`-video batch.
- **Local-first ownership** — your SQLite FTS5 vault stays on your disk forever, even if you go offline or cancel nothing (because Pro is one-time).

## Free Core vs. Pro

| Tier | What You Get | Price |
| --- | --- | --- |
| **Core (Open Source, MIT)** | Single-channel ingestion, RSS sync, local `node:sqlite` FTS5 index, timestamped transcript search | `$0` |
| **Pro (Private Repo + License)** | Multi-channel API sweeps, Map-Reduce money/playbook schemas, FX normalization (INR/USD/EUR/GBP + K/M/Cr/Lakh), Hindi/English digest packs, MCP wrapper, private GitHub repo updates, 3 activations + 7-day offline grace cache | **`$49` founding** (`$79` regular) |

Full matrix: [FREE_VS_PRO.md](./FREE_VS_PRO.md).

## Get Pro (Founding One-Time Price)

1. Unlock your `YTDBPRO` license key, private GitHub repo invite, and downloadable starter pack: **[Get ytdb Research Kit Pro](https://buy.polar.sh/polar_cl_wpwclwJLroH3bgTRrtvAb0098OR6FhTRBst774EXmmi)**.
2. Accept the automatic GitHub collaborator invite emailed by Polar.sh.
3. Activate on up to `3` machines using your license key (self-serve deactivation anytime in the Polar Customer Portal).

## Empirical Benchmark Notes

Measured locally on the zero-dep Node `node:sqlite` FTS5 core:

- **Batch reliability:** `53` videos indexed, `0` failed
- **Ingestion speed:** `~264 ms` for `5` videos
- **Compressed size:** `~6.5 KB` per video gzipped
- **Runtime dependencies:** `0` npm packages

## Included in This Kit

- [`FREE_VS_PRO.md`](./FREE_VS_PRO.md) — Open-core boundary and pricing rationale (`40%` free / `60%` Pro)
- [`license-client.mjs`](./license-client.mjs) — Zero-dep Polar Customer Portal license client (`/activate`, `/validate`, `/deactivate`) with `8s` timeout, `0600` HMAC-tamper-evident cache, and `7`-day offline grace fallback
- [`test_license_client.mjs`](./test_license_client.mjs) — Offline `node:test` suite verifying activation, offline grace, expiry fail-closed, revocation cache clearing, tamper rejection, and deactivation
- [`POLAR_SETUP_SPEC.md`](./POLAR_SETUP_SPEC.md) — Exact Polar.sh API payloads (`license_keys`, `github_repository`, `downloadables`, `products`) and 6-part direct-response listing copy

## Using `license-client.mjs`

```js
import { activateLicense, validateLicense, deactivateLicense } from './license-client.mjs';

const orgId = '<POLAR_ORG_ID>'; // public UUID, never a secret token
const key = process.env.YTDB_LICENSE_KEY;
const cachePath = `${process.env.HOME}/.config/ytdb-pro/license.json`;

// First run on a machine (reserves 1 of 3 activation slots)
const act = await activateLicense({ organizationId: orgId, key, label: 'work-laptop', cachePath, graceDays: 7 });
if (!act.ok) throw new Error(`Activation failed: ${act.reason}`);

// Subsequent runs (online check with 8s timeout; falls back to 7-day HMAC cache when offline)
const check = await validateLicense({ organizationId: orgId, key, cachePath, graceDays: 7 });
if (!check.ok) console.warn(`Pro locked (${check.reason}); falling back to free core.`);

// Free a machine slot
// await deactivateLicense({ organizationId: orgId, key, cachePath });
```

## Verify Locally

```bash
node --test test_license_client.mjs
```

Zero network calls, zero npm installs, runs cleanly on Node `v22+` / `v26+`.
