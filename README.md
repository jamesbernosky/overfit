# oeuvre at overfit.fyi

This Vercel project proxies the cgit browser at <https://overfit.fyi>.
The root opens the `oeuvre` repository. Repository paths, stylesheets, and
read-only Git HTTP endpoints are forwarded to the origin in `vercel.json`.

cgit, lighttpd, and the bare repository run on the owner's Mac. Vercel supplies
the public domain and HTTPS proxy; it does not store the Git repository or
accept pushes. Local pushes to `~/oeuvre/oeuvre.git` appear in cgit immediately.

## Availability

The current origin is a temporary Cloudflare Quick Tunnel. The Mac must stay
awake and online. If cloudflared restarts, the tunnel URL changes and these
rewrites must be updated and deployed again. A fixed public domain does not
remove this dependency. Use a stable origin on an always-on host for permanent
hosting.

## Deploy and restore

Vercel deploys commits to `main` automatically. Update both destination URLs
in `vercel.json` when changing the origin.

The previous blog is preserved in Git at commit
`6dac12a780497cd09f573e84f66954123283f4c5`. Revert the proxy change to restore
the blog, or use Vercel's Instant Rollback for the previous deployment.

References: [Vercel rewrites](https://vercel.com/docs/routing/rewrites),
[Cloudflare Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/).
