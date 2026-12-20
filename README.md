# Ravenswood Archive

A search engine and archive for [Blood on the Clocktower](https://bloodontheclocktower.com/) scripts: browse, search, filter and download community-created scripts with customisable PDF generation.

## Current state

- **The hosted site closed on 2026-12-16.** ravenswoodarchive.com now redirects here. There is no official instance any more, and no hosted API.
- **The code is yours to self-host** under the [GNU AGPL-3.0](LICENSE). If you run a modified version for other people, the AGPL requires you to publish your changes (the source of what you run) to its users.
- **The scripts are preserved** in [ravenswood-archive-stacks](https://github.com/Dan-314/ravenswood-archive-stacks), a content-addressed Git archive of BotC JSON. Its sync from the live site has stopped, so it is a snapshot as of the shutdown.
- **A public data dump** of the archive is attached to the [`data-2026-12-20` release](https://github.com/Dan-314/ravenswood-archive/releases/tag/data-2026-12-20). See [Importing the public data](#importing-the-public-data).

## Features

- **Script search** with fuzzy matching on name and author, plus filters for script type, character inclusions/exclusions, base 3 only, homebrew content and collections
- **PDF generation** with extensive customisation: colours, fonts, backgrounds, paper sizes, compact modes and multi-language support
- **Script versioning** so authors can publish updates without losing history
- **Collections** for curating and browsing grouped scripts
- **Competitions** with bracket generation, seeding and community voting
- **User accounts** for submitting scripts, claiming authorship, favourites, comments and saved PDF preferences
- **Search API** for third-party tools (see [API](#api))

## Tech stack

- [Next.js](https://nextjs.org/) 16 (App Router) + React + TypeScript
- [Supabase](https://supabase.com/) (Postgres with Row-Level Security, Auth, Storage)
- [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/)
- [Puppeteer](https://pptr.dev/) + Chrome/Chromium for server-side PDF rendering

## Getting it running

### Prerequisites

- Node.js 24 (`engines` in `package.json`) and npm
- Docker, for the Supabase CLI's local stack or for self-hosted Supabase
- Chrome or Chromium on the machine running Next.js, if you want PDF downloads (see [PDF generation](#pdf-generation))

The Supabase CLI is a dev dependency, so `npx supabase ...` works after `npm install`.

### Option A: local development

```bash
npm install

# config.toml enables Discord login, and the CLI refuses to start if its
# client ID/secret are empty. Export your own Discord app's values, or any
# non-empty placeholder if you don't need Discord locally (or set
# [auth.external.discord] enabled = false in supabase/config.toml).
export SUPABASE_AUTH_EXTERNAL_DISCORD_CLIENT_ID=placeholder
export SUPABASE_AUTH_EXTERNAL_DISCORD_SECRET=placeholder

# Starts Postgres, Auth, Storage, Studio etc. in Docker and applies
# everything in supabase/migrations to a fresh database
npx supabase start

# Prints the local URL and keys
npx supabase status
```

Local services (ports from `supabase/config.toml`):

| Service | Address |
|---|---|
| API (use as `NEXT_PUBLIC_SUPABASE_URL`) | http://127.0.0.1:54321 |
| Postgres | `postgresql://postgres:postgres@127.0.0.1:54322/postgres` |
| Studio (database UI, SQL editor) | http://127.0.0.1:54323 |
| Inbucket/Mailpit (catches auth emails, e.g. sign-up confirmations) | http://127.0.0.1:54324 |

Create `.env.local` from the example and fill in the values from `npx supabase status`:

```bash
cp .env.local.example .env.local
# NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
# NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>
# SUPABASE_SERVICE_ROLE_KEY=<service_role key>
# NEXT_PUBLIC_SITE_URL=http://127.0.0.1:3000

npm run dev
```

Open http://127.0.0.1:3000. Use `127.0.0.1` rather than `localhost`, because the local Auth `site_url` and redirect list in `config.toml` are set to `127.0.0.1:3000`.

The database starts empty. To get real scripts to work with, [import the public data](#importing-the-public-data) into the local Postgres. `supabase/seed.sql` is a local-development file and is not part of the repo (it is gitignored), so `supabase start` and `supabase db reset` load no seed data on a fresh clone. `npx supabase db reset` wipes the local database and reapplies the migrations.

### Option B: self-hosting

#### 1. Supabase

The migrations use Supabase-specific schemas (`auth`, `storage`) and roles, so you need a Supabase stack, not plain Postgres. Either:

- **Self-hosted Supabase** with the official Docker Compose setup: see [Self-Hosting with Docker](https://supabase.com/docs/guides/self-hosting/docker). You set the database password, JWT secret and anon/service keys in its `.env`.
- **A hosted Supabase project** at [supabase.com](https://supabase.com/).

#### 2. Apply the migrations

```bash
# Any Supabase Postgres, including self-hosted
npx supabase db push --db-url "postgresql://postgres:<password>@<db-host>:5432/postgres"

# Or, for a hosted project
npx supabase link --project-ref <project-ref>
npx supabase db push
```

This creates the tables, RLS policies, functions and the `script-images` storage bucket. Then [import the public data](#importing-the-public-data) if you want the archive's scripts.

#### 3. Auth settings

- Set the **Site URL** to your site (e.g. `https://scripts.example.com`) and add `https://scripts.example.com/**` to the **redirect URLs**. Sign-up confirmation links return to `/auth/callback`, and Discord login returns to the site root. On self-hosted Supabase these are `SITE_URL` and `ADDITIONAL_REDIRECT_URLS` in its `.env`; on a hosted project they are under Authentication > URL Configuration.
- **Email and password login** works without any extra setup, but Supabase must be able to send confirmation emails. Configure SMTP (self-hosted `.env` `SMTP_*` settings, or custom SMTP on a hosted project; the hosted built-in sender is heavily rate-limited).
- **Discord login** is optional; see [Optional parts](#optional-parts).

#### 4. Build and run Next.js

There is no Dockerfile in this repo; run it as a normal Node app (or deploy to Vercel, which the original site used).

```bash
npm ci
# Set the environment variables first: NEXT_PUBLIC_* values are baked into the build
npm run build
npm start   # listens on port 3000; use `npx next start -p <port>` for another port
```

Put it behind a reverse proxy for HTTPS, and pass through the `Host` and `X-Forwarded-Proto` headers (see the next section for why).

#### PDF generation

`src/lib/pdf/browser.ts` uses `@sparticuz/chromium` only when `VERCEL` or `AWS_LAMBDA_FUNCTION_NAME` is set. Everywhere else it launches the first browser it finds at one of these fixed paths:

- `/usr/bin/google-chrome`
- `/usr/bin/google-chrome-stable`
- `/usr/bin/chromium`
- `/usr/bin/chromium-browser`
- `/snap/bin/chromium`
- `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`

If your browser lives elsewhere, symlink it to one of those paths (the error message mentions `PUPPETEER_EXECUTABLE_PATH`, but the code does not read it). It runs with `--no-sandbox`.

The headless browser loads fonts and images from the site itself, using a base URL built from the request's `Host` and `X-Forwarded-Proto` headers. The server must therefore be able to reach its own public URL.

### Optional parts

- **Discord login.** Create an application in the [Discord developer portal](https://discord.com/developers/applications) and add your Supabase callback as an OAuth2 redirect: `https://<your-supabase-host>/auth/v1/callback` (locally `http://127.0.0.1:54321/auth/v1/callback`). Enable the Discord provider in Supabase with its client ID and secret (hosted: Authentication > Providers; self-hosted: the `GOTRUE_EXTERNAL_DISCORD_*` settings of the auth service; local: the two `SUPABASE_AUTH_EXTERNAL_DISCORD_*` variables above). Without it, email login still works; the Discord buttons will just fail.
- **Email notifications via Resend.** When a user claims authorship of a script, the app emails `ADMIN_EMAIL` through [Resend](https://resend.com/) using `RESEND_API_KEY`. If either is unset the email is skipped with a warning and the claim is still saved. The sender address is hard-coded in `src/app/api/claims/route.ts`; change it to a domain you have verified with Resend. This is separate from Supabase's own auth emails.
- **Storage.** The `script-images` bucket (public, 2 MB, PNG/JPEG/WebP) is created by the migrations and used for images uploaded with scripts. Nothing else to set up.
- **PDF assets.** Fonts, background images and textures for PDFs are served from `public/pdf-assets/` by the app itself. `NEXT_PUBLIC_PDF_ASSETS_URL` optionally points the server-side PDF renderer's *images* at another base URL (such as a CDN or storage bucket holding a copy of `public/pdf-assets/images`); fonts always come from the site.
- **Translations.** Character and UI translations live in `public/translations/` and are fetched from the BotC [Weblate](https://translation.botc.app/) project with `npm run fetch-translations`. `WEBLATE_API_TOKEN` is optional and only raises Weblate's rate limits.
- **Characters.** The `characters` table is filled from `roles.json` by `node scripts/seed-characters.mjs` (reads `.env.local`). The public data dump already includes the characters.
- **Scheduled GitHub workflows** in `.github/workflows`:
  - `update-roles.yml` (daily): downloads `roles.json` from release.botc.app, commits it if it changed, then runs `seed-characters.mjs` against the database in the `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` secrets.
  - `update-translations.yml` (daily): runs `fetch-translations.mjs` (optional `WEBLATE_API_TOKEN` secret) and commits changes to `public/translations/`.

  GitHub disables scheduled workflows on forks until you enable them. Forks need their own secrets, pointing at their own database. Note that the seeding step does not run `npm ci` first, so it will fail as written until you add an install step.

### Making someone an admin

Admin rights come from `role: "admin"` in the user's **app_metadata** (not user_metadata, which users can edit themselves). Run this in the SQL editor or psql after the user has signed up:

```sql
update auth.users
set raw_app_meta_data = raw_app_meta_data || '{"role": "admin"}'
where email = 'admin@example.com';
```

The user then needs to sign out and back in so their session token picks up the role. Admins get the `/admin` pages (authorship claim queue, collections) and can edit or remove any script and remove any comment.

### Environment variables

| Variable | Needed for | Description |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Required | Supabase API URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Required | Supabase anon (public) key |
| `SUPABASE_SERVICE_ROLE_KEY` | Required | Supabase service role key. Server-side only, never expose it. Used for API key checks, download tracking, image uploads, PDF downloads and the export endpoint |
| `NEXT_PUBLIC_SITE_URL` | Recommended | Your site's public URL, used for metadata, `sitemap.xml`, `robots.txt` and links in claim emails. Falls back to `https://ravenswoodarchive.com` if unset |
| `NEXT_PUBLIC_PDF_ASSETS_URL` | Optional | Base URL for PDF images. Default: `<site origin>/pdf-assets/images` |
| `RESEND_API_KEY` | Optional | Resend API key for claim notification emails |
| `ADMIN_EMAIL` | Optional | Where claim notifications are sent |
| `WEBLATE_API_TOKEN` | Optional | Weblate token for `npm run fetch-translations` (script and workflow only) |
| `SUPABASE_AUTH_EXTERNAL_DISCORD_CLIENT_ID` | Local dev | Read by the Supabase CLI from `supabase/config.toml`; must be non-empty for `supabase start` |
| `SUPABASE_AUTH_EXTERNAL_DISCORD_SECRET` | Local dev | As above |
| `VERCEL` / `AWS_LAMBDA_FUNCTION_NAME` | Set by the platform | Switch PDF generation to `@sparticuz/chromium`. Don't set them yourself |

## Importing the public data

Download [`ravenswood-public-data.sql`](https://github.com/Dan-314/ravenswood-archive/releases/download/data-2026-12-20/ravenswood-public-data.sql) from the [`data-2026-12-20` release](https://github.com/Dan-314/ravenswood-archive/releases/tag/data-2026-12-20) (about 900 KB).

**Run it after the migrations**, on the app's database, in either of these ways:

```bash
# psql (local CLI stack: postgresql://postgres:postgres@127.0.0.1:54322/postgres)
psql "<connection string>" -f ravenswood-public-data.sql
```

or paste its contents into the Supabase SQL editor (Studio) and run it.

**What's included:** 392 approved scripts, 110 script versions, 178 characters, 2 collections and 23 script-collection links. Download counts are kept.

**What's not included:** user accounts or any personal data (the submitter and editor of each script are cleared, and favourite counts are reset to 0), competitions, comments and images (the live site had none of these).

**Safe to re-run:** it is a single idempotent block. Rows that already exist are skipped, and it prints a NOTICE per table with the number of rows added, so a second run adds 0.

## API

A self-hosted instance exposes a search API for third-party tools. The base URL is your own site, e.g. `https://scripts.example.com/api`. An interactive OpenAPI page is served at `/api/docs` (spec at `/openapi.json`).

### API keys

Every request to `/api/search` needs an `X-API-Key` header. Keys are stored only as SHA-256 hex hashes in the `api_keys` table (`name`, `key_hash`), which only the service role can read. The app hashes the incoming key and looks for a matching `key_hash`, and updates `last_used_at` on use. Each key is limited to 60 requests per minute (in memory, per server process).

To issue a key as the operator:

```bash
KEY=$(openssl rand -hex 32)
echo "$KEY"                                   # give this to the consumer; it is not stored
printf '%s' "$KEY" | sha256sum | cut -d' ' -f1   # the hash to store
```

```sql
insert into api_keys (name, key_hash) values ('Some tool', '<hash from above>');
```

To revoke a key, delete its row.

### `GET /api/search`

Search and filter approved scripts. Query parameters:

| Parameter | Description |
|---|---|
| `q` | Fuzzy search on name or author |
| `type` | `full`, `teensy` or `all` (default `all`) |
| `base3` | `true` to exclude carousel characters |
| `homebrew` | `true` for homebrew-only, `false` to exclude homebrew |
| `include` | Comma-separated character IDs (scripts must contain all) |
| `exclude` | Comma-separated character IDs (scripts must contain none) |
| `collections` | Comma-separated collection UUIDs |
| `sort` | `newest`, `downloads` or `favourites` (default `newest`) |
| `asc` | `true` for ascending order |
| `page` / `pageSize` | Pagination (default 24 per page, max 100) |

Response: `{ data, count, page, pageSize }`.

### `GET /api/export-scripts`

Unauthenticated bulk export of approved scripts' JSON, paged with `cursor` and `limit` (max 500). This is what [ravenswood-archive-stacks](https://github.com/Dan-314/ravenswood-archive-stacks) synced from.

## Archive stacks

All scripts are also preserved in [ravenswood-archive-stacks](https://github.com/Dan-314/ravenswood-archive-stacks), a community-owned, content-addressed Git archive, so no scripts are lost now that the hosted site is gone.

## Acknowledgements

PDF rendering is ported from [botc-script-pdf-generator](https://github.com/JohnForster/botc-script-pdf-generator) by John Forster (MIT License). See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for details.

Blood on the Clocktower is created and owned by [The Pandemonium Institute](https://www.thepandemoniumInstitute.com/).

## Licence

Licensed under the [GNU Affero General Public License v3.0](LICENSE).
