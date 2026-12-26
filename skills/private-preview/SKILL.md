---
name: private-preview
description: Share a requested website preview with the owner on their private tailnet.
---

Use this for an owner-requested preview link or cross-device test. Honor local-only requests and host-specific preview rules. Only share the intended site. For static pages, serve a dedicated directory containing just the public files. Never expose the repository root, secrets, admin services or a public Funnel.

Start the server on loopback. Check the requested change with curl. Inspect `tailscale serve status` and preserve existing routes. Choose an unused HTTPS port allowed by the tailnet other than 443, for example 8443. Use `tailscale serve --bg --https=8443 http://127.0.0.1:PORT` with the actual ports. Recheck Serve status and return the exact private HTTPS URL. Report access or verification failures honestly. Keep the server alive for the requested test.
