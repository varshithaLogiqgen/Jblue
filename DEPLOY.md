# Jblue Deployment Guide — Railway + Vercel

## Architecture
- **Backend** → Railway (Docker, FastAPI)
- **PostgreSQL** → Railway Plugin
- **Redis** → Railway Plugin
- **Frontend** → Vercel (React/Vite static)

---

## Step 1 — Deploy Backend on Railway

### 1.1 Create a Railway project
1. Go to https://railway.app → New Project
2. Choose **"Deploy from GitHub repo"** → select your repo
3. Set the **Root Directory** to `jblue-backend`

### 1.2 Add PostgreSQL
- In Railway project → **New** → **Database** → **PostgreSQL**
- Railway auto-sets `DATABASE_URL` — no action needed

### 1.3 Add Redis
- **New** → **Database** → **Redis**
- Railway auto-sets `REDIS_URL` — no action needed

### 1.4 Set Backend Environment Variables
In Railway → your backend service → **Variables**, add:

| Variable | Value |
|---|---|
| `ENVIRONMENT` | `production` |
| `DEBUG` | `False` |
| `SECRET_KEY` | Run: `openssl rand -hex 32` |
| `CORS_ORIGINS` | `https://your-app.vercel.app` (update after Vercel deploy) |
| `FRONTEND_URL` | `https://your-app.vercel.app` |
| `ALGORITHM` | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` |
| `GROQ_API_KEY` | Your Groq key |
| `GROQ_MODEL` | `groq/compound` |
| `RAZORPAY_KEY_ID` | Your Razorpay key |
| `RAZORPAY_KEY_SECRET` | Your Razorpay secret |
| `RAZORPAY_WEBHOOK_SECRET` | Your Razorpay webhook secret |
| `EMAIL_ENABLED` | `true` |
| `SMTP_HOST` | `smtp.gmail.com` |
| `SMTP_PORT` | `587` |
| `SMTP_USER` | Your Gmail address |
| `SMTP_PASSWORD` | Gmail App Password |
| `EMAIL_FROM` | `hello@jblue.ai` |
| `STREAM_API_KEY` | Your Stream Chat key |
| `STREAM_API_SECRET` | Your Stream Chat secret |
| `INIT_ADMIN_EMAIL` | Your admin email (first deploy only) |
| `INIT_ADMIN_PASSWORD` | Strong admin password (first deploy only) |
| `INIT_ADMIN_FULL_NAME` | Admin display name |

> `DATABASE_URL` and `REDIS_URL` are auto-injected by Railway plugins — do NOT add manually.

### 1.5 Note your backend URL
After deploy, Railway gives you a URL like:
`https://jblue-backend-production.up.railway.app`

---

## Step 2 — Deploy Frontend on Vercel

### 2.1 Import project
1. Go to https://vercel.com → **New Project** → import your repo
2. Set **Root Directory** to `jblue-frontend`
3. Framework preset: **Vite**

### 2.2 Set Frontend Environment Variables
In Vercel → Project Settings → **Environment Variables**:

| Variable | Value |
|---|---|
| `VITE_API_BASE_URL` | `https://jblue-backend-production.up.railway.app` |
| `VITE_RAZORPAY_KEY_ID` | Your Razorpay Key ID (public key only) |

### 2.3 Deploy
Click **Deploy**. Vercel builds with `npm run build` and serves `dist/`.

---

## Step 3 — Update CORS after both are live

Go back to Railway → backend Variables → update:
- `CORS_ORIGINS` = `https://your-actual-vercel-url.vercel.app`
- `FRONTEND_URL` = `https://your-actual-vercel-url.vercel.app`

If you have a custom domain, use that instead.

Redeploy the backend after changing these.

---

## File Uploads

The backend saves uploaded files to `private_uploads/` and `uploads/` locally.
On Railway, these **do not persist across deploys** (ephemeral filesystem).

For production uploads, you need an S3-compatible bucket (AWS S3, Cloudflare R2, etc.)
and to update the upload path config in the backend.

---

## Custom Domain (optional)

- **Vercel**: Project Settings → Domains → Add your domain
- **Railway**: Service Settings → Networking → Custom Domain
- Update `CORS_ORIGINS` and `FRONTEND_URL` to your custom domain after adding it
