# ytdb Research Kit: Free Core vs. Pro

Modeled on the **UI Arc** open-source-to-paid funnel (`$95K` in `45` days): ship a genuinely useful, zero-dependency MIT core that earns stars, trust, and developer adoption on GitHub, then monetize the multi-channel research automation, synthesis schemas, and private continuous updates through **Polar.sh**.

## The 40 / 60 Split

| Capability | Free GitHub Core (`MIT`, `$0`) | Polar Pro (`$49` founding -> `$79` once) |
| --- | :---: | :---: |
| Zero external npm dependencies (Node `v22+`/`v26+` built-ins) | Yes | Yes |
| Local `node:sqlite` FTS5 full-text index | Yes | Yes |
| Timestamped transcript search (`t=<sec>` jump links) | Yes | Yes |
| Single-channel ingestion | Yes | Yes |
| RSS feed sync (last ~15 public uploads) | Yes | Yes |
| Gzipped transcript storage (`~6.5 KB`/video) | Yes | Yes |
| **Multi-channel API sweeps** (batch playlists, full channel backfills, quota-aware incremental diffs) | No | **Yes** |
| **Map-Reduce research schemas** (money/revenue claims, step-by-step playbooks, tool stacks, contrarian bets) | No | **Yes** |
| **FX & unit normalization** (INR/USD/EUR/GBP + K/M/Cr/Lakh normalized to canonical USD integers) | No | **Yes** |
| **Hindi / Hinglish / English digest packs** (transliteration-safe query expansion + bilingual executive summaries) | No | **Yes** |
| **Zero-dep MCP wrapper** (expose your indexed SQLite vault directly to AI coding agents & Claude/Gemini CLI) | No | **Yes** |
| **Private GitHub repo access & updates** (auto-invited & auto-managed via Polar `github_repository` benefit) | No | **Yes** |
| **Downloadable starter packs & schema bundles** (delivered via Polar `downloadables` benefit) | No | **Yes** |
| **Self-serve device licensing** (`3` concurrent activations, `7`-day offline HMAC-signed grace cache) | No | **Yes** |

## Why This Split Converts (Zero Artificial Crippling)

1. **Free Core solves a complete job.** A developer can index a favorite channel via RSS, search every spoken word in milliseconds with `node:sqlite` FTS5, and jump directly to exact timestamps. Zero paywall nag screens on basic search.
2. **Pro sells leverage and time saved.** Serious builders, indie hackers, and analysts hit the RSS 15-video ceiling immediately when researching 10+ channels, extracting structured playbooks across languages, normalizing global revenue numbers, or wiring transcripts into an MCP agent.
3. **One-time pricing removes subscription fatigue.** `$49` founding one-time (increasing to `$79` after founding seats close) buys lifetime access to the v1 Pro kit, the private GitHub repository, downloadable packs, and 3 machine activations via Polar.sh.
4. **Native Polar.sh enforcement, zero custom backend.** Polar handles checkout, Merchant-of-Record tax/VAT, license key issuance (`YTDBPRO_*`), activation limits (`limit: 3`), private GitHub collaborator invites/revokes, and secure file downloads.

## Upgrade Boundary

- **Never obfuscate or phone-home the free core.** `ytdb` Core stays 100% open, local, and MIT-licensed.
- **Pro modules gate cleanly through `license-client.mjs`.** Online validation runs against Polar's public Customer Portal API (`POST /v1/customer-portal/license-keys/validate` & `/activate`) with an `8s` timeout and a `7`-day HMAC-signed offline grace cache (`chmod 600`).
- **Fail-closed on entitlement loss.** Revoked, disabled, expired, grace-expired, or tampered caches return `{ ok: false, reason }` and immediately fall back to free-core behavior rather than breaking the user's local SQLite archive.
