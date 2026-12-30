---
title: "零知识加密快传架构：不登社交软件跨电脑安全传一段话的工程实现"
slug: "zero-knowledge-encrypted-clipboard"
description: "剖析浏览器端零知识阅后即焚文本快传的真实工程实现：32 字符无歧义 6 位取件码、域隔离 SHA-256 查询哈希、每条独立随机 salt/IV + 120,000 次 PBKDF2-SHA256 与 AES-256-GCM 及可选额外口令、SQLite 单语句原子 DELETE ... RETURNING 阅后即焚，以及流式请求体上限防 DoS。"
keywords:
  - 零知识加密剪贴板
  - web crypto pbkdf2 aes-256-gcm
  - sqlite delete returning 阅后即焚
  - 跨设备安全传文本架构
  - 流式请求体上限 防 DoS
updated: "2026"
---

[English](./zero-knowledge-encrypted-clipboard.md) | 简体中文

# 零知识加密快传架构：不登社交软件跨电脑安全传一段话的工程实现

日常办公和开发里经常遇到同一个别扭场景：你需要把一串 API Token、一段 `.env` 配置、Wi-Fi 密码或临时备忘，从自己的电脑传到另一台新机器、会议室电脑或同事工位上。

常见凑合办法都有硬伤：
- 在不属于自己的电脑上登微信、Slack 或私人邮箱，会留下登录态和永久聊天记录；
- 对着屏幕手敲 64 位随机密钥，敲错一个字符就得重来；
- 贴进普通在线剪贴板，相当于把明文直接交给第三方服务器、访问日志和数据库备份。

更干净的解法是：用一个肉眼好念好敲的 **6 位取件码（`XXX-XXX`）**，配合一台**只存密文与不可逆查询哈希的盲中继服务器**。这篇文章把 **KaloKit CipherDrop** 线上真实落地的加密架构、诚实的威胁模型权衡、SQLite 原子阅后即焚以及流式防 DoS 护栏一次讲清。

---

## 1. 威胁模型：它能防什么，以及诚实的权衡边界

先说清这套短码浏览器中继的安全边界，不夸大也不回避权衡：

- **常规运行下能防住的：** 原文与原始 6 位取件码从不离开浏览器。中继服务器只存 `{ lookupHash, salt, iv, ciphertext }` 与过期时间，访问日志、边缘代理和常规服务端排查都看不到明文。
- **防并发双领竞态：** 默认开启阅后即焚时，取件走单条原子 SQLite `DELETE ... RETURNING` 语句，两个并发请求不可能同时读走同一份密文。
- **6 位短码的诚实熵权衡：** 32 字符字母表选 6 位的组合空间是 $32^6 = 2^{30} \approx 1.07 \times 10^9$（30 bit 熵）。配合严格的服务端 IP 限流和 5–60 分钟短过期时间，它非常适合临时便签与日常跨机快传；但**单靠 30 bit 熵本身，不足以抵御数据库被拖库后针对未领记录的离线暴力枚举**。
- **重要密码或密钥怎么防离线爆破：** CipherDrop 提供**可选额外口令（`extraPin`）**，会与 6 位码拼接后经每条独立随机 16 字节 `salt` 和 `120,000` 次 `PBKDF2-SHA256` 迭代派生加密密钥。即便数据库记录被脱库，不知道额外口令依然解不开密文。
- **防不住的：** 终端本身中了木马或键盘记录器，或者别人在你取件前直接偷看了屏幕上的 6 位码。

---

## 2. 为什么原始 6 位码绝不发给服务器

很多“端到端加密剪贴板”教程里最常见的致命缺陷，是把原始取件码直接当成服务端主键来查表：

```text
发送端:   code = "K7M4P9"
          key  = PBKDF2(code, salt)
          POST /api/v1/drops  { id: code, salt, iv, ciphertext }  <-- 架构失效
```

你把 `id: code` 连同 `salt` 和 `ciphertext` 一起交给了服务器，等于把重算 `key` 所需的全部输入都送了出去，所谓客户端加密立刻失效。

### 第一步：32 字符无歧义字母表（零取模偏差）

人眼跨屏抄写时，最容易看混的是 `0`/`O` 和 `1`/`I`。剔除这 4 个字符后，刚好剩下 **32 个字符**（2 的整数次幂）：

```text
23456789ABCDEFGHJKLMNPQRSTUVWXYZ   （8 个数字 + 24 个大写字母 = 32 = 2^5）
```

因为 `32` 整除 `256`，把 `crypto.getRandomValues()` 产出的每个随机字节直接按位与 `byte & 31` 映射到字符表，每个字符概率严格相等、**零取模偏差**（无需拒绝采样循环）：

