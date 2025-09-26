# Minimal NestJS API — Vercel (v3)

This version adds `import 'reflect-metadata'` to fix runtime crashes (`FUNCTION_INVOCATION_FAILED`).

## Deploy
1) Push all files to a new GitHub repo.
2) In Vercel → New Project → Import → Framework: Other.
3) Build Command: `npm run vercel-build`
   Output Directory: `public`
4) Deploy → Test `/health`.

## Notes
- API is served by `api/index.ts` (serverless). Static `/public` is only for Vercel's output check.
- Endpoints:
  - GET /health
  - GET /rounds/current
  - GET /commitments/me
  - POST /commitments
