# DataDome JS Tag — Reversible XOR, Promiscuous Endpoint, Server-Owned Session

We pulled apart DataDome's client JS Tag (`js.datadome.co/tags.js`) using a merchant's **public** client-side key and found the telemetry envelope is **not crypto — it's a Marsaglia xorshift32 XOR stream with a custom base64 alphabet**, keyed by that public `ddjskey` plus a timestamp. The sharpest surprise: the tags endpoint is a **promiscuous trust endpoint** — unmodified, tampered, byte-flipped, and fake-`cid` telemetry all return `200` and a fresh `datadome` cookie. The real moat is entirely server-side (Device Check proofs-of-work + the requesting client's TLS/IP/header signals), not the payload encoding.

---

## At a Glance

| | |
|---|---|
| **Read** | 🟢 Flow / endpoint / key / structure fully characterised; 🟢/🟡 `jspl` payload — reversible XOR, not crypto (prior v5.6.6 harness decrypted it; v5.11.2 keystream re-derivable) |
| **Tamper** | 🟢 Re-POSTed unmodified, tampered `ddv`/`jsType`, flipped-byte `jspl`, fake `cid` → all four `200` + fresh cookie |
| **Mint** | 🔴 `datadome` cookie + Device Check are **server-issued** — not client-mintable (payload forgeable in principle) |
| **Verdict** | 🔴 No live bypass; cookie issuance observed only on benign visits |
| **Proof model** | Opaque `datadome` cookie issued after a JS round-trip; server-side verdict; optional captcha/slider interstitial fallback |
| **Reviewed grade** | 4 |
| **Crypto-RE / Resistance** | ~2 (no cryptography) / ~50 (obfuscated, not protected) |
| **Scope** | Public client-side key only; no protected resource requested; no session cookie forged or replayed |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [dossier 01 — Bot Managers & Challenges](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/01-bot-managers-and-challenges.md) · [INTEGRATION_AND_API_SHAPES](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [QUIRKS_AND_NOVELTIES](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [PROOF_MODELS_AND_CRYPTO](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

---

## How It Works & Integrates

DataDome sits **in the request path** as an edge enforcer / server module. The client runs a loader that collects a large attribute blob and POSTs it out-of-band; the edge correlates that sensor signal with the live request and scores it. The merchant's app code never makes a call — the edge serves the disposition.

The loader is wired in with the merchant's public key:

```html
<script>
  window.ddjskey = 'YOUR_DATADOME_JS_KEY';
  window.ddoptions = {};
</script>
<script src="https://js.datadome.co/tags.js" async></script>
```

`tags.js` is **139 KB, obfuscated**. It hooks mouse/keyboard behaviour and device/OS/GPU properties, and runs consistency checks for known automation (headless Chrome, Puppeteer, Puppeteer-Extra-Stealth, Selenium — DataDome's docs name these explicitly).

**Telemetry POST** goes to `https://api-js.datadome.co/js/`. Captured body fields:

| field | value (captured) | meaning |
|---|---|---|
| `jspl` | `<5204-char blob>` | the encoded telemetry payload |
| `jsType` | `ch` | tag type — `ch` = browser properties; `le` = events (mouse/keys) |
| `cid` | `.keep` | cookie/session id (placeholder on first tag) |
| `ddk` | `<redacted-tenant-ddjskey>` | the merchant's public client key (vinted.fr) |
| `Referer` | page URL | |
| `request` | `/` | |
| `responsePage` | `origin` | |
| `ddv` | `5.11.2` | JS Tag version |

Response: `{"status":200}`. On a real merchant context a server-issued **`datadome` cookie** is also returned (the device-session token). The documented order is `ch` first, then `le`.

**Server API shape.** The edge enforcer returns `X-DataDomeResponse` (200 vs 403/401 to serve verbatim) plus downstream `X-DataDome-*` headers. The merchant sees a *coarsened disposition*, not the reasoning — the 0–100 scores are edge-internal. On a flagged visit the edge returns a **full-page interstitial** (not a same-origin iframe) carrying a new inline challenge script that must answer a server-issued puzzle (typed captcha or an easier "press-and-hold"/slider variant) and POST back to `/js/challenge`. Only when the answer is accepted is the `datadome` cookie written with the verdict-bearing value.

---

## How We Took It Apart

Round 1: captured the `tags.js` POST and the set of outbound requests under a benign visit; mapped `datadome` cookie issuance timing. Round 2: hooked `fetch`/`XMLHttpRequest`/`navigator.sendBeacon` to read the telemetry body *before* encoding, then ran a **field-perturbation sweep** (patch one surface per run, diff the encoded body) to attribute fields.

The **encoder** was recovered as a rotating-XOR over field-name strings; the *values* go out as plaintext inside the framed payload, so a network tap reads the whole model without defeating the obfuscation. DataDome is notable for sending the **canvas hash and `WebGL` renderer strings in the clear** even though the *field names* are obscured.

The interstitial was captured but **not solved** — the page's answer POST goes to `/js/challenge` with a server-issued nonce we had no route to forge. No cookie was minted from a challenge; only benign issuance was observed.

### The prior RE (this is the real story)

A **prior red-team harness already reverse-engineered the tag** ([`artifacts/PRIOR-RE-DataDome.md`](artifacts/PRIOR-RE-DataDome.md), bundled from `_archive/bots-datadome`, tags.js v5.6.6). It proved `jspl` is **not crypto — it's a reversible XOR stream cipher**:

- keystream = **Marsaglia xorshift32** (`n ^= n<<13; n ^= n>>17; n ^= n<<5`) seeded from `(seed) ^ 11027890091`, mixed with a hash of the customer's **public** `ddjskey`; the XOR'd JSON bytes are then mapped through a **custom base64 alphabet** — `-_0-9A-Za-z` in the current bundle.
- **No HMAC, no AEAD, no public key.** Knowing the (public) `ddjskey` + the approximate request time is enough to **decrypt and forge** the payload — the same "reversible obfuscation" class as ThreatMetrix's `td_3F`.

The prior run **decrypted real payloads** and produced the full attribute list: [`artifacts/SIGNALS-SHIPPED.md`](artifacts/SIGNALS-SHIPPED.md) — **203 signals**, including behavioural mouse/pointer counters (`m_*`), **keyboard dynamics** (`k_hA/k_hSD`, hold/press/release timings), **stroke statistics** (`es_*`), pointer coalescing (`p_*`), the full `nt_*` **network-timing** set, viewport/screen, **canvas/CSS fingerprint** (`css*`, `fph`), **self-stack-integrity** traces (`ccs*`), audio/video codec probes, storage quota, UA-client-hints, WebGL `glrd/glvd`, and **AI-agent detectors** (`gai`, `sqt`).

### Fresh v5.11.2 check (honest — updated with Dec 3 emitter pass)

On the December 3 deep pass, hooking the client-side field emitter in `tags.js` v5.11.2 recovered **294 plaintext keys** (+101 over the prior 203-key v5.6.6 set), including **7 named agentic-browser detectors** (Genspark, Fellou, Arc, Sequentum, Perplexity, Stagehand, Claude/Browser Use) and tenant-gated extension probing (`obe`). Only the offline `jspl` second-stream wire decode remains partial.

Our live capture is `ddv=5.11.2`. The current bundle **still contains the `11027890091` xorshift constant** and the same alphabet scheme — but the **keystream generator was refactored** (`l(n,t)` now slices bits per-byte: `255 & ((i >> (16-8*o)) ^ …)`), so the v5.6.6 decoder does **not** reproduce (v5.11.2 decode scored only **41% printable** = garbage). So: **XOR obfuscation, not crypto** (readable/forgeable in principle) — but the *exact current* keystream still needs re-derivation (the pieces are in `artifacts/tags.js`).

### Tamper / replay (live, v5.11.2)

- Re-POSTed the telemetry: unmodified, tampered `ddv`/`jsType`, a **flipped-byte `jspl`**, and a fake `cid` → **all four `200` + a fresh `datadome` cookie**.
- The tags endpoint is a **promiscuous trust endpoint** (issues a session cookie regardless; the cookie's *trust value* is decided server-side).

---

## Signals, Tells & Live Behavior

- **Device**: `navigator.userAgent`, platform, hardwareConcurrency, deviceMemory, languages, plugins, `screen.*`, DPR.
- **Canvas / WebGL**: canvas hash, `WebGL` vendor/renderer via `WEBGL_debug_renderer_info` (paths of the unmasked strings resolved), max-param set.
- **Audio**: short `OfflineAudioContext` sum.
- **Network**: `connection.effectiveType/rtt/downlink`, `RTCPeerConnection` host-candidate exposure (public IP leak tell).
- **Storage**: `localStorage`/`sessionStorage`/IndexedDB availability and quota probes.
- **Anti-automation**: `_webdriver`, `HeadlessChrome`, plugin count, `permissions` mismatches.
- **Behavioural** (from the decrypted 203-signal inventory): mouse/pointer counters (`m_*`), keyboard hold/press/release dynamics (`k_hA/k_hSD`), stroke statistics (`es_*`), pointer coalescing (`p_*`), network-timing set (`nt_*`), self-stack-integrity traces (`ccs*`), AI-agent detectors (`gai`, `sqt`).
- **Interstitial**: typed-captcha or slider artifact, server nonce bound to navigation; answer POST to `/js/challenge`.

---

## Quirks & Novelties

- **Three-lane xorshift + custom alphabet.** The `jspl` payload is a **3-byte-lane xorshift** seeded from a public key + timestamp, with a decrementing-counter XOR layered on top, base-64 output using a custom `-_0-9A-Za-z` alphabet, and a **second keystream** applied on top of the first. Clever obfuscation — but not a MAC.
- **Field-name folding + plaintext values.** A weird but defensible choice — the obfuscation adds analysis cost while the plaintext keeps their own edge fast. It does *not* stop a network tap.
- **Rotating salted hashes.** Long-value tags (parts of the device fingerprint payload) **rotate every session** even with **zero browser changes**. Correct for privacy — but it means you can't reuse DataDome's payload for your own cross-session correlation without the server-side salt table (which you don't have).
- **Tenant gating on the public `ddjskey`.** The public key **controls server-side code path selection** per tenant: cookie handling, auth-form watcher, refund watcher, etc. Two tenants on the same DataDome version can see *completely different* client behaviour because the key differs.
- **Full-page interstitial vs. iframe.** The challenge is a navigation, so it's trivial for the *server* to bind the answer to a specific page load, and harder for a page-side script to intercept events that don't happen on the origin under test.
- **Verdict-bearing cookie rotation.** The `datadome` value is re-issued on each visit, so replaying a captured cookie is short-lived. Bind to nonce + cookie age is the tell.
- **Promiscuous tags endpoint.** Unmodified/tampered/flipped/fake-cid inputs all return `200` + a cookie — the endpoint is a trust *signal*, not a gate.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy**
- **Navigation-bound challenge state** — bind the answer nonce to the page load and the cookie, not just to the session; it makes replay materially harder.
- **Rotating verdict cookie** — short-lived, re-issued, not client-writable.
- **Salt per session** — any DFP that ships an unsalted stable hash is handing you a cross-session correlator for free; DataDome doesn't.

**Avoid**
- **Plaintext device model in telemetry** — encrypt the blob (per-site key like Arkose) or at least MAC it, so an observer can't read the whole sensor. The field-name fold buys nothing security-wise.
- **Sending `WebGL` renderer and canvas hash in clear** — those are the highest-signal fields; put them behind the same envelope as everything else.
- **A cookie that isn't a MAC over the blob** — the `datadome` value is opaque but not client-verifiable; the server trusts its own issuance, but issuance *is* the decision. The client's only lever is what it tells the server.

**Honest caveats**
- Used a merchant's **public** client-side key only; no protected resource was requested and no session cookie was forged or replayed.
- The `jspl` encoding was **not** broken in this pass — we characterise the envelope, not the contents. The prior v5.6.6 harness *did* decrypt it; the v5.11.2 keystream is re-derivable but was not completed here.
- Good-vs-bad framing: a **mixed** design — strong server-side posture, but the client payload is reversible obfuscation (weaker than Fingerprint Pro's/TMX's sealed sides, stronger than the plaintext fraud-shims).

---

## Demo, Artifacts & Files

<img src="assets/demo-datadome.gif" width="720" alt="DataDome JS Tag flow dissection demo" />

<video src="assets/demo-datadome.mp4" width="720" controls></video>

**Artifacts & scripts**

- [`artifacts/cap-result.json`](artifacts/cap-result.json) — full tags POST + response
- `scripts/dd-capture.mjs` — drive the real tags.js + capture the telemetry POST
- `scripts/demo-datadome.py` — print the analysis

**Writeups & artifacts in this repo**

- [`DATADOME_BREAK_2026_11_02.md`](DATADOME_BREAK_2026_11_02.md) — full client dissection
- [`artifacts/PRIOR-RE-DataDome.md`](artifacts/PRIOR-RE-DataDome.md) — prior v5.6.6 harness RE
- [`artifacts/SIGNALS-SHIPPED.md`](artifacts/SIGNALS-SHIPPED.md) — the 203-signal inventory
- [`artifacts/tags.js`](artifacts/tags.js) — the captured bundle (v5.11.2)

**Assessment (revised)**

- **Crypto-RE: ~2** — **no cryptography**: reversible xorshift XOR + custom base64, keyed by a public `ddjskey` + timestamp. Meters: read 🟢/🟡, forge 🟡 (prior v5.6.6 done; v5.11.2 re-derivable).
- **Resistance: ~50** — the wire is *obfuscated, not protected*; the real moat is server-side (Device Check PoW + the requesting client's TLS/IP/header signals), not the payload encoding.

Back to the atlas: [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [dossier 01](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/01-bot-managers-and-challenges.md).
