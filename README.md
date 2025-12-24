# NextJS-Infinity-Scale-Best-Practice

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Project Structure

```text
nextjs-infinity-scale-best-practice/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                  # Lint, Test, Build
│   │   └── deploy.yml              # Deploy to Production
│   └── CODEOWNERS                  # 👮‍♂️ Define team ownership
│
├── .husky/                         # Git hooks (pre-commit)
├── .vscode/                        # Shared extensions/settings
│
├── docker/                         # 🐳 Containerization
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── nginx.conf
│   └── .dockerignore               # 🆕 Added: Critical for build size
│
├── messages/                       # 🌍 i18n JSONs
│   ├── en.json
│   └── th.json
│
├── public/                         # Static Assets
│   ├── fonts/
│   └── images/
│
├── scripts/                        # Automation
│   ├── generate-client.ts          # Wrapper for openapi-codegen
│   └── setup-env.sh
│
├── tests/                          # 🧪 Testing Infrastructure
│   ├── e2e/                        # Playwright
│   ├── integration/
│   └── unit/                       # Vitest
│
├── src/
│   ├── app/                        # 🟢 Routing Layer
│   │   ├── [locale]/
│   │   │   ├── (auth)/
│   │   │   │   └── layout.tsx      # 🔓 Public Layout
│   │   │   ├── (dashboard)/
│   │   │   │   ├── layout.tsx      # 🔒 Auth Guard (The Logic lives here!)
│   │   │   │   ├── todos/
│   │   │   │   │   ├── @modal/     # Intercepting Routes
│   │   │   │   │   ├── page.tsx    # Server Component
│   │   │   │   │   └── search-params.ts # ⭐️ URL State Config (nuqs)
│   │   │   │   └── settings/
│   │   │   └── layout.tsx          # Root Layout (Providers)
│   │   ├── api/                    # Webhooks / Health Checks Only
│   │   ├── global-error.tsx
│   │   └── not-found.tsx
│   │
│   ├── features/                   # 🟡 Feature-Sliced (Domain Logic)
│   │   ├── todos/
│   │   │   ├── server/             # 🔒 Server-Side Only (Strict DAL)
│   │   │   │   ├── actions.ts      # Mutations (Write)
│   │   │   │   └── queries.ts      # Data Fetching ('use cache')
│   │   │   ├── components/         # Feature UI
│   │   │   ├── hooks/              # Client Hooks (TanStack)
│   │   │   ├── types.ts            # DTOs
│   │   │   └── utils.ts            # Feature-specific helpers
│   │   └── auth/
│   │       └── server/
│   │           └── verify-session.ts # Reusable Session Logic
│   │
│   ├── lib/                        # 🟣 Infrastructure (Shared)
│   │   ├── api/
│   │   │   ├── client.ts           # Client-side Fetch
│   │   │   ├── server.ts           # 🔒 Server-side Fetch (Token Injection)
│   │   │   └── endpoints.ts        # 🆕 Centralized API Routes
│   │   ├── auth/
│   │   │   └── session.ts          # Session Management
│   │   ├── cache/
│   │   │   └── profiles.ts         # 🆕 Cache Lifetime Configs
│   │   ├── config/                 # 🆕 App Configuration
│   │   │   ├── env.ts              # Zod Env Validation
│   │   │   └── site.ts             # Metadata / SEO Config
│   │   └── utils.ts                # Global Helpers (cn, dates)
│   │
│   ├── components/                 # 🔵 Design System
│   │   ├── ui/                     # Shadcn/Radix Primitives
│   │   └── icons/
│   │
│   ├── types/                      # Global Types
│   │   ├── api.d.ts
│   │   └── next.d.ts
│   │
│   ├── instrumentation.ts          # 🔴 Monitoring (OpenTelemetry)
│   ├── proxy.ts                    # ⚡️ Network Boundary (Replacing middleware.ts)
│   └── navigation.ts               # Type-safe Navigation Wrapper
│
├── .env.example                    # ✅ Documentation
├── .eslintrc.json                  # 🆕 Code Quality
├── .prettierrc                     # 🆕 Formatting Rules
├── next.config.ts                  # ✅ Next.js 16 Config
├── nuqs.config.ts                  # ✅ URL Serializer Config
├── openapi-codegen.config.ts       # ✅ .NET Sync Config (Vital)
├── package.json                    # ✅ Dependencies
├── postcss.config.mjs              # ✅ Tailwind Requirement
├── tailwind.config.ts              # ✅ UI Config
├── tsconfig.json                   # ✅ TypeScript Config
├── vitest.config.ts                # ✅ Unit Test Config
└── README.md                       # 🆕 Project Documentation
