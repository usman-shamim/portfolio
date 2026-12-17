# Session Handoff

> **DELETE THIS FILE AFTER READING IT.** This is a one-off note for the next agent, not project documentation. Run `rm /home/usman/Projects/portfolio/SESSION-HANDOFF.md` (and if it is tracked, remove it with a commit) once you have read it.

## What this session did

Bought `usman-shamim.dev` (Name.com) and attached it to the portfolio Next.js site on Vercel.

## Current state

- Live: https://usman-shamim.dev and https://www.usman-shamim.dev (Vercel project `portfolio`, production READY).
- Repo: https://github.com/usman-shamim/portfolio, branch `main`; GitHub -> Vercel auto-deploy is connected.
- Local clone: `/home/usman/Projects/portfolio`, linked to the Vercel project (`.vercel/project.json`).
- README has `Live: **https://usman-shamim.dev**` at the top (commit `9c58d09`); GitHub repo homepage is set to the domain.
- DNS: Name.com nameservers switched to `ns1.vercel-dns.com` + `ns2.vercel-dns.com`; verified for both apex and `www` (`vercel domains verify`, Google DoH). Name.com parking `A 91.195.240.94` is replaced by Vercel anycast.
- SSL: free Let's Encrypt certs issued for apex + `www`, 90-day, auto-renew (`vercel certs list`).
- Domain ownership: `usman-shamim.dev` was initially claimed under a different Vercel account; the user removed it there, then it was added to the CLI-logged-in team and attached to `portfolio` (`vercel domains add usman-shamim.dev portfolio`, and the same for `www`).
- CLI: `vercel` v65.2.0 via mise; logged in as the team in `~/.local/share/com.vercel.cli/config.json`. Never pass tokens via `--token`; use `VERCEL_TOKEN` or the existing login.

## Open / uncommitted

- `~/Projects/portfolio/.gitignore` has an uncommitted change adding `.env*` (from `vercel link`); it also created `.env.local` (gitignored, contains an OIDC token — never commit it). Decide whether to commit the `.gitignore` line.
- The production site was not visually checked in a browser; Vercel DNS/SSL verification and deployment status were confirmed via CLI/API.
- If DNS/domain issues recur: `vercel domains verify usman-shamim.dev` and `vercel domains inspect usman-shamim.dev`.

## Project docs (read these for project work, not this note)

- `README.md`, `handoff.md` (design/product handoff — distinct from this file), `docs/backlog.md`, `docs/scenarios.md` in `/home/usman/Projects/portfolio`.

## Suggested skills for the next agent

- `vercel-cli-with-tokens` — for deploys, domains, env vars via CLI without `vercel login`.
- `deploy-to-vercel` — if redeploying or changing the deployment.
- `handoff` — if writing another session handoff.
