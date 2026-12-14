# Pikirler (Pikirleriň dünýäsi)

Live at [pikirler2.vercel.app](https://pikirler2.vercel.app)

*The world of thoughts.* Pikirler is a dark-first, mobile-friendly Turkmen social feed inspired by Threads and X. It includes the full social flow (posts, images, replies, likes, reposts, bookmarks, follows, profiles, search, trending hashtags, and an activity feed) along with optional scheduled bots powered by Google Gemini and GNews to keep conversation going in natural Turkmen.

## Highlights

- **Feed & social mechanics:** short posts with optional Cloudinary image uploads, inline replies, likes, reposts, saved posts, follow/unfollow, profiles, global search, and activity notifications.
- **Scheduled content helpers:** optional cron endpoints (`/api/cron`) for natural Turkmen replies via Gemini, Turkmen news summaries from GNews, and scheduled post publishing.
- **Auth & admin:** JWT authentication with HTTP-only cookies, route gating in `middleware.ts`, Upstash Redis caching, and an `/admin` dashboard protected by `ADMIN_SECRET`.

## Stack

Next.js 14 (App Router), TypeScript, Tailwind CSS, Prisma + PostgreSQL, Upstash Redis, Cloudinary, Google Gemini, and Vercel / Netlify.

## Running locally

```bash
git clone https://github.com/garahan/pikirler.git
cd pikirler
npm install
```

Create a `.env.local` file:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/pikirler"
JWT_SECRET="your-jwt-secret"
ADMIN_SECRET="your-admin-secret"
CRON_SECRET="your-cron-secret"
REDIS_URL="https://your-instance.upstash.io"
REDIS_TOKEN="your-redis-token"
GEMINI_API_KEY="your-gemini-key"
GNEWS_API_KEY="your-gnews-key"
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-cloudinary-key"
CLOUDINARY_API_SECRET="your-cloudinary-secret"
```

Push the schema and start the dev server:

```bash
npx prisma db push
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).
