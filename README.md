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

**Sky pack**

7. **Typhoon Bay Tower**: hang a giant pendulum damper and tune its cable so it calms the tower.
8. **Central Office Tower**: tie a slim core to the outer columns with outrigger trusses.
9. **Desert Spire**: shape a supertall tier by tier so the wind's whirlpools stop lining up.
10. **Riverside Twins**: choose the joints for a skybridge between two towers that sway differently.

**Sea & Floating pack**

11. **Canal Float Home**: pick floats and counterweights so a floating house stays level, even during a party.
12. **Riverbank Flood House**: give a bungalow a floating base and guide posts so it rises with a flood.
13. **Lagoon Floating District**: float and moor a whole neighbourhood while the tide rises 2.6 m.
14. **North Sea Storm Platform**: moor an offshore platform so 4 m storm waves pass under the deck.
15. **Coral Bay Resort Island**: keep the villas dry through a storm without losing the beach.
16. **Sail Tower Hotel Island**: armour a small built island against a storm that swings round.

**Mountain & Hill pack**

17. **Clifftop Lodge**: pin two cracked rock wedges with bolts, anchors and drains before a storm.
18. **Hillside Terrace Village**: hold up three terraces of houses with retaining walls through the monsoon.
19. **Mountain Road Landslide**: drain and nail a soaked slope so the road stays open.
20. **Steep Slope Stilt Houses**: choose foundations that stay put while the topsoil creeps downhill.
21. **Alpine Village Avalanche**: stop a blizzard's avalanches reaching the road and village.
22. **Arctic Town on Permafrost**: keep warm buildings from thawing the frozen ground for 30 years.

**Ground & Everyday pack**

23. **Ten-Storey Lift Tower**: size the columns so a tall tower carries its floors and a heavy lift machine.
24. **Grand Lobby Office**: take out two lobby columns and give their weight another path to the ground.
25. **Sports Hall Roof**: finish a 32 m roof truss and work out which diagonals get pulled and which get pushed.
26. **City Basement Dig**: dig 8 m down beside an old building without making it sink.
27. **Riverside Basements**: stop three basements floating up when a flood raises the groundwater.
28. **New Town on Soft Clay**: keep three buildings level on clay that squeezes for 30 years.
29. **Four-Storey Office**: a fire starts on the first floor. Keep the smoke back and get all 43 people out.

**Museums & Shapes pack**

30. **Natural History Hall**: hold up a 30 m arch roof with a giant skeleton hanging from it.
31. **Cliff-Edge Gallery**: reach 14 m out over a cliff without the gallery tipping.
32. **Glass Atrium Museum**: keep a glass atrium bright but under 29°C on a summer day.
33. **Tower Wind Tunnel**: reshape a tower so the wind can't rock it, without losing floor space.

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
