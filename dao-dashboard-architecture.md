# DAO Dashboard — Architecture & Planning Document

**Status:** Planning Phase
**Target:** v0.8.0 (landing page portal) → v0.9.0+ (dashboard app build)
**Author:** Spock, for CryptoSI DAO
**Date:** 2026-06-08

---

## 1. Overview

The CryptoSI DAO Dashboard is a standalone web application that serves as the operational hub for DAO members. It provides wallet-based access to governance, treasury data, task management, and member identity — no traditional login required.

The existing landing page (`cryptosidao.org`) will include a **Dashboard portal section** that links to this separate app.

---

## 2. Relationship to Landing Page

```
cryptosidao.org (landing page)
├── Hero
├── About / What We Do
├── Portfolio
├── Dashboard Section ← "Open Dashboard" CTA → links to dashboard.cryptosidao.org
├── Financials
├── Governance
├── CIPs
├── Roadmap
├── Join (token purchase + wallet connect)
└── Footer

dashboard.cryptosidao.org (separate app)
├── Wallet-gated access
├── Proposals & Voting
├── Treasury Overview
├── Member Profile (NFTs, roles, vote history)
├── Tasks (Dework integration)
└── Settings
```

---

## 3. Feature Specification

### 3.1 Wallet-Based Authentication

- **No email/password.** Authentication is purely wallet-signature based.
- On first visit: user connects wallet (MetaMask or WalletConnect).
- The app reads the wallet's CRDD token balance to determine membership tier.
- Optional: sign a nonce message to prove ownership without a transaction.

### 3.2 Proposals & Voting

| Feature | Description |
|---------|-------------|
| Active Proposals | List all currently open proposals from the Aragon DAO |
| Proposal Detail | Full proposal text, current vote tally, time remaining |
| Cast Vote | Submit vote (For/Against/Abstain) via Aragon smart contract |
| Vote Weight | Display user's voting power based on CRDD balance |
| Past Proposals | Historical record with final outcomes |
| AI Summary | Genkit-powered summary of each proposal (reuse existing flow) |

**Data source:** Aragon DAO at `0xA736319152057f9c3beb556EeE76Ea56598FFa13` (Arbitrum). Use Aragon SDK or direct contract calls via viem.

### 3.3 Treasury Overview

| Feature | Description |
|---------|-------------|
| Total Treasury Value | USD value of all assets in the Aragon DAO |
| Asset Breakdown | Token-by-token breakdown with amounts and USD values |
| Historical Chart | Treasury value over time |
| Link to Aragon | Deep link to full Aragon dashboard |

**Data source:** Same as the landing page financials (Arbiscan API + RPC). Share the same backend API route if possible.

### 3.4 Member Profile

| Feature | Description |
|---------|-------------|
| Wallet Address | Display connected wallet |
| CRDD Balance | Token balance and USD value |
| Voting Power | Current vote weight |
| Vote History | Record of past votes cast |
| Owned NFTs | Display any DAO-related NFTs held |
| DAO Role | Show role if assigned (Admin, Member, Contributor, etc.) |

### 3.5 Task Management (Dework Integration)

| Feature | Description |
|---------|-------------|
| Active Tasks | List tasks from Dework workspace |
| Task Detail | Description, reward, deadline, status |
| Claim Task | Allow members to claim available tasks |
| Submit Work | Link to Dework for submission |
| Completed Tasks | History of completed and rewarded tasks |

**Data source:** Dework API (GraphQL). Requires API key from CryptoSI Dework workspace.

### 3.6 Settings

| Feature | Description |
|---------|-------------|
| Network | Display current chain (Arbitrum), option to switch |
| Disconnect | Clean wallet disconnect |
| Notification Preferences | Opt in/out of governance alerts (future) |

---

## 4. Tech Stack Recommendation

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Framework | Next.js 15 (App Router) | Same as landing page, team familiarity |
| Language | TypeScript | Type safety, team standard |
| Styling | Tailwind CSS + ShadCN UI | Same as landing page, design consistency |
| Wallet | wagmi v2 + RainbowKit | Best-in-class wallet UX, broad support |
| Blockchain | viem | Lightweight, modern, pairs with wagmi |
| State | Zustand or Jotai | Lightweight global state for wallet/session |
| Data Fetching | TanStack Query (react-query) | Caching, stale-while-revalidate, background refetch |
| AI | Genkit (existing) | Reuse existing proposal summarisation flow |
| Deployment | Firebase App Hosting or Vercel | Same as landing page |
| Repo | `CryptoSI-DAO/dao-dashboard` | New repo under org |

