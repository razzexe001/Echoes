# Echoes — Words That Stay With Us

A quiet, anonymous space for people to share the most painful words they've ever heard. Built with emotional care, production-grade engineering, and a deep respect for human vulnerability.

---

## ✨ Features

- **100% Anonymous** — No accounts, no login, no tracking of personal data
- **Real-time Feed** — New posts appear instantly via Supabase Realtime
- **Search** — Find echoes by keyword
- **Report System** — Community-driven moderation with auto-hide threshold
- **Rate Limiting** — Client-side + server-side spam prevention
- **Infinite Scroll** — Smooth pagination
- **Mobile-First** — Responsive across all screen sizes
- **Accessibility** — ARIA labels, keyboard navigation, screen reader support
- **Dark Mode** — Beautiful dark theme by default
- **Production Ready** — Optimized build, security headers, CSP

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS 3 |
| Data Fetching | TanStack React Query v5 |
| Backend | Supabase (PostgreSQL + Realtime) |
| Deployment | Cloudflare Pages |
| Fonts | Cormorant Garamond + DM Sans |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- A [Supabase](https://supabase.com) account
- A [Cloudflare Pages](https://pages.cloudflare.com) account (for deployment)

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/echoes.git
cd echoes
npm install
```

### 2. Set Up Supabase

1. Create a new project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** in your Supabase dashboard
3. Run the migration file:

```bash
# Copy and paste the contents of this file into Supabase SQL Editor:
supabase/migrations/001_initial_schema.sql
```

4. Enable **Realtime** for the `posts` table:
   - Go to **Database → Replication**
   - Enable the `posts` table for realtime

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Edit `.env`:
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

Find these in **Supabase → Settings → API**.

### 4. Run Locally

```bash
npm run dev
```

Visit `http://localhost:5173`

---

## 📁 Project Structure

```
echoes/
├── public/
│   ├── _headers          # Cloudflare security headers
│   ├── _redirects        # SPA redirect rules
│   ├── favicon.svg
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── components/
│   │   ├── Background.tsx       # Floating orb animations
│   │   ├── EchoesSection.tsx    # Community feed with realtime
│   │   ├── Footer.tsx
│   │   ├── HeroSection.tsx      # Submission form
│   │   ├── PostCard.tsx         # Individual post card
│   │   └── PostCardSkeleton.tsx # Loading skeletons
│   ├── hooks/
│   │   └── usePosts.ts    # React Query hooks + Realtime
│   ├── lib/
│   │   ├── fingerprint.ts # Anonymous ID + rate limiting
│   │   ├── sanitize.ts    # Input validation + XSS prevention
│   │   └── supabase.ts    # Supabase client
│   ├── types/
│   │   └── database.ts    # TypeScript database types
│   ├── App.tsx
│   ├── config.ts          # ← All site configuration lives here
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

---

## ⚙️ Customization

Everything about the site's content and branding lives in **`src/config.ts`**:

```typescript
export const SITE_CONFIG = {
  name: 'Echoes',              // Site name
  hero: {
    heading: "What's the most...",  // Main heading
    submitButton: 'Share Anonymously',
    // ...
  },
  contact: {
    instagram: '@yourusername',
    email: 'you@example.com',
  },
  maxChars: 2000,              // Max post length
  rateLimitMs: 30000,          // 30s between submissions
  reportsBeforeHidden: 5,      // Reports to auto-hide a post
}
```

---

## 🗄️ Database Schema

### `posts` table
| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key |
| `content` | TEXT | Post content |
| `created_at` | TIMESTAMPTZ | Submission time |
| `reports_count` | INTEGER | Number of reports |
| `hidden` | BOOLEAN | Auto-hidden when reports ≥ 5 |
| `fingerprint_hash` | VARCHAR(64) | Anonymous user identifier |

### `reports` table
| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key |
| `post_id` | UUID | FK → posts |
| `fingerprint_hash` | VARCHAR(64) | Reporter identifier |
| `reason` | TEXT | Optional reason |
| `created_at` | TIMESTAMPTZ | Report time |

### Row Level Security
- **Public can:** Read non-hidden posts, insert posts (with valid content), insert reports
- **Public cannot:** Update posts, delete posts, read reports

---

## 🌐 Deploying to Cloudflare Pages

### Option 1: Via GitHub (Recommended)

1. Push your code to GitHub
2. Go to [Cloudflare Pages](https://pages.cloudflare.com)
3. Create a new project → Connect to Git
4. Select your repository
5. Build settings:
   - **Build command:** `npm run build`
   - **Build output:** `dist`
6. Add environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
7. Deploy!

### Option 2: Direct Upload

```bash
npm run build
npx wrangler pages deploy dist --project-name echoes
```

---

## 🔒 Security

- **Anonymous fingerprinting** — Browser-based hash for rate limiting (never personally identifying)
- **Rate limiting** — 30 seconds between submissions (client + DB level)
- **Input sanitization** — XSS prevention on all user content
- **Content filtering** — Blocks extreme abuse patterns
- **Report system** — Community moderation with auto-hide
- **RLS policies** — Supabase Row Level Security prevents unauthorized data access
- **Security headers** — CSP, X-Frame-Options, HSTS via Cloudflare
- **No auth storage** — Zero personal data retained

---

## 📊 Performance

- Code-split chunks (vendor, supabase, query)
- Lazy infinite scroll loading
- Debounced search
- Stale-while-revalidate with React Query
- Optimized font loading with `display=swap`
- Minimal runtime JS

---

## 📝 License

MIT — use it freely, build something meaningful.

---

*Created with care by Raj*
