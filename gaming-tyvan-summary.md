# Gaming Feed Project Summary

## Overview

Gaming Feed is a Next.js web application for browsing gaming news articles that have already been collected into PostgreSQL. The project focuses on a simple, fast, readable feed where users can scan article titles, summaries, sources, authors, publication times, and cover images before opening the original article in a new browser tab.

The final product is a server-rendered news feed with search, source filtering, pagination, API endpoints, database configuration helpers, Docker packaging, Kubernetes deployment manifests, and a clear integration point with the scheduled RSS ingestion pipeline.

## Initial Planning

The project began with a product and technical design document in `PROJECT_DESIGN.md`. The intended user experience was intentionally narrow: show the latest gaming articles clearly, preserve the link back to the original publisher, and keep the interface responsive across desktop and mobile screens.

The design phase defined the core data model around RSS-style article fields:

- Source identifier
- External article identifier
- Title and original URL
- Summary and author
- Cover image URL
- Publication and fetch timestamps

It also outlined the main interface needs: latest article ordering, source labels, search, filters, pagination, and graceful empty/error states.

## Technology Choices

The implemented stack is:

- Next.js 15 with the App Router
- React 19
- TypeScript
- Tailwind CSS
- PostgreSQL through the `pg` package
- Zod for query parsing and validation
- date-fns for date formatting
- lucide-react for interface icons

The original design mentioned Prisma as a possible ORM, but the implementation uses direct PostgreSQL queries through `pg`. This kept the application close to the existing database shape and avoided introducing a migration layer for an already-populated article table.

## Application Architecture

The codebase is organized into a small set of clear layers:

- `app/` contains the Next.js pages, layout, loading state, global styles, and API routes.
- `components/` contains reusable feed UI components.
- `lib/` contains database access, article queries, source formatting, and date formatting.
- `scripts/` contains operational helpers, including a database connectivity check.
- `k8s/` contains Kubernetes manifests for namespace, service, ingress, and deployment.
- `public/` contains static icons and fallback visual assets.

The home page is rendered dynamically on the server. It reads URL search parameters, validates them, queries PostgreSQL, fetches source options, and renders the feed with the selected filters already applied.

The broader system separates article collection from article presentation. A Kubernetes-based scheduler and RSS consumer pipeline is responsible for periodically fetching RSS/news data and writing normalized article records into PostgreSQL. This Next.js project then reads from that shared table and focuses on browsing, filtering, searching, and displaying the saved articles.

## Database Integration

Database access is centralized in `lib/db.ts`. The app reads `DATABASE_URL` from the environment and supports optional connection parameters such as:

- `schema`, mapped to the PostgreSQL search path
- `sslmode`, used to disable SSL when needed
- `sslaccept=accept_invalid_certs`, used to allow invalid certificates in trusted environments

The article table defaults to `public.rss_articles`, but it can be overridden with `ARTICLES_TABLE`. Table names are validated and quoted before being used in SQL, which keeps the dynamic table configuration controlled.

The article query layer in `lib/articles.ts` handles:

- Pagination with a default limit of 20 and a maximum of 50
- Source filtering
- Case-insensitive search across title and summary
- Stable ordering by `published_at DESC NULLS LAST, fetched_at DESC`
- Total count calculation for pagination

The implementation maps the database image column `img_url` to the application field `imageUrl`.

## Scheduler and Cron Workflow

The project depends on a scheduled ingestion workflow to keep the feed fresh. Instead of fetching RSS feeds directly inside the web request path, article collection is treated as a background pipeline with two independent workloads:

- A scheduler that decides when each source should be crawled
- A consumer that fetches feeds, parses articles, and writes them to PostgreSQL

The scheduler runs as a Kubernetes `CronJob` on a frequent interval. Each run is short-lived: it loads configured sources, checks that Redis and PostgreSQL are reachable, determines which sources are due, publishes crawl jobs, and exits. It does not download RSS feeds itself.

To avoid sending every source at the same time, the scheduler assigns each source a deterministic offset inside its polling interval. Conceptually, each source ID is hashed and mapped to a minute within the interval. This spreads crawl work across time instead of creating periodic bursts.

Several Kubernetes controls keep scheduler execution bounded:

- Overlapping runs are forbidden
- Failed runs have limited retries
- Old job history is retained only briefly
- Completed jobs are cleaned up automatically
- Application-level timeouts limit unexpected connection delays

## Redis Streams and Consumer Pipeline

Redis Streams connects the scheduler to the RSS consumer. The scheduler publishes crawl jobs to a stream, and the consumer reads them through a Redis consumer group. This gives the ingestion pipeline durable asynchronous delivery: the consumer does not need to process a job at the exact moment it is scheduled.

The consumer runs continuously as a Kubernetes `Deployment`. It can share the same application image as the scheduler, with runtime mode selecting whether the process schedules jobs or consumes them.

For each crawl job, the consumer:

- Decodes the JSON payload
- Validates that the job type is supported
- Builds an HTTP request with configured source headers
- Applies request timeouts and response-size limits
- Rejects unsuccessful HTTP responses
- Parses RSS or Atom XML
- Normalizes article fields
- Upserts the resulting records into PostgreSQL

The consumer processes messages conservatively, one at a time. This keeps memory use predictable and makes transaction handling straightforward. Consumer identities are derived from runtime environment metadata so additional replicas can be distinguished if the deployment is scaled later.

The high-level pipeline is:

```txt
Kubernetes CronJob
  -> scheduler publishes crawl job
  -> Redis Stream stores pending work
  -> consumer reads through a consumer group
  -> consumer fetches RSS/Atom feed
  -> consumer normalizes and deduplicates articles
  -> PostgreSQL stores durable article records
  -> Gaming Feed web app reads PostgreSQL
  -> users browse the latest saved feed
```