```ts
export const CODE_ALPHABET = "23456789ABCDEFGHJKLMNPQRSTUVWXYZ"; // 32 字符（剔除 0, 1, I, O）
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

生成分享短链或二维码时，取件码放在 **URL 锚点片段**（`/drop#code=XXX-XXX`）里。浏览器在发起 HTTP 请求时绝不会把 `#fragment` 发送给服务器，也不会写进 `Referer`。

### 第二步：域隔离 `lookupHash` + 每条独立 `salt/IV`、`PBKDF2-SHA256` 与 `AES-256-GCM`

浏览器端 Web Crypto 分为清晰的两步：

1. **服务端查询索引（`lookupHash`）：** 计算带协议前缀的域隔离哈希 `SHA-256("kalokit-drop-v1:" + normalizedCode)`，编码为 **43 字符 base64url 字符串**。全链路只传 `lookupHash`，原始 6 位码从不出现在 URL、请求头或请求体里。
2. **认证加密（`AES-256-GCM`）：** 每条密文都独立随机生成 **16 字节 `salt`** 与 **12 字节 `iv`**；将标准化后的 6 位码与可选额外口令组合（设置口令时为 `${normalizedCode}:${pin}`），经 **`120,000` 次 `PBKDF2-SHA256`** 派生 256 位 `AES-GCM` 密钥，再对 UTF-8 明文（单条上限 **64 KB**）做加密。

```text
normalizedCode ──► SHA-256("kalokit-drop-v1:" + code) ──► 43 字符 base64url lookupHash（发给服务端）

normalizedCode（+ 可选 ":extraPin"）
  + 随机 16 字节 salt
  ──► PBKDF2-SHA256 (120,000 次迭代) ──► 256 位 AES-GCM 密钥（严格留在浏览器内存）
  ──► AES-256-GCM(key, 随机 12 字节 iv, 明文) ──► ciphertext（连同 salt + iv 存入中继）
```

### 零依赖 Web Crypto 实现（TypeScript）

```ts
const PBKDF2_ITERATIONS = 120_000;
const LOOKUP_PREFIX = "kalokit-drop-v1:";
const MAX_DROP_BYTES = 64 * 1024;
const encoder = new TextEncoder();
const decoder = new TextDecoder("utf-8", { fatal: true });

export interface EncryptedDropPayload {
  salt: string;       // base64（16 字节随机盐）
  iv: string;         // base64（12 字节随机 IV）
  ciphertext: string; // base64（AES-256-GCM 密文 + 16 字节认证标签）
}

export async function deriveLookupHash(code: string): Promise<string> {
  const normalized = normalizePickupCode(code);
  const digest = await crypto.subtle.digest(
    "SHA-256",
    encoder.encode(`${LOOKUP_PREFIX}${normalized}`),
  );
  return bytesToBase64Url(new Uint8Array(digest)); // 43 位 base64url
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
    throw new Error("文本长度须在 1 字节到 64 KB 之间。");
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

### 进阶加固扩展参考（Optional Further Hardening）

如果你要把这套模式扩展到**更长留存周期、且不依赖用户额外口令**的场景，还有两项值得叠加的进阶加固：
1. **分裂 KDF 派生 `lookupHash`：** 把快速 `SHA-256` 索引换成单次高迭代 `PBKDF2-SHA256`（或 Argon2id）派生 512 位材料，前半再哈希作 `lookupHash`，后半结合每条 `salt` 作加密密钥。这样即便未设额外口令且数据库遭拖库，离线爆破 `lookup_hash` 表的成本也能被 KDF 迭代数完整放大（代价是每次查取略增一点前端计算耗时）。
2. **AES-GCM `additionalData`（AAD）绑定：** 在加解密参数中传入 `additionalData: encoder.encode(lookupHash)`，即可防止恶意中继把 A 槽位密文静默替换到 B 槽位而不被 GCM 认证标签察觉。

在 CipherDrop 当前线上实现中，取件索引采用域隔离 `SHA-256`、加密采用每条独立随机 16 字节 `salt` / 12 字节 `iv` + `120,000` 次 `PBKDF2-SHA256`（支持叠加 `extraPin` 额外口令），当前未传 AAD——在短时快传响应速度与重要内容按需加口令之间做了务实平衡。

---

## 3. SQLite 单语句原子 `DELETE ... RETURNING` 阅后即焚

服务端最容易踩的坑，是把“阅后即焚”写成先查后删两条语句，留下经典的 **TOCTOU（检查与使用时间差）竞态漏洞**：

```sql
-- 错误示范：两个并发取件请求在 DELETE 提交前都能读到同一份密文
SELECT salt, iv, ciphertext FROM cipher_drops WHERE lookup_hash = ?1;
DELETE FROM cipher_drops WHERE lookup_hash = ?1;
```

只要两个请求在同一毫秒到达，两条 `SELECT` 都会命中，一次性密文就会被读走两次。

SQLite `3.35+` 支持在 `DELETE` 上直接带 `RETURNING`，把“校验未过期 + 读取密文 + 物理删除”合并成**一条原子语句**：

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

写入新密文时，服务端用同一批事务先删掉同 `lookup_hash` 下**已过期**的陈旧记录，再执行 `INSERT OR IGNORE`：若该哈希正被未过期记录占用（`changes !== 1`），接口返回 `409`，前端会自动重新生成新的 6 位码重试（最多 3 次），绝不误覆盖他人活跃密文。

取件接口 `POST /api/v1/drops/claim`（请求体为 `{ lookupHash }`）按两条路径处理：

```sql
-- 1）阅后即焚记录（burn_after_read = 1）：单语句原子领取并销毁
DELETE FROM cipher_drops
WHERE lookup_hash = ?1
  AND burn_after_read = 1
  AND expires_at > ?2
