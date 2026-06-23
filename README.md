# Blockzilla II — Promo Site

Public landing page for **Blockzilla II — Die Rueckkehr**, a family-friendly animated story project with a voxel-inspired visual world, audio chapters, merchandise previews, and a playable browser game teaser.

## What is inside

- Responsive one-page promo site in plain HTML, CSS, and JavaScript
- Integrated audio chapter player with local MP3/JSON chapter assets
- Character, poster, merchandise, and preview artwork
- Playable Phaser-based runner teaser in `play.html`
- Static deployment setup suitable for GitHub Pages, Netlify, or any simple web server

## Project Structure

```text
.
├── index.html              # Main landing page
├── play.html               # Embedded browser game teaser
├── karaoke.js              # Audio/chapter interaction logic
├── assets/                 # Artwork, posters, audio chapters, merch images
└── game/assets/            # Built Phaser game bundle and game sprites
```

## Local Preview

```bash
python3 -m http.server 8099
```

Then open:

- `http://localhost:8099/`
- `http://localhost:8099/play.html`

## Lessons Learned

- Static promo sites work well for story-world projects when the first screen immediately shows the characters and product world.
- Game teasers should be shipped as self-contained static bundles so they can run on Netlify or GitHub Pages without server logic.
- Generated media assets need a clear curation pass before becoming part of a public repository.
- Session notes and production handoffs should stay in the private project workspace, not in the public website export.

## Privacy and Assets

This repository contains curated public-facing assets only. Internal production notes, prompts, source workspaces, and private environment files are intentionally excluded.

## License

Code and assets are copyright Peter / PtrX unless stated otherwise. No reuse, resale, or redistribution of the story assets, characters, audio, or artwork is permitted without permission.
