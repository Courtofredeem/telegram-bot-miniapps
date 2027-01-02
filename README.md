# Telegram Bot Miniapps

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Courtofredeem%2Ftelegram-bot-miniapps-0A66C2?logo=github)](https://skills.sh/Courtofredeem/telegram-bot-miniapps)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Courtofredeem/telegram-bot-miniapps)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Courtofredeem/telegram-bot-miniapps)

Production-ready AI coding agent skills for **Telegram Bot Miniapps** (`telegram`, `telegram-kit`, `twilio`, `email`, `webhooks`, `nodejs`, `markdown`, `docs`, `stripe`, `solana`, `anchor`, `solidity`, `defi`, `web3`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Courtofredeem/telegram-bot-miniapps@telegram -y && node .agents/skills/telegram/scripts/check-telegram.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Courtofredeem/telegram-bot-miniapps -y && node .agents/skills/telegram/scripts/check-telegram.mjs --json
npx -y skills add Courtofredeem/telegram-bot-miniapps --skill telegram --skill telegram-kit -y && node .agents/skills/telegram/scripts/check-telegram.mjs --json
```

## Included Skills (14)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`telegram`](./skills/telegram/SKILL.md)** | Customer Messaging And Comms | [`check-telegram.mjs`](./skills/telegram/scripts/check-telegram.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@telegram -y && node .agents/skills/telegram/scripts/check-telegram.mjs --json` | Production Telegram Bot API architecture enforcing X-Telegram-Bot-Api-Secret-Token constant-time validation, monoto... |
| 2 | **[`telegram-kit`](./skills/telegram-kit/SKILL.md)** | Messaging Bots & Mini Apps | [`check-telegram-kit.mjs`](./skills/telegram-kit/scripts/check-telegram-kit.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@telegram-kit -y && node .agents/skills/telegram-kit/scripts/check-telegram-kit.mjs --json` | Production Telegram Bot & Mini App kit enforcing constant-time `X-Telegram-Bot-Api-Secret-Token` validation, `WebAp... |
| 3 | **[`twilio`](./skills/twilio/SKILL.md)** | Customer Messaging And Comms | [`check-twilio.mjs`](./skills/twilio/scripts/check-twilio.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@twilio -y && node .agents/skills/twilio/scripts/check-twilio.mjs --json` | Production Twilio messaging and voice engineering covering fail-closed X-Twilio-Signature HMAC-SHA1 validation, str... |
| 4 | **[`email`](./skills/email/SKILL.md)** | Customer Messaging And Comms | [`check-email.mjs`](./skills/email/scripts/check-email.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@email -y && node .agents/skills/email/scripts/check-email.mjs --json` | Production transactional email architecture enforcing strict SPF/DKIM/DMARC alignment, RFC 8058 one-click unsubscri... |
| 5 | **[`webhooks`](./skills/webhooks/SKILL.md)** | Event-Driven API Patterns | [`check-webhooks.mjs`](./skills/webhooks/scripts/check-webhooks.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@webhooks -y && node .agents/skills/webhooks/scripts/check-webhooks.mjs --json` | Production webhook ingestion and delivery engineering covering raw-body HMAC-SHA256 verification, constant-time dua... |
| 6 | **[`nodejs`](./skills/nodejs/SKILL.md)** | JavaScript & TypeScript Server Runtimes | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@nodejs -y && node .agents/skills/nodejs/scripts/check-nodejs.mjs --json` | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLoca... |
| 7 | **[`markdown`](./skills/markdown/SKILL.md)** | Docs And Knowledge Workspaces | [`check-markdown.mjs`](./skills/markdown/scripts/check-markdown.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@markdown -y && node .agents/skills/markdown/scripts/check-markdown.mjs --json` | Production Markdown parsing and rendering architecture enforcing CommonMark/GFM AST compilation, strict HTML saniti... |
| 8 | **[`docs`](./skills/docs/SKILL.md)** | Docs And Knowledge Workspaces | [`check-docs.mjs`](./skills/docs/scripts/check-docs.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@docs -y && node .agents/skills/docs/scripts/check-docs.mjs --json` | Production technical documentation engineering built on Diataxis separation (tutorials, how-to guides, reference, e... |
| 9 | **[`stripe`](./skills/stripe/SKILL.md)** | Payments And Billing | [`check-stripe.mjs`](./skills/stripe/scripts/check-stripe.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@stripe -y && node .agents/skills/stripe/scripts/check-stripe.mjs --json` | Production Stripe integration patterns enforcing raw-body webhook signature verification, transactional event-ID de... |
| 10 | **[`solana`](./skills/solana/SKILL.md)** | Web3 And Blockchain | [`check-solana.mjs`](./skills/solana/scripts/check-solana.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@solana -y && node .agents/skills/solana/scripts/check-solana.mjs --json` | Production native Solana program engineering covering strict account-owner/signer validation, canonical PDA bump de... |
| 11 | **[`anchor`](./skills/anchor/SKILL.md)** | Web3 And Blockchain | [`check-anchor.mjs`](./skills/anchor/scripts/check-anchor.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@anchor -y && node .agents/skills/anchor/scripts/check-anchor.mjs --json` | Production Solana Anchor program engineering covering canonical PDA derivation, strict `#[derive(Accounts)]` constr... |
| 12 | **[`solidity`](./skills/solidity/SKILL.md)** | Web3 And Blockchain | [`check-solidity.mjs`](./skills/solidity/scripts/check-solidity.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@solidity -y && node .agents/skills/solidity/scripts/check-solidity.mjs --json` | Production Solidity 0.8.28 smart-contract engineering enforcing Checks-Effects-Interactions, EIP-712 chain-bound si... |
| 13 | **[`defi`](./skills/defi/SKILL.md)** | Web3 & Blockchain | [`check-defi.mjs`](./skills/defi/scripts/check-defi.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@defi -y && node .agents/skills/defi/scripts/check-defi.mjs --json` | Production DeFi smart contract architecture enforcing Checks-Effects-Interactions (CEI), SafeERC20 non-standard tok... |
| 14 | **[`web3`](./skills/web3/SKILL.md)** | Web3 And Blockchain | [`check-web3.mjs`](./skills/web3/scripts/check-web3.mjs) | `npx -y skills add Courtofredeem/telegram-bot-miniapps@web3 -y && node .agents/skills/web3/scripts/check-web3.mjs --json` | Production EVM Web3 client and indexing architecture using viem fallback RPC transports, strict bigint wei arithmet... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/telegram/scripts/check-telegram.mjs --json
node skills/telegram/scripts/check-telegram.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
