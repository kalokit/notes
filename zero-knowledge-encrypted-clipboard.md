---
title: "Zero-Knowledge Encrypted Clipboard: Architecture of a One-Time Cross-Device Text Drop"
slug: "zero-knowledge-encrypted-clipboard"
description: "How to pass sensitive text between two computers without signing into chat apps or trusting the relay server: 32-character ambiguity-free pickup codes, domain-separated SHA-256 lookup hashes, per-drop salt/IV with 120,000-iteration PBKDF2-SHA256 + AES-256-GCM and optional extra passphrase, atomic SQLite DELETE ... RETURNING burn-after-reading, and streaming body limits."
keywords:
  - zero-knowledge encrypted clipboard
  - web crypto pbkdf2 aes-256-gcm
  - sqlite delete returning burn after reading
  - cross-device secret sharing architecture
  - streaming request body limit dos protection
updated: "2026"
---

English | [简体中文](./zero-knowledge-encrypted-clipboard.zh-CN.md)

# Zero-Knowledge Encrypted Clipboard: Architecture of a One-Time Cross-Device Text Drop

Everyone eventually hits the same awkward workflow: you need to move a long API token, a `.env` snippet, a Wi-Fi passphrase, or a recovery note from your own laptop to a fresh machine, a conference-room PC, or a colleague's desk.

The usual workarounds are all messy:
- Signing into Slack, WeChat, or personal email on a machine you do not own leaves session cookies and permanent message history behind.
- Typing a 64-character secret by hand invites typos.
- Pasting into a generic pastebin hands the plaintext directly to a third-party server, its access logs, and its database backups.

You can solve this cleanly with a short, human-typeable **6-character pickup code** (`XXX-XXX`) and a **blind relay server** that stores only encrypted bytes and an opaque lookup hash. This note walks through the exact cryptographic design, honest threat-model tradeoffs, SQLite atomicity, and streaming DoS guardrails used in **KaloKit CipherDrop**.

---

## 1. Threat Model: What It Protects — and Its Honest Tradeoffs

Be precise about what a short-code browser relay protects, and where its boundaries sit:

- **Protected in normal operation:** Plaintext and the raw 6-character pickup code never leave the browser. The relay stores only `{ lookupHash, salt, iv, ciphertext }` plus expiration metadata, so access logs, edge proxies, and routine server inspection never see your message.
- **Protected against concurrent double-claims:** When burn-after-reading is enabled (the default), claiming a drop executes a single atomic SQLite `DELETE ... RETURNING` statement so two simultaneous requests cannot both read the secret.
- **Honest tradeoff of a 6-character code:** A 6-character code from a 32-character alphabet has $32^6 = 2^{30} \approx 1.07 \times 10^9$ combinations (30 bits of entropy). That is plenty for a 5-to-60-minute convenience drop behind strict server IP rate limits—but 30 bits alone is **not** strong enough against offline brute force if an attacker ever dumped the database while an unclaimed row was still alive.
- **How high-sensitivity secrets stay protected:** CipherDrop supports an **optional extra passphrase (`extraPin`)** mixed into the per-drop `PBKDF2-SHA256` key derivation alongside a random 16-byte `salt`. Even if a leaked database row were targeted offline, the attacker cannot recover the AES key without that passphrase.
- **Not protected:** A compromised endpoint (keylogger, malicious browser extension) or someone reading the 6-character code off your screen before you claim it.

---

## 2. Why the Raw 6-Character Code Never Leaves the Browser

The classic bug in naive "encrypted pastebin" implementations is sending the raw pickup code as the database lookup key:

```text
Sender:   code = "K7M4P9"
          key  = PBKDF2(code, salt)
          POST /api/v1/drops  { id: code, salt, iv, ciphertext }  <-- BROKEN
```

Handing the server `id: code` alongside `salt` and `ciphertext` defeats client-side encryption completely—the server now holds every input needed to re-derive `key`.

### Step A: 32-Character Ambiguity-Free Alphabet (Zero Modulo Bias)

When reading a code off one screen and typing it into another, `0`/`O` and `1`/`I` cause constant mistakes. Dropping those four characters leaves an exact power-of-two alphabet of **32 characters**:

```text
23456789ABCDEFGHJKLMNPQRSTUVWXYZ   (8 digits + 24 letters = 32 = 2^5)
```

Because `32` divides `256` evenly, masking random bytes from `crypto.getRandomValues()` with `byte & 31` maps uniformly across all 32 symbols with **zero modulo bias** (no rejection loop needed):

