# DEPLOYMENT_LOG.md

> Deployment debugging log for DevLog — Migrations and Start Scripts.

---

## 1. What Failed?

The Render deploy showed a green checkmark and the health check passed. However:

1. The service crashed immediately on startup because `npm start` ran `node src/app.js` — a file that doesn't exist:
   ```
   Error: Cannot find module '/opt/render/project/src/app.js'
   ```

2. After fixing the start script, the first API request (signup) returned 500 with:
   ```
   Error: The table 'User' does not exist in the current database.
   ```

3. Under load, connection timeouts appeared because the external database URL was being used instead of the internal one.

---

## 2. Root Cause Analysis

| # | Issue Found | File(s) Affected | Why It Caused a Failure |
|---|---|---|---|
| 1 | Build command missing `prisma migrate deploy` | `render.yaml` | Prisma Client was generated (code compiles), but tables were never created in the production database. `prisma migrate dev` was only run locally. |
| 2 | Start script points to `src/app.js` instead of `src/server.js` | `package.json` | The entry file was renamed from `app.js` to `server.js` but the start script wasn't updated. The `dev` script correctly uses `server.js`, which is why it worked locally. |
| 3 | DATABASE_URL uses external connection string | `render.yaml` | External URLs route through the public internet with higher latency and a 5-connection limit on free tier. Internal URLs within Render's network are faster and unlimited. |

---

## 3. Fixes Applied

### Fix 1 — Migrations:
Changed `render.yaml` build command from `npm install && npx prisma generate` to `npm install && npx prisma generate && npx prisma migrate deploy`. This applies all pending migration SQL files to the production database.

### Fix 2 — Start Script:
Changed `package.json` start script from `"start": "node src/app.js"` to `"start": "node src/server.js"` to match the actual entry file.

### Fix 3 — Database URL:
Replaced the hardcoded external DATABASE_URL in `render.yaml` with `fromDatabase` reference to automatically use the internal connection string.

---

## 4. Verification

- **Deploy log shows migration**: `1 migration applied successfully.`
- **Service starts**: `🚀 DevLog API running on port 10000`
- **Signup request**: Returns `201` with user data and JWT token
- **No connection limit errors** in logs

---

## 5. Key Takeaways

`prisma migrate dev` creates AND applies migrations locally, but in production you must explicitly run `prisma migrate deploy` to apply existing migration files. Always verify that your start script matches your actual entry file — rename bugs are silent until `npm start` runs in production. Use internal database URLs on Render for better performance and no connection limits.
