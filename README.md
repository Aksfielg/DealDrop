# Smart Product Price Tracker(https://deal-drop-mocha.vercel.app/)

A Next.js app that tracks product prices across e‑commerce websites, stores price history, and sends alerts when prices drop. Designed for easy local development and deployment.

## Features

- Product tracking across multiple retailers (configurable scrapers)
- Price history visualization with interactive charts
- User authentication (Google OAuth via Supabase)
- Scheduled price checks (cron endpoint using `pg_cron` or Next.js API route)
- Email notifications for price drops via Resend
- Modern UI built with shadcn/ui and Tailwind CSS

## Tech Stack

- Next.js (App Router)
- Supabase (Postgres, Auth, RLS)
- Firecrawl (web scraping / JS rendering)
- Resend (transactional email service)
- Tailwind CSS and shadcn/ui
- Recharts (charts)

## Quickstart — Local Development

Prerequisites:

- Node.js 18+
- A Supabase project and service role key
- Firecrawl API key
- Resend API key (optional for email testing)

1. Install dependencies

```bash
git clone <your-repo-url>
cd smart-product-price-tracker
npm install
```

2. Create a `.env` file in the project root. Example variables used by the app:

```
NEXT_PUBLIC_SUPABASE_URL=https://your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=anon-public-key
SUPABASE_SERVICE_ROLE_KEY=service-role-key
FIRECRAWL_API_KEY=fc_xxx
RESEND_API_KEY=re_xxx
GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx
```

3. Run the development server

```bash
npm run dev
```

Open http://localhost:3000 to view the app.

## Project Structure

- `app/` — Next.js App Router pages and API routes
  - `app/api/cron/check-prices/route.js` — price-checking cron endpoint
- `components/` — React UI components
- `lib/` — helpers for scraping, email, and utilities
- `utils/supabase/` — Supabase client and server helpers

## Scheduling & Cron

The project includes a server endpoint at `app/api/cron/check-prices/route.js` that runs the price-check workflow. For production scheduling you can either:

- Use `pg_cron` in your Supabase Postgres instance to call the cron job regularly, or
- Use an external scheduler (Vercel Scheduled Functions, GitHub Actions, or a cron job on a server) to request the endpoint.

## Environment & Secrets

Keep secrets out of the repo. Use your host's secret management (Vercel, Netlify, or Supabase). The important env vars are listed above in the Quickstart section.

## Deployment

Recommended: deploy to Vercel. Ensure you add each env var in the Vercel Project settings. The app uses server-side routes and the App Router, which Vercel supports.

## Contributing

- Fork the repo, add a branch, and open a pull request.
- Add tests for new functionality when possible.

## Troubleshooting

- If scrapers fail, verify your `FIRECRAWL_API_KEY` and check Firecrawl dashboard for blocked requests.
- For email issues, confirm `RESEND_API_KEY` and check the Resend dashboard.

## License

This project is provided under the MIT License. See the `LICENSE` file for details.

---

If you'd like, I can also:

- add example `.env.local` template file,
- update `package.json` scripts for deployment,
- or commit and push this README to your repo.

### 2. Supabase Setup

#### Create Project

