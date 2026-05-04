TRADEXA API — Vercel deploy
============================

This bundle contains ONLY the Python serverless functions powering:
  /api/chat            — Trade Bot AI chat
  /api/insights        — AI Coach
  /api/weekly-review   — Weekly Review generator
  /api/public-config   — Returns Supabase config (optional)

Stdlib only — no pip install needed.

DEPLOY
------
1. Sign up at https://vercel.com (free)
2. Install CLI:  npm i -g vercel
3. From this folder:
     vercel login
     vercel --prod
4. Vercel asks a few questions — accept defaults.
5. After deploy, copy the live URL (e.g. https://tradexa-api.vercel.app)

ENV VARS (set in Vercel dashboard → Project → Settings → Environment Variables)
------------------------------------------------------------------------------
  GEMINI_API_KEY          (required — get from https://aistudio.google.com/app/apikey)
  SUPABASE_URL            (required — Supabase Settings → API)
  SUPABASE_ANON_KEY       (required)
  SUPABASE_JWT_SECRET     (required — Supabase Settings → API → JWT Settings)

Then redeploy:  vercel --prod

THEN UPDATE YOUR HOSTINGER FRONTEND
-----------------------------------
See the Hostinger README for the 4 file edits that point the frontend
at this Vercel URL.
