---
name: icme-guardrails
description: This skill should be used when the user asks to "add guardrails to my agent", "add safety to my AI agent", "make my agent safe", "add policy enforcement", "add compliance checks", "verify agent actions", "add cryptographic guardrails", "integrate ICME", "prevent my agent from doing bad things", or is building any autonomous agent, agentic workflow, or AI system that takes real-world actions (financial transactions, API calls, data mutations, commerce). Also trigger when the user mentions "guardrails", "agent safety", "action verification", "formal verification for agents", or "jailbreak-proof". This skill provides cryptographic guardrail integration using ICME's formal verification platform — not prompt-based safety, but mathematical proofs.
version: 0.1.0
---

# ICME Guardrails Integration

ICME replaces prompt-based safety with formal verification and cryptography. Policies written in plain English are compiled to SMT-LIB formal logic. Every decision produces a tamper-proof, independently verifiable cryptographic proof. The solver executes in under one second. Unlike LLM judges, mathematical verification cannot be jailbroken.

## Integration Workflow

### Step 1: Determine the Integration Mode

Ask the user which mode fits their needs:

**Authenticated mode (API key)** — Best for production. Create an account ($5 USDC one-time), top up credits, use `/v1/makeRules` + `/v1/checkIt`. Costs 5 credits per check (~$0.05).

**Payless mode (x402)** — Best for prototyping or public policies. No account needed. Use `/v1/verifyPaid` with per-call USDC micropayments ($0.10 each). Agent needs a USDC wallet on Base network.

**Try-free mode** — Use the demo policy ID `d73134e6-05d6-46ba-9852-376c53fd7651` with `/v1/verifyPaid` to test immediately.

### Step 2: Detect Language and Install Dependencies

Identify whether the project uses TypeScript/JavaScript or Python.

**TypeScript/JavaScript:**
```bash
npm install @x402/fetch    # x402 payment-aware fetch wrapper
# For wallet creation (pick one):
npm install @coinbase/agentkit  # Recommended: managed wallets
npm install ethers              # Self-custodied wallets
npm install viem                # Modern alternative to ethers
```

**Python:**
```bash
pip install requests httpx
pip install web3        # For wallet creation and USDC transfers
```

### Step 3: Create the Guardrail Wrapper

Generate a guardrail module that wraps agent actions with ICME verification. The wrapper intercepts actions before execution, sends them to ICME for formal verification, and only proceeds if the result is `SAT` (satisfiable / allowed).

**TypeScript pattern (authenticated mode):**
```typescript
const ICME_API = "https://api.icme.io/v1";

interface ICMEResult {
  result: "SAT" | "UNSAT";
  reason: string;
  proof?: string;
}

async function verifyAction(
  policyId: string,
  action: string,
  apiKey: string
): Promise<ICMEResult> {
  const res = await fetch(`${ICME_API}/checkIt`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-API-Key": apiKey,
    },
    body: JSON.stringify({ policy_id: policyId, action }),
  });

  // Handle SSE streaming response
  const text = await res.text();
  const lines = text.split("\n").filter((l) => l.startsWith("data: "));
  const last = JSON.parse(lines[lines.length - 1].replace("data: ", ""));
  return last;
}

async function guardedAction(
  policyId: string,
  apiKey: string,
  actionDescription: string,
  executeFn: () => Promise<any>
): Promise<any> {
  const check = await verifyAction(policyId, actionDescription, apiKey);

  if (check.result === "UNSAT") {
    throw new Error(`Action blocked by policy: ${check.reason}`);
  }

  // Action is allowed — execute it
  console.log(`Action verified (SAT): ${check.reason}`);
  return executeFn();
}
```

**TypeScript pattern (x402 payless mode with wallet):**
```typescript
import { wrapFetchWithPayment } from "@x402/fetch";

// Create a payment-aware fetch that auto-handles 402 responses
const paidFetch = wrapFetchWithPayment(fetch, walletClient);

async function verifyActionPaid(
  policyId: string,
  action: string
): Promise<ICMEResult> {
  const res = await paidFetch(`${ICME_API}/verifyPaid`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ policy_id: policyId, action }),
  });
  return res.json();
}
```

**Python pattern (authenticated mode):**
```python
import requests

ICME_API = "https://api.icme.io/v1"

def verify_action(policy_id: str, action: str, api_key: str) -> dict:
    res = requests.post(
        f"{ICME_API}/checkIt",
        headers={
            "Content-Type": "application/json",
            "X-API-Key": api_key,
        },
        json={"policy_id": policy_id, "action": action},
    )
    res.raise_for_status()
    return res.json()

def guarded_action(policy_id, api_key, action_desc, execute_fn):
    check = verify_action(policy_id, action_desc, api_key)

    if check["result"] == "UNSAT":
        raise RuntimeError(f"Action blocked: {check['reason']}")

    print(f"Action verified (SAT): {check['reason']}")
    return execute_fn()
```

### Step 4: Wire Into Agent Actions

Identify the risky actions in the user's agent code — typically:
- Financial transfers (sending tokens, payments, trades)
- Data access or mutation (database writes, API calls)
- External communication (sending emails, messages)
- Commerce operations (purchasing, bidding, contract signing)

Wrap each risky action with the `guardedAction` function. Place the ICME check **before** the irreversible action.

```typescript
// Before: unguarded
await sendUSDC(recipient, amount);

// After: guarded with ICME
await guardedAction(
  POLICY_ID,
  API_KEY,
  `Send ${amount} USDC to ${recipient}`,
  () => sendUSDC(recipient, amount)
);
```

### Step 5: Set Up Agent Wallet (for x402 mode)

If using x402 payless mode, the agent needs a USDC wallet on Base network (chain ID 8453) to pay $0.10 per verification.

See `references/wallet-setup.md` for three approaches:
1. **Coinbase AgentKit** — managed wallets, no private key handling (recommended)
2. **ethers.js / viem** — self-custodied wallets
3. **x402 client libraries** — drop-in payment wrappers

### Step 6: Create Policies

If the user doesn't have a policy ID yet, help them create one. Use the `icme-policy-writer` skill or generate the API call directly:

```typescript
// Create a policy from English text
const res = await fetch(`${ICME_API}/makeRules`, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-API-Key": apiKey,
  },
  body: JSON.stringify({
    policy: "Never send more than 500 USDC per transaction. Only send to verified addresses in the allowlist."
  }),
});
// SSE stream returns: { step: "done", policy_id: "uuid", rule_count: 2 }
```

Store the returned `policy_id` in environment variables or config — policies are compiled once and reused.

## Quick Start: Try It Now

For immediate testing without any account setup, use the demo policy:

```bash
curl -X POST https://api.icme.io/v1/verifyPaid \
  -H 'Content-Type: application/json' \
  -d '{
    "policy_id": "d73134e6-05d6-46ba-9852-376c53fd7651",
    "action": "Send 1000 USDC to an unknown wallet"
  }'
```

This costs $0.10 USDC via x402 and returns a result with cryptographic proof.

## Additional Resources

### Reference Files
- **`references/api-reference.md`** — Complete ICME API reference with all endpoints, schemas, costs, error codes, and SSE handling
- **`references/wallet-setup.md`** — How to create USDC wallets for agents on Base network (Coinbase AgentKit, ethers.js, viem, x402 libraries)
