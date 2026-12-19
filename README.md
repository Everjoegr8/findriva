<picture>
  <source media="(max-width: 600px)" srcset=".github/readme/banner-mobile.svg">
  <img src=".github/readme/banner.svg" alt="Findriva. Your business deserves to be found." width="100%">
</picture>

**Findriva helps customers find a business that is hard to find online, with or without a website.** It checks how the business shows up, explains what to fix in plain words, prepares the fix, and waits for the owner to approve it. Then it checks again to prove the fix worked.

<img src=".github/readme/home.jpg" alt="The Findriva home page: Get found on Instagram by the customers already looking. Example screens show a map result, a review reply and a list of fixes." width="100%">

## How it works

1. **Discover.** Add the business name. Findriva collects its locations, contacts, services and online profiles in one record.
2. **Audit.** 40 plain-language checks, each with its evidence, a recommendation and a way to confirm the fix.
3. **Approve.** Anything that touches a customer channel waits for the owner or an admin.
4. **Fix.** Findriva prepares the page, post, listing detail or file that is needed.
5. **Check again.** A fix counts as done only when a fresh check says so.

> We never promise a number-one ranking, guaranteed indexing or results in 48 hours. Search engines decide rankings. We fix what is holding a business back, publish what it approves, and measure what changes.

## What's built

| Area | Includes |
|---|---|
| **Workspaces** | Business and agency accounts, roles, tenant isolation, authenticator-app sign-in, audit log |
| **Audit** | Safe website crawler, 40 checks, identity checks that need no website |
| **Action Centre** | Priorities, approvals and automatic re-checks |
| **Search** | Keyword research and grouping, competitor map, weekly rank tracking, Google Maps position grid |
| **Content** | Drafts written only from approved facts, claim checker, version history |
| **Publishing** | Hosted one-page site, generated robots.txt, sitemap and structured data, WordPress plugin, IndexNow |
| **Results** | Google Search Console and Bing reports, monthly report, AI answer visibility |
| **Business Profile** | Compare facts with Google, daily actions, review replies to approve |
| **Billing** | Plans with Paystack checkout in Naira |

Some of these need an outside account before they carry live data: Google, Bing, DataForSEO, Paystack, Resend and Anthropic. Until then the product says "not connected" and shows no made-up numbers. A Shopify connector is planned. The [roadmap](docs/roadmap.md) lists the exact status of each one.

## Run it locally

You need PHP 8.3 with pdo_pgsql or pdo_sqlite, Composer, and Node 20 or newer.

```bash
# API
cd backend
composer install
cp .env.example .env && php artisan key:generate
touch database/database.sqlite          # or point DB_* at PostgreSQL
php artisan migrate --seed              # adds clearly labelled demo users
php artisan serve                       # http://127.0.0.1:8000
```

```bash
# Worker, in a second terminal: audits and profile checks run here
cd backend
php artisan queue:work --queue=crawl,scan,default
```

```bash
# Dashboard, in a third terminal
cd frontend
npm install
npm run dev                             # http://127.0.0.1:5173, sends /api to :8000
```

The seeder creates local demo users: `demo@findriva.test` (owner) with password `demo-password-123`, and `ops@findriva.test` (operations staff).

Or start everything with Docker:

```bash
export APP_KEY=base64:$(openssl rand -base64 32) && docker compose up --build
```

## Built with

| Folder | What it is |
|---|---|
| `backend/` | Laravel 13 API on PHP 8.3, PostgreSQL, Redis queues |
| `frontend/` | React 19, TypeScript, Vite and Tailwind CSS dashboard |
| `docs/` | Product blueprint, architecture, API reference, roadmap |

## Test it

```bash
cd backend && php artisan test         # tenancy, roles, crawler safety, audit rules, Action Centre and more
cd frontend && npm run lint && npm run build
```

The suite also runs against PostgreSQL in CI. Tests never touch the network: HTTP is faked and DNS is stubbed.

## Read more

- [Product blueprint](docs/product-blueprint.md): the original plan and build handoff
- [Architecture](docs/architecture.md): modules, data model, tenancy, crawler safety and security notes
- [API reference](docs/api.md)
- [Roadmap and integration checklist](docs/roadmap.md)

---

Built by [Everjoe](https://github.com/Everjoegr8) at [ERA Technologiz](https://eratechnologiz.com.ng), Lagos, Nigeria.
