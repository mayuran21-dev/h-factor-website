# H Factor — Complete Deployment Guide
### Railway + Supabase + Stripe + Cloudflare

This guide walks you through setting up the entire H Factor system from scratch.
Work through each section **in order** — later steps depend on earlier ones.

---

## What You're Building

```
Visitor → h-factor.co.uk (Cloudflare Pages)
                │
                ├── /api/stripe-products  (Cloudflare Function — fetches pricing)
                │
                └── Clicks "Start Free Trial"
                          │
                          ▼
              api.h-factor.co.uk (Railway — your backend)
                          │
                    ┌─────┴─────┐
                    ▼           ▼
               Supabase      Stripe
              (database)   (payments)
                                │
                          Webhook fires
                                │
                          Railway creates
                          user + sends email
                                │
                          Customer logs in at
                          app.h-factor.co.uk
```

---

## Prerequisites

Before starting, make sure you have accounts at:
- [supabase.com](https://supabase.com) — free tier is fine to start
- [railway.app](https://railway.app) — free trial available
- [stripe.com](https://stripe.com) — you'll need test mode keys
- [Cloudflare](https://cloudflare.com) — for the frontend (already set up)
- A Gmail account for sending welcome emails (or use [Resend](https://resend.com))

---

## Step 1 — Set Up Supabase (Your Database)

Supabase is a hosted Postgres database with a web dashboard. This stores your
user accounts, company profiles, and subscription records.

### 1.1 Create a Project

1. Go to [app.supabase.com](https://app.supabase.com)
2. Click **New project**
3. Fill in:
   - **Name**: `h-factor`
   - **Database Password**: generate a strong one and **save it somewhere safe**
   - **Region**: `West EU (Ireland)` — closest to your UK users
4. Click **Create new project** and wait ~2 minutes for it to spin up

### 1.2 Get Your Connection Details

1. In your project, go to **Settings → Database**
2. Scroll to **Connection string** and choose **URI**
3. Copy the string — it looks like:
   ```
   postgresql://postgres:[YOUR-PASSWORD]@db.xxxxxxxxxxxx.supabase.co:5432/postgres
   ```
4. Replace `[YOUR-PASSWORD]` with the password you set in step 1.1
5. **Save this** — you'll need it for Railway

Also grab your API keys:
1. Go to **Settings → API**
2. Copy the **Project URL** (looks like `https://xxxxxxxxxxxx.supabase.co`)
3. Copy the **service_role** key (the long one under "Project API keys")
   > **Keep the service_role key private** — it bypasses row-level security

### 1.3 Create the Database Schema

1. In your Supabase project, click **SQL Editor** in the left sidebar
2. Click **New query**
3. Paste the following SQL and click **Run**:

```sql
-- Company profiles (holds both single companies and holding groups)
CREATE TABLE company_profiles (
  id          SERIAL PRIMARY KEY,
  company_name      VARCHAR(255) NOT NULL,
  is_holding_company BOOLEAN DEFAULT FALSE,
  stripe_customer_id VARCHAR(255),
  num_employees  INTEGER,
  num_entities   INTEGER,
  plan_key       VARCHAR(100),
  plan_name      VARCHAR(255),
  industry_pack  VARCHAR(100) DEFAULT 'General',
  created_at     TIMESTAMPTZ DEFAULT NOW()
);

-- User accounts
CREATE TABLE users (
  id                    SERIAL PRIMARY KEY,
  email                 VARCHAR(255) UNIQUE NOT NULL,
  password_hash         VARCHAR(255) NOT NULL,
  company_profile_id    INTEGER REFERENCES company_profiles(id),
  must_change_password  BOOLEAN DEFAULT TRUE,
  is_active             BOOLEAN DEFAULT TRUE,
  created_at            TIMESTAMPTZ DEFAULT NOW()
);

-- Stripe subscriptions
CREATE TABLE subscriptions (
  id                       SERIAL PRIMARY KEY,
  stripe_subscription_id   VARCHAR(255) UNIQUE,
  stripe_customer_id       VARCHAR(255),
  company_profile_id       INTEGER REFERENCES company_profiles(id),
  plan_key                 VARCHAR(100),
  plan_name                VARCHAR(255),
  status                   VARCHAR(50),  -- trialing, active, past_due, cancelled
  trial_end                TIMESTAMPTZ,
  current_period_end       TIMESTAMPTZ,
  created_at               TIMESTAMPTZ DEFAULT NOW(),
  updated_at               TIMESTAMPTZ DEFAULT NOW()
);

-- Index for fast lookups
CREATE INDEX idx_users_email              ON users(email);
CREATE INDEX idx_users_company            ON users(company_profile_id);
CREATE INDEX idx_subscriptions_stripe_sub ON subscriptions(stripe_subscription_id);
CREATE INDEX idx_subscriptions_customer   ON subscriptions(stripe_customer_id);
CREATE INDEX idx_company_stripe_customer  ON company_profiles(stripe_customer_id);
```

4. You should see **"Success. No rows returned"** — that means it worked

### 1.4 Verify Tables Were Created

1. Click **Table Editor** in the left sidebar
2. You should see three tables: `company_profiles`, `users`, `subscriptions`

---

## Step 2 — Prepare Your Backend Repository

Your backend is a **separate Node.js repository** from this marketing site.
If you haven't created it yet, create a new GitHub repository called
`h-factor-backend` (or similar).

### What your backend needs to do

The backend must expose two HTTP endpoints:

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/api/stripe/create-checkout` | Creates a Stripe checkout session |
| `POST` | `/api/stripe/webhook` | Receives events from Stripe |

#### `POST /api/stripe/create-checkout`

Receives from the frontend:
```json
{
  "priceId": "price_xxxxx",
  "planKey": "starter_hr",
  "planName": "Starter Plan",
  "isHoldingCompany": false,
  "customerEmail": "user@example.com",
  "companyName": "Acme Ltd",
  "numEmployees": 25,
  "numEntities": 0,
  "industryPack": "General",
  "trialDays": 14,
  "successUrl": "https://h-factor.co.uk/success.html",
  "cancelUrl": "https://h-factor.co.uk/#pricing"
}
```

Must return:
```json
{ "url": "https://checkout.stripe.com/..." }
```

#### `POST /api/stripe/webhook`

- Receives raw Stripe webhook events
- Verifies the signature using `STRIPE_WEBHOOK_SECRET`
- On `checkout.session.completed`:
  1. Creates a `company_profiles` record
  2. Creates a `users` record with a bcrypt-hashed temporary password
  3. Creates a `subscriptions` record
  4. Sends a welcome email to the customer

#### CORS

The backend must allow requests from `https://h-factor.co.uk` and
`https://www.h-factor.co.uk`.

---

## Step 3 — Deploy to Railway

Railway runs your Node.js backend and gives it a public HTTPS URL.

### 3.1 Create a Railway Account

1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub (recommended — makes deployment easier)

### 3.2 Create a New Project

1. Click **New Project**
2. Choose **Deploy from GitHub repo**
3. Select your backend repository
4. Railway will detect Node.js automatically and start deploying

> If Railway asks for a **Start Command**, enter: `node index.js`
> (or `npm start` — whatever starts your Express server)

### 3.3 Set Environment Variables

This is the most important step. Get it wrong and nothing will work.

1. In your Railway project, click on your service (the box with your repo name)
2. Click the **Variables** tab
3. Add each of these one by one:

```
# ── Stripe ───────────────────────────────────────
STRIPE_SECRET_KEY        = sk_test_xxxxxxxx     ← from Stripe Dashboard → Developers → API Keys
STRIPE_WEBHOOK_SECRET    = whsec_xxxxxxxx       ← you'll get this in Step 4, come back here

# ── Database ─────────────────────────────────────
DATABASE_URL             = postgresql://postgres:YOUR_PASSWORD@db.xxxx.supabase.co:5432/postgres
                                                 ← the URI from Step 1.2

# ── Email (Gmail) ─────────────────────────────────
SMTP_HOST                = smtp.gmail.com
SMTP_PORT                = 587
SMTP_SECURE              = false
SMTP_USER                = noreply@h-factor.co.uk   ← or your gmail address
SMTP_PASS                = xxxx xxxx xxxx xxxx      ← Gmail App Password (see Step 5)

# ── App URLs ──────────────────────────────────────
APP_URL                  = https://app.h-factor.co.uk
MARKETING_URL            = https://h-factor.co.uk

# ── CORS ──────────────────────────────────────────
ALLOWED_ORIGINS          = https://h-factor.co.uk,https://www.h-factor.co.uk

# ── Server ────────────────────────────────────────
PORT                     = 3000
NODE_ENV                 = production
```

> For now use test keys (`sk_test_...`). Switch to live keys when you're
> ready to accept real payments.

### 3.4 Get Your Railway Public URL

1. Click the **Settings** tab in your Railway service
2. Scroll to **Networking** and click **Generate Domain**
3. Railway gives you a URL like `https://h-factor-backend-production.up.railway.app`
4. **Save this URL** — you'll need it for Stripe webhooks in Step 4

### 3.5 (Optional) Add a Custom Domain

To use `api.h-factor.co.uk` instead of the Railway URL:

1. In Railway **Settings → Networking**, click **Custom Domain**
2. Enter: `api.h-factor.co.uk`
3. Railway shows you a CNAME target (looks like `xxxxxxxx.railway.app`)
4. In Cloudflare DNS, add:
   ```
   Type: CNAME
   Name: api
   Target: xxxxxxxx.railway.app
   Proxy: OFF (grey cloud — important!)
   ```
5. Wait up to 5 minutes, then Railway will show the domain as active

---

## Step 4 — Configure Stripe

### 4.1 Create Your Products

You need 24 products in Stripe. See **STRIPE_SETUP.md** for the full list
with all metadata fields. Do this in **test mode first** (toggle in top-left
of Stripe Dashboard).

### 4.2 Set Up a Webhook

1. Go to [Stripe Dashboard → Developers → Webhooks](https://dashboard.stripe.com/webhooks)
2. Click **Add endpoint**
3. For **Endpoint URL**, enter your Railway URL + `/api/stripe/webhook`:
   ```
   https://h-factor-backend-production.up.railway.app/api/stripe/webhook
   ```
   (or `https://api.h-factor.co.uk/api/stripe/webhook` if you set up the custom domain)
4. Under **Select events**, add:
   - `checkout.session.completed` ← the most important one
   - `customer.subscription.created`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
   - `invoice.paid`
   - `invoice.payment_failed`
5. Click **Add endpoint**

### 4.3 Copy the Webhook Secret

1. After creating the webhook, click on it
2. Click **Reveal** under "Signing secret"
3. Copy the value (starts with `whsec_`)
4. Go back to Railway → Variables and add/update:
   ```
   STRIPE_WEBHOOK_SECRET = whsec_xxxxxxxxxxxxxxxx
   ```

### 4.4 Note Your Stripe Keys

1. In Stripe Dashboard → **Developers → API Keys**
2. **Publishable key** (starts with `pk_test_`) — frontend can use this safely
3. **Secret key** (starts with `sk_test_`) — already set in Railway Variables

---

## Step 5 — Set Up Gmail for Sending Emails

You need a **Gmail App Password** — this is different from your regular
Gmail password and is specific to this application.

### 5.1 Enable 2-Factor Authentication

Gmail App Passwords require 2FA to be active.

1. Go to [myaccount.google.com/security](https://myaccount.google.com/security)
2. Under "How you sign in to Google", click **2-Step Verification**
3. Follow the steps to turn it on if it isn't already

### 5.2 Create an App Password

1. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
   (You may need to search "App passwords" in the Google Account search bar)
2. Under "App name", type: `H Factor Backend`
3. Click **Create**
4. Google shows you a 16-character password like: `xxxx xxxx xxxx xxxx`
5. **Copy it immediately** — it won't be shown again
6. Put it in Railway Variables as `SMTP_PASS` (spaces are fine to include)

> **Using a custom email domain?**
> If you want to send from `noreply@h-factor.co.uk`, you can either:
> - Set up Gmail "Send as" with your domain and use Gmail's SMTP
> - Or use [Resend.com](https://resend.com) (free up to 3,000 emails/month,
>   easier to set up with custom domains)

---

## Step 6 — Configure Cloudflare Pages

The marketing website (this repo) also needs one environment variable.

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → **Pages**
2. Click on your `h-factor-website` project
3. Go to **Settings → Environment variables**
4. Click **Add variable**:
   ```
   Variable: STRIPE_SECRET_KEY
   Value:    sk_test_xxxxxxxx   ← same test key from Stripe
   ```
5. Make sure **Production** is selected, then click **Save**
6. Click **Deployments → Retry deployment** (or push a commit) so it picks up the new variable

---

## Step 7 — Environment Variables Checklist

Before testing, verify every variable is set correctly.

### Railway (backend)

| Variable | Where to get it | Example |
|----------|-----------------|---------|
| `STRIPE_SECRET_KEY` | Stripe → Developers → API Keys | `sk_test_abc...` |
| `STRIPE_WEBHOOK_SECRET` | Stripe → Webhooks → click endpoint → Reveal | `whsec_abc...` |
| `DATABASE_URL` | Supabase → Settings → Database → URI | `postgresql://postgres:pass@db.xxx.supabase.co:5432/postgres` |
| `SMTP_HOST` | Fixed value | `smtp.gmail.com` |
| `SMTP_PORT` | Fixed value | `587` |
| `SMTP_SECURE` | Fixed value | `false` |
| `SMTP_USER` | Your Gmail address | `noreply@h-factor.co.uk` |
| `SMTP_PASS` | Gmail App Password (Step 5) | `xxxx xxxx xxxx xxxx` |
| `APP_URL` | Your H Factor app URL | `https://app.h-factor.co.uk` |
| `MARKETING_URL` | Fixed value | `https://h-factor.co.uk` |
| `ALLOWED_ORIGINS` | Fixed value | `https://h-factor.co.uk,https://www.h-factor.co.uk` |
| `PORT` | Fixed value | `3000` |
| `NODE_ENV` | Fixed value | `production` |

### Cloudflare Pages (frontend)

| Variable | Where to get it |
|----------|-----------------|
| `STRIPE_SECRET_KEY` | Stripe → Developers → API Keys (same key as Railway) |

---

## Step 8 — Test the Full Flow

Work through this checklist top to bottom. Fix any failures before moving on.

### 8.1 Verify Backend is Running

Open your Railway URL in a browser:
```
https://h-factor-backend-production.up.railway.app/
```
You should get some kind of response (even a 404 is fine — it means the
server is up). A connection error means the server crashed — check Railway logs.

**How to check Railway logs:**
1. In Railway, click your service
2. Click the **Deployments** tab
3. Click the latest deployment
4. Scroll through logs for errors

### 8.2 Verify Pricing Loads on the Website

1. Visit `https://h-factor.co.uk/#pricing`
2. The pricing calculator should show plan names and prices
3. If it shows "Loading plans..." forever → `STRIPE_SECRET_KEY` not set in Cloudflare,
   or products not created in Stripe yet

### 8.3 Test a Checkout

1. On the pricing page, enter:
   - Company type: Single Company
   - Number of employees: `5`
   - Company name: `Test Company Ltd`
   - Email: your real email address
2. Click **Calculate My Pricing**
3. A result should appear on the right
4. Click **Start Free Trial**
5. You should be redirected to a Stripe checkout page

If you get an error here, open browser DevTools → Network tab and check
what the `/api/stripe/create-checkout` call returned.

### 8.4 Complete the Test Checkout

On the Stripe checkout page:
- Card number: `4242 4242 4242 4242`
- Expiry: any future date, e.g. `12/30`
- CVC: any 3 digits, e.g. `123`
- Name / address: anything

Click **Start Trial**. You should be redirected to `h-factor.co.uk/success.html`.

### 8.5 Verify the Webhook Fired

1. Go to [Stripe Dashboard → Developers → Webhooks](https://dashboard.stripe.com/webhooks)
2. Click your webhook endpoint
3. Click the **Events** tab
4. You should see a `checkout.session.completed` event with a green **200** badge

If it shows a red error code:
- Check Railway logs for the error message
- Common causes: wrong `STRIPE_WEBHOOK_SECRET`, CORS issue, backend crash

### 8.6 Verify User Was Created in Supabase

1. In Supabase, go to **Table Editor**
2. Click the `users` table
3. You should see a row for your test email

If no row: check Railway logs around the time of the checkout.

### 8.7 Verify Welcome Email

Check your inbox (and spam folder) for a welcome email from H Factor.
It should contain a login URL and temporary password.

If no email arrives within 2 minutes:
- Check Railway logs for SMTP errors
- Verify `SMTP_PASS` is the App Password, not your regular Gmail password
- Make sure Gmail 2FA is enabled

---

## Step 9 — Going Live

Once everything works in **test mode**, switch to live Stripe keys.

### 9.1 Switch Stripe to Live Mode

1. In Stripe Dashboard, toggle from **Test** to **Live** (top-left)
2. Create your 24 live products (same as test, under the Live toggle)
3. Copy your **live secret key** (starts with `sk_live_`)
4. Create a **live webhook endpoint** (same URL as test but in Live mode)
5. Copy the live webhook signing secret (starts with `whsec_`)

### 9.2 Update Railway Variables

In Railway, update:
```
STRIPE_SECRET_KEY     = sk_live_xxxxxxxx
STRIPE_WEBHOOK_SECRET = whsec_xxxxxxxx    ← the LIVE webhook secret
```

### 9.3 Update Cloudflare Pages Variable

In Cloudflare Pages → Settings → Environment Variables, update:
```
STRIPE_SECRET_KEY = sk_live_xxxxxxxx
```

Then redeploy Cloudflare Pages (push a commit or click retry).

### 9.4 Run One Final Test

Make a real small-value test purchase (you can immediately refund it from
the Stripe dashboard) to confirm the live flow works end to end.

---

## Common Problems & Fixes

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Pricing shows "Loading plans..." | `STRIPE_SECRET_KEY` missing in Cloudflare, or no active products in Stripe | Add the key, create products |
| "Failed to start checkout" alert | Backend URL wrong, or backend not running | Check `CONFIG.backendUrl` in index.html, check Railway logs |
| Stripe checkout page shows error | Wrong `priceId` passed to create-checkout | Check products metadata in Stripe |
| Webhook shows 401 in Stripe | `STRIPE_WEBHOOK_SECRET` wrong | Copy the secret again from Stripe webhook page |
| Webhook shows 500 in Stripe | Backend code error | Check Railway logs for stack trace |
| No user in Supabase after checkout | Webhook not received, or DB error | Check Stripe webhook events tab, check Railway logs |
| No welcome email | SMTP misconfigured | Check Railway logs for SMTP error, re-verify App Password |
| CORS error in browser console | Backend `ALLOWED_ORIGINS` missing the frontend domain | Update the variable in Railway |
| Railway service keeps crashing | Missing required env variable | Check Railway logs — usually says "Cannot read property of undefined" |

---

## What's NOT in This Repo

The backend code itself is in a separate repository.
This repo is only the marketing website (Cloudflare Pages).

The backend repo needs:
- `POST /api/stripe/create-checkout` — creates Stripe checkout session
- `POST /api/stripe/webhook` — handles Stripe events, creates users, sends email
- Supabase/postgres client (e.g. `pg` npm package)
- bcrypt for password hashing
- nodemailer for SMTP emails
- CORS middleware
- Stripe Node.js SDK

See the **backend repository → AUTOMATED_ONBOARDING.md** for implementation details.
