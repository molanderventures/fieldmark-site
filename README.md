# fieldmark-site

The Fieldmark landing page and waitlist. It's one static file, `index.html`, served by GitHub Pages from the `main` branch root.

## Connect the waitlist

The form sends each sign-up as JSON to a form endpoint, such as [Formspree](https://formspree.io).

1. Create a form on Formspree and copy its URL, e.g. `https://formspree.io/f/abcd1234`.
2. In `index.html`, find `const CONFIG` and set `endpoint:"https://formspree.io/f/abcd1234"`.
3. Commit to `main`. Pages redeploys in about a minute.

Each sign-up sends `email`, `role` (`athlete`, `hs_athlete`, `parent`, `business`, `school`), `school`, `joined` (ISO time), `local` (date) and `ref` (the URL hash, e.g. `/#coach-smith`, for tracking referrals). A hidden `_gotcha` field catches bots.

Until `endpoint` is set, the form shows "The waitlist isn't connected on this copy of the page yet." and saves nothing.