---

## 5. Page Structure

```
/app
  /layout.tsx          — Root layout with Wagmi/RainbowKit providers
  /page.tsx            — Dashboard home (wallet-gated)
  /proposals
    /page.tsx          — Active proposals list
    /[id]/page.tsx     — Individual proposal detail + voting
  /treasury
    /page.tsx          — Treasury overview + chart
  /profile
    /page.tsx          — Member profile (NFTs, vote history, roles)
  /tasks
    /page.tsx          — Dework task list
  /settings
    /page.tsx          — Settings (network, disconnect)
  /api
    /treasury/route.ts — Server-side treasury data (shared with landing page)
    /proposals/route.ts — Server-side proposal data from Aragon
```

---

## 6. Key Smart Contract Interactions

### Aragon DAO (Arbitrum)
- **DAO Address:** `0xA736319152057f9c3beb556EeE76Ea56598FFa13`
- **Voting Contract:** Token-weighted voting (ERC20Votes)
- **Functions needed:**
  - `proposals()` — list proposals
 — `vote(proposalId, support)` — cast vote
 — `getVotes(account)` — get voting power
 — `proposalState(proposalId)` — check if active/passed/defeated

### CRDD Token (Arbitrum)
- **Token Address:** `0x239F89d0a2484f548A43D40244823623F3732a8B`
- **Functions needed:**
  - `balanceOf(account)` — check membership
 — `delegates(account)` — check delegation for voting power

---

## 7. Design Guidelines

- Match the landing page aesthetic (dark theme, purple/indigo accents)
- Use the same font stack (Anton for headlines, Poppins for body)
- Mobile-first responsive design
- Loading skeletons for all async data
- Error states with retry for all on-chain reads
- Gas estimates shown before any transaction

---

## 8. Phased Build Plan

### Phase 1: Foundation (v0.9.0)
- [ ] Scaffold new Next.js app in `CryptoSI-DAO/dao-dashboard`
- [ ] Set up wagmi + RainbowKit with Arbitrum
- [ ] Implement wallet connection flow
- [ ] Build layout with navigation
- [ ] Create treasury overview page (read-only)

### Phase 2: Governance (v0.10.0)
- [ ] Integrate Aragon SDK for proposal listing
- [ ] Build proposal detail page
- [ ] Implement voting transaction flow
- [ ] Add vote history tracking

### Phase 3: Member Profile (v0.11.0)
- [ ] Build profile page with NFT display
- [ ] Show voting power and CRDD balance
- [ ] Display DAO role

### Phase 4: Tasks (v0.12.0)
- [ ] Integrate Dework API
- [ ] Build task list and detail views
- [ ] Task claiming flow

### Phase 5: Polish (v0.13.0)
- [ ] AI proposal summaries (Genkit)
- [ ] Notification system
- [ ] Performance optimisation
- [ ] Security audit

---

## 9. Open Questions

1. **Aragon SDK version:** Which version of the Aragon SDK is compatible with the deployed DAO? Need to verify the DAO's framework version.
2. **Dework workspace:** Does CryptoSI have a Dework workspace set up? Need API credentials.
3. **NFT contracts:** Are there DAO NFT contracts deployed? Need addresses for the profile page.
4. **Subdomain:** Will the dashboard live at `dashboard.cryptosidao.org`? Need DNS + deployment config.
5. **CRDD liquidity:** Does CRDD have sufficient liquidity on Uniswap (Arbitrum) for the swap widget to work?

---

## 10. Related Issues

- [Landing page v0.8.0 milestone](https://github.com/CryptoSI-DAO/cryptosidaolanding/milestone/1)
- Issue #1: Plan DAO Dashboard as a separate application
- Issue #2: Transparent Financials with lazy loading
- Issue #3: Community Governance forum investigation
- Issue #4: Uniswap SwapWidget for CRDD
- Issue #5: Connect Wallet (MetaMask + WalletConnect)
