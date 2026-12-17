# SportPredict — Match Analysis Upgrade

This package keeps the existing SportPredict app and adds a real-data Match Analysis Centre.

## Added
- “View match analysis” buttons on featured matches and the daily/live fixture list.
- Recent five completed fixtures for both teams, when supplied by API-Football.
- Recent win/draw/loss form and average goals scored/conceded from those matches.
- Up to five recent head-to-head meetings, when available.
- Odds from API-Football only when the account plan returns them.
- Server-side caching to reduce repeat API calls and a small per-IP request limit.
- The API key remains server-side; no key is placed in browser code.

Missing information is displayed as unavailable. The site does not invent odds, statistics, or guaranteed predictions.

## Deploy
1. Back up your current GitHub repository.
2. Replace the repository files with the contents of this package, keeping the same structure: `server.js`, `package.json`, `render.yaml`, and `public/index.html`.
3. Do not delete or change your Render environment variables. Keep `DATABASE_URL`, `ADMIN_PASSWORD`, `API_FOOTBALL_KEY`, and `NODE_ENV=production` configured in Render.
4. Commit and push to GitHub. Render should deploy automatically if auto-deploy is enabled.
5. After deployment, open your site and click **View match analysis** on an upcoming fixture.
6. If analysis is unavailable, check Render logs and your API-Football plan/quota. Odds and some competitions may not be included in every plan.

## New backend route
`GET /api/football/analysis?fixture=FIXTURE_ID`

The route requests the fixture, recent team fixtures, head-to-head data, and odds. Results are cached in server memory (10–30 minutes). First-time analysis of a match can use several API requests, so avoid repeatedly opening many matches if your daily API quota is small.

## Existing configuration
The existing Neon database, membership, admin, Wave/Orange Money manual payment flow, featured matches, fixtures, live scores, standings, and bottom Adsterra placement are retained. No API keys or database passwords are included in this ZIP.
