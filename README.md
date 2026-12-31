# CROWDROOM

**Your Crowd. Your Room. Your Stage.**

CROWDROOM is a social and live-room platform starter. Public visitors can explore the interface; account-based interactions will be enabled through Supabase.

## Included in this starter
- React + TypeScript + Vite frontend
- Responsive discovery/home interface
- Login and sign-up modal with Supabase Auth wiring
- Supabase client configured through environment variables
- Netlify build and SPA redirect configuration
- Stage 0 Supabase SQL files (if copied into `supabase/`)

## Run locally
1. Install Node.js 20 or later.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Add your Supabase project URL and publishable/anon key.
5. Run `npm run dev`.

## Deploy to Netlify
- Connect the GitHub repository.
- Build command: `npm run build`
- Publish directory: `dist`
- Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Netlify environment variables.

## Important
This is a frontend starter, not a completed production social/live-streaming platform. Live video, messaging, payments, gifts, moderation workflows and production-grade authorization still require implementation and testing. Never put a Supabase `service_role` key in frontend code. Use only the publishable/anon key in browser environment variables, with correctly configured Row Level Security.

Review and run the SQL migrations in a test Supabase project before applying them to production. The Stage 0 SQL tests have not been represented as executed by this package.
