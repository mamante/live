# Live

Free static, client-side live web viewers hosted on GitHub Pages for Mike Amante's iOS and MIT App Inventor apps.

## Live viewers

| App | Live URL | Purpose |
| --- | --- | --- |
| Countdown | [mamante.github.io/live/countdown/](https://mamante.github.io/live/countdown/) | Live 1-second ticking viewer for shared single countdowns (`#e=...`) and shared Events lists (`#l=...`) created in the Countdown iOS app, with browser `.ics` calendar export. |

## Privacy & architecture

- **100% static HTML/CSS/JS** hosted free on GitHub Pages — no backend server, no database, no analytics, and no user accounts.
- Shared countdown data lives strictly in the URL `#hash` fragment, which is decoded locally in the viewer's browser and never sent to GitHub's servers.
- Brand icons and favicons are single-sourced from [mamante/web-assets](https://github.com/mamante/web-assets).

## Maintainer

Mike Amante — Technology Education & Computer Science
