## Hi, I'm Dongjun 👋

**Product engineer who ships end to end — planning, building, releasing and operating — with AI agents as teammates.**

I build products across the whole stack: mobile, web, backend, infrastructure, even smart contracts.
I started my first company — a cloud hosting business — at 14, and I've been shipping products ever since.

### Now — Product Engineer at Narrative
Building **[Capable](https://capable.net)**, a personal insight & growth assistant (news, podcasts, events, community, network), from the first commit to open beta in 3.5 months — as the sole engineer, by designing and running a development system of parallel AI coding agents with strict quality gates.

- **App** — Expo / React Native, 6 languages, OTA updates with code signing, E2E with Maestro
- **Backend** — 8 services (NestJS + Prisma + PostgreSQL on AWS ECS, Cloudflare Workers), later consolidated into a Turborepo monorepo with OpenAPI / AsyncAPI contracts
- **Chat** — Cloudflare Workers + Durable Objects, end-to-end encryption with MLS (RFC 9420) via a Rust library bound to iOS / Android / WASM
- **Infra** — all of AWS and Cloudflare in Terraform, tag-based production promotion and rollback, alerting, runbooks and restore drills
- **Security** — ran a full audit across every repo: 63 confirmed findings triaged and resolved in 16 days
- **Product** — owned the product vision and recorded decisions as ADRs

### Also — Rocketpunch (career platform), frontend lead → full stack, still maintaining the platform
- **Rocketpunch 3.0** — rebuilt the web app with Next.js SSR and owned web releases for 1.5 years: 750+ merged PRs, 550+ reviews of teammates' PRs, E2E coverage 15 → 53 scenarios
- **Non-custodial Web3 wallet** — designed and built solo, front to back: Turnkey MPC, EVM / Solana / Tron, swaps & bridges, gas sponsorship; later split the wallet into its own NestJS service with a zero-downtime cutover
- **[rockets.app](https://rockets.app)** — ENS subname service: 3 Solidity contracts (incl. EIP-3668 CCIP-Read L1 resolver), gasless registration via ERC-4337, async pipeline on AWS SQS + Lambda
- **BFF** — moved web, console and wallet traffic behind a NestJS BFF; full cutover with zero 5xx and 48/48 response-parity tests
- **Cost & traffic** — cut malicious bot traffic by 99.8% with AWS WAF Bot Control; moved hosting Vercel → Amplify → Cloudflare Workers, taking monthly hosting from ~$4.5K to hundreds of dollars

🏆 1st place, Story Track — BUIDL AI Hackathon 2025 (team)

### Side projects
| Project | What it does | Stack |
|---|---|---|
| [veriqo](https://github.com/ph8nt0m/veriqo) | Self-hosted AI code review engine + dashboard — reviews a whole GitHub org from a daemon with your own Claude Code credentials. Built for and used on our team's PRs | TypeScript, Claude Code, GitHub App |
| [oncue](https://github.com/ph8nt0m/oncue) | An attention queue for AI coding agents — shows which sessions are waiting on *you*, most urgent first | Rust, TUI |
| [jukebox](https://github.com/ph8nt0m/jukebox) | Office jukebox: queue YouTube songs from your phone, vote, react, see synced lyrics | Cloudflare Workers, Durable Objects, WebSocket |

### Open source
- **[gajae-code](https://github.com/Yeachan-Heo/gajae-code/pulls?q=is%3Apr+author%3Aph8nt0m+is%3Amerged)** (★3.1k, AI coding agent) — 16 merged PRs: coordinator MCP session reaper & `stop_session`, bounded concurrent stdio dispatch, a `bisect` tool for finding regressions, live turn streaming for notifications, multi-line status line
- **[opennextjs-aws](https://github.com/opennextjs/opennextjs-aws/issues/1217)** (★5.1k) — found and reported a routing bug (`getUrlParts` with a root destination plus query) while migrating production to Cloudflare Workers; fixed upstream
- **[react-native-naver-login](https://github.com/crossplatformkorea/react-native-naver-login/pull/230)** — fixed an iOS build error (merged)

### Experience
| Period | Company | Role |
|---|---|---|
| 2026.04 – now | Narrative | Product Engineer — Capable (sole engineer); Rocketpunch backend & infra |
| 2025.03 – now | Rocketpunch | Frontend Lead — web, mobile app, Web3 wallet, ENS; platform maintenance |
| 2023.10 – 2025.03 | Frism Investment Advisory | Frontend Lead — asset allocation app *Frism*, IBK wealth diagnosis service |
| 2022.07 – 2023.10 | Dataknows | Frontend Developer — early *Frism* app, real-estate analytics |
| 2020.05 – 2022.06 | Meta-Up | PM & frontend — 6+ mobile products in parallel |
| 2019.06 – 2020.07 | Ychal | Founder & CEO — *Ychal Cloud*, VPS / bare-metal / colocation hosting |

### Stack
TypeScript · React Native · Expo · Next.js · NestJS · PostgreSQL · Rust · Solidity · AWS · Cloudflare Workers · Terraform · Claude Code

### Contact
[LinkedIn](https://www.linkedin.com/in/ph8nt0m)
