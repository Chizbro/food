# Food architecture

Static recipe/country site (index.html, app.js, sw.js) served by a small Node server (server.mjs) in one Docker service (docker-compose.yml). A Netlify function (netlify/functions/publish.mjs) is the alternative publisher.

## Where things live
- Code: the live folder, a clean git checkout (~/code/food).
- Data: /home/chizbro/data/food, mounted at /data; data.json is the published file.
- Settings and secrets (EDIT_TOKEN, GH_TOKEN, optional GH_REPO/GH_BRANCH overrides): /home/chizbro/data/food/food.env only. The compose file's env_file names that absolute path; no .env sits beside the compose file and nothing interpolates from one. `.env` stays in .gitignore as a guard.
- Secrets are declared by name in jarvis.app.json.

## Rules
- Server reads settings only from process.env; compose supplies them.
- Any new setting goes in food.env and, if secret, in jarvis.app.json.

## Debts
- The data volume still uses `~/data/food` (tilde) rather than the absolute path.
