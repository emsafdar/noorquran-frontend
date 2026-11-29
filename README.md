# Noor-E-Quran — static frontend (Cloudflare Pages)

The public website: Home, Register, Live Classroom, Parent/Student/Teacher/
Admin portals. Plain HTML + JS, **no build step, no Perchance engine**.
It talks to the Django backend (`noorquran-django-backend/`) for everything.

## Files

- `index.html` — whole site (same markup as the original generator page)
- `src/app.js` — all UI logic (unchanged from the original, except it now
  talks to `src/config.js` instead of the built-in server)
- `src/config.js` — **the only file you may need to touch**: backend
  address + the `rpc(name, {...})` → Django translator + classroom socket
- `src/styles.css` — theme

## Deploy (Cloudflare Pages from GitHub)

GitHub repository: <https://github.com/emsafdar/noorquran-frontend>

1. Open <https://dash.cloudflare.com> → **Workers & Pages** → **Create** →
   **Pages** → **Connect to Git** → **GitHub**.
2. Select `emsafdar/noorquran-frontend`.
3. Build settings:
   - Framework preset: **None**
   - Root directory: **/** (leave blank)
   - Build command: **leave empty**
   - Build output directory: **/** (or `.`)
4. Deploy. Cloudflare gives a `https://<project>.pages.dev` URL. Future pushes
   to GitHub redeploy the site automatically.

The backend already allows all `https://*.pages.dev` origins.

## Point it at your backend (already configured)

This copy is preconfigured for the live Vercel backend:

```text
Backend:  https://noorquran-flame.vercel.app
Frontend: https://round-flower-0b9a.safdar-isl08.workers.dev
```

`index.html` sets `window.NQ_API_BASE` and `window.NQ_WS_BASE` before
`src/config.js` loads, and `src/config.js` also has the same values as
defaults. Do not add `/api/` to the base URL — the adapter appends `/api/...`
and `/ws/...` itself.

The backend already allows the Cloudflare origin in `CORS_ALLOWED_ORIGINS`
and `CSRF_TRUSTED_ORIGINS`, so no backend change is needed.

Use HTTPS/WSS in production, otherwise browsers block camera/mic in the
classroom. Editing `index.html` or `src/config.js` on GitHub will redeploy
the Cloudflare Pages site automatically.

## Local test (optional, needs Python only for serving files)

```bash
cd noorquran-static-frontend
python -m http.server 8080
# open http://127.0.0.1:8080 — with NQ_API_BASE pointing at your Django runserver
```

Without a backend the site still opens (seed courses/teachers/reviews,
offline Quran reader) but logins and saving do not work.

## Notes

- HTTPS is required for camera/mic (Cloudflare gives it free).
- The Quran text reader loads full surahs from api.alquran.cloud when
  online; 7 short surahs + Ayatul Kursi work offline.
- Password-reset codes are demo codes returned on screen; wire a real
  SMS/WhatsApp sender on the backend before production.
- Invoice payment is a demo button; plug in JazzCash/Stripe on the backend
  before taking money.
