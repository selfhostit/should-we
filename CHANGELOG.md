# Changelog

## Unreleased

- github/codeql-action 4.39.7 in the security workflows, which fixes GHSA-r4rr-x8p7-qv2x.
- Images are built with the Go version in `backend/go.mod` (now 1.27.5) instead of the
  one in the build image, so a Go security fix reaches the image with the go.mod bump.
- Go 1.27.5 and golang.org/x/net 0.64.0 (with x/crypto 0.60.0, x/sync 0.25.0, x/sys
  0.50.0 and x/text 0.44.0), which fix GO-2026-7037, GO-2026-7038, GO-2026-7039,
  GO-2026-7049, GO-2026-7051 and GO-2026-7052.
- Every published image carries a software bill of materials (SBOM), and an OpenSSF
  Scorecard run checks the repository's security practices every week. Dependabot now
  also keeps the Go, npm and Docker dependencies up to date.
- Nightly backups into `pb_data/backups`, keeping the last 7, like the other apps.
- golang.org/x/net 0.62.0, which fixes GO-2026-6860, with the golang.org/x modules it needs.
- Runs as a normal user (1000:1000, or `PUID`/`PGID`): it starts as root only to give the
  data folder to that user, then switches. An install that keeps an older compose file keeps
  running as root and says so in its log; the installer brings the new compose file.
- The container's filesystem is read-only apart from `pb_data` and `/tmp`.
- SECURITY.md: how to report a problem privately, and how quickly fixes ship.
- Security scans on every pull request and every Monday: CodeQL, govulncheck, Grype (web
  dependencies and the released image), dependency review.

## 2.2.0 (2026-11-04)

- `:2` and `:latest` now only move on a release; `main` publishes `:edge`. Every
  published image has a signed provenance attestation (`gh attestation verify`).
- The web app now sends a Content Security Policy, so only its own scripts run
  in the page and it only talks to its own server.
- **A friendlier welcome for invited people.** Opening a shared link shows
  "Alice invited you to help decide" with the question in large type, then
  a short "here's what you'll do" step and the name step, one screen at a
  time.
- Starting a decision asks for your name and joins you right away, so the
  invite can say who it's from. Shared links remember who sent them
  (`?from=`), so a link Bob passes on says "Bob invited you".

- The project moved to the [selfhostit](https://github.com/selfhostit)
  organization. New images are published as `ghcr.io/selfhostit/should-we`;
  update the `image:` line in your `docker-compose.yml`.

## 2.1.0

- **Start a new decision like this one**: copies the title and what matters,
  joins you under the same name with the same priorities, and leaves options
  and ratings empty. Handy for a recurring choice such as job hunting.
- **Edit what matters** after starting: add or remove points for everyone.
  Ratings for points that stay are kept; options rated before a new point show
  "New point to rate".
- Hide a decision from the "Your decisions" list on the start screen.

## 2.0.0

A rebuild, with the same stack and deployment as Splitwiz. Not compatible
with 1.x data.

- **No accounts.** Anyone opens the app, starts a decision and shares its
  link. Whoever has the link picks a name, says what matters to them, adds
  and rates options, and sees the ranking. No admins, passwords or `.env`.
- **PocketBase (Go) + Svelte**, in one small Docker image
  (`ghcr.io/kalfasyan/should-we:2`) that needs no settings. Works behind any
  reverse proxy without WebSocket headers.
- Priorities are words (Don't care, A little, Important, Must-have) and
  everything saves as you tap. Scoring is unchanged: each person's ratings
  weighted by their priorities, averaged over everyone who rated an option.
- Removed: the CLI, admin screens, test users, join-link expiry, charts and
  CSV/JSON export.

## 1.0.0

The Python + NiceGUI app: admin login, join links, weighted 0–5 voting,
charts and export. Image: `ghcr.io/kalfasyan/should-we:fc2bf2c8cc2d27048d1b7cbf498253f2100da347`.
