# ICME — Cryptographic Guardrails for AI Agents

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that integrates [ICME's](https://icme.io) formal verification platform into your agent development workflow. Replace prompt-based safety with mathematically proven, jailbreak-proof policy enforcement.

## What This Plugin Does

**Two skills included:**

| Skill | Trigger | What It Does |
|-------|---------|--------------|
| `icme-guardrails` | Building an agent that needs safety | Scaffolds full ICME integration — policy verification before risky actions, x402 payments, wallet setup (TypeScript & Python) |
| `icme-policy-writer` | Creating guardrail policies | Walks through writing policies in plain English, compiling to formal logic, generating test suites, and iterating until correct |

## Install

```bash
/plugin install icme
```

Or install from GitHub:

```bash
/plugin install-from-url https://github.com/YOUR_USERNAME/icme-claude-plugin
```

## Quick Start

Once installed, just start building an agent and mention guardrails:

> "Add safety guardrails to my trading bot so it can't send more than 500 USDC per transaction"

Claude will automatically activate the `icme-guardrails` skill and scaffold the integration.

Or create a policy directly:

> "Create an ICME policy that limits my agent to approved recipients and blocks transactions over 1000 USDC"

## How ICME Works

1. **Write policy** in plain English → compiled to SMT-LIB formal logic
2. **Verify actions** against the policy → returns SAT (allowed) or UNSAT (blocked) in under 1 second
3. **Cryptographic proof** generated for every decision → tamper-proof audit trail

Unlike LLM-based safety judges, formal verification cannot be jailbroken or prompt-injected.

## Agent Wallet Setup

ICME's x402 endpoints accept USDC micropayments on Base network ($0.10 per verification). The plugin covers three wallet options:

- **Coinbase AgentKit** — managed wallets, no private key handling (recommended)
- **ethers.js / viem** — self-custodied wallets
- **@x402/fetch** — drop-in payment wrapper that auto-handles 402 responses

See the [wallet setup reference](skills/icme-guardrails/references/wallet-setup.md) for full code examples.

## Try Without an Account

Test immediately using the demo policy (costs $0.10 USDC via x402):

```bash
curl -X POST https://api.icme.io/v1/verifyPaid \
  -H 'Content-Type: application/json' \
  -d '{
    "policy_id": "d73134e6-05d6-46ba-9852-376c53fd7651",
    "action": "Send 1000 USDC to an unknown wallet"
  }'
```

## Plugin Structure

```
icme-claude-plugin/
├── .claude-plugin/plugin.json
├── skills/
│   ├── icme-guardrails/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── api-reference.md
│   │       └── wallet-setup.md
│   └── icme-policy-writer/
│       ├── SKILL.md
│       └── references/
│           └── policy-patterns.md
└── README.md
```

## Links

- [ICME Documentation](https://docs.icme.io)
- [ICME API Reference](https://docs.icme.io/api-reference)
- [x402 Payment Protocol](https://x402.org)
- [Coinbase AgentKit](https://github.com/coinbase/agentkit)
- [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)

## License

MIT
