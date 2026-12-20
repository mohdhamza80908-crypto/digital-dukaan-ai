# Digital Dukaan AI

A free, bilingual (Hindi / English) storefront builder for small shop owners. Each owner signs up, creates a shop with a shareable link, adds products with photos and prices, and takes orders straight on WhatsApp.

No paid APIs, no subscriptions, no card details.

## Features

- Email + password authentication (Better Auth) with a protected owner dashboard
- Shop profile: name, logo, tagline, description, WhatsApp number, address, Google Maps link, custom slug
- Product management: create, edit, delete, photo upload (compressed in the browser), price + original price, category, in-stock toggle
- Public shop page at `/s/<slug>` with search, category filters, out-of-stock states and a WhatsApp order button on every product plus a sticky mobile order bar
- Shareable link with copy and WhatsApp share actions
- Hindi / English toggle across the whole app (persisted in a cookie)
- Responsive, mobile-first design with light and dark theme tokens

## Tech stack

- Next.js (App Router) + React + TypeScript
- Tailwind CSS v4 + shadcn/ui components
- PostgreSQL (Neon) with Drizzle ORM
- Better Auth for sessions
- TanStack Query for dashboard data

Everything here runs on free tiers.

## Local development

1. Install dependencies:

   ```bash
   bun install
   ```

2. Create `.env` in the project root:

   ```bash
   DATABASE_URL=postgresql://...    # any PostgreSQL connection string (Neon free tier works)
   BETTER_AUTH_SECRET=...           # generate with: openssl rand -base64 32
   # BETTER_AUTH_URL=https://your-domain.com   # only needed in production
   ```

3. Run migrations and seed the demo shop:

   ```bash
   bun run db:migrate
   bun run db:seed
   ```

4. Start the dev server:

   ```bash
   bun run dev --port 4000
   ```

5. Open http://localhost:4000

## Demo account

After seeding, you can sign in with:

- Email: `demo@digitaldukaan.ai`
- Password: `demo12345`
- Public shop: `/s/sharma-store`

New accounts land on `/onboarding` to create their own shop.

## Database scripts

| Command | Purpose |
| --- | --- |
| `bun run db:generate` | Generate SQL migrations from the schema |
| `bun run db:migrate` | Apply migrations to the database |
| `bun run db:studio` | Open Drizzle Studio |
| `bun run db:seed` | Seed the demo shop (skips if it exists) |

Schema lives in `src/lib/schema/` (`auth-schema.ts` for Better Auth tables, `shops.ts` for `shops` and `products`).

## Required setup

1. **Database** — provision a free PostgreSQL database (Neon, Supabase, or any Postgres). Copy the connection string into `DATABASE_URL`, then run `bun run db:migrate`.
2. **Auth secret** — set `BETTER_AUTH_SECRET` to a random 32+ byte string.
3. **Production URL** — set `BETTER_AUTH_URL` to your deployed HTTPS URL (for example `https://your-app.vercel.app`).

## Free hosting steps

The app is a standard Next.js project with a Postgres database, so it deploys free on Vercel or Render.

### Vercel + Neon (recommended)

1. Push this repo to GitHub.
2. Create a free database at [neon.tech](https://neon.tech) and copy the pooled connection string.
3. On [vercel.com](https://vercel.com), **New Project → Import** your repo (Vercel detects Next.js).
4. Add environment variables:
   - `DATABASE_URL` — your Neon connection string
   - `BETTER_AUTH_SECRET` — `openssl rand -base64 32`
   - `BETTER_AUTH_URL` — `https://<your-project>.vercel.app`
5. Deploy, then run migrations once against the production database:

   ```bash
   DATABASE_URL="<production-url>" bun run db:migrate
   ```

6. (Optional) seed the demo shop:

   ```bash
   DATABASE_URL="<production-url>" bun run db:seed
   ```

7. Open your deployment, sign up, and create your shop.

### Render (alternative)

1. Create a free Postgres instance on [render.com](https://render.com).
2. Create a **Web Service** from your repo:
   - Build command: `bun install && bun run build`
   - Start command: `bun run start`
3. Add the same environment variables. Set `BETTER_AUTH_URL` to your Render URL.
4. Run `bun run db:migrate` once from the Render shell (or locally with the production `DATABASE_URL`).

### Notes for production

- Product and logo images are stored as compressed data URLs in the database, so no external object storage or paid image API is needed. Keep the 900px compression (already applied). For very large catalogs, switch to a free object store (for example Vercel Blob or Cloudflare R2) and store only the URL.
- WhatsApp ordering uses `wa.me` links — no WhatsApp Business API or paid provider required.
- Google Maps uses the share link the owner pastes; no Maps API key required.
- The app derives its base URL from the incoming request, so the same build works on localhost, the preview host and production.

## How the language toggle works

The chosen language is stored in a `lang` cookie so the server renders the correct language and the client toggle updates instantly. Both Hindi and English strings live in `src/lib/i18n.ts`.

## Security

- All dashboard pages check the session on the server and redirect signed-out users.
- Every API route validates the session and scopes shop and product reads/writes to the signed-in owner.
- Input is validated with Zod on the server; prices are stored as integers.
- Slugs are unique and normalized, and a taken slug returns a clear error.
- Auth cookies use `SameSite=None; Secure; Partitioned` outside production so the preview iframe works, and defaults in production.
