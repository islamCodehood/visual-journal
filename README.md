## Vision Journal

Vision Journal turns any publicly accessible image URL into a fully fledged blog entry. Each submission is downloaded, analyzed via HuggingFace Florence-2, narrated with Groq Llama 3.1, and persisted in Supabase together with all user interactions (views, likes/dislikes, comments) in real time.

### Highlights

- **Modern stack** – Next.js App Router (TypeScript), Tailwind UI, SWR + Supabase Realtime.
- **AI pipeline** – HuggingFace Inference for structured vision insights, Groq LLM for storytelling.
- **Background processing** – submissions instantly stored with `status=pending` and processed asynchronously.
- **Engagement tracking** – view throttling, like/dislike dedupe per anonymous client, comment threads with realtime fan-out.
- **Cloud persistence** – Supabase Postgres schema + SQL migration provided, ready for Supabase CLI or dashboard.

---

## Architecture

```
Client (Next.js + SWR)
 ├─ Submit image URL -> /api/images
 │    └─ stores row in images + kick off processImage background job
 ├─ Feed page (SSR) <- Supabase posts + aggregates
 ├─ Post detail page (SSR) + realtime overlays (views, reactions, comments)
 └─ Supabase Realtime channels keep UI in sync

processImage(imageId)
 ├─ Downloads the image
 ├─ HuggingFace Florence-2 → caption + heuristics
 ├─ Groq Llama 3.1 → title, narrative, highlights
 └─ Upserts post + updates image status
```

---

## Prerequisites

- Node.js 18+ and npm 10+
- Supabase account + CLI (optional but recommended)
- HuggingFace account with an Inference API token
- Groq account & API key (free tier available)

---

## 1. Install dependencies

```bash
npm install
```

---

## 2. Environment variables

1. Copy `env.example` to `.env.local`.
2. Fill in the blanks:

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL (`https://xxxx.supabase.co`). |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key (for client-side realtime). |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (server-only, never ship to client). |
| `HUGGINGFACE_API_KEY` | Token with access to Florence-2 (or another `image-to-text` model). |
| `GROQ_API_KEY` | API key for Groq Cloud. |
| `HUGGINGFACE_VISION_MODEL` | Optional override (default: `microsoft/Florence-2-large`). |
| `GROQ_STORY_MODEL` | Optional override (default: `llama-3.1-70b-versatile`). |
| `IMAGE_ANALYSIS_TIMEOUT_MS` / `STORY_GENERATION_TIMEOUT_MS` | Optional tweakable timeouts. |

> Tip: leave the AI keys empty to run the UI without automatic storytelling (placeholder text is used when the providers are missing).

---

## 3. Supabase database

1. Create a new project from the Supabase dashboard.
2. Run the SQL migration found at `supabase/migrations/001_init.sql`:

   - **Dashboard**: open the SQL editor → paste the file → Run.
   - **CLI**: place the repo inside a Supabase project folder and run:
     ```bash
     supabase db push
     ```

3. Realtime is enabled by default. No additional configuration is required for the tables used by the app (RLS policies are included in the migration, currently open for anonymous access – tighten them once Supabase Auth is introduced).

---

## 4. Local development

```bash
npm run dev
```

Visit `http://localhost:3000` and:

1. Paste an image URL (Unsplash works well).
2. Wait ~20–40 seconds for the background job – cards update automatically.
3. Open the post detail page to see the AI narrative, metadata, and comments.
4. Open another browser window to watch realtime likes/dislikes/views/comments sync instantly via Supabase realtime channels.

### Production build

```bash
npm run build
npm start
```

Deploy to Vercel (or any Next-compatible host) and point the same Supabase project + API keys via environment variables.

---

## Testing & QA checklist

- `npm run lint` to ensure ESLint/TypeScript health.
- Manual flow:
  1. Submit valid/invalid URLs to verify validation + error handling.
  2. Confirm pending → processing → completed status transitions in Supabase.
  3. Validate that reloading `/posts/:id` increments views once per 30 minutes per browser (localStorage client id).
  4. Use two browser sessions to ensure likes/dislikes/comments sync in realtime.
  5. Trigger `/api/posts/:id` `PATCH` via REST client to force reprocessing (optional smoke test).

---

## Notes & Next steps

- **Authentication**: the schema + client-id abstractions are ready for Supabase Auth. Once users are introduced, RLS policies should be tightened to scope rows by `auth.uid()`.
- **AI costs**: Florence-2 + Groq calls happen per submission. Cache results or add rate limiting in production.
- **Background jobs**: `processImage` currently runs inline after inserting an image. For heavy workloads, move it to a Supabase Edge Function, a queue worker, or Vercel cron.
- **Image hosting**: the current implementation renders remote URLs directly via `<img>`. For stricter setups consider downloading to Supabase Storage.

Enjoy building with Vision Journal!
# visual-journal
