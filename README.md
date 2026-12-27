# Rubik Club Hub

Next.js + Supabase starter for a shared Rubik club platform.

## Included in this first code drop
- Supabase email/password registration and login.
- Shared PostgreSQL profiles and solve storage with RLS.
- Browser timer using `performance.now()` and Space key.
- Event selector and scramble generation through `cubing`.
- Manual OK / +2 / DNF result recording.
- Profile with recent solves.
- Basic best-single leaderboard.
- CFOP/Roux library placeholder and database tables.

The algorithm trainer, official competition management, cube visualization, Ao5/Ao12 statistics, admin tools and realtime leaderboard invalidation are planned for subsequent implementation. This is not yet the complete feature set.

## 1. Create Supabase project
1. Create a project at https://supabase.com.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Project Settings -> API, copy Project URL and publishable/anon key.
4. Copy `.env.example` to `.env.local` and fill in those two values.
5. In Authentication -> URL Configuration, add your local URL `http://localhost:3000` and your deployed URL later.

## 2. Run locally
Requires Node.js 20.9+.
```bash
npm install
npm run dev
```
Open http://localhost:3000.

## 3. Push to GitHub
Create a new empty repository, then:
```bash
git init
git add .
git commit -m "Initial Rubik Club Hub"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rubik-club-hub.git
git push -u origin main
```

## 4. Deploy
Import the GitHub repository into Vercel and add the same environment variables:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Then add the Vercel domain to Supabase Auth URL Configuration.

## Security notes
- Never commit `.env.local`.
- Use only the publishable/anon key in browser code; never expose a Supabase secret/service-role key.
- RLS policies are required and included in the SQL.
- Club practice solves are self-reported and should not be presented as official WCA results.
