# CampaignOS Full Deployment Guide (Vercel + Railway)

## Architecture
- Frontend → Vercel
- Backend → Railway
- Worker → Railway
- Scheduler → Railway
- Redis → Railway
- DB/Auth → Supabase

---

## STEP 1: Upload to GitHub
git init
git add .
git commit -m "initial"
git remote add origin YOUR_REPO
git push -u origin main

---

## STEP 2: Railway Backend
- Deploy /backend
- Add ENV variables
- Note backend URL

---

## STEP 3: Add Redis
- Add Redis plugin in Railway
- Copy REDIS_URL

---

## STEP 4: Worker
- New service → start: node worker/index.js

---

## STEP 5: Scheduler
- New service → start: node scheduler/index.js

---

## STEP 6: Vercel Frontend
- Import repo → select /frontend
- Add ENV:
  NEXT_PUBLIC_API_URL=YOUR_BACKEND_URL

---

## DONE 🚀"# campaign" 
