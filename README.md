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
