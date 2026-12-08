# Security Policy

## Supported versions

This repository is a static website with a minimal Node.js static file server. Security fixes are applied to the `main` branch; there are no maintained release branches.

| Version | Supported |
|---------|-----------|
| `main`  | ✅ Yes    |

## Reporting a vulnerability

If you find a security issue, **please do not open a public issue**. Instead, email:

**roventistechnologies@gmail.com**

Please include:

- A description of the issue and its impact
- Steps to reproduce (or a proof of concept)
- The affected file(s) and, if known, a suggested fix

We will acknowledge your report, investigate, and fix confirmed issues on `main`. There is no bug-bounty program.

## Scope notes (honest limitations)

- The site is static HTML/CSS/JS with a tiny Node `http` static file server (`server.js`). It stores no user data and has no database, authentication, or payment flow.
- The on-site reservation form is front-end only — it does not transmit or store guest details anywhere.
- The site loads Google Fonts from `fonts.googleapis.com` / `fonts.gstatic.com` at runtime (see `index.html`); that is the only third-party request the page makes.
- The server falls back to `index.html` for unknown paths (SPA-style routing), which is intentional for this static site.
