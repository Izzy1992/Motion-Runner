# Dodge the X! — Milestone 1: Visual Foundation

This is the first visual/navigation prototype for the agreed game specification.

## Included
- Animated loading screen and lobby
- 1-player / 2-player mode selection
- Four child character cards
- Original-photo reference beside each matching 2D cartoon character
- Two-second press-and-hold selection interaction (temporary UI test interaction)
- Camera permission and live preview panel
- Gameplay visual preview with live camera background when camera access is enabled
- Results screen and navigation flow
- Responsive landscape-first layout for TV mirroring

## Important milestone boundary
This is **Milestone 1**, not the complete playable game.
- Hand-landmark tracking and camera-based hand cursor selection are not implemented yet.
- The current two-second selection uses pointer press-and-hold to validate the UI flow. Milestone 2 will replace this with camera hand tracking.
- The gameplay scene is a visual preview. Obstacle collision detection, live pose tracking, scoring, round timers and difficulty progression are Milestones 2–4.
- The generated cartoon illustrations are initial character-art assets. Review them with the children and refine likeness before final production animation.

## Run locally
Because browser camera access requires a secure context, use HTTPS or localhost.

For example, with Python installed:
```bash
python -m http.server 8000
```
Then open:
`http://localhost:8000`

## GitHub Pages
Upload the contents of this folder (not the ZIP itself) into the repository root, preserving the `assets/` folder. Commit and enable GitHub Pages. Open the published HTTPS URL on the iPhone.

## Camera
Camera permission is requested only when the user presses **Enable camera** on the character-selection screen. Camera access requires HTTPS or localhost and user permission.


## Portrait-only display
The game is designed to run only in portrait orientation. If the device is landscape, a full-screen rotate-phone instruction appears and the game interface is hidden. Some browsers (including iOS Safari) do not allow websites to force orientation; the instruction overlay is the reliable fallback.

## Important GitHub Pages upload note
Upload **the contents of this ZIP** into the repository root, not the ZIP file itself and not an extra enclosing folder. `index.html` must be beside the `assets` folder. The expected structure is `index.html` and `assets/characters/...`. Preserve filename spelling and letter case exactly. GitHub Pages paths are case-sensitive.
