---
name: private-preview
description: Share a requested website preview with the owner on their private tailnet.
---

Start on loopback. A request to run a site alone does not authorize sharing. Require explicit permission from the owner for the intended audience. Check the effective tailnet policy for the host and port before sharing. Serve status alone cannot establish who has access. If permission or access scope is unclear, stay on loopback and explain what is needed. Never change access controls. Honor local-only requests and host-specific preview rules. Only share the intended site. For static pages, serve a dedicated directory containing just the public files. Never expose the repository root, secrets, admin services or a public Funnel.

Start the server on loopback. Check the requested change with curl. Inspect `tailscale serve status` and preserve existing routes. Choose an unused HTTPS port allowed by the tailnet other than 443, for example 8443. Use `tailscale serve --bg --https=8443 http://127.0.0.1:PORT` with the actual ports. Recheck Serve status and return the exact private HTTPS URL. Report access or verification failures honestly. Keep the server alive for the requested test.

Record the server PID, local address and new Serve port. When the owner finishes testing or asks to stop, check that the route still points to that server and that the PID still belongs to the process you started. Disable only that route with `tailscale serve --https=8443 off` using the actual port. Stop only your server and verify the route is gone. Never reset Serve or disturb a changed route. If the session ends first, give the owner the exact cleanup steps.
