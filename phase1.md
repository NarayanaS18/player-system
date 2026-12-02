# Player System: Build Doc

## Files
- `index.html`: the whole app (UI, logic, styles)
- `manifest.webmanifest` + `icon.svg`: make it installable
- `sw.js`: service worker, lets it open offline
- `DOCS.md`: this file

## How to run and host (free)
1. **Test locally:** open the folder in VS Code and use the Live Server extension, or run `npx serve` in the folder.
2. **Host free:** push the folder to a GitHub repo, then Settings > Pages > deploy from the `main` branch. You get an https link.
3. **Install:** open the link on your phone. Chrome: menu > Install app. iPhone Safari: Share > Add to Home Screen.

Data is saved in your browser (localStorage) on each device. It does not sync between devices yet, and clearing browser data erases it.

## Phase 1: MVP (done)
- Status window: name (tap to rename), level, rank, XP bar, streak
- 5 stats: Strength, Intelligence, Agility, Vitality, Discipline (start at 5)
- Daily quests (repeat every day) and one-time quests
- Add quests with an XP reward and up to 2 stats they boost
- Complete a quest to gain XP and stat points
- Level formula: XP to go from level L to L+1 = `100 x L^1.5`
- Ranks by level: E (1), D (10), C (25), B (40), A (60), S (80)
- Level-up popup
- Daily reset: missing a daily when you next open the app costs half its XP (you never drop a level) and resets the streak. Completing all dailies a day in a row grows the streak.
- Works offline and installs as an app

## Phase 2: Game feel (next)
- Titles and skills unlocked by streaks and totals (e.g. "Iron Will" at a 7-day streak)
- Level-up animation and sound, richer system-window styling
- Edit quests, undo a completion
- Export/import backup file

## Phase 3: Depth
- Exercise and DSA problem library, each feeding specific stats
- History log and weekly charts
- Per-stat levels

## Phase 4: Optional
- Cloud sync across devices (Supabase or Firebase free tier)
- Notifications and reminders
- Boss quests (big goals split into steps)
- Move to React + Vite once the app outgrows one file
