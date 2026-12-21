# ARCHI-PHYSICS: The Masters Campaign

A 3D architecture puzzle game drawn like an inked comic diorama. Build like the great architects and engineers, and learn the physics that keeps real buildings standing.

The whole game is one file (`index.html`). There is nothing to install or build.

## Levels

**The Masters**
1. **Sunlight Plaza**: rotate walls, open skylights and add ramps to guide visitors and daylight through a flowing civic building.
2. **Gale-Force Waterfront**: stack curved pods with a crane to 100 m, then survive the storm.

**Earthquake pack**

3. **Shake Table Lab**: brace and damp a test frame through three quakes that get stronger each time.
4. **Mercy Hill Hospital**: isolate a hospital on rubber bearings and sliders so surgery keeps going.
5. **Parkview Apartments**: fix a deadly open parking floor (a "soft storey") and keep the parking.
6. **Niigata Quay Tower**: stop a tower tipping when wet sand turns to liquid.

More packs (Sky, Sea & Floating, Mountain & Hill, Ground & Everyday) are coming.

## How to play

- **Desktop:** drag to orbit the diorama, scroll to zoom, and click to build. In the crane level, move the mouse to steer and click or press Space to drop.
- **Phone or tablet:** drag to orbit, pinch to zoom, and tap to build. In the crane level, drag a finger to steer and tap to drop.
- Press **?** to see the level briefing again, and **💡** for hints. Hints start gentle and end with a full answer.
- Your stars are saved in the browser.

## Put it online with GitHub Pages (free)

1. Sign in to GitHub and create a new **public** repository, for example `archi-physics`.
2. Click **Add file → Upload files** and drag in `index.html`, `README.md` and `.nojekyll`. Then click **Commit changes**.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and click **Save**.
4. Wait a minute or two, then refresh the page. GitHub shows your link, which looks like `https://<your-username>.github.io/archi-physics/`.
5. Send that link to your friends. It works on desktop and phone browsers.

To update the game later, upload the new `index.html` to the same repository. The site updates by itself after a minute or two.

## Play offline

Double-click `index.html` to open it in a browser. It needs an internet connection the first time it loads, because it fetches the 3D engine (three.js) and the fonts from a CDN.

## Tech

Plain HTML and JavaScript with [three.js](https://threejs.org) r187, loaded from the jsDelivr CDN. The sound effects are generated in the browser.
