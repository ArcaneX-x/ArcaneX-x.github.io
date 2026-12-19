# ArcaneX-x.github.io
https://arcanex-x.github.io/

Public pages for the Android apps: privacy policies and support. Links to them are in the apps and in Google Play, so the addresses must not change.

| Path | What | Source |
|---|---|---|
| `index.html` | Home page with links to the apps | edited by hand here |
| `crumbs/` | Crumb / Крошка: about, privacy, support, data deletion | **generated** by the Kroshka build (`01-source/scripts/prepare-store.py`, texts in `01-source/store/site/site_text.py`); do not edit by hand |
| `privacy-policy.html`, `support.html` | Redirects from the old Kroshka addresses (versions up to 1.5.0) to `crumbs/` | generated together with `crumbs/` |
| `globe-currency-converter/` | Globe Currency Converter: privacy policy (its URL is built into the app), support | edited by hand here |
| `police-patrol/` | Police Patrol: All Units (game): about, privacy, support (RU/EN) | **generated** by `docs/site/make_site.py` in the game repository (`C:\Pet\PoliceAllUnits`): policy text from its `docs/privacy_policy.md`, pictures from its `Builds/store`; do not edit by hand |

Publishing: review `git status` / `git diff`, then `git commit` and `git push`; GitHub Pages updates in 1–2 minutes.
Commits here use the GitHub no-reply address (`git config user.email` in this repository), because the repository is public.
