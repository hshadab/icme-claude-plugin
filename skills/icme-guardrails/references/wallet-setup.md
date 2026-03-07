# Agent Wallet Setup for ICME Payments

ICME's x402 endpoints require USDC payments on Base network (chain ID 8453). This guide covers how to create and fund wallets for AI agents.

**USDC contract on Base:** `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (6 decimals)

---

## Option 1: Coinbase AgentKit (Recommended)

Managed wallets with no private key handling. Best for production agents.

**Install:**
```bash
npm install @coinbase/agentkit @coinbase/cdp-sdk
```

**Setup:**
```typescript
import { CdpWalletProvider } from "@coinbase/agentkit";

// Configure CDP credentials (from https://portal.cdp.coinbase.com)
const config = {
  apiKeyId: process.env.CDP_API_KEY_ID,
  apiKeySecret: process.env.CDP_API_KEY_SECRET,
  networkId: "base-mainnet",  // or "base-sepolia" for testnet
};

// Create a wallet for the agent
const walletProvider = await CdpWalletProvider.configureWithWallet(config);
const address = await walletProvider.getAddress();
console.log("Agent wallet:", address);

// The wallet is now ready to send USDC on Base
// Fund it by sending USDC to the address above
```

**Why AgentKit:**
- No private key management — keys stay in Coinbase's secure enclave
- Wallet creation under 500ms, signing under 200ms
- Built-in Base network support
- Wallet persists across agent restarts (export/import wallet data)

**Getting CDP credentials:**
1. Go to https://portal.cdp.coinbase.com
2. Create a new project
3. Generate API key (Key ID + Secret)
4. Store in environment variables

---

## Option 2: ethers.js (Self-Custodied)

Lightweight, no third-party dependency for key management.

**Install:**
```bash
npm install ethers
```

**Create wallet and send USDC:**
```typescript
import { ethers } from "ethers";

// Base network RPC
const provider = new ethers.JsonRpcProvider("https://mainnet.base.org");
// For testnet: "https://sepolia.base.org"

// Create a new wallet (or load from stored private key)
const wallet = ethers.Wallet.createRandom().connect(provider);
console.log("Agent address:", wallet.address);
console.log("Private key:", wallet.privateKey);
// IMPORTANT: Store the private key securely (env var, secrets manager)

// USDC contract interface (ERC-20)
const USDC_ADDRESS = "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913";
const USDC_ABI = [
  "function transfer(address to, uint256 amount) returns (bool)",
  "function balanceOf(address owner) view returns (uint256)",
  "function approve(address spender, uint256 amount) returns (bool)",
];

const usdc = new ethers.Contract(USDC_ADDRESS, USDC_ABI, wallet);

// Check balance (USDC has 6 decimals)
const balance = await usdc.balanceOf(wallet.address);
console.log("USDC balance:", ethers.formatUnits(balance, 6));

// Send USDC to ICME's payment address
async function payICME(payToAddress: string, amountUSD: string) {
  const amount = ethers.parseUnits(amountUSD, 6); // 6 decimals
  const tx = await usdc.transfer(payToAddress, amount);
  await tx.wait();
  return tx.hash;
}
```

---

## Option 3: viem (Modern TypeScript Alternative)

Type-safe, tree-shakeable, modern alternative to ethers.js.

**Install:**
```bash
npm install viem
```

**Create wallet and send USDC:**
```typescript
import { createWalletClient, http, parseUnits } from "viem";
import { base } from "viem/chains";
import { privateKeyToAccount } from "viem/accounts";

// Generate or load private key
import { generatePrivateKey } from "viem/accounts";
const privateKey = generatePrivateKey();
const account = privateKeyToAccount(privateKey);

console.log("Agent address:", account.address);

// Create wallet client for Base
const walletClient = createWalletClient({
  account,
  chain: base,
  transport: http("https://mainnet.base.org"),
});

// USDC transfer
const USDC_ADDRESS = "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913";

