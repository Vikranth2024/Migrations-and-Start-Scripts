# 📝 DevLog — Solution (Fix the Broken Deploy #3)

> ⚠️ **This is the SOLUTION repo.** For the broken starter, see `lu-8.7-Migrations-and-Start-Scripts`.

---

## Summary of Fixes

| Fix # | What Changed | Files Modified |
|-------|---|---|
| 1 | Added `prisma migrate deploy` to build command | `render.yaml` |
| 2 | Start script: `app.js` → `server.js` | `package.json` |
| 3 | DATABASE_URL: external URL → `fromDatabase` (internal) | `render.yaml` |

---

## Detailed Fix Breakdown

### Fix 1 — Add `prisma migrate deploy` to Build Command

**`render.yaml`**
```diff
-   buildCommand: npm install && npx prisma generate
+   buildCommand: npm install && npx prisma generate && npx prisma migrate deploy
```

**Why this crashes without the fix:**
- `prisma generate` creates the JavaScript client code that maps to your schema
- But it does NOT create the actual database tables
- `prisma migrate deploy` reads the SQL files in `prisma/migrations/` and applies them to the production database
- Without it: Prisma Client exists → code compiles → first DB query → `"The table 'User' does not exist"`

**`prisma migrate dev` vs `prisma migrate deploy`:**
| Command | Environment | What It Does |
|---|---|---|
| `migrate dev` | Local only | Creates new migration files + applies them + can reset DB |
| `migrate deploy` | Production/CI | Applies existing migration files only — never creates or resets |

### Fix 2 — Correct the Start Script

**`package.json`**
```diff
 "scripts": {
-  "start": "node src/app.js",
+  "start": "node src/server.js",
   "dev": "nodemon src/server.js",
```

**Why this is tricky:**
- `npm run dev` (local) uses `nodemon src/server.js` — **correct**
- `npm start` (production) used `node src/app.js` — **wrong file**
- The entry file was renamed from `app.js` to `server.js`, but only the `dev` script was updated
- Render runs `npm start`, so it tries to load a file that doesn't exist

### Fix 3 — Use Internal Database URL

**`render.yaml`**
```diff
     - key: DATABASE_URL
-      value: "postgresql://devlog_user:abc123xyz@dpg-abc123xyz-a.oregon-postgres.render.com:5432/devlog_db"
+      fromDatabase:
+        name: devlog-db
+        property: connectionString
```

**Internal vs External URLs:**
| Type | Pattern | Latency | Connection Limit |
|---|---|---|---|
| **Internal** | `postgres://...@dpg-xxx-a/db` | Low (same network) | None |
| **External** | `postgres://...@dpg-xxx-a.region.render.com/db` | Higher (public internet) | 5 on free tier |

`fromDatabase` automatically provisions the internal URL.

---

## Rubric Mapping

| Points | Criteria | How Satisfied |
|--------|----------|---------------|
| 3 | `prisma migrate deploy` in build command | ✅ Deploy log shows `1 migration applied successfully` |
| 3 | Start script fixed, service starts | ✅ `"start": "node src/server.js"` |
| 2 | Internal DATABASE_URL, no connection limits | ✅ `fromDatabase` in render.yaml |
| 2 | DEPLOYMENT_LOG.md filled in | ✅ All sections documented |
| **10** | **Total** | |
