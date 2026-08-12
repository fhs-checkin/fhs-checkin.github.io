# FHS Office Check-In Kiosk

Single-page iPad kiosk wrapper for the Faculty of Health Sciences Office Check-In
Microsoft Form (Durham College). Served via GitHub Pages.

- **Live page:** the repo's GitHub Pages URL (`index.html`)
- **What it does:** embeds the check-in form full-screen with a "Next visitor" reset
  button and an idle auto-reset ("Still there?" prompt), so the kiosk always returns
  to a blank form between visitors.
- **Tuning:** edit the `CONFIG` block in `index.html` (`idleMinutes`, `warnSeconds`,
  `title`, `formUrl`). Test timers quickly with URL overrides, e.g. `?idle=0.1&warn=5`.
- **Canonical source & setup guide:** maintained in the AQA OneDrive workspace
  (`Agent Outputs/Projects & Ad Hoc/Forms Kiosk Wrapper — 2026-08/`), including
  `SETUP.md` with the iPad setup steps (Add to Home Screen + Guided Access).

Pushing to `main` redeploys the page automatically.