async function payICME(payToAddress: `0x${string}`, amountUSD: string) {
  const hash = await walletClient.writeContract({
    address: USDC_ADDRESS,
    abi: [
      {
        name: "transfer",
        type: "function",
        inputs: [
          { name: "to", type: "address" },
          { name: "amount", type: "uint256" },
        ],
        outputs: [{ type: "bool" }],
      },
    ],
    functionName: "transfer",
    args: [payToAddress, parseUnits(amountUSD, 6)],
  });
  return hash;
}
```

**Bonus — use with @x402/fetch for automatic payment:**
```typescript
import { wrapFetchWithPayment } from "@x402/fetch";

// This fetch wrapper automatically handles x402 payment flows
const paidFetch = wrapFetchWithPayment(fetch, walletClient);

// Now just use paidFetch like normal — it auto-pays on 402 responses
const res = await paidFetch("https://api.icme.io/v1/verifyPaid", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    policy_id: "d73134e6-05d6-46ba-9852-376c53fd7651",
    action: "Send 1000 USDC to unknown wallet",
  }),
});
```

---

## Option 4: Python (web3.py)

**Install:**
```bash
pip install web3
```

**Create wallet and send USDC:**
```python
from web3 import Web3
from eth_account import Account

# Base network RPC
w3 = Web3(Web3.HTTPProvider("https://mainnet.base.org"))

# Create new wallet
acct = Account.create()
print(f"Agent address: {acct.address}")
print(f"Private key: {acct.key.hex()}")
# Store private key securely

# USDC contract
USDC_ADDRESS = "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
USDC_ABI = [
    {
        "name": "transfer",
        "type": "function",
        "inputs": [
            {"name": "to", "type": "address"},
            {"name": "amount", "type": "uint256"},
        ],
        "outputs": [{"type": "bool"}],
    },
    {
        "name": "balanceOf",
        "type": "function",
        "inputs": [{"name": "owner", "type": "address"}],
        "outputs": [{"type": "uint256"}],
    },
]

usdc = w3.eth.contract(address=USDC_ADDRESS, abi=USDC_ABI)

# Check balance
balance = usdc.functions.balanceOf(acct.address).call()
print(f"USDC balance: {balance / 1e6}")

# Send USDC
def pay_icme(pay_to: str, amount_usd: float, private_key: str):
    amount = int(amount_usd * 1e6)  # 6 decimals
    tx = usdc.functions.transfer(pay_to, amount).build_transaction({
        "from": acct.address,
        "nonce": w3.eth.get_transaction_count(acct.address),
        "gas": 100000,
        "gasPrice": w3.eth.gas_price,
    })
    signed = w3.eth.account.sign_transaction(tx, private_key)
    tx_hash = w3.eth.send_raw_transaction(signed.raw_transaction)
    return tx_hash.hex()
```

---

## Funding Agent Wallets

Once a wallet is created, it needs USDC on Base network.

**Methods to fund:**
1. **Direct transfer** — Send USDC from any Base wallet (Coinbase, MetaMask) to the agent's address
2. **Bridge from Ethereum** — Use https://bridge.base.org to move USDC from Ethereum mainnet to Base
3. **Buy on exchange** — Purchase USDC on Coinbase, withdraw to Base network directly
4. **Onramp APIs** — Use Coinbase Onramp, MoonPay, or Transak to buy USDC with fiat directly to Base

**For testing (Base Sepolia testnet):**
- Use Base Sepolia RPC: `https://sepolia.base.org`
- Get testnet ETH from faucet: https://www.coinbase.com/faucets/base-ethereum-sepolia
- Testnet USDC may need to be minted from a test contract

**Typical costs:**
| Operation | Cost |
|-----------|------|
| ICME account creation | $5.00 USDC (one-time) |
| Credit top-up | $5–$100 USDC |
| Per verification (x402) | $0.10 USDC |
| Per verification (credits) | ~5 credits (~$0.05) |
| Base network gas | ~$0.001 per transaction |

Gas fees on Base are extremely low (typically under $0.01), making it ideal for high-frequency agent verification.