```ts
export const CODE_ALPHABET = "23456789ABCDEFGHJKLMNPQRSTUVWXYZ"; // 32 chars (no 0, 1, I, O)
export const CODE_LENGTH = 6;

export const normalizePickupCode = (raw: string): string =>
  raw.toUpperCase().replace(/[\s-]+/g, "");

export function generatePickupCode(): string {
  const bytes = new Uint8Array(CODE_LENGTH);
  crypto.getRandomValues(bytes);
  let code = "";
  for (let i = 0; i < CODE_LENGTH; i++) {
    code += CODE_ALPHABET[(bytes[i] ?? 0) & 31];
  }
  return `${code.slice(0, 3)}-${code.slice(3)}`;
}
```

When sharing via link or QR code, the code is placed in the **URL fragment** (`/drop#code=XXX-XXX`). Browsers never transmit the `#fragment` to the HTTP server in request paths or `Referer` headers.

### Step B: Domain-Separated `lookupHash` + Per-Drop `PBKDF2-SHA256` & `AES-256-GCM`

Client-side cryptography splits into two clean steps inside Web Crypto:

1. **Server lookup identity (`lookupHash`):** Compute a domain-separated digest `SHA-256("kalokit-drop-v1:" + normalizedCode)` encoded as a **43-character base64url string**. Only `lookupHash` crosses the network; the raw 6-character code never appears in URLs, headers, or JSON bodies.
2. **Authenticated payload encryption (`AES-256-GCM`):** For every drop, generate a fresh cryptographically random **16-byte `salt`** and **12-byte `iv`**. Combine `normalizedCode` with the optional user passphrase (`extraPin` if set: `${normalizedCode}:${pin}`), run **`PBKDF2-SHA256` for `120,000` iterations** to derive a 256-bit `AES-GCM` key, and encrypt the UTF-8 plaintext (capped at **64 KB**).

```text
normalizedCode ──► SHA-256("kalokit-drop-v1:" + code) ──► 43-char base64url lookupHash (sent to server)

normalizedCode (+ optional ":extraPin")
  + random 16-byte salt
  ──► PBKDF2-SHA256 (120,000 iterations) ──► 256-bit AES-GCM key (stays in browser RAM)
  ──► AES-256-GCM(key, random 12-byte iv, plaintext) ──► ciphertext (sent with salt + iv)
```

### Zero-Dependency Web Crypto Implementation (TypeScript)

```ts
const PBKDF2_ITERATIONS = 120_000;
const LOOKUP_PREFIX = "kalokit-drop-v1:";
const MAX_DROP_BYTES = 64 * 1024;
const encoder = new TextEncoder();
const decoder = new TextDecoder("utf-8", { fatal: true });

export interface EncryptedDropPayload {
  salt: string;       // base64 (16 random bytes)
  iv: string;         // base64 (12 random bytes)
  ciphertext: string; // base64 (AES-256-GCM ciphertext + 16-byte auth tag)
}

export async function deriveLookupHash(code: string): Promise<string> {
  const normalized = normalizePickupCode(code);
  const digest = await crypto.subtle.digest(
    "SHA-256",
    encoder.encode(`${LOOKUP_PREFIX}${normalized}`),
  );
  return bytesToBase64Url(new Uint8Array(digest)); // 43 base64url chars
}

async function deriveAesKey(
  normalizedCode: string,
  salt: Uint8Array<ArrayBuffer>,
  extraPin?: string,
): Promise<CryptoKey> {
  const pin = extraPin?.trim() ?? "";
  const secret = pin ? `${normalizedCode}:${pin}` : normalizedCode;
  const keyMaterial = await crypto.subtle.importKey(
    "raw",
    encoder.encode(secret),
    "PBKDF2",
    false,
    ["deriveKey"],
  );
  return crypto.subtle.deriveKey(
    { name: "PBKDF2", salt, iterations: PBKDF2_ITERATIONS, hash: "SHA-256" },
    keyMaterial,
    { name: "AES-GCM", length: 256 },
    false,
    ["encrypt", "decrypt"],
  );
}

export async function encryptDropText(
  text: string,
  code: string,
  extraPin?: string,
): Promise<EncryptedDropPayload> {
  const normalized = normalizePickupCode(code);
  const plainBytes = encoder.encode(text);
  if (plainBytes.byteLength === 0 || plainBytes.byteLength > MAX_DROP_BYTES) {
    throw new Error("Text must be between 1 byte and 64 KB.");
  }

  const salt = new Uint8Array(new ArrayBuffer(16));
  const iv = new Uint8Array(new ArrayBuffer(12));
  crypto.getRandomValues(salt);
  crypto.getRandomValues(iv);

  const key = await deriveAesKey(normalized, salt, extraPin);
  const cipherBuffer = await crypto.subtle.encrypt({ name: "AES-GCM", iv }, key, plainBytes);
  return {
    salt: bytesToBase64(salt),
    iv: bytesToBase64(iv),
    ciphertext: bytesToBase64(new Uint8Array(cipherBuffer)),
  };
}

export async function decryptDropText(
  payload: EncryptedDropPayload,
  code: string,
  extraPin?: string,
): Promise<string> {
  const normalized = normalizePickupCode(code);
  const salt = base64ToBytes(payload.salt);
  const iv = base64ToBytes(payload.iv);
  const cipherBytes = base64ToBytes(payload.ciphertext);

  const key = await deriveAesKey(normalized, salt, extraPin);
  const plainBuffer = await crypto.subtle.decrypt({ name: "AES-GCM", iv }, key, cipherBytes);
  return decoder.decode(plainBuffer);
}

function bytesToBase64(bytes: Uint8Array): string {
  let binary = "";
  for (let i = 0; i < bytes.length; i += 0x8000) {
    binary += String.fromCharCode(...bytes.subarray(i, i + 0x8000));
  }
  return btoa(binary);
}

const bytesToBase64Url = (bytes: Uint8Array): string =>
  bytesToBase64(bytes).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");

function base64ToBytes(b64: string): Uint8Array<ArrayBuffer> {
  const normalized = b64.replace(/-/g, "+").replace(/_/g, "/");
  const padded = normalized.padEnd(normalized.length + ((4 - (normalized.length % 4)) % 4), "=");
  const binary = atob(padded);
  const out = new Uint8Array(new ArrayBuffer(binary.length));
  for (let i = 0; i < binary.length; i++) out[i] = binary.charCodeAt(i);
  return out;
}
```

