# Songfore DJ Trip Archive

Static archive of the former `/dj` trip board from the `songfore` site.

This version is meant for GitHub Pages. It loads the preserved sample trip data and does not call Netlify Functions automatically.

## Run Locally

```bash
npm start
```

Then open `http://localhost:4173`.

## GitHub Pages

Publish the repository root. The app entrypoint is `index.html`.

## What Is Disabled

- Supabase-backed shared trip data
- Place search through Naver Open API
- Server geocoding
- Remote place, comment, save, and schedule persistence

The UI still supports local in-session interactions where the original app had a demo fallback.

## Restore Remote Mode Later

The original remote implementation is preserved in:

- `src/lib/remoteApi.js`
- `archived-backend/netlify/functions/`
- `archived-backend/supabase/`
- `archived-backend/netlify.toml`
- `archived-backend/.env.example`

To restore the full app:

1. Move `archived-backend/netlify/functions/` back to `netlify/functions/`.
2. Restore `archived-backend/netlify.toml` as `netlify.toml`.
3. Restore the Supabase schema and migrations from `archived-backend/supabase/`.
4. Configure the environment variables listed in `archived-backend/.env.example`.
5. Replace the static API functions in `src/lib/api.js` with the implementation preserved in `src/lib/remoteApi.js`, or point the frontend to a deployed API base URL.
6. Re-enable the remote hydration flow in `src/app.js`.
