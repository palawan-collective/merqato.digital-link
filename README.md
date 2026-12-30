# MerQato

## Language Codes

UI locales shipped (`src/locales/`, wired in `src/i18n/config.ts`):

| Code | Language |
|---|---|
| `en` | English (default) |
| `ar` | العربية |
| `zh` | 中文 |
| `fr` | Français |
| `de` | Deutsch |
| `it` | Italiano |
| `ja` | 日本語 |
| `pt-BR` | Português (Brasil) |
| `ru` | Русский |
| `es` | Español |
| `tr` | Türkçe |

## Tech Stack

- **Framework:** Next.js 16 (App Router, Server Components, Route Handlers, `next/og` image generation), React 19, TypeScript 5
- **UI:** Tailwind CSS v4, shadcn-style components on Base UI (`@base-ui/react`), Lucide icons, Motion, `@dnd-kit` drag-and-drop, Recharts
- **Data:** SQLite (`better-sqlite3`) + Drizzle ORM (`drizzle-kit` migrations), Zod validation
- **Auth & security:** Argon2id (`@node-rs/argon2`) + bcrypt legacy, HMAC-signed session cookies, TOTP (`otpauth`), OIDC/OAuth2 SSO, rate limiting
- **i18n:** `next-intl`
- **Tooling libs:** Cheerio + LinkPeek (link previews/favicons), QRCode, PassKit Generator (Apple Wallet), Google Wallet JWT, PDF vCard export
- **Quality:** Vitest (+ `sql.js` integration harness), Playwright + axe-core, ESLint 9, Lighthouse CI
- **Runtime & deploy:** Node.js >= 22, Docker multi-stage build (Next.js standalone), Docker Compose

## Code Tree

```text
merqato.digital-link/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   └── lighthouse.yml
│   ├── dependabot.yml
│   └── SECURITY.md
├── data/                          # runtime SQLite DB + uploads (gitignored)
├── docs/
│   ├── adr/                       # architecture decision records (0001–0004)
│   ├── ab-testing.md
│   ├── custom-domains.md
│   ├── DESIGN.md
│   └── TROUBLESHOOTING.md
├── e2e/                           # Playwright specs + manual OIDC helpers
├── examples/                      # Caddy, Nginx, Traefik, Cloudflare Tunnel,
│                                  # https-portal, backup sidecar, Kubernetes
├── public/                        # logo mark, favicons, PWA icons, banner, site.webmanifest
├── scripts/                       # i18n check/audit scripts, API probe, reseed
├── src/
│   ├── app/
│   │   ├── (admin)/               # accounts, audit, dashboard, domains, links,
│   │   │                          # login, pages, profile, settings, setup, theme
│   │   ├── (public)/              # [slug] public link page, invite
│   │   ├── api/                   # analytics, audit, auth, backup, health,
│   │   │                          # onboarding, pdf, qr, setup, subscribers,
│   │   │                          # themes, totp-qr, track, uploads, v1,
│   │   │                          # vcard, wallet
│   │   ├── go/[id]/               # link redirect handler
│   │   ├── unlock/[id]/           # locked-link unlock handler
│   │   ├── favicon.ico/           # favicon route
│   │   ├── sitemap.xml/           # sitemap route
│   │   ├── fonts/                 # bundled Clash Display / Satoshi + Google fonts
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── robots.ts
│   │   ├── not-found.tsx
│   │   └── global-error.tsx
│   ├── components/
│   │   ├── admin/                 # sidebar, nav, markdown editor, preview pane,
│   │   │                          # migration wizard, update checker, page switcher
│   │   ├── aurora/                # animated background
│   │   ├── public/                # link cards, popups, embeds, FAQ, vCard, lock,
│   │   │                          # file preview, profile header, share block
│   │   └── ui/                    # shared UI primitives
│   ├── db/
│   │   ├── migrations/            # Drizzle SQL migrations + meta snapshots
│   │   ├── index.ts
│   │   └── schema.ts
│   ├── hooks/
│   ├── i18n/                      # locale registry, request config, formatting
│   ├── lib/                       # domain logic: auth, theme, QR, backups, A/B
│   │                              # testing, vCard, wallet passes, OpenAPI, SSRF
│   ├── locales/                   # ar, de, en, es, fr, it, ja, pt-BR, ru, tr, zh
│   ├── server/
│   │   ├── actions/               # server actions (links, pages, theme, settings,
│   │   │                          # domains, accounts, roles, invites, backups…)
│   │   ├── queries/               # data-access layer
│   │   └── *.ts                   # access control, audit, api-auth, domains,
│   │                              # backup scheduler, oidc-flow
│   ├── instrumentation.ts         # startup migrations + secret bootstrap
│   └── proxy.ts                   # host routing, locale + auth middleware
├── .env.example
├── .nvmrc
├── components.json
├── docker-compose.yml
├── Dockerfile
├── drizzle.config.ts
├── eslint.config.mjs
├── latest-version.json
├── LICENSE
├── next.config.ts
├── package.json
├── package-lock.json
├── playwright.config.ts
├── postcss.config.mjs
├── tsconfig.json
├── vitest.config.ts
└── README.md
```
