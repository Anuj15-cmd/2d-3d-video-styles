# 2d-3d-video-styles

Reusable animation templates for short vertical (9:16) story videos in 2D and 3D styles, made with Claude. Everything is plain HTML, so you can open a file in any browser, edit it, and screen-record it.

## What's inside

| Template | What it does |
| --- | --- |
| `TEMPLATES/2D/hud-and-captions.html` | Top HUD (location, day, episode pill, status pills) and word-by-word captions with highlighted keywords |
| `TEMPLATES/2D/phone-alert.html` | Phone screen with a draining battery, a falling percentage, and a message notification that fills in line by line |
| `TEMPLATES/2D/tactical-map.html` | Blueprint-style school map with drifting red dots and a dotted escape route that draws itself while a marker follows it |
| `TEMPLATES/2D/stat-cards.html` | Three stacked stat cards (battery, person, bell) that slide in one by one, with an optional live countdown |
| `TEMPLATES/3D/hallway.html` | 3D school hallway with a slow walking camera, bright fog, and a figure standing at the end |

Next up: more 3D scenes.

## How to use

1. Download or clone this repo.
2. Open any template file in a browser (Chrome or Edge).
3. Edit the settings block in the file (scene text, locations, numbers). In the 2D files it is near the bottom, in the 3D file it is near the top of the script.
4. For 2D files, change colors and the font in the `:root` block at the top.
5. Record the stage at 720x1280 with any screen recorder.

The 3D template loads Three.js from the internet, so it needs a connection to run.

## Make your own with Claude

Paste a template into Claude and ask for changes, for example: "Add a new scene type that shows a countdown timer card." Keep the prompt and the result together in this repo so others can learn from them.

## Contributing

Ideas and improvements are welcome. Open an issue to suggest a template, or send a pull request that adds one under `TEMPLATES/2D/` or `TEMPLATES/3D/`. Please include only art and fonts you have the right to share.

## License

Apache License 2.0. See the `LICENSE` file.
