# 2d-3d-video-styles

Reusable animation templates for short vertical (9:16) story videos in 2D and 3D styles, made with Claude. Everything is plain HTML, so you can open a file in any browser, edit it, and screen-record it.

## What's inside

| Template | What it does |
| --- | --- |
| `templates/2d/hud-and-captions.html` | Top HUD (location, day, episode pill, status pills) and word-by-word captions with highlighted keywords |
| `templates/2d/phone-alert.html` | Phone screen with a draining battery, a falling percentage, and a message notification that fills in line by line |
| `templates/2d/tactical-map.html` | Blueprint-style school map with drifting red dots and a dotted escape route that draws itself while a marker follows it |
| `templates/2d/stat-cards.html` | Three stacked stat cards (battery, person, bell) that slide in one by one, with an optional live countdown |

Next up: a 3D hallway scene (Three.js).

## How to use

1. Download or clone this repo.
2. Open any file in `templates/2d/` in a browser.
3. Edit the settings block near the bottom of the file (scene text, locations, numbers).
4. Change colors and the font in the `:root` block at the top.
5. Record the stage at 720x1280 with any screen recorder.

## Make your own with Claude

Paste a template into Claude and ask for changes, for example: "Add a new scene type that shows a countdown timer card." Keep the prompt and the result together in this repo so others can learn from them.

## Contributing

Ideas and improvements are welcome. Open an issue to suggest a template, or send a pull request that adds one under `templates/2d/` or `templates/3d/`. Please include only art and fonts you have the right to share.

## License

Apache License 2.0. See the `LICENSE` file.
