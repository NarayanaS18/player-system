# Player System

A personal leveling app inspired by the "system" in anime and manhwa. Complete daily quests and one-time quests to earn XP, raise your stats and level up. It runs as a website and installs on your phone like an app (PWA).

## Features
- Player status window: level, rank (E to S), XP bar, streak
- Five stats: Strength, Intelligence, Agility, Vitality, Discipline
- Daily quests (repeat every day) and one-time quests
- Add your own quests with an XP reward and stat boosts
- Level-up popup and a penalty for missed dailies
- Works offline, no account, no tracking

## Privacy
All data is stored only in your browser (localStorage) on your device. The app makes no network requests and sends nothing anywhere. Clearing browser data erases your progress.

## Run locally
```
npx serve
```
Then open the address it prints. You can also open the folder in VS Code and use the Live Server extension. (The service worker needs a local server or https, so opening `index.html` directly may not enable offline mode.)

## Deploy free with GitHub Pages
1. Push this folder to a public GitHub repo.
2. Go to Settings > Pages.
3. Under Build and deployment, choose "Deploy from a branch", select `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone
- **Android (Chrome):** open the link, menu > Install app.
- **iPhone (Safari):** open the link, Share > Add to Home Screen.

## Project files
| File | Purpose |
|---|---|
| `index.html` | The whole app: UI, logic and styles |
| `manifest.webmanifest` | App name, colors and icon for installing |
| `icon.svg` | App icon |
| `sw.js` | Service worker for offline use |
| `DOCS.md` | What each build phase includes and what's next |

## How XP works
XP needed to go from level L to L+1 is `100 x L^1.5`. Ranks unlock at levels 10 (D), 25 (C), 40 (B), 60 (A) and 80 (S). Missing a daily costs half its XP and resets your streak, but you never lose a level.

## Roadmap
See `DOCS.md` for the phase plan.

## License
Personal project. Add a license file (for example MIT) if you want others to reuse the code.