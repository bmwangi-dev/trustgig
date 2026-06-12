# TrustGig

A decentralized gig economy platform built on Cardano blockchain, enabling trustless transactions between clients and artisans.

## 🏗️ Architecture

TrustGig is a monorepo project with the following structure:

- **`contracts/`** - Aiken smart contracts (escrow, reputation, multisig, dispute, credentials)
- **`packages/`** - Shared TypeScript packages
  - `contracts-sdk` - TypeScript SDK for interacting with smart contracts
  - `shared-types` - Shared type definitions
  - `config` - Shared configuration (ESLint, TypeScript, Tailwind)
- **`src/`** - Next.js 16 web application
- **`prisma/`** - Database schema and migrations
- **`scripts/`** - Deployment and utility scripts

## 🚀 Features

- **Smart Contract Escrow** - Secure job paSearch
yments with milestone-based releases
- **Reputation System** - On-chain reputation tracking for artisans
- **Dispute Resolution** - Mediator-based conflict resolution
- **Credential Verification** - Artisan certification management
- **Wallet Integration** - Support for Nami, Eternl, and other Cardano wallets
- **M-Pesa Integration** - Fiat on-ramp for African markets

## 📋 Prerequisites

- Node.js >= 18.0.0
- Yarn >= 1.22.0
- PostgreSQL database
- [Aiken](https://aiken-lang.org/installation-instructions) for smart contract development
- [Blockfrost](https://blockfrost.io) API key

## 🛠️ Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/trustgig/trustgig.git
   cd trustgig
   ```

2. **Install dependencies**
   ```bash
   yarn install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Set up database**
   ```bash
yarn db:push
   ```

5. **Compile smart contracts**
   ```bash
yarn contracts:build
   ```

6. **Start development server**
   ```bash
yarn dev
   ```

## 📦 Smart Contracts

### Validators

- **Escrow** - Manages job payments with deposit/release/refund logic
- **Reputation** - Updates artisan scores after job completion
- **Multisig** - Committee approval for governance decisions
- **Dispute** - Mediator resolution for conflicts
- **Credentials** - Artisan certification verification

### Compile Contracts

```bash
yarn contracts:build
```

### Deploy to Testnet

```bash
yarn contracts:deploy:testnet
```

## 🗄️ Database

The project uses Prisma ORM with PostgreSQL.

### Generate Prisma Client

```bash
yarn db:generate
```

### Run Migrations

```bash
yarn db:migrate
```

### Open Prisma Studio

```bash
yarn db:studio
```

## 🌐 Web Application

Built with Next.js 16, featuring:

- **Partial Pre-Rendering (PPR)** for optimal performance
- **Turbopack** for faster builds
- **Server Components** for efficient data fetching
- **MeshJS** for Cardano blockchain integration

### Routes

- `/connect` - Wallet connection
- `/dashboard` - Worker dashboard
- `/jobs` - Browse available jobs
- `/post-job` - Create new job (client)
- `/profile` - User profile management

## 🔧 Development Scripts

```bash
# Development
yarn dev              # Start dev server
yarn build            # Build for production
yarn lint             # Run linter
yarn type-check       # TypeScript type checking

# Smart Contracts
yarn contracts:build  # Compile Aiken contracts

# Database
yarn db:generate      # Generate Prisma client
yarn db:push          # Push schema to database
yarn db:migrate       # Run migrations
yarn db:studio        # Open Prisma Studio

# Utilities
yarn utils:generate-addresses  # Generate test wallet addresses
```

## 🧪 Testing

### Contract Testing

```bash
cd contracts
aiken check
```

### Integration Tests

```bash
yarn test
```

## 🚢 Deployment

### Testnet Deployment

1. Fund your wallet with testnet ADA from the [faucet](https://docs.cardano.org/cardano-testnet/tools/faucet)
2. Deploy contracts:
   ```bash
   yarn contracts:deploy:testnet
   ```

### Mainnet Deployment

1. Ensure all contracts are thoroughly tested
2. Update environment to mainnet
3. Deploy contracts:
   ```bash
   yarn contracts:deploy:mainnet
   ```

## 📚 Documentation

- [Aiken Documentation](https://aiken-lang.org)
- [MeshJS Documentation](https://meshjs.dev)
- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

## 📄 License

Apache-2.0

## 🔗 Links

- [Website](https://trustgig.io)
- [Documentation](https://docs.trustgig.io)
- [Discord](https://discord.gg/trustgig)
- [Twitter](https://twitter.com/trustgig)

## 💡 Support

For support, email support@trustgig.io or join our Discord community.
