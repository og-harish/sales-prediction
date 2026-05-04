# SalesMind AI — Netlify Deployment

## Deploy in 60 seconds (Zero cost)

### Method 1: Drag & Drop (Easiest)
1. Go to https://app.netlify.com
2. Sign up / log in (free)
3. Drag the entire project folder onto the Netlify dashboard
4. Done — get a live URL like `https://salesmind-ai.netlify.app`

### Method 2: GitHub (Recommended for updates)
1. Push this folder to a GitHub repo
2. Go to https://app.netlify.com → "Add new site" → "Import from Git"
3. Select your repo → Deploy
4. Auto-deploys on every push

## Features
- ✅ Upload CSV / Demo Dataset
- ✅ Instant sales predictions (XGBoost formula)
- ✅ Live Dashboard: trend, category, region, forecast, P&L, anomalies
- ✅ AI Report: narrative, recommendations, risk flags, download
- ✅ AI Chatbot: 15+ intents, data-aware responses
- ✅ Zero backend — runs 100% in browser
- ✅ Mobile responsive

## Files
```
index.html     ← entire app (single file)
netlify.toml   ← Netlify config
README.md      ← this file
```

## CSV Format
Your CSV should have these columns:
```
date, region, product_category, units_sold, revenue,
discount_pct, return_rate, ad_spend, customer_reviews
```
