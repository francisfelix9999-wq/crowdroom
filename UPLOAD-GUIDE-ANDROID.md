# CROWDROOM — Android upload guide

## What this ZIP contains
This package contains the CROWDROOM frontend starter source code and Netlify build configuration.

## Important limitation
It is not yet the complete production social platform. Live video, direct messaging, creator payments, gifts, moderation tools, and production-ready room workflows still need to be built and tested. Supabase authentication is wired into the sign-in/sign-up form, but it remains inactive until you add your own Supabase project URL and publishable/anon key.

The original Stage 0 database migration ZIP is a separate package. It was not available in this packaging session, so its SQL migration files are NOT included here. Do not assume the database schema has been installed.

## GitHub upload
1. Extract this ZIP on your device.
2. Open the extracted `CROWDROOM-WEB-STARTER` folder.
3. Upload the CONTENTS of that folder to the root of your GitHub repository named `crowdroom`.
4. Do not upload only this ZIP file.
5. Preserve the `src/` and `src/lib/` folders. Do not flatten the folders.

The repository root should contain at least:
- `package.json`
- `index.html`
- `netlify.toml`
- `vite.config.ts`
- `src/`
- `tsconfig.json`

## Netlify settings
After the source files are in GitHub, import the `crowdroom` repository in Netlify:
- Build command: `npm run build`
- Publish directory: `dist`

Do not add Supabase environment variables until you have created a Supabase project and copied its Project URL and publishable/anon key. Never put a `service_role` key in frontend code.

## Before public launch
Run and verify the frontend build, configure Supabase Auth and Row Level Security, test registration/login/password recovery, and independently test every database migration. A successful Netlify deployment alone does not certify application security.
