# Odyssey Works Portal

Static Heimdall-style portal served at https://portal.odyssey-works.io

## Deploy
1. Create a new GitHub repo (e.g. `odyssey-portal`) and push these files to `main`.
2. Repo Settings → Pages → Source: "Deploy from a branch" → `main` / root.
3. Settings → Pages → Custom domain: `portal.odyssey-works.io` (the CNAME file here keeps it set).
4. In your DNS (where odyssey-works.io is managed), add:
   `CNAME  portal  →  satoshigreek.github.io`
5. Wait for DNS + cert (~10 min), then enable "Enforce HTTPS".