1. Create a new project at [supabase.com](https://supabase.com)
2. Wait for the project to be ready

#### Run Database Migrations

Go to SQL Editor in your Supabase dashboard and run these migrations:

**Migration 1: Database Schema** (`supabase/migrations/001_schema.sql`)

```sql
-- Enable UUID extension
create extension if not exists "uuid-ossp";

-- Products table
create table products (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid references auth.users(id) on delete cascade not null,
  url text not null,
  name text not null,
  current_price numeric(10,2) not null,
  currency text not null default 'USD',
  image_url text,
  created_at timestamp with time zone default now(),
  updated_at timestamp with time zone default now()
);

-- Price history table
create table price_history (
  id uuid primary key default uuid_generate_v4(),
  product_id uuid references products(id) on delete cascade not null,
  price numeric(10,2) not null,
  currency text not null,
  checked_at timestamp with time zone default now()
);

-- Add unique constraint for upsert functionality
ALTER TABLE products
ADD CONSTRAINT products_user_url_unique UNIQUE (user_id, url);

-- Enable Row Level Security
alter table products enable row level security;
alter table price_history enable row level security;

-- Policies for products
create policy "Users can view their own products"
  on products for select
  using (auth.uid() = user_id);

create policy "Users can insert their own products"
  on products for insert
  with check (auth.uid() = user_id);

create policy "Users can update their own products"
  on products for update
  using (auth.uid() = user_id);

create policy "Users can delete their own products"
  on products for delete
  using (auth.uid() = user_id);

-- Policies for price_history
create policy "Users can view price history for their products"
  on price_history for select
  using (
    exists (
      select 1 from products
      where products.id = price_history.product_id
      and products.user_id = auth.uid()
    )
  );

-- Indexes for performance
create index products_user_id_idx on products(user_id);
create index price_history_product_id_idx on price_history(product_id);
create index price_history_checked_at_idx on price_history(checked_at desc);
```

**Migration 2: Setup Cron Job** (`supabase/migrations/002_setup_cron.sql`)

```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS pg_cron;
CREATE EXTENSION IF NOT EXISTS pg_net;

-- Create function to trigger price check via HTTP
CREATE OR REPLACE FUNCTION trigger_price_check()
RETURNS void
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  PERFORM net.http_post(
    url := 'https://your-app-url.vercel.app/api/cron/check-prices',
    headers := jsonb_build_object(
      'Content-Type', 'application/json',
      'Authorization', 'Bearer YOUR_CRON_SECRET_HERE'
    )
  );
END;
$$;

-- Schedule cron job to run daily at 9 AM UTC
SELECT cron.schedule(
  'daily-price-check',
  '0 9 * * *',
  'SELECT trigger_price_check();'
);
```

**Note:** Update the URL and Authorization Bearer token in the function after deployment.

#### Enable Google Authentication

1. Go to **Authentication** → **Providers** in Supabase
2. Enable **Google** provider
3. Get OAuth credentials from [Google Cloud Console](https://console.cloud.google.com/):
   - Create a new project or select existing
   - Enable Google+ API
   - Create OAuth 2.0 credentials
   - Add authorized redirect URI: `https://<your-project>.supabase.co/auth/v1/callback`
4. Copy Client ID and Client Secret to Supabase

#### Get API Credentials

1. Go to **Settings** → **API**
2. Copy your **Project URL**
3. Copy your **anon/public** key
4. Copy your **service_role** key (keep this secret!)

### 3. Firecrawl Setup

1. Sign up at [firecrawl.dev](https://firecrawl.dev)
2. Go to dashboard and get your API key

### 4. Resend Setup

1. Sign up at [resend.com](https://resend.com)
2. Get your API key from the dashboard
3. (Optional) Add and verify your domain for custom email addresses

### 5. Environment Variables

Create `.env.local` in the root directory:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Firecrawl
FIRECRAWL_API_KEY=your_firecrawl_api_key

# Resend
RESEND_API_KEY=your_resend_api_key
RESEND_FROM_EMAIL=onboarding@resend.dev

# Cron Job Security (generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")
CRON_SECRET=your_generated_cron_secret

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**Generate CRON_SECRET:**

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 6. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 📦 Deployment

### Deploy to Vercel

1. **Install Vercel CLI** (optional)

   ```bash
   npm install -g vercel
   ```

2. **Deploy**

   ```bash
   vercel --prod
   ```

   Or connect your GitHub repository to Vercel for automatic deployments.

3. **Add Environment Variables in Vercel**

   Go to your project settings and add all variables from `.env.local`:

   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY` ⚠️
   - `FIRECRAWL_API_KEY`
   - `RESEND_API_KEY`
   - `RESEND_FROM_EMAIL`
   - `CRON_SECRET`
   - `NEXT_PUBLIC_APP_URL` (set to your Vercel URL)

4. **Update Supabase Cron Function**

   After deployment, update the cron function with your production URL:

   ```sql
   CREATE OR REPLACE FUNCTION trigger_price_check()
   RETURNS void
   LANGUAGE plpgsql
   SECURITY DEFINER
   AS $$
   BEGIN
     PERFORM net.http_post(
       url := 'https://your-actual-vercel-url.vercel.app/api/cron/check-prices',
       headers := jsonb_build_object(
         'Content-Type', 'application/json',
         'Authorization', 'Bearer your_actual_cron_secret'
       )
     );
   END;
   $$;
   ```

5. **Update Google OAuth Redirect URI**

   Add your Vercel domain to Google Cloud Console authorized redirect URIs.

## 🔍 How It Works

### User Flow

1. **User adds product** - Paste any e-commerce URL on the homepage
2. **Firecrawl scrapes** - Instantly extracts product name, price, currency, and image
3. **Data stored** - Product saved to Supabase with Row Level Security
4. **View tracking** - See current price and interactive price history chart

### Automated Price Checking

1. **Supabase pg_cron** - Runs daily at 9 AM UTC
2. **Triggers API endpoint** - Makes secure POST request to `/api/cron/check-prices`
3. **Firecrawl scrapes all products** - Updates prices for all tracked products
4. **Updates database** - Saves new prices and adds to history if changed
5. **Sends email alerts** - Notifies users via Resend when prices drop

### Why Firecrawl?

Firecrawl solves the hard problems of web scraping:

- ✅ **JavaScript Rendering** - Handles dynamic content loaded via JS
- ✅ **Anti-bot Bypass** - Built-in mechanisms to avoid detection
- ✅ **Rotating Proxies** - Prevents IP blocking
- ✅ **AI-Powered Extraction** - Uses prompts to extract structured data
- ✅ **Multi-site Support** - Same code works across different e-commerce platforms
- ✅ **Fast & Reliable** - Built for production use

No need to maintain brittle, site-specific scrapers!

## 📁 Project Structure

```
dealdrop/
├── app/
│   ├── page.js                         # Landing page with product input
│   ├── actions.js                      # Server actions for DB operations
│   ├── auth/
│   │   └── callback/
│   │       └── route.js                # OAuth callback handler
│   └── api/
│       └── cron/
│           └── check-prices/
│               └── route.js            # Cron endpoint for price checks
├── components/
│   ├── ui/                             # shadcn/ui components
│   ├── AddProductForm.js               # Product URL input with auth modal
│   ├── ProductCard.js                  # Product display with chart toggle
│   ├── PriceChart.js                   # Recharts price history
│   └── AuthModal.js                    # Google sign-in modal
├── lib/
│   ├── firecrawl.js                    # Firecrawl API integration
│   ├── email.js                        # Resend email templates
│   └── utils.js                        # Utility functions
├── utils/
│   └── supabase/
│       ├── client.js                   # Browser Supabase client
│       ├── server.js                   # Server Supabase client
│       └── middleware.js               # Session refresh middleware
├── supabase/
│   └── migrations/
│       ├── 001_schema.sql              # Database tables & RLS
│       └── 002_setup_cron.sql          # Cron job setup
├── proxy.ts                            # Next.js 15 proxy (replaces middleware)
└── .env.local                          # Environment variables
```

## 🧪 Testing

### Test with cURL

```bash
curl -X POST https://your-app.vercel.app/api/cron/check-prices \
  -H "Authorization: Bearer your_cron_secret" \
  -H "Content-Type: application/json"
```

### Verify Cron Job

Check if cron is scheduled:

```sql
SELECT * FROM cron.job;
```

View cron run history:

```sql
SELECT * FROM cron.job_run_details
ORDER BY start_time DESC
LIMIT 10;
```

## 🎨 Customization

### Change Cron Schedule

Edit the cron expression in `002_setup_cron.sql`:

```sql
-- Daily at 9 AM UTC
'0 9 * * *'

-- Every 6 hours
'0 */6 * * *'

-- Daily at 9 AM and 9 PM
'0 9,21 * * *'

-- Every Monday at 9 AM
'0 9 * * 1'
```

### Email Template

Customize the email template in `lib/email.js` - modify HTML, styling, or content.

### Add More Product Data

Update the Firecrawl prompt in `lib/firecrawl.js` to extract additional fields:

```javascript
prompt: "Extract product name, price, currency, image URL, brand, rating, and availability";
```

## 🐛 Troubleshooting

### Products not found in cron job

- Make sure `SUPABASE_SERVICE_ROLE_KEY` is set in Vercel
- Service role bypasses RLS to access all products

### Firecrawl extraction fails

- Some sites may be difficult to scrape
- Check Firecrawl dashboard for error logs
- Try adjusting the extraction prompt

### Email alerts not sending

- Verify `RESEND_API_KEY` is correct
- Check Resend dashboard for delivery logs
- Ensure sender email is verified (for custom domains)

### Cron job not running

- Check cron job exists: `SELECT * FROM cron.job;`
- Verify the function URL and Authorization header are correct
- Check Supabase logs for errors

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

Built with ❤️ by Rishabh Chaudhary using Next.js, Firecrawl, and Supabase
