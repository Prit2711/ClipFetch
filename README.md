# ClipFetch frontend

Static site (one file: `index.html`). Deploy on Vercel as a static project, no build step.

Backend URL is set at the top of the script in `index.html`:

    const API = "https://clipfetch-backend-h4sn.onrender.com";

Backend endpoints used: `GET /api/health`, `POST /api/info`, `GET /api/download`.