The web app already reflects this background-job design through its database fields and ordering strategy. It displays `published_at` when available, falls back to `fetched_at`, and sorts by both fields so scheduled updates appear in a stable latest-first feed.

## Article Normalization and Storage

The RSS consumer handles differences between publishers by applying fallback rules before storage.

Article identity is selected from the most stable available field:

- RSS GUID
- Atom ID
- Article URL

Articles without both an identifier and a usable URL are skipped. This prevents incomplete records from entering the feed.

Author and timestamp handling are also normalized. The consumer supports common RSS and Atom author fields, recognizes several standard publication timestamp formats, and stores parsed times in UTC.

For article text and images, the consumer:

- Uses description content first and falls back to content fields
- Extracts the first HTML image URL when present
- Stores the extracted image separately as `img_url`
- Removes image tags from the saved summary

Articles are stored in PostgreSQL with a composite primary key based on source ID and external article ID. This gives source-aware deduplication, which matters because two different publishers could theoretically use the same article identifier for unrelated content.

Writes are idempotent. The consumer uses an upsert pattern, so repeated processing refreshes existing records instead of creating duplicates. All articles from a single feed are saved inside one database transaction. The Redis message is acknowledged only after the PostgreSQL transaction commits, giving the pipeline at-least-once delivery combined with idempotent database writes.

## User Interface Work

The interface was built as a compact feed rather than a marketing-style page. The main screen includes:

- A branded header link for `R/PCGAMING`
- A search form that preserves the active source filter
- Horizontal source filter chips with article counts
- Article cards with thumbnails, summaries, source labels, authors, and dates
- Newer/older pagination controls
- Empty and loading states
- A database error state for failed article loading

Article thumbnails use the article image when available and fall back to recognizable source images for known sources such as IGN, PC Gamer, and Steam. Summaries are cleaned before display to remove common HTML and entity noise from feed content.

The styling is implemented with Tailwind CSS and a restrained, readable visual system. The layout is responsive and keeps feed scanning efficient on both mobile and desktop.

## API Routes

Two API routes were added for future client-side or external use:

- `GET /api/articles`
- `GET /api/sources`

`/api/articles` accepts the same query parameters as the page: `page`, `limit`, `source`, and `q`. It returns serialized article data plus pagination metadata.

`/api/sources` returns source options with display labels and article counts.

## Operational Setup

The project includes a database check script:

```bash
npm run db:check
```

This script loads `.env` when present, connects to PostgreSQL, applies the same schema and SSL handling as the app, and reports basic database context plus the article count.

A production Dockerfile was added using a multi-stage build:

- Install dependencies with `npm ci`
- Build the Next.js app
- Run the standalone production output as a non-root user

Kubernetes manifests were prepared for deployment, including:

- Namespace
- Deployment
- Service
- Ingress
- Secret-based `DATABASE_URL`
- Optional `ARTICLES_TABLE`
- Readiness and liveness probes
- Basic CPU and memory requests/limits

The current manifests in this repository cover the web application deployment. The ingestion pipeline runs as separate scheduler and consumer workloads, which keeps the web server independent from feed polling and background processing.

The ingestion workloads are designed with small resource requests and limits because scheduling and single-message feed processing are lightweight. They also use restricted container security settings, load credentials from Kubernetes secrets, and connect to Redis/PostgreSQL through encrypted authenticated connections.

One operational workaround was used while cluster service networking was unreliable: workloads temporarily bypassed the broken service virtual-IP path while still using service hostnames for TLS verification. This was treated as temporary infrastructure glue, not application design. Once service networking is healthy, the workaround should be removed and standard Kubernetes service discovery should be used again.

## Final Behavior

At the end of the implementation, the project provides a working gaming news feed with:

- Server-rendered article browsing
- PostgreSQL-backed data loading
- Search by title or summary
- Source filtering
- Pagination
- Article cards linking to original publishers
- Image fallback handling
- JSON API endpoints
- Docker and Kubernetes deployment support
- Database connectivity diagnostics
- Compatibility with a scheduler, Redis Streams, RSS consumer, and PostgreSQL ingestion pipeline

## Important Implementation Notes

The application assumes an existing PostgreSQL table containing RSS article records. The expected default table is `public.rss_articles`, and the implementation expects an image column named `img_url`.

The scheduler/consumer ingestion process is outside the current web app codebase. This project consumes the resulting article table; it does not currently define the feed-fetching job, RSS parser, Redis stream setup, or cron configuration directly.

The app does not currently own database migrations. If the database schema needs to evolve, migrations should be managed in the upstream ingestion/database project or added here as a dedicated follow-up.

The search implementation currently uses `ILIKE`, which is simple and effective for the MVP. If the article volume grows significantly, PostgreSQL full-text search or indexed trigram search would be a good next improvement.

## Suggested Next Steps

- Add automated tests for article query parsing, SQL filtering behavior, and API serialization.
- Add a `.env.example` file documenting `DATABASE_URL` and `ARTICLES_TABLE`.
- Replace fallback source images with locally hosted assets if external image reliability becomes a concern.
- Add full-text search indexes when the article table becomes large.
- Add CI for linting, building, and container publishing.
- Replace placeholder container image names in Kubernetes manifests with the final registry path.
- Add sanitized deployment documentation for the scheduler, Redis stream, consumer group, retry policy, and deduplication rules.
- Add observability around ingestion lag, failed jobs, pending Redis messages, and latest successful fetch time per source.
- Remove temporary cluster networking workarounds once standard Kubernetes service discovery is reliable.
