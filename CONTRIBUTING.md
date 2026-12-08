# Contributing to Misty Valley Resort & Events

Thank you for helping improve the resort's website. This is a small, static site — contributions should stay small and honest.

## What is welcome

- **Copy corrections** — typos, grammar, or facts that are wrong about the resort, verified against the resort itself or the site's own content.
- **Photo updates** — replacement photographs of the actual resort, rooms, pool, dining, or experiences. Keep filenames stable where possible so `index.html` references do not break.
- **Accessibility fixes** — alt text, contrast, keyboard navigation, reduced-motion behaviour.
- **Performance & correctness** — removing dead CSS/JS, fixing broken references, improving the static checks in `.github/workflows/ci.yml`.

## What is not welcome

- **Invented content** — do not add prices, room counts, contact details, amenities, or locations that the resort does not actually offer. If a fact is not on the site or verifiable from the resort, leave it out.
- **Framework rewrites** — the site is intentionally vanilla HTML/CSS/JS with no build step. Do not introduce a framework, bundler, or backend.
- **Booking/payment features** — the reservation form is front-end only by design. Do not add a backend, payment flow, or personal-data collection without explicit discussion first.

## How to contribute

1. Fork the repository and create a branch from `main`.
2. Make focused changes and keep the diff small.
3. Run the checks locally before opening a pull request:
   - `node --check app.js && node --check server.js`
   - `npm run build`
   - Confirm every photo referenced in `index.html` exists under `photos/`.
4. Open a pull request describing **what** changed and **how it was verified**. Screenshots are appreciated for visual changes.
5. CI must pass on the pull request before it is merged.

## Questions

See [SUPPORT.md](SUPPORT.md) for how to get in touch.
