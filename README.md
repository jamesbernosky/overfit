# oeuvre at overfit.fyi

This Vercel project proxies the cgit browser at <https://overfit.fyi>.
The root opens the `oeuvre` repository. Repository paths, stylesheets, and
read-only Git HTTP endpoints are forwarded to the origin in `vercel.json`.

cgit, lighttpd, and the bare repository run on the owner's Mac. Vercel supplies
the public domain and HTTPS proxy; it does not store the Git repository or
accept pushes. Local pushes to `~/oeuvre/oeuvre.git` appear in cgit immediately.

## Availability

The current origin is a temporary Cloudflare Quick Tunnel. The Mac must stay
awake and online. At login, macOS starts cgit, cloudflared, and a periodic
updater. If cloudflared restarts, the updater detects its new URL, updates these
rewrites, and pushes a commit to deploy again. Recovery takes up to a minute
plus DNS propagation and deployment time. A fixed public domain does not remove
the Mac dependency. Use a stable origin on an always-on host for uninterrupted
hosting.

## Deploy and restore

Vercel deploys commits to `main` automatically. The local updater changes only
the two tunnel destination URLs in `vercel.json`. It retries failed pushes and
stops rather than publishing unrelated local edits. Changing to a stable origin
requires disabling the local updater first.

The previous blog is preserved in Git at commit
`6dac12a780497cd09f573e84f66954123283f4c5`. Revert the proxy change to restore
the blog, or use Vercel's Instant Rollback for the previous deployment.

References: [Vercel rewrites](https://vercel.com/docs/routing/rewrites),
[Cloudflare Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/).
