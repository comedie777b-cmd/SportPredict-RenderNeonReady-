# SportPredict — Render + Neon + API-Football

## Included
- Existing SportPredict frontend and member/admin workflows.
- Neon PostgreSQL persistence for members, sessions, predictions and manual payment requests.
- API-Football integration: fixtures by date, live fixtures, leagues and standings.
- Existing Wave / Orange Money manual payment-reference workflow and plan prices are retained.

## Deploy on Render (free web service, subject to Render free-tier limits)
1. Push this folder to a GitHub repository.
2. In Render, create **New → Web Service** and connect the repository.
3. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
4. Add these Environment Variables in Render:
   - `DATABASE_URL`: copy the **pooled** PostgreSQL connection string from Neon → project → Connect. Use the actual Neon hostname (normally ending in `.neon.tech`). Do not enter `base` or the example placeholders.
   - `ADMIN_PASSWORD`: a unique password of at least 12 characters.
   - `API_FOOTBALL_KEY`: your key from https://dashboard.api-football.com/.
   - `NODE_ENV`: `production`.
5. Deploy. Check `https://YOUR-SERVICE.onrender.com/health` for `{ "ok": true }`.

## Neon setup
Create a Neon project/database, then copy the pooled connection string from the Connect dialog. Keep `sslmode=require` in the connection string. The app creates its tables automatically at first start.

## API-Football
The key is read only by the server and is never exposed in browser JavaScript. API routes:
- `GET /api/football/fixtures?date=YYYY-MM-DD`
- `GET /api/football/live`
- `GET /api/football/leagues?search=NAME`
- `GET /api/football/standings?league=ID&season=YYYY`

API-Football usage depends on your subscription quota and competition coverage.

## Notes
- Render free services may sleep after inactivity and take time to wake up. Free-tier availability and limits can change.
- Neon free plans may suspend/scale down inactive compute; first request may take longer.
- Do not upload `.env` or expose database/API credentials in GitHub or screenshots.
- Manual payments are not automatically verified. Admin approval is still required to activate Premium.