### Optional Further Hardening (Not Currently Required for Short-TTL Drops)

If you adapt this architecture for longer-lived drops *without* asking users for an extra passphrase, two further hardening steps are worth adding:
1. **Stretched split-KDF lookup derivation:** Derive 512 bits from one stretched `PBKDF2-SHA256` (or Argon2id) pass over the code with a fixed domain salt—hash the first 256 bits into `lookupHash` and use the second 256 bits (mixed with per-drop `salt`) for encryption. That slows offline dictionary attacks against a leaked `lookup_hash` table by the full KDF iteration count, at the cost of a small CPU pause on claim.
2. **AES-GCM `additionalData` (AAD) binding:** Pass `encoder.encode(lookupHash)` as `additionalData` in both `encrypt` and `decrypt` so even a malicious server cannot silently swap ciphertext rows between two different `lookup_hash` slots without tripping GCM tag verification.

In CipherDrop today, the production path uses fast domain-separated `SHA-256` for `lookupHash` plus per-drop random 16-byte `salt` / 12-byte `iv` and 120,000-iteration `PBKDF2-SHA256` (`normalizedCode` + optional `extraPin`) without AAD—keeping creation and claim snappy while letting users add high-entropy `extraPin` protection whenever a secret warrants it.

---

## 3. Atomic Burn-After-Reading in SQLite (`DELETE ... RETURNING`)

On the server side, the single biggest bug in one-time secret relays is the classic **TOCTOU (Time-of-Check to Time-of-Use)** race condition:

```sql
-- BROKEN: two concurrent claim requests can both read the row before DELETE executes
SELECT salt, iv, ciphertext FROM cipher_drops WHERE lookup_hash = ?1;
DELETE FROM cipher_drops WHERE lookup_hash = ?1;
```

Under concurrent requests—or an attacker racing the legitimate user—both connections execute `SELECT` before either commits `DELETE`, leaking a one-time secret twice.

SQLite `3.35+` supports `RETURNING` on `DELETE`, collapsing expiration check, read, and deletion into **one atomic statement**:

```sql
CREATE TABLE IF NOT EXISTS cipher_drops (
  lookup_hash     TEXT PRIMARY KEY,
  salt            TEXT NOT NULL,
  iv              TEXT NOT NULL,
  ciphertext      TEXT NOT NULL,
  burn_after_read INTEGER NOT NULL DEFAULT 1,
  expires_at      TEXT NOT NULL,
  created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX IF NOT EXISTS idx_cipher_drops_expires ON cipher_drops(expires_at);
```

When storing a new drop, a batched transaction first deletes any *expired* row sharing the same `lookup_hash` and then runs `INSERT OR IGNORE`: if an active row already occupies that hash (`changes !== 1`), the server returns `409` and the client automatically regenerates a fresh 6-character code (up to 3 attempts) instead of overwriting an active drop.

When claiming via `POST /api/v1/drops/claim` with `{ lookupHash }`:

```sql
-- 1) Burn-after-reading drops (burn_after_read = 1): single atomic claim-and-delete
DELETE FROM cipher_drops
WHERE lookup_hash = ?1
  AND burn_after_read = 1
  AND expires_at > ?2
RETURNING salt, iv, ciphertext, burn_after_read, expires_at;
```

