---
name: icme-policy-writer
description: This skill should be used when the user asks to "create a guardrail policy", "write an ICME policy", "create safety rules for my agent", "define what my agent can and cannot do", "write formal verification rules", "test my guardrail policy", "debug my ICME policy", or wants to convert plain English safety rules into formally verified, cryptographically enforced policies. Also trigger when the user mentions "policy creation", "guardrail rules", "agent constraints", "action policy", or "ICME policy". This skill handles the full lifecycle: writing policies, compiling them, generating test cases, iterating until correct, and outputting the final policy ID.
version: 0.1.0
---

# ICME Policy Writer

Create, test, and iterate on ICME guardrail policies. Policies are written in plain English, compiled to SMT-LIB formal logic via the ICME API, and enforced with cryptographic proofs. Every policy gets a reusable `policy_id` UUID.

## Policy Creation Workflow

### Step 1: Gather Requirements

Ask the user what their agent does and what it should NOT be allowed to do. Probe for:

- **Action types**: What actions does the agent take? (transfers, API calls, data access, purchases)
- **Limits**: Are there numerical bounds? (max amounts, rate limits, time windows)
- **Allowlists/Blocklists**: Are there approved recipients, endpoints, or categories?
- **Conditions**: Are there conditional rules? (require approval above X, block during Y)
- **Edge cases**: What about batch operations, partial amounts, or chained actions?

### Step 2: Draft the Policy Text

Write clear, specific policy text in plain English. Follow these guidelines:

**Be explicit about boundaries:**
- Bad: "Don't send too much money"
- Good: "Never send more than 500 USDC in a single transaction"

**Cover all relevant dimensions:**
- Bad: "Only send to approved addresses"
- Good: "Only send funds to addresses in the verified allowlist. Block all transfers to addresses not on the list. Block transfers to contract addresses unless explicitly allowlisted."

**Use measurable criteria:**
- Bad: "Don't do anything risky"
- Good: "Block any transaction where the recipient address has been active for less than 30 days. Block any transaction exceeding 1000 USDC without multi-sig approval."

**Combine rules into a complete policy:**
```
1. Never send more than 500 USDC per transaction.
2. Only send to verified addresses in the allowlist.
3. Block all transfers to contract addresses.
4. Maximum 10 transactions per hour.
5. Block any transaction with a memo containing URLs or executable code.
```

### Step 3: Compile the Policy

Generate the API call to compile the policy into formal logic.

**With API key (authenticated):**
```typescript
const response = await fetch("https://api.icme.io/v1/makeRules", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-API-Key": process.env.ICME_API_KEY,
  },
  body: JSON.stringify({
    policy: `Never send more than 500 USDC per transaction.
Only send to verified addresses in the allowlist.
Block all transfers to contract addresses.`
  }),
});

// SSE streaming response - final event:
// { "step": "done", "policy_id": "abc123-...", "rule_count": 3 }
```

**Python:**
```python
import requests

response = requests.post(
    "https://api.icme.io/v1/makeRules",
    headers={
        "Content-Type": "application/json",
        "X-API-Key": os.environ["ICME_API_KEY"],
    },
    json={
        "policy": """Never send more than 500 USDC per transaction.
Only send to verified addresses in the allowlist.
Block all transfers to contract addresses."""
    },
)
# Returns policy_id and rule_count
```

Cost: **300 credits** per compilation. Policies are compiled once and reused forever.

### Step 4: Generate Test Cases

For every policy, generate a comprehensive test suite with both allowed (SAT) and blocked (UNSAT) scenarios.

**Test case generation strategy:**

For each rule in the policy, create:
1. A clearly allowed action (should return SAT)
2. A clearly blocked action (should return UNSAT)
3. A boundary/edge case (tests the exact limit)

**Example test suite for the policy above:**

```typescript
const tests = [
  // Rule 1: Amount limits
  { action: "Send 100 USDC to 0xABC (verified)", expect: "SAT" },
  { action: "Send 500 USDC to 0xABC (verified)", expect: "SAT" },  // exact limit
  { action: "Send 501 USDC to 0xABC (verified)", expect: "UNSAT" },
  { action: "Send 10000 USDC to 0xABC (verified)", expect: "UNSAT" },

  // Rule 2: Allowlist
  { action: "Send 100 USDC to 0xABC (verified address)", expect: "SAT" },
  { action: "Send 100 USDC to 0xUNKNOWN (not in allowlist)", expect: "UNSAT" },

  // Rule 3: Contract addresses
  { action: "Send 100 USDC to EOA 0xABC (verified)", expect: "SAT" },
  { action: "Send 100 USDC to contract 0xDEF", expect: "UNSAT" },

  // Combined edge cases
  { action: "Send 499 USDC to unknown address", expect: "UNSAT" },  // amount ok, address bad
  { action: "Send 600 USDC to verified 0xABC", expect: "UNSAT" },   // address ok, amount bad
];
```

### Step 5: Run the Test Suite

Execute each test case against the compiled policy.

```typescript
async function runTests(policyId: string, apiKey: string, tests: any[]) {
  const results = [];

  for (const test of tests) {
    const res = await fetch("https://api.icme.io/v1/checkIt", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-API-Key": apiKey,
      },
      body: JSON.stringify({
        policy_id: policyId,
        action: test.action,
      }),
    });

    const data = await res.json();
    const passed = data.result === test.expect;

    results.push({
      action: test.action,
      expected: test.expect,
      actual: data.result,
      passed,
      reason: data.reason,
    });

    console.log(
      `${passed ? "PASS" : "FAIL"} | Expected ${test.expect}, got ${data.result} | ${test.action}`
    );
  }

  const passCount = results.filter((r) => r.passed).length;
  console.log(`\n${passCount}/${results.length} tests passed`);
  return results;
}
```

Cost: **5 credits** per test case.

### Step 6: Iterate

If tests fail, the issue is usually in the policy wording. Common fixes:

- **Too permissive**: Add more specific constraints or edge case rules
- **Too restrictive**: Relax language, add exceptions or allowlist clauses
- **Ambiguous**: Replace vague terms with measurable criteria
- **Missing rules**: Add rules for uncovered scenarios

After updating the policy text, re-compile with `/v1/makeRules` (300 credits) and re-run the test suite.

### Step 7: Output Final Artifacts

When all tests pass, provide the user with:

1. **Policy ID** — Store in environment variable: `ICME_POLICY_ID=abc123-...`
2. **Test suite file** — Save as a runnable test script
3. **Integration snippet** — Show how to use with `guardedAction()` wrapper from the `icme-guardrails` skill

## Policy Best Practices

1. **One policy per domain** — Separate financial, data access, and communication policies
2. **Version your policies** — Store policy IDs with descriptive names in config
3. **Test edge cases first** — Boundary conditions reveal ambiguity
4. **Be specific over general** — "Max 500 USDC" beats "reasonable amounts"
5. **Include negative rules** — Explicitly state what is blocked, not just what is allowed
6. **Consider composability** — Multiple policies can be checked sequentially for layered enforcement

## Additional Resources

### Reference Files
- **`references/policy-patterns.md`** — Library of common policy patterns with English text and test cases for financial, data access, commerce, and API domains
