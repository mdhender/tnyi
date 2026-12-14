# Adding the application

This outlines how to add the Laravel for Go application to this repository, next to the documentation site in `docs/`.
It comes from a trial install on 2026-12-14 with Laravel CLI 0.5.0 and `go.laravel.com` v0.3.0.
The framework is in beta, so check each step against its installed docs (`~/go/pkg/mod/go.laravel.com@<version>/docs/installation.md`) before following it.

## What the trial showed

- The default app serves the Hugo build from `public/docs/` with no code changes.
  Pages, CSS, JavaScript, and the search index all load, and `/docs` redirects to `/docs/`.
- Static files skip the session middleware, so the docs load even before the database exists.
- `docs/` has its own `go.mod`, so the app's root module excludes it.
  The root `go.mod` needs no `ignore ./docs`.

## Prerequisites

- Go 1.27 or later.
- Node.js LTS with npm.
- The Laravel CLI (`curl -fsSL https://laravel.com/install.sh | sh`), which installs to `~/.laravel/bin`.
- Hugo extended, for the documentation.

## Outline

1. **Scaffold in a scratch directory.**
   `laravel new --go tnyi-app` creates a new directory, so scaffold outside the repository and copy the result in.
   The app's Go module is always named `app`.
2. **Switch the datastore to SQLite.**
   In `bootstrap/app.go`, import `go.laravel.com/db/sqlite` instead of `go.laravel.com/db/postgres`, and use `sqlite.Driver` in the `Drivers` list.
   Run `go mod tidy`.
   In `.env` and `.env.example`, set `DATABASE_URL=sqlite:storage/database.sqlite`.
3. **Copy the app into the repository root.**
   Four files collide or overlap with ours:
   - `CLAUDE.md`: the app's is the single line `@AGENTS.md`.
     Take it as is.
   - `AGENTS.md`: merge the app's guidance (layout, commands, conventions, skills) into ours.
   - `.gitignore`: merge the app's rules with ours (see step 4).
   - `LICENSE.md`: Laravel's MIT licence, beside our `LICENSE`.
     Decide whether to keep it, and replace the app's `README.md`.
4. **Update the ignore rules.**
   Keep the app's rules (`.env`, `/app`, `/node_modules`, `/public/build`, `/public/hot`, and others).
   Add `/public/docs/`, which the docs build writes into.
   `/public/` must stay tracked, because it is the app's web root.
5. **Add the documentation build and publish step.**
   See [Building the documentation into the app](#building-the-documentation-into-the-app).
6. **Make the app migrate on start.**
   The rules say the application initializes and migrates its datastore every time it starts.
   The default app does not: it needs `laravel migrate` (or `./app migrate`) before its first request, and `/` returns 500 until then.
7. **Build and run.**
   `npm run build`, then the docs build, then `go build -o app .`, then `./app`.
   The default app listens on `http://127.0.0.1:8000`.
8. **Add authentication and the interface.**
   The default app has no `/login` or Administration section.
   Follow [sidereal](https://github.com/mdhender/sidereal)'s screens and labels, and copy its `TAILWIND_LICENSE.md` with the first Catalyst components.
   The files copied from `~/Software/tailwind` into the app's components fall under Tailwind's licence, not MIT.
   Give them a header that says so when they are copied.
9. **Update the operator guide** (`docs/content/operator/how-to/set-up-a-new-game.md`) for the new build: Hugo on the build machine, the build order, `public/docs/` in the tarball, and the Caddy configuration.

## Building the documentation into the app

The documentation is built separately from the app and published into its web root.
Run it after `npm run build` and before packaging:

```sh
cd docs
hugo --gc --minify --destination ../public/docs
```

Alternatively, set `publishDir: ../public/docs` in `docs/hugo.yaml` so a plain `hugo` writes there.
`docs/hugo.yaml` already sets `baseURL: https://tnyi.pbbgaming.com/docs/`, so links, assets, and search work under `/docs/`.

> [!WARNING]
> **Open question: which 404 page do missing documentation pages show?**
> A request for a missing page under `/docs/` gets the app's 404 page, not Hugo's `public/docs/404.html`.
> Options include having Caddy serve `/docs/*` directly with `file_server` and a `handle_errors` block that returns `/docs/404.html`, or adding an app route that serves Hugo's 404 for unmatched `/docs/` paths.
