# Whimsy Grove

![Whimsy Grove title beneath an illustrated cat, ghost, sleeping pink rabbit, and mushroom creature.](public/assets/whimsy-grove-preview-v4.jpg)

**Somewhere to put your weird little guys.**

Create a whimsical scene with plants, creatures, weather, and whatever else belongs there.

**Play online:** [https://bunhouselabs.itch.io/whimsy-grove/](https://bunhouselabs.itch.io/whimsy-grove/)

First-time visitors see the welcome page. Returning visitors in the same browser go straight to their last open grove. Select the Whimsy Grove title to revisit the welcome page. Selecting **Create** then resumes your current creation.

## Browser-only saves

No account or backend is required. Drafts, Album, History, favorites, and achievements are stored in your browser using IndexedDB. The editor uses SQLite compiled to WebAssembly to keep the existing scene validation and achievement rules.

**Saves do not sync between devices or browsers.** Clearing site data, storage eviction, or ending a private browsing session can delete them. Download PNG or GIF images to keep visual copies. These are not editable scene backups. The old local server's saves and the original hosted app's saves are separate and are not automatically imported.

## Editable album backups

In Album, choose **Album options → Export album** to download a JSON backup. **Album options → Import album** shows a count before merging new groves, skips existing IDs, and preserves the current scene and existing library. Files are limited to 20 MB and 1,000 groves. Backups include Album scenes and thumbnails, not History, preferences, or favorites. Keep backup files somewhere safe before clearing browser data.

## Features

- Illustrated landscapes, plants, creatures, and objects
- Move, resize, rotate, flip, duplicate, undo, and redo
- Weather, palettes, atmospheric motion, and optional sound
- Album, History, favorites, and achievements
- PNG and animated GIF export

## Source layout

- `public/`: editor, artwork, audio, and client code
- `scripts/welcome-page.mjs`: public landing page
- `scripts/browser-storage.mjs`: browser persistence adapter
- `worker/index.js`: reused scene validation, collection, and achievement rules, which run in the browser rather than on a server
- `drizzle/`: SQLite schema migrations bundled at build time
- `docs/`: art records and historical Sites notes

The original Git history is preserved. Historical Sites deployment files and notes are retained for provenance, but are not needed for GitHub Pages. Local data, dependencies, generated migrations, and build output are ignored by Git.

## Privacy

[Whimsy Grove privacy policy](https://bunhouselabs.com/whimsy-grove/privacy/).

## License

**All rights reserved.** Except as permitted by applicable law or under GitHub’s Terms of Service, no rights are granted to reproduce, modify, distribute, sublicense, sell, or otherwise use Whimsy Grove’s original code, artwork, audio, or documentation without the prior written permission of the rights holder. See [LICENSE](LICENSE).

Third-party software retains its own licenses. The bundled [gifenc](public/vendor/gifenc-LICENSE.md) and [sql.js](public/vendor/sql.js-LICENSE.txt) components are MIT-licensed. Those licenses apply to those components, not to Whimsy Grove as a whole. SQLite is in the public domain.

The logo and in-game title use **Almendra Regular (400)** by Ana Sanfelippo, bundled under the [SIL Open Font License](public/fonts/almendra-OFL.txt).
