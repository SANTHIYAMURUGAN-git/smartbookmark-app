# Smart Bookmark App

A real-time bookmark manager built with Next.js, Supabase, and Tailwind CSS.

## Live Demo
[Your Vercel URL here]

## GitHub Repo
[Your GitHub URL here]

## Tech Stack
- Next.js 15 (App Router)
- Supabase (Auth, Postgres, Realtime)
- Tailwind CSS
- TypeScript
- Vercel (Deployment)

## Features
- Google OAuth login (no email/password)
- Add bookmarks (title + URL)
- Delete bookmarks
- Private bookmarks per user (RLS)
- Real-time sync across tabs (no page refresh needed)

## Problems Encountered & Solutions

### 1. Next.js Security Vulnerability (CVE-2025-66478)
**Problem:** Vercel blocked deployment due to vulnerable Next.js version 15.0.3.
**Solution:** Updated Next.js to 15.2.4 which contains the security patch.

### 2. Real-time Updates Not Working
**Problem:** Bookmarks only updated after manual page refresh. Cross-tab sync was broken.
**Solution:** Converted page.tsx from a server component to a full client component ('use client'). Used Supabase Realtime postgres_changes subscription combined with optimistic UI updates so the same tab also updates instantly without waiting for the realtime event.

### 3. Google OAuth Redirect Loop
**Problem:** After Google login, app kept redirecting in a loop.
**Solution:** Created /auth/callback/route.ts to handle the OAuth code exchange. Updated Supabase Site URL and Redirect URLs. Updated Google Cloud Console Authorized redirect URIs.

### 4. Row Level Security Blocking Bookmarks
**Problem:** Users could not see their own bookmarks after enabling RLS.
**Solution:** Added correct RLS policies allowing users to SELECT, INSERT, DELETE only their own bookmarks using auth.uid() = user_id.

### 5. Environment Variables Not Working in Production
**Problem:** App worked locally but failed on Vercel due to missing env vars.
**Solution:** Added all 3 environment variables in Vercel project settings and redeployed.

### 6. Session Not Persisting After Redirect
**Problem:** User was logged out after Google OAuth redirect.
**Solution:** Used @supabase/ssr package with proper cookie handling in the auth callback route.

### 7. Vercel Deployment Limit Reached
**Problem:** Hit 100 deployments/day limit on free plan.
**Solution:** Created a new Vercel project connected to the same GitHub repo with fresh deployment limits.

### 8. page.tsx Not Being Tracked by Git
**Problem:** Downloaded file was saved as "page (1).tsx" by Windows, so git didn't recognize it as the correct file.
**Solution:** Used copy command to rename it correctly, then force added with git add -f.

## Setup Instructions

### 1. Supabase Setup
Run this SQL in Supabase SQL Editor:
```sql
create table bookmarks (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade not null,
  title text not null,
  url text not null,
  created_at timestamptz default now() not null
);

alter table bookmarks enable row level security;

create policy "Users can view own bookmarks"
  on bookmarks for select
  using (auth.uid() = user_id);

create policy "Users can insert own bookmarks"
  on bookmarks for insert
  with check (auth.uid() = user_id);

create policy "Users can delete own bookmarks"
  on bookmarks for delete
  using (auth.uid() = user_id);

alter publication supabase_realtime add table bookmarks;
```

### 2. Google OAuth Setup
1. Go to Google Cloud Console
2. Create OAuth 2.0 credentials
3. Add Authorized JavaScript Origins:
   - http://localhost:3000
   - https://your-vercel-url.vercel.app
4. Add Authorized Redirect URIs:
   - http://localhost:3000/auth/callback
   - https://your-supabase-project.supabase.co/auth/v1/callback
   - https://your-vercel-url.vercel.app/auth/callback

### 3. Supabase Auth Setup
1. Go to Supabase → Authentication → Providers → Google
2. Add Google Client ID and Secret
3. Go to Authentication → URL Configuration
4. Set Site URL to your Vercel URL
5. Add Redirect URL: https://your-vercel-url.vercel.app/auth/callback

### 4. Vercel Environment Variables
Add these in Vercel → Settings → Environment Variables:
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- NEXT_PUBLIC_SITE_URL

### 5. Local Development
```bash
npm install
cp .env.local.example .env.local
# Fill in your values in .env.local
npm run dev
```
