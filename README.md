# flows-popup-assets

Public static assets (3D models, images) for Flows Wave popups, served via jsDelivr:
`https://cdn.jsdelivr.net/gh/alvaro866/flows-popup-assets@<commit>/<popup>/<file>`

**Only public, freely licensed media goes here. Never code, config, keys or customer data.**

Popups pin a commit and check each file's SHA-256 before using it, so files are never changed in place:
add new versions as new files/commits.

## olympus-rush/
All CC0 (public domain):
- `sky_6144.jpg`, `bust.glb`, `horse.glb`, `vase.glb` - Poly Haven (polyhaven.com)
- `zeus.glb` - Greenough seated statue, Smithsonian Open Access 3D (3d.si.edu)

## olympus-rush-v3/
All CC0. `titan-hi.glb` / `titan-lo.glb`: Greenough seated statue, Smithsonian Open Access 3D (3d.si.edu), optimised with gltf-transform.
`music.mp3`: "QaziJamJam (orchestral battle theme)" by Emma M. Andersson (looneybits), OpenGameArt.org (https://opengameart.org/content/qazijamjam-orchestral-battle-theme), CC0. Other files: same Poly Haven sources as olympus-rush/.

## duck-dash/
Duck Dash demo minigame (Flows Wave popup).
- `*.webp`: original art generated for Flows with ChatGPT image generation; free to use in Flows popups.
- `*.ogg`: CC0 sound effects and music from OpenGameArt.org (rubberduck, Kenney, 0new4y, Tozan, LokiF); per-file sources in `duck-dash/LICENSES.md`.
- `lilita-one-latin.woff2`: Lilita One by Juan Montoreano, SIL Open Font License 1.1 (`duck-dash/OFL.txt`).

## cluck-drop/
Cluck Drop demo minigame (Flows Wave popup).
- `*.webp`: original art generated for Flows with ChatGPT image generation (btn_*, coin reused from duck-dash/).
- `*.ogg`: CC0 sound effects, music and ambience (Freesound CC0 items, OpenGameArt CC0); per-file sources in `cluck-drop/LICENSES.md`.
- `lilita-one-latin.woff2`: Lilita One, SIL Open Font License 1.1 (`cluck-drop/OFL.txt`).

## cauldron-club/
Cauldron Club demo slot (Flows Wave popup).
- `*.webp`: original 1930s rubber-hose style art generated for Flows with ChatGPT image generation (no existing IP).
- `*.ogg` / `*.mp3`: CC0 music and sound effects (OpenGameArt CC0, Freesound CC0, Kenney CC0); sources in `cauldron-club/LICENSES.md`.
- `limelight-latin.woff2`: Limelight, SIL Open Font License 1.1 (`cauldron-club/OFL.txt`).

## aperion-pilot/
Bonus mini-game popups (Jackal's Gold, Sky Jet, Safe Cracker, Croc Cups, Balloon Pop), one folder per game.
- `*.webp`: original art generated for Flows with ChatGPT image generation; free to use in Flows popups.

## neon-grand-prix/
Neon Grand Prix race bonus popup.
- `*.webp`: original art generated for Flows with ChatGPT image generation (invented vehicles/liveries, no third-party marks); free to use in Flows popups.
- `flows_logo_white.png`: Flows logo (own brand).

## penalty-cup/
Flows Penalty Cup demo (Flows Wave popup) - TEST ONLY, not CC0.
- `pk-striker.glb`, `pk-keeper.glb`: Adobe Mixamo characters and animations (Remy, Adam), licensed to Flows for use inside its games; not for reuse or redistribution as standalone assets. To be moved to Flows-owned hosting before production.
- `pk-crowd.webp`: original crowd photo generated for Flows with ChatGPT image generation.

## penalty-cup-2d/
Flows Penalty Cup 2D (PixiJS) - TEST ONLY. Stadium, net, posts, hero and sprite sheets pre-rendered from the 3D version (Adobe Mixamo characters/animations, licensed to Flows for use inside its games; crowd photo generated with ChatGPT). Move to Flows-owned hosting before production.
