# Payment buttons demo

This small project serves a static `index.html` page with three buttons for PhonePe, PayTM and Google Pay. It's a demo that attempts to open app-specific URI schemes (or the generic UPI URI) — behavior depends on the client (mobile vs desktop).

How to run

1. Ensure you have Node.js installed (v12+ recommended).
2. From the project root (`/home/oem/Desktop/openap`) run:

```bash
node server.js
```

3. Open http://localhost:3000 in your browser or on mobile.

Notes
- The demo uses a placeholder payee `merchant@upi` and amount `1` INR. Replace with real values and server-side generation for production.
- No external dependencies are required — the server uses Node's built-in `http` module.

Netlify deployment

This project is a static site (the served files live in `public/`) and is ready to be deployed to Netlify.

Automatic deploy (recommended):

- Commit this repository to GitHub (or GitLab/Bitbucket) and connect the repository in the Netlify UI.
- Netlify will detect `netlify.toml` and publish the `public` directory.

Manual deploy via Netlify CLI:

```bash
# install netlify CLI if you want to deploy from command-line
npm install -g netlify-cli

# deploy a draft (use --prod to publish to production)
netlify deploy --dir=public

# to publish to production
netlify deploy --dir=public --prod
```

Local dev with Netlify CLI (optional):

```bash
# will run `node server.js` and serve the `public` folder as configured in netlify.toml
netlify dev
```

Notes
- `netlify.toml` sets `publish = "public"` so Netlify serves the static files directly. The included `server.js` is for local testing only; Netlify will publish static files and does not run `server.js` in production.
- If you want to run server-side code (functions) on Netlify, move server code into Netlify Functions or deploy to a platform that supports persistent Node servers.
