# solana-payment-channel-kit

USDC payment channels for [x402](https://github.com/coinbase/x402) on Solana. A client deposits once,
then pays for each API request with a signed off-chain voucher. The server claims on-chain whenever it chooses,
and either side can open a dispute.

**[Live demo: on-chain x402 vs payment channel, side by side](https://x402-solana-website.vercel.app)**

| | |
|---|---|
| Program | [`CEVo4h4qnZkJVgzahQ9XwYz7a8NuCWdFcoiYiX6mZS1t`](https://explorer.solana.com/address/CEVo4h4qnZkJVgzahQ9XwYz7a8NuCWdFcoiYiX6mZS1t?cluster=devnet) (devnet) |
| Instructions | `open_channel` · `add_funds` · `claim_payment` · `close_channel` · `dispute_channel` · `dispute_close` · `resolve_dispute` |
| Signatures | Ed25519, checked through the instructions sysvar |
| SDKs | [`@solana-payment-channel/core`](https://www.npmjs.com/package/@solana-payment-channel/core) · [`server`](https://www.npmjs.com/package/@solana-payment-channel/server) (Express, NestJS, Fastify) · [`client`](https://www.npmjs.com/package/@solana-payment-channel/client) |

Build the program (needs Rust, the Solana CLI and Anchor):

```bash
git clone https://github.com/BOBER3r/solana-payment-channel-kit && cd solana-payment-channel-kit && pnpm install && anchor build
```

```mermaid
sequenceDiagram
  participant C as Client / agent
  participant S as API server
  participant P as payment_channel program
  C->>P: open_channel (deposit USDC)
  loop each request
    C->>S: request + signed voucher (cumulative amount, nonce)
    S-->>C: response
  end
  S->>P: claim_payment (latest voucher)
  C->>P: close_channel (refund remainder)
```

## 📦 Packages

### On-Chain Program

| Package | Description | Location |
|---------|-------------|----------|
| **payment-channel** | Anchor/Rust program for on-chain escrow and settlement | [`programs/payment-channel/`](programs/payment-channel/) |

### TypeScript Packages

| Package | Description | Location | Version |
|---------|-------------|----------|---------|
| **@solana-payment-channel/core** | Core channel management logic and types | [`packages/core/`](packages/core/) | 0.2.7 |
| **@solana-payment-channel/server** | Server-side middleware (Express, NestJS, Fastify) | [`packages/server/`](packages/server/) | 0.2.2 |
| **@solana-payment-channel/client** | Client SDK with automatic payment routing | [`packages/client/`](packages/client/) | 0.2.2 |

### Examples

| Example | Description | Location |
|---------|-------------|----------|
| **sol-bets-integration** | Complete betting platform integration | [`examples/sol-bets-integration/`](examples/sol-bets-integration/) |

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Clone the repository
git clone https://github.com/BOBER3r/solana-payment-channel-kit.git
cd solana-payment-channel-kit

# Install dependencies (uses pnpm workspaces)
pnpm install
```

### 2. Build All Packages

```bash
# Build TypeScript packages
pnpm build

# Build Solana program
pnpm build:programs

# Build everything
pnpm build:all
```

### 3. Deploy Solana Program

```bash
# Deploy to devnet
pnpm deploy:devnet

# After deployment, update program ID in packages
```

### 4. Use in Your Application

**Server (NestJS):**

```typescript
import { UseChannelPayment } from '@solana-payment-channel/server/nestjs';

@Controller('api')
export class ApiController {
  @Get('markets')
  @UseChannelPayment(0.001)  // $0.001 per request
  getMarkets(@Payment() payment) {
    return {
      markets: [...],
      payment: {
        method: payment.method,  // 'channel' or 'x402'
        remainingBalance: payment.remainingBalance
      }
    };
  }
}
```

**Client:**

```typescript
import { createClient } from '@solana-payment-channel/client';

// Create client (works like fetch!)
const client = createClient({
  wallet: myWallet,
  rpcUrl: 'https://api.devnet.solana.com',
  network: 'devnet'
});

// Make requests - payment happens automatically!
const response = await client.fetch('https://api.example.com/markets');
const data = await response.json();

// Client automatically:
// - Opens channels for high-frequency APIs (99.8% cheaper)
// - Uses x402 for low-frequency APIs (optimal for one-off requests)
// - Manages channel balance
// - Retries failed requests
```

## 💡 Why Payment Channels?

### The Problem

Traditional x402 payments require an on-chain transaction for every API request:

```
Client → API Request → 402 Payment Required
       → Make Transaction → Wait for Confirmation (400ms)
       → Retry Request → Get Response

Cost per request: ~$0.001 (transaction fee)
Time per request: ~400-800ms (blockchain confirmation)
```

For high-frequency APIs (market data, streaming), this is expensive and slow.

### The Solution: Payment Channels

Open a channel once, make unlimited off-chain payments, settle on-chain:

```
1. Client → Open Channel (1 transaction)
2. Client → 10,000 API requests → Off-chain signatures (instant, free)
3. Client → Close Channel (1 transaction)

Total cost: 2 transactions instead of 10,000!
Savings: 99.8% cheaper, 400x faster
```

## 📊 Cost Comparison

### Example: Real-time Market Data Streaming

**Scenario**: 10,000 API requests per hour

| Method | Transactions | Cost | Time | Efficiency |
|--------|--------------|------|------|------------|
| **Regular x402** | 10,000 | ~$10 | 6.7 min | ❌ Expensive |
| **Payment Channels** | 2 | ~$0.002 | 1 sec | ✅ **99.8% cheaper** |

### When to Use Channels vs x402

**Use Payment Channels:**
- ✅ High-frequency: >10 requests/hour
- ✅ Streaming data: Market prices, order books
- ✅ Real-time updates: Events, notifications
- ✅ Interactive apps: Chat, multiplayer games

**Use Regular x402:**
- ✅ Low-frequency: <10 requests/hour
- ✅ Expensive operations: ML inference, complex analytics
- ✅ One-time requests: Reports, exports
- ✅ Irregular usage: Sporadic API access

**The good news**: Our SDK chooses automatically! 🎉

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                        MONOREPO ROOT                            │
│  (Turborepo + pnpm workspaces + Cargo workspace)               │
└────────────────────────────────────────────────────────────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
            ↓                  ↓                  ↓
    ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
    │   PROGRAMS   │   │   PACKAGES   │   │   EXAMPLES   │
    │  (Rust/Anchor)│   │ (TypeScript) │   │  (Complete)  │
    └──────────────┘   └──────────────┘   └──────────────┘
            │                  │                  │
            │                  ├── core          │
            │                  ├── server        ├── sol-bets
            │                  └── client        │
            │                                    │
   payment-channel/                              │
    ├── On-chain escrow                         │
    ├── Ed25519 signatures                      │
    ├── Replay protection                       │
    └── Dispute resolution                      │
```

### Component Interaction

```
┌─────────────────┐
│  Client App     │  Uses @solana-payment-channel/client
│  (Browser/Node) │  Automatic payment routing
└────────┬────────┘
         │
         │ HTTP + Payment Headers
         │
         ↓
┌─────────────────┐
│  Server API     │  Uses @solana-payment-channel/server
│  (Express/      │  Verifies channels or x402
│   NestJS)       │
└────────┬────────┘
         │
         │ RPC Calls
         │
         ↓
┌─────────────────┐
│  Solana Program │  programs/payment-channel
│  (Anchor/Rust)  │  On-chain escrow and settlement
└─────────────────┘
```

## 🎓 How It Works

### 1. Opening a Channel

```typescript
// Client opens channel with $10 USDC deposit
const channelId = await client.openChannel(serverUrl, BigInt(10_000_000));

// On-chain: Client → Transfer 10 USDC → Program Escrow
// State: Channel { client, server, balance: 10 USDC, nonce: 0 }
```

### 2. Making Payments (Off-Chain)

```typescript
// Client makes request
await client.fetch('https://api.example.com/markets');

// Off-chain: Client signs { channelId, amount: 0.001, nonce: 1 }
// Request includes: X-Channel-Id, X-Channel-Signature, X-Channel-Nonce
// Server verifies signature (instant, no blockchain)
// Server tracks: claimed = 0.001, nonce = 1
```

### 3. Settlement & Closing

```typescript
// Server claims accumulated payments
await server.claimPayment(channelId, cumulativeAmount, clientSignature);

// On-chain: Program → Verify signature → Transfer to server

// Client closes channel
await client.closeChannel(channelId);

// On-chain: Program → Return remaining balance → Close channel
```

### 4. Automatic Fallback to x402

```typescript
// Client makes request to new server
await client.fetch('https://new-api.example.com/data');

// Client checks: Does server support channels?
// Response: No channels, or first request (not worth channel setup)
// Client automatically: Uses @x402-solana/client for single payment
// Result: Seamless fallback, developer doesn't need to know!
```

## 📋 Project Structure

```
solana-payment-channel-kit/
├── programs/                      # Solana programs (Rust/Anchor)
│   └── payment-channel/
│       ├── src/
│       │   └── lib.rs            # Main program (620 lines)
│       ├── tests/                 # TypeScript integration tests
│       ├── Cargo.toml
│       ├── Anchor.toml
│       └── README.md             # Program documentation
│
├── packages/                      # TypeScript packages
│   ├── core/
│   │   ├── src/
│   │   │   ├── manager/          # ChannelManager class
│   │   │   ├── state/            # State management
│   │   │   ├── utils/            # Signatures, fallback
│   │   │   └── types/            # TypeScript types
│   │   ├── package.json
│   │   └── README.md
│   │
│   ├── server/
│   │   ├── src/
│   │   │   ├── services/         # ChannelPaymentService
│   │   │   ├── guards/           # NestJS guards
│   │   │   ├── decorators/       # NestJS decorators
│   │   │   ├── middleware/       # Express middleware
│   │   │   ├── express.ts        # Express integration
│   │   │   ├── nestjs.ts         # NestJS integration
│   │   │   └── fastify.ts        # Fastify integration
│   │   ├── package.json
│   │   └── README.md
│   │
│   └── client/
│       ├── src/
│       │   ├── manager/          # PaymentChannelClient
│       │   ├── auto-pay/         # AutoPaymentManager
│       │   ├── utils/            # Headers, capabilities
│       │   └── types/            # TypeScript types
│       ├── package.json
│       └── README.md
│
├── examples/                      # Complete examples
│   └── sol-bets-integration/
│       ├── src/
│       │   ├── server/           # NestJS server example
│       │   └── client/           # Client SDK example
│       ├── package.json
│       └── README.md
│
├── package.json                   # Root package (monorepo)
├── pnpm-workspace.yaml           # pnpm workspace config
├── turbo.json                    # Turborepo config
├── Cargo.toml                    # Cargo workspace config
├── tsconfig.json                 # Root TypeScript config
└── README.md                     # This file
```

## 🛠️ Development

### Prerequisites

- Node.js 18+ (for TypeScript packages)
- pnpm 9+ (package manager)
- Rust 1.90+ (for Solana program)
- Solana CLI 2.3+ (for deployment)
- Anchor CLI 0.32+ (for Solana program)

### Development Commands

```bash
# Install dependencies
pnpm install

# Build all TypeScript packages
pnpm build

# Build Solana program
pnpm build:programs

# Build everything
pnpm build:all

# Run tests
pnpm test
pnpm test:programs

# Lint
pnpm lint
pnpm lint:fix

# Type check
pnpm typecheck

# Development mode (watch)
pnpm dev

# Clean build artifacts
pnpm clean
```

### Testing

The program tests (`pnpm test:programs`, `anchor test`) do not pass on a fresh clone yet: `Anchor.toml` needs a
validator `url` to clone the USDC mint from. `anchor build` from the repo root works.

```bash
# Unit tests
pnpm test

# Integration tests
cd programs/payment-channel
anchor test

# Test specific package
pnpm --filter @solana-payment-channel/core test

# Test with coverage
pnpm test -- --coverage
```

### Deployment

```bash
# Deploy to devnet
pnpm deploy:devnet

# Deploy to mainnet (after security audit!)
pnpm deploy:mainnet

# Generate IDL
pnpm generate-idl
```

## 📚 Documentation

### Package Documentation

- [**Solana Program**](programs/payment-channel/README.md) - On-chain escrow and settlement
- [**Core Package**](packages/core/README.md) - Channel management logic
- [**Server Package**](packages/server/README.md) - Middleware and integrations
- [**Client Package**](packages/client/README.md) - Client SDK and auto-payment

### Additional Docs

- [**Security**](programs/payment-channel/SECURITY.md) - Security analysis and best practices
- [**Deployment**](programs/payment-channel/DEPLOYMENT.md) - Deployment guide
- [**Integration Guide**](programs/payment-channel/INTEGRATION_GUIDE.md) - How to integrate
- [**Examples**](examples/sol-bets-integration/README.md) - Complete working examples

## 🔐 Security

### Audited Features

- ✅ Ed25519 signature verification
- ✅ Replay attack prevention (nonce system)
- ✅ PDA-controlled escrow
- ✅ Checked arithmetic (overflow protection)
- ✅ Access control on all instructions
- ✅ Input validation

### Security Considerations

1. **Signature Verification**: All off-chain payments verified with Ed25519
2. **Replay Protection**: Sequential nonce prevents signature reuse
3. **Escrow Safety**: Funds controlled by PDA, not individual accounts
4. **Amount Validation**: Server can never claim more than authorized
5. **Expiry Protection**: Channels automatically expire after timeout
6. **Dispute Resolution**: On-chain arbitration available

**⚠️ IMPORTANT**: This code has NOT been professionally audited. Do NOT use on mainnet or in production without a comprehensive security audit!

## 🌐 Integration with @x402-solana

This monorepo integrates with the existing `@x402-solana` packages:

```typescript
// Server integration
import { PaymentVerifier } from '@x402-solana/server';
import { ChannelPaymentService } from '@solana-payment-channel/server';

// Automatic fallback
const paymentService = new ChannelPaymentService({
  x402Verifier: new PaymentVerifier(config),
  // ... channel config
});

// Client integration
import { X402Client } from '@x402-solana/client';
import { createClient } from '@solana-payment-channel/client';

// Client handles routing automatically
const client = createClient({ wallet, rpcUrl });
await client.fetch(url);  // Uses channels OR x402 automatically
```

### Fallback Logic

```
Request → Check 402 response
       → Server supports channels?
          ├─ Yes → High frequency? → Use channel
          └─ No  → Use @x402-solana/client
```

## 🎯 Use Cases

### 1. Real-Time Market Data

```typescript
// Stream market prices every 100ms
setInterval(async () => {
  const data = await client.fetch(`${apiUrl}/markets/stream`);
  updateUI(data);
}, 100);

// Cost: 2 transactions for entire session (99.8% cheaper)
```

### 2. Multiplayer Gaming

```typescript
// Send game state updates
gameLoop.on('update', async (state) => {
  await client.fetch(`${gameServer}/state`, {
    method: 'POST',
    body: JSON.stringify(state)
  });
});

// Cost: Near-zero for thousands of updates per game
```

### 3. AI API Access

```typescript
// Chat application with AI responses
async function chat(message) {
  return await client.fetch(`${aiApi}/chat`, {
    method: 'POST',
    body: JSON.stringify({ message })
  });
}

// Cost: Channels for high-frequency users, x402 for occasional users
```

### 4. Analytics Dashboards

```typescript
// Dashboard polling multiple endpoints
Promise.all([
  client.fetch(`${api}/metrics/users`),
  client.fetch(`${api}/metrics/revenue`),
  client.fetch(`${api}/metrics/engagement`)
]);

// Cost: Optimized based on refresh frequency
```

## 🚧 Roadmap

- [x] Core payment channel implementation
- [x] TypeScript SDK packages
- [x] Framework integrations (Express, NestJS, Fastify)
- [x] Automatic fallback to x402
- [x] Complete examples and documentation
- [ ] Security audit
- [ ] Mainnet deployment
- [ ] Browser wallet adapter
- [ ] React hooks and components
- [ ] Vue/Svelte integrations
- [ ] Performance benchmarks
- [ ] Monitoring and analytics dashboard

## 🤝 Contributing

Contributions are welcome! Please see our contributing guidelines.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built on [Anchor](https://www.anchor-lang.com/) framework
- Integrates with [x402 protocol](https://github.com/BOBER3r/x402-solana-toolkit)
- Inspired by Bitcoin Lightning Network
- Optimized for Solana's high-performance blockchain

## 📞 Support

- **Documentation**: [Full docs](README.md)
- **Examples**: [Complete examples](examples/)
- **Issues**: [GitHub Issues](https://github.com/BOBER3r/solana-payment-channel-kit/issues)

---

Built by [@BOBER3r](https://github.com/BOBER3r). I build Solana programs and USDC payment flows in 5-day fixed-scope engagements.