If that returns no row, the server checks whether an active **reusable-until-expiry** drop (`burn_after_read = 0`, when the sender explicitly turned off burn-after-reading) exists:

```sql
-- 2) Reusable drops (burn_after_read = 0): read-only until expires_at passes
SELECT salt, iv, ciphertext, burn_after_read, expires_at
FROM cipher_drops
WHERE lookup_hash = ?1
  AND burn_after_read = 0
  AND expires_at > ?2;
```

Two production invariants keep this tight:
1. **`AND expires_at > ?2` stays inside both statements.** Even before background cleanup sweeps expired rows, an expired drop can never be returned.
2. **One generic `404` on empty result.** The API never tells callers whether a code never existed, expired, or was already burned, eliminating state-probing side channels.

---

## 4. Streaming Request Body Limits to Stop Memory DoS

An anonymous ciphertext relay is an inviting target for memory exhaustion. Calling `await request.json()` or `await request.text()` directly is unsafe even if you inspect `Content-Length` first:

- HTTP/1.1 `Transfer-Encoding: chunked` and HTTP/2 streams do not require a `Content-Length` header.
- A malicious client can declare a tiny `Content-Length` or stream megabytes of junk, crashing a low-memory edge worker before your JSON validation ever runs.

Read the body incrementally via `ReadableStream`, rejecting immediately with `413 Payload Too Large` as soon as accumulated bytes exceed the hard ceiling (**`128 KB`** for `POST /api/v1/drops`, **`4 KB`** for `POST /api/v1/drops/claim`):

```ts
export class PayloadTooLargeError extends Error {
  constructor(maxBytes: number) {
    super(`Request body exceeds ${maxBytes} bytes.`);
  }
}

export async function readBodyWithLimit(
  request: Request,
  maxBytes: number,
): Promise<Uint8Array> {
  const declared = request.headers.get("content-length");
  if (declared !== null) {
    const parsed = Number(declared);
    if (Number.isFinite(parsed) && parsed > maxBytes) {
      throw new PayloadTooLargeError(maxBytes);
    }
  }

  if (!request.body) return new Uint8Array(0);

  const reader = request.body.getReader();
  const chunks: Uint8Array[] = [];
  let total = 0;

  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      total += value.byteLength;
      if (total > maxBytes) {
        await reader.cancel();
        throw new PayloadTooLargeError(maxBytes);
      }
      chunks.push(value);
    }
  } finally {
    reader.releaseLock();
  }

  const out = new Uint8Array(total);
  let offset = 0;
  for (const chunk of chunks) {
    out.set(chunk, offset);
    offset += chunk.byteLength;
  }
  return out;
}
```

Pair the streaming cap with strict server-side invariants:
- **Bounded payload and TTL:** Plaintext capped at `64 KB` client-side (base64 ciphertext capped at `96,000` chars server-side); raw JSON body hard-capped at `128 KB` on create and `4 KB` on claim; TTL clamped server-side to `[60, 3600]` seconds (UI presets: `5 / 10 / 30 / 60` minutes).
- **Per-IP rate limits:** `25` creates per hour and `20` claim attempts per 10 minutes per IP, making online guessing across $2^{30}$ codes infeasible within any TTL window.
- **No-store responses:** Avoid intermediate proxy or browser caching of claimed ciphertext.

---

## 5. How to Verify Zero-Knowledge in 30 Seconds

Any tool claiming client-side end-to-end encryption should hold up under browser DevTools:

1. Open **DevTools → Network** before clicking Send.
2. Inspect **`POST /api/v1/drops`**: the JSON request body contains only `{ lookupHash, salt, iv, ciphertext, ttlSec, burnAfterRead }`. Neither your plaintext, your optional `extraPin`, nor the raw 6-character pickup code appears anywhere in the URL, headers, or payload.
3. On the receiving device (or another tab), inspect **`POST /api/v1/drops/claim`**: the request body sends only `{ lookupHash }`, and the server returns `{ salt, iv, ciphertext, burnAfterRead, expiresAt }` for local decryption inside your browser.
4. With burn-after-reading enabled, try claiming the same 6-character code a second time—the server immediately returns `404`.

This exact architecture powers **KaloKit CipherDrop** ([kalokit.com/drop](https://kalokit.com/drop)), built for passing text snippets safely across machines without logging into personal chat apps or email. Spot an edge case or want to discuss browser crypto tradeoffs? Write to us at [hello@kalokit.com](mailto:hello@kalokit.com).

---

*KaloKit is an independent software studio and is not affiliated with or endorsed by Etsy, Inc.*
