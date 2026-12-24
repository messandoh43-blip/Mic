# MicCart – Shopping Simplified

Everyday shopping made better.  
Founded by **Michael Essandoh**.

## Features

- Official MicCart logo + premium gold/black/blue/purple design
- System dark / light mode
- Animated splash screen
- Terms & Conditions gate
- About Us page with CEO photo
- Instagram & TikTok links
- Continuous cart animation
- Customer chatbot
- Vendor Dashboard (photo upload, price controls, socials, WhatsApp)
- Vendor Registration Fee: **₵25** (Paystack)
- Premium Listing: **₵15** (appear first in search)
- Paystack integration (Ghana Cedis)

---

## Deploy to Vercel (Public Link)

### Step 1 – Push to GitHub (recommended)

1. Create a new repository on GitHub (e.g. `miccart`)
2. Upload the project files (or use the zip)
3. Do **not** upload the real `.env.local` file

### Step 2 – Deploy on Vercel

1. Go to → [https://vercel.com](https://vercel.com) and sign in (use GitHub)
2. Click **Add New Project**
3. Import your `miccart` repository
4. Before deploying, click **Environment Variables** and add these:

| Name | Value |
|------|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | `https://amwtdpvygkujvveeish.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | (your anon key) |
| `SUPABASE_SERVICE_ROLE_KEY` | (your service role key) |
| `NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY` | `pk_test_e9fb5f58540437521293ba3b04ef38dffcfc69c7` |
| `PAYSTACK_SECRET_KEY` | `sk_test_447dda398609974fba5c7bd6634e13345010084d` |
| `PAYSTACK_MERCHANT_PHONE` | `0242710225` |
| `NEXT_PUBLIC_APP_URL` | (leave empty first, update after deploy) |
| `NEXT_PUBLIC_APP_NAME` | `MicCart` |

5. Click **Deploy**

### Step 3 – After deployment

Vercel will give you a link like:
`https://miccart-xxxxx.vercel.app`

1. Copy that link
2. Go back to **Project Settings → Environment Variables**
3. Update `NEXT_PUBLIC_APP_URL` to your new Vercel URL
4. Redeploy (or it will pick it up on next deploy)

Also update the **Paystack callback URL** in your Paystack dashboard to:
`https://your-vercel-url.vercel.app/payment/callback`

---

## Local Development

```bash
npm install
cp .env.local.example .env.local
# Edit .env.local with your keys
npm run dev
```

Open http://localhost:3000

---

## Fees (GHS)

| Item | Amount |
|------|--------|
| Vendor Registration | ₵25 |
| Premium Listing | ₵15 |

---

Made with passion in Ghana 🇬🇭
