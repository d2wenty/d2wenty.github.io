# D2wenty™ Duel

The two-player d20 and coin dueling game, by Ben Byrom.

## Files
- index.html: the whole game
- manifest.webmanifest: the app's name, colors and icons (makes it installable)
- sw.js: lets the game work offline after the first visit
- icon.png, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png: app icons
- .nojekyll: tells GitHub Pages to publish every file as-is (needed later for the Play Store link file)

## Updating the game later
1. Upload the new index.html, replacing the old one.
2. Open sw.js on GitHub, tap the pencil, change `d2wenty-v1` to `d2wenty-v2` (then v3, v4...), and commit.
Players get the update the next time they open the app.
