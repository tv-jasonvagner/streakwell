# Streak Life — marketing site

Public landing site for **Streak Life**, served at
**https://teamv02.com/streaklife/**.

## Files

- `index.html` — landing page
- `privacy.html` — privacy policy (App Store requirement)
- `support.html` — support + FAQ (App Store requirement)
- `styles.css` — shared stylesheet
- `app-icon.png` — 1024×1024 app icon
- `screenshots/weekly-score.png` — home screen with the weekly progress score
- `screenshots/score-details.png` — summary details explaining the score
- `.nojekyll` — serve files as-is

## Deploy

Push to `main`. GitHub Pages serves the repo root. This is a project site under
the `tv-jasonvagner.github.io` user site, so it inherits the `teamv02.com`
custom domain and is reachable at `/streaklife/`.

## Before App Store submission

- Replace the two screenshots with final 6.9" captures if needed.
- Settle pricing and update the availability block + App Store listing.
- Verify `privacy.html` and `support.html` load over HTTPS.
- Confirm `apps@teamvagner.com` is monitored.
