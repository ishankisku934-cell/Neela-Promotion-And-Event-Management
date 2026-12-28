# NEELA — Client Website (GitHub Pages Repository)

Static frontend for **NEELA Event Management & Offline Promotions**. Connects over HTTPS to the central Node.js + MySQL Backend API hosted on Windows via Cloudflare Tunnel.

## Quick Setup
1. Open `config.js` and set `API_BASE_URL` to your live Cloudflare Tunnel HTTPS URL (for example, `https://api.neela.in`).
2. Push this folder to a public GitHub repository named `neela-client`.
3. Go to **Settings → Pages → Branch: `main` / `/ (root)` → Save**.
4. Add your GitHub Pages origin (`https://<your-username>.github.io`) to `ALLOWED_ORIGINS` in `neela-backend/.env`.