RETURNING salt, iv, ciphertext, burn_after_read, expires_at;
```

若未命中即焚行，且发送方主动关闭了阅后即焚（`burn_after_read = 0`，允许有效期内多次读取），再走只读查询：

```sql
-- 2）非即焚记录（burn_after_read = 0）：在 expires_at 之前可重复读取
SELECT salt, iv, ciphertext, burn_after_read, expires_at
FROM cipher_drops
WHERE lookup_hash = ?1
  AND burn_after_read = 0
  AND expires_at > ?2;
```

两条线上不变量不可省略：
1. **`AND expires_at > ?2` 必须同时写进两条 SQL。** 哪怕定时清理尚未扫过过期数据，过期记录也绝不会被意外读出。
2. **未命中时统一返回笼统的 `404`（`DROP_NOT_FOUND`）。** 不区分“从未存在”“已过期”和“已被焚毁”，避免暴露状态探测侧信道。

---

## 4. 流式请求体上限防内存打爆（DoS 护栏）

匿名可写的密文中继接口天然容易被恶意大包打爆内存。直接调用 `await request.json()` 或 `await request.text()` 很危险——哪怕提前检查过 `Content-Length` 也兜不住：

- HTTP/1.1 分块传输（`Transfer-Encoding: chunked`）与 HTTP/2 流可以不带 `Content-Length`；
- 攻击者也能伪造很小的 `Content-Length` 后持续往流里灌几十 MB 数据，在 JSON 校验前就把低内存边缘 Worker 打崩。

正确做法是通过 `ReadableStream` 逐块累计字节数，一旦超限立刻 `reader.cancel()` 掐断并返回 `413 Payload Too Large`（`POST /api/v1/drops` 原始 JSON 流式上限 **`128 KB`**，`POST /api/v1/drops/claim` 上限 **`4 KB`**）：

```ts
export class PayloadTooLargeError extends Error {
  constructor(maxBytes: number) {
    super(`请求体超出上限 ${maxBytes} 字节。`);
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

再叠上三条服务端硬规则，整条链路才算闭环：
- **体积与 TTL 强边界：** 前端单条明文上限 `64 KB`（服务端限制 Base64 密文 ≤ `96,000` 字符、原始 JSON 请求体 ≤ `128 KB`）；TTL 服务端钳位在 `[60, 3600]` 秒（界面提供 `5 / 10 / 30 / 60` 分钟四档）。
- **按 IP 限流：** 创建接口每 IP 每小时最多 `25` 次，领取接口每 IP 每 10 分钟最多 `20` 次，彻底堵死在线枚举 6 位码的可行性。
- **禁缓存响应：** 防止中间代理或浏览器缓存残留已取走的密文。

---

## 5. 30 秒亲手验货：打开 DevTools 对照抓包

任何宣称“零知识端到端加密”的网页工具，都应该经得起用户自己抓包核对：

1. 点击发送前，打开浏览器 **DevTools → Network** 面板；
2. 检查 **`POST /api/v1/drops`** 的请求体：里面只包含 `{ lookupHash, salt, iv, ciphertext, ttlSec, burnAfterRead }`——既没有你的原文，也没有可选口令 `extraPin`，更不会在 URL、请求头或 JSON 中出现原始 6 位取件码；
3. 在另一台设备（或新标签页）取件时，检查 **`POST /api/v1/drops/claim`**：请求体只发送 `{ lookupHash }`，服务端返回 `{ salt, iv, ciphertext, burnAfterRead, expiresAt }` 由浏览器在本地完成解密；
4. 开启阅后即焚的情况下，用同一个 6 位码再取一次，服务端立刻返回 `404`。

这套真实架构目前运行在免费在线快传工具 **KaloKit CipherDrop**（[kalokit.com/drop](https://kalokit.com/drop)）里，专门解决不登社交软件跨电脑传密码、配置与文本片段的日常麻烦。如果你在浏览器端加密或边缘存储实践中遇到过有趣的边界问题，欢迎写信交流：[hello@kalokit.com](mailto:hello@kalokit.com)。

---

*KaloKit 为独立软件工作室，与 Etsy, Inc. 无任何隶属、合作或背书关系。*
