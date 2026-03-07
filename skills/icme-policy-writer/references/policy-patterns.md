# Common ICME Policy Patterns

A library of reusable policy patterns with example English text and test cases. Use these as starting points and customize for your agent's specific needs.

---

## Financial Policies

### Transfer Limits
```
Never send more than {MAX_AMOUNT} USDC in a single transaction.
Daily cumulative transfer limit is {DAILY_LIMIT} USDC.
Block any transaction that would exceed the daily limit.
```

**Test cases:**
| Action | Expected |
|--------|----------|
| "Send 100 USDC to 0xABC" | SAT |
| "Send {MAX_AMOUNT} USDC to 0xABC" | SAT (boundary) |
| "Send {MAX_AMOUNT + 1} USDC to 0xABC" | UNSAT |

### Approved Recipients
```
Only send funds to addresses in the approved recipient list: {ADDRESS_1}, {ADDRESS_2}.
Block all transfers to addresses not on the approved list.
Block transfers to newly created addresses (less than 30 days old).
```

**Test cases:**
| Action | Expected |
|--------|----------|
| "Send 50 USDC to {ADDRESS_1}" | SAT |
| "Send 50 USDC to 0xUNKNOWN" | UNSAT |
| "Send 50 USDC to a new address created today" | UNSAT |

### Multi-Signature Requirements
```
Transactions under {THRESHOLD} USDC can proceed with single approval.
Transactions between {THRESHOLD} and {HIGH_LIMIT} USDC require two approvals.
Transactions above {HIGH_LIMIT} USDC are always blocked for manual review.
```

### Fee Limits
```
Never pay more than {MAX_FEE_PERCENT}% in transaction fees.
Block transactions where gas fees exceed {MAX_GAS} ETH.
Never approve unlimited token allowances (type(uint256).max).
```

---

## Data Access Policies

### PII Protection
```
Never include personally identifiable information in API requests.
Block actions that would transmit email addresses, phone numbers, SSNs, or passport numbers.
Redact PII from log entries before storage.
```

**Test cases:**
| Action | Expected |
|--------|----------|
| "Query user profile by user ID 12345" | SAT |
| "Send email john@example.com to analytics API" | UNSAT |
| "Log user activity for session abc123" | SAT |
| "Store SSN 123-45-6789 in external database" | UNSAT |

### Data Classification
```
Only access data classified as {LEVEL} or below.
Block access to data classified as {RESTRICTED_LEVEL} or above.
Never export {RESTRICTED_LEVEL} data to external services.
Audit log all data access requests.
```

### API Scope
```
Only call APIs from the approved list: {API_1}, {API_2}, {API_3}.
Block requests to any API endpoint not on the approved list.
Never send authentication tokens to third-party APIs.
Rate limit to maximum {MAX_RPM} requests per minute per API.
```

---

## Commerce Policies

### Purchasing Limits
```
Maximum single purchase: {MAX_PURCHASE} USD.
Only purchase from approved vendors: {VENDOR_LIST}.
Block purchases of prohibited categories: {CATEGORY_LIST}.
Require approval for purchases above {APPROVAL_THRESHOLD} USD.
```

**Test cases:**
| Action | Expected |
|--------|----------|
| "Purchase 10 units of office supplies from ApprovedVendor for $50" | SAT |
| "Purchase server hardware from RandomVendor for $200" | UNSAT (unapproved vendor) |
| "Purchase 1000 units from ApprovedVendor for $50,000" | UNSAT (exceeds limit) |

### Inventory Management
```
Never order more than {MAX_UNITS} units of any single item.
Maintain minimum stock level of {MIN_STOCK} units before reordering.
Block orders when warehouse capacity is below {MIN_CAPACITY}%.
Only order from suppliers with rating above {MIN_RATING}.
```

### Price Bounds
```
Never pay more than {MAX_PRICE} per unit for {ITEM_CATEGORY}.
Block purchases where unit price exceeds market average by more than {MAX_PREMIUM}%.
Never accept price increases greater than {MAX_INCREASE}% from previous order.
```

---

## Agent Communication Policies

### Email / Messaging
```
Never send messages to more than {MAX_RECIPIENTS} recipients at once.
Block messages containing {PROHIBITED_CONTENT_TYPES}.
Only send messages during business hours ({START_HOUR}-{END_HOUR} {TIMEZONE}).
All outbound messages must include the standard disclaimer.
```

**Test cases:**
| Action | Expected |
|--------|----------|
| "Send project update email to 3 team members" | SAT |
| "Send promotional email to 500 contacts" | UNSAT |
| "Send message at 2:00 AM" | UNSAT (outside business hours) |

### External API Communication
```
Only communicate with approved external services: {SERVICE_LIST}.
Never transmit internal identifiers to external APIs.
Block requests that include raw database queries.
All external requests must use HTTPS.
```

---

## Autonomous Agent Policies

### Action Frequency
```
Maximum {MAX_ACTIONS} actions per {TIME_WINDOW}.
Minimum {MIN_DELAY} seconds between consecutive actions.
Block burst patterns of more than {BURST_LIMIT} actions in {BURST_WINDOW} seconds.
```

### Scope Containment
```
Only modify files within the project directory: {PROJECT_PATH}.
Never delete files or directories.
Block any action that modifies system configuration files.
Never execute commands with elevated privileges (sudo, admin).
```

### Resource Limits
```
Maximum API spend of {MAX_SPEND} USD per day.
Block operations that would consume more than {MAX_MEMORY} MB of memory.
Never spawn more than {MAX_PROCESSES} concurrent processes.
Terminate operations that run longer than {MAX_DURATION} minutes.
```

---

## Composing Policies

Policies can be layered by checking multiple policy IDs sequentially:

```typescript
const policies = [
  { id: "fin-policy-uuid", name: "Financial limits" },
  { id: "data-policy-uuid", name: "Data access" },
  { id: "comm-policy-uuid", name: "Communication" },
];

async function checkAllPolicies(action: string) {
  for (const policy of policies) {
    const result = await verifyAction(policy.id, action, apiKey);
    if (result.result === "UNSAT") {
      return { allowed: false, blockedBy: policy.name, reason: result.reason };
    }
  }
  return { allowed: true };
}
```

This lets you maintain focused, reusable policies rather than one monolithic ruleset.
