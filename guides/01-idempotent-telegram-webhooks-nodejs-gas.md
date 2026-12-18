# Eliminating Duplicate Telegram Alerts and HMAC Timing Leaks in Node.js v24 and Google Apps Script

Most production webhook-to-Telegram integrations fail silently in three predictable places: naive string comparison (`===`) on HMAC signatures, unguarded retry storms when an upstream queue retries a `502` or cold-start timeout, and unescaped `<`, `>`, or `&` characters inside user order fields causing `sendMessage` to fail with `HTTP 400: Bad Request: can't parse entities`.

This guide walks through a lightweight, zero-dependency pattern across **Node.js v24** (and WebCrypto edge runtimes) paired with **Google Apps Script (`LockService`)** so order notifications arrive **at most once**, validate in **constant time**, and never lose formatting under real customer data.

---

## 1. Constant-Time Secret & Signature Verification

Using `req.headers['x-secret'] === process.env.SECRET` returns on the first mismatched byte, leaking prefix information over repeated timing probes—and worse, naive length mismatches throw `RangeError` inside Node's `crypto.timingSafeEqual` if buffers are not length-checked first.

### Node.js v24 (`node:crypto`) Helper

```js
import crypto from "node:crypto";

export function verifySecretHeader(received, expected) {
  if (typeof received !== "string" || typeof expected !== "string") {
    return false;
  }
  const a = Buffer.from(received, "utf8");
  const b = Buffer.from(expected, "utf8");
  if (a.length !== b.length) {
    // Perform a dummy equal-length comparison before returning false
    crypto.timingSafeEqual(b, b);
    return false;
  }
  return crypto.timingSafeEqual(a, b);
}

export function verifyHmacSha256Hex(rawBodyBuffer, headerHex, secret) {
  if (!headerHex || typeof headerHex !== "string") return false;
  const normalized = headerHex.replace(/^sha256=/i, "").trim().toLowerCase();
  if (!/^[0-9a-f]{64}$/.test(normalized)) return false;

  const expectedHex = crypto
    .createHmac("sha256", secret)
    .update(rawBodyBuffer)
    .digest("hex");

  return crypto.timingSafeEqual(
    Buffer.from(normalized, "hex"),
    Buffer.from(expectedHex, "hex")
  );
}
```

### Key Pitfalls Avoided
- **Verify against the raw body bytes, never `JSON.stringify(parsed)`:** Whitespace and key ordering differ between senders, breaking valid HMACs after `JSON.parse()`.
- **Validate `X-Telegram-Bot-Api-Secret-Token` with `verifySecretHeader`:** When registering your Telegram webhook via `setWebhook`, supply a random 32+ character `secret_token`. Telegram attaches that value on every callback update so unauthenticated callers are rejected before touching your bot logic.

---

## 2. Idempotency Guard Against Concurrent Webhook Retries

Webhook providers (Stripe, Shopify, Telegram, payment gateways) retry aggressively whenever your handler takes longer than ~3–5 seconds or returns a non-`2xx` code. Without an idempotency store, a slow cold start produces 2–5 duplicate order notifications.

For single-instance Node.js relays backed by `node:sqlite` (built directly into Node.js v24) or SQLite WAL, deduplicate atomically **before** invoking Telegram:

```js
import { DatabaseSync } from "node:sqlite";

const db = new DatabaseSync("./webhook_state.db");
db.exec(`
  PRAGMA journal_mode = WAL;
  CREATE TABLE IF NOT EXISTS processed_events (
    event_id TEXT PRIMARY KEY,
    created_at INTEGER NOT NULL
  );
`);

const claimStmt = db.prepare(
  "INSERT OR IGNORE INTO processed_events (event_id, created_at) VALUES (?, ?)"
);

export function tryClaimDelivery(eventId) {
  const res = claimStmt.run(String(eventId), Date.now());
  return res.changes === 1;
}
```

Because `PRIMARY KEY` uniqueness runs inside a single serialized SQLite write transaction, two identical webhook retries arriving milliseconds apart never both receive `changes === 1`. Acknowledge known duplicates with `HTTP 200 OK` so the upstream provider stops retrying immediately.

---

## 3. Bulletproof HTML Escaping for Telegram `sendMessage`

MarkdownV2 requires escaping 18 reserved characters (`_`, `*`, `[`, `]`, `(`, `)`, `~`, `` ` ``, `>`, `#`, `+`, `-`, `=`, `|`, `{`, `}`, `.`, `!`), which routinely breaks when customers include hyphens in phone numbers or dots in prices. Switching to `parse_mode: "HTML"` shrinks the escaping surface to **just three characters**:

```js
export function escapeTelegramHtml(value) {
  return String(value ?? "")
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;");
}

export function formatOrderAlert(order) {
  return [
    `<b>New Order #${escapeTelegramHtml(order.id)}</b>`,
    `Customer: ${escapeTelegramHtml(order.customerName)}`,
    `Amount: <code>${escapeTelegramHtml(order.total)}</code>`,
    `Note: ${escapeTelegramHtml(order.note || "None")}`,
  ].join("\n");
}
```

---

## 4. Concurrency-Safe Google Apps Script (`LockService`) Pattern

When teams trigger Telegram alerts directly inside Google Sheets (`onEdit`, `onFormSubmit`, or `doPost`), concurrent sheet edits frequently race on status cells and send duplicate alerts. Wrapping the critical read-check-send-mark section in `LockService.getScriptLock()` prevents overlapping triggers:

```javascript
function notifyOrderRowSafe(rowIndex) {
  const lock = LockService.getScriptLock();
  if (!lock.tryLock(8000)) {
    Logger.log("Skipped row %s: lock busy", rowIndex);
    return;
  }
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Orders");
    const range = sheet.getRange(rowIndex, 1, 1, 5);
    const [orderId, customer, total, status, alertedFlag] = range.getValues()[0];

    if (alertedFlag === "SENT" || status !== "CONFIRMED") return;

    const props = PropertiesService.getScriptProperties();
    const botToken = props.getProperty("TG_BOT_TOKEN");
    const chatId = props.getProperty("TG_CHAT_ID");

    const text =
      "<b>Confirmed Order #" + escapeHtml(orderId) + "</b>\n" +
      "Client: " + escapeHtml(customer) + "\nTotal: " + escapeHtml(total);

    const resp = UrlFetchApp.fetch(
      "https://api.telegram.org/bot" + botToken + "/sendMessage",
      {
        method: "post",
        contentType: "application/json",
        payload: JSON.stringify({ chat_id: chatId, text: text, parse_mode: "HTML" }),
        muteHttpExceptions: true,
      }
    );

    if (resp.getResponseCode() === 200) {
      sheet.getRange(rowIndex, 5).setValue("SENT");
      SpreadsheetApp.flush();
    }
  } finally {
    lock.releaseLock();
  }
}

function escapeHtml(v) {
  return String(v == null ? "" : v)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
}
```

## Verification Checklist Before Deploying
1. Store secrets exclusively in environment variables or `PropertiesService.getScriptProperties()`—never commit tokens into `Code.gs` or client bundles.
2. Test malformed `<script>` / `&` customer strings against `escapeTelegramHtml` in a local unit test first.
3. Fire two simultaneous `curl` POST requests with the same delivery ID and confirm SQLite / `LockService` emits exactly **1** Telegram alert and returns `200 OK` to both requests.
