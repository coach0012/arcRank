# ArcRank

ArcRank is a full-stack Web3 voting platform for Arc ecosystem project competitions. Projects submit metadata, community members vote once per wallet, judges score projects across five criteria, and winners receive USDC prizes from an onchain pool.

## Stack

- Frontend: Next.js, TypeScript, TailwindCSS, wagmi, viem, RainbowKit, Recharts
- Contracts: Solidity, Hardhat, OpenZeppelin
- Metadata: Next.js API route now, IPFS or Supabase-ready later
- Target chain: Arc EVM-compatible network, with local Hardhat/Anvil defaults

## Structure

- `contracts/src/CompetitionFactory.sol`: deploys competitions and the badge contract.
- `contracts/src/Competition.sol`: submissions, one-wallet-one-vote voting, judge scoring, score weights, prize deposits, finalization, USDC distribution.
- `contracts/src/ArcRankBadge.sol`: ERC-1155 soulbound participation and winner badges.
- `contracts/src/MockUSDC.sol`: local test USDC.
- `contracts/test/Competition.test.ts`: major behavior tests.
- `frontend/app`: requested app pages and API route.
- `frontend/data/mock.ts`: example competition and project data.
- `packages/abis`: frontend-ready contract ABI fragments.

## Install

```bash
npm install
```

## Contracts

```bash
npm run compile
npm test
```

Deploy locally:

```bash
npx hardhat node
npm run deploy:local --workspace contracts
```

Deploy to Arc testnet after adding RPC, chain ID, USDC, and deployer key in `contracts/.env`:

```bash
npm run deploy:arc-testnet --workspace contracts
```

## Frontend

Copy `frontend/.env.example` to `frontend/.env.local`, then add deployed contract addresses and Arc RPC details.

```bash
npm run dev
```

Open `http://localhost:3000`.

## Arc Network Config

Contracts use Hardhat networks in `contracts/hardhat.config.ts`:

```ts
arcTestnet: {
  url: process.env.ARC_TESTNET_RPC_URL,
  chainId: Number(process.env.ARC_TESTNET_CHAIN_ID),
  accounts
}
```

Frontend chains live in `frontend/config/chains.ts`. Arc is defined with USDC as the native currency:

```ts
nativeCurrency: {
  decimals: 6,
  name: "USDC",
  symbol: "USDC"
}
```

When Arc publishes final testnet/mainnet RPC URLs and chain IDs, update:

- `ARC_TESTNET_RPC_URL`
- `ARC_TESTNET_CHAIN_ID`
- `NEXT_PUBLIC_ARC_TESTNET_RPC_URL`
- `NEXT_PUBLIC_ARC_TESTNET_CHAIN_ID`
- `NEXT_PUBLIC_ARC_TESTNET_EXPLORER`

## Contract Flow

1. Admin deploys `CompetitionFactory`.
2. Admin creates a competition with metadata URI, voting period, score weights, and prize split.
3. Project owners submit project metadata URI/hash before voting starts.
4. Sponsors deposit USDC with `depositPrize`.
5. Voters call `vote(projectId)` once during the voting period and receive a participant badge.
6. Judges with `JUDGE_ROLE` call `scoreProject`.
7. After the deadline, anyone can call `finalize`.
8. Contract ranks projects by 60/40 default weighted score, distributes 50/30/20 USDC prizes, and mints winner badges.

## Security Notes

- OpenZeppelin `AccessControl`, `Ownable`, `SafeERC20`, and `ReentrancyGuard` are used.
- Duplicate wallet voting is blocked.
- Duplicate project submission by owner is blocked.
- Voting and admin metadata updates validate the voting period.
- Finalization cannot happen before voting ends and cannot run twice.
- Prize distribution happens after `finalized = true` and is guarded against reentrancy.

## Production Next Steps

- Replace mock reads with viem contract reads and event indexing.
- Pin project metadata to IPFS or store it in Supabase from `frontend/app/api/projects/route.ts`.
- Add category-specific badge minting during finalization once category metadata is indexed.
- Add quadratic voting by replacing `hasVoted` with credit accounting and a per-wallet budget.
