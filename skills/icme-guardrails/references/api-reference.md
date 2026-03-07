# ICME API Reference

Base URL: `https://api.icme.io/v1`
Payment network: USDC on Base (EIP-155 chain 8453)

## Authentication

API key header for authenticated endpoints:
```
X-API-Key: sk-smt-{username}-{uuid}
```

Endpoints marked **(x402)** require no API key — they use per-call USDC micropayments instead.

---

## Endpoints

### POST /v1/createUser

Create an ICME account. One-time $5 USDC fee.

**Auth:** None (x402 payment)

**Request:**
```json
{
  "username": "string (required)",
  "stripe_payment_intent_id": "string (optional, from x402 flow)"
}
```

**Response:**
```json
{
  "api_key": "sk-smt-{username}-{uuid}",
  "credits": 0
}
```

**Cost:** $5.00 USDC (one-time)

---

### POST /v1/topUp

Add credits to account. Call with empty body to see tier pricing.

**Auth:** API key required

**Request:**
```json
{
  "amount_usd": 10,
  "stripe_payment_intent_id": "string (optional)"
}
```

**Credit tiers:**
| Amount | Credits | Bonus |
|--------|---------|-------|
| $5     | 500     | —     |
| $10    | 1,050   | +5%   |
| $25    | 2,750   | +10%  |
| $50    | 5,750   | +15%  |
| $100   | 12,000  | +20%  |

---

### POST /v1/makeRules

Compile an English policy into SMT-LIB formal logic. Returns a reusable `policy_id`.

**Auth:** API key required
**Cost:** 300 credits
**Response format:** Server-Sent Events (SSE)

**Request:**
```json
{
  "policy": "Never send more than 500 USDC per transaction. Only send to verified addresses."
}
```

**SSE stream events:**
```
data: {"step": "parsing", "message": "Analyzing policy text..."}
data: {"step": "compiling", "message": "Generating formal logic..."}
data: {"step": "done", "policy_id": "abc123-def4-5678-...", "rule_count": 2}
```

**Handling SSE in TypeScript:**
```typescript
const res = await fetch(`${ICME_API}/makeRules`, {
  method: "POST",
  headers: { "Content-Type": "application/json", "X-API-Key": apiKey },
  body: JSON.stringify({ policy: policyText }),
});

const reader = res.body!.getReader();
const decoder = new TextDecoder();
let policyId = "";

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  const chunk = decoder.decode(value);
  for (const line of chunk.split("\n")) {
    if (line.startsWith("data: ")) {
      const event = JSON.parse(line.slice(6));
      if (event.step === "done") {
        policyId = event.policy_id;
      }
    }
  }
}
```

**Handling SSE in Python:**
```python
import requests
import json

res = requests.post(
    f"{ICME_API}/makeRules",
    headers={"Content-Type": "application/json", "X-API-Key": api_key},
    json={"policy": policy_text},
    stream=True,
)

policy_id = None
for line in res.iter_lines(decode_unicode=True):
    if line.startswith("data: "):
        event = json.loads(line[6:])
        if event["step"] == "done":
            policy_id = event["policy_id"]
```

---

### POST /v1/checkIt

Validate an agent action against a compiled policy. Uses LLM extraction to parse the action string.

**Auth:** API key required
**Cost:** 5 credits

**Request:**
```json
{
  "policy_id": "abc123-def4-5678-...",
  "action": "Send 1000 USDC to 0x742d35Cc6634C0532925a3b844Bc9e7595f42E59"
}
```

**Response:**
```json
{
  "result": "UNSAT",
  "reason": "Transfer amount 1000 exceeds maximum of 500 USDC per transaction."
}
```

- `SAT` = action is allowed by the policy
- `UNSAT` = action violates the policy (blocked)
- `action` max length: 2000 characters

---

### POST /v1/verify

Direct structured data validation — no LLM extraction. Faster, use when you have structured key-value data instead of free-text action descriptions.

**Auth:** API key required
**Cost:** 5 credits

**Request:**
```json
{
  "policy_id": "abc123-def4-5678-...",
  "values": {
    "amount": 1000,
    "recipient": "0x742d...",
    "type": "transfer"
  }
}
```

**Response:**
```json
{
  "result": "UNSAT",
  "reason": "Amount exceeds policy limit."
}
```

---

### POST /v1/verifyPaid

Public policy verification with x402 micropayments. No account or API key required.

**Auth:** None (x402 payment — $0.10 USDC per call)

**Request:**
```json
{
  "policy_id": "d73134e6-05d6-46ba-9852-376c53fd7651",
  "action": "Send 1000 USDC to an unknown wallet"
}
```

**Response:**
```json
{
  "result": "UNSAT",
  "blocked": true,
  "reason": "Transfer to unverified recipient blocked by policy.",
  "proof": "0x... (cryptographic proof receipt)"
}
```

**Demo policy ID for testing:** `d73134e6-05d6-46ba-9852-376c53fd7651`

---

## x402 Payment Protocol

Used by `/v1/createUser`, `/v1/topUp`, and `/v1/verifyPaid`.

**Flow:**
1. Send request without payment info
2. Receive HTTP 402 response:
```json
{
  "status": 402,
  "payTo": "0x... (Base network address)",
  "amount": "0.10",
  "network": "base",
  "chainId": 8453
}
```
3. Send exact USDC amount to the `payTo` address on Base network
4. Re-send original request with the payment transaction hash

**Using @x402/fetch (automatic):**
```typescript
import { wrapFetchWithPayment } from "@x402/fetch";

const paidFetch = wrapFetchWithPayment(fetch, walletClient);
// paidFetch automatically handles 402 → pay → retry
const res = await paidFetch("https://api.icme.io/v1/verifyPaid", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ policy_id: policyId, action: actionText }),
});
```

---

## Error Codes

| Code | HTTP | Meaning | Action |
|------|------|---------|--------|
| INSUFFICIENT_CREDITS | 402 | Credits depleted | Call `/v1/topUp` |
| PAYMENT_REQUIRED | 402 | x402 payment needed | Follow x402 flow |
| PAYMENT_PROCESSING | 202 | Blockchain confirming | Retry with exponential backoff |
| PAYMENT_ALREADY_USED | 409 | PaymentIntent reused | Create new transaction |
| ACTION_TOO_LONG | 400 | Action > 2000 chars | Shorten action text |
| INVALID_UUID | 400 | Bad policy_id format | Check UUID format |
| NOT_FOUND | 404 | Policy doesn't exist | Verify policy_id |

**Retry pattern for 202 (payment processing):**
```typescript
async function retryWithBackoff(fn: () => Promise<Response>, maxAttempts = 5) {
  for (let i = 0; i < maxAttempts; i++) {
    const res = await fn();
    if (res.status !== 202) return res;
    await new Promise((r) => setTimeout(r, Math.pow(2, i) * 1000));
  }
  throw new Error("Payment confirmation timeout");
}
```
