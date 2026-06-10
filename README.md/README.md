# Pipe Rescue — Playable Ad
**Bombay Play AI Intern Assessment**

---

## What I Built
Pipe Rescue is a 2D HTML5 playable ad built in Cocos Creator 3.8.8. The player rotates pipe tiles on a 4×4 grid to connect a Water Source (green) to a Goal (gold) before running out of moves. It includes a gameplay screen and a win/lose end card with a mock Call to Action button.

---

## How to Run

### Option 1 — Open the HTML5 build directly
1. Navigate to the `build/web-mobile/` folder
2. Open `index.html` in any modern browser (Chrome recommended)
3. For best experience, set browser window to portrait / mobile size (e.g. 390×844)

### Option 2 — Run in Cocos Creator
1. Install Cocos Creator 3.8.8 from https://www.cocos.com/creator
2. Open the project folder in Cocos Creator
3. Open `assets/scenes/GameScene.scene`
4. Click the ▶ Play button to preview in browser

---

## How to Play
- Tap/click a blue pipe tile to rotate it 90°
- Connect the green Water Source (top-left) to the gold Goal (bottom-right)
- You have 12 moves — use them wisely!
- Click **Check Path** to verify your connection at any time
- Win → "You Fixed It!" end card appears with a Play Now button
- Lose → "Out of Moves!" end card appears with a Try Again button

---

## Cocos Creator Version
**3.8.8**

---

## Project Structure
```
assets/
  scenes/
    GameScene.scene       — main game scene
  scripts/
    GameManager.ts        — core game logic, grid, path detection
    TileController.ts     — per-tile component (reserved for future use)
    UIController.ts       — button event handlers
build/
  web-mobile/
    index.html            — playable HTML5 build
README.md
```

---

## AI & Tools Used

| Tool | How I used it |
|---|---|
| **Claude (Anthropic)** | Wrote all TypeScript game logic, scene setup guidance, path-finding algorithm, tile rendering with Graphics API |
| **Cocos Creator 3.8.8** | Scene editor, node hierarchy, Layout component, HTML5 export |
| **Cocos Creator Docs** | Reference for cc.Graphics, cc.Layout, cc.Button, cc.Label components |

All code was generated with AI assistance and reviewed/tested manually in Cocos Creator. I verified tile rotation logic, BFS path detection, win/lose conditions, and button wiring by running the game in the browser preview.

---

## Game Logic Overview

### Tile Types
- `SOURCE` — water start point (connects in all 4 directions)
- `GOAL` — target end point (connects in all 4 directions)
- `STRAIGHT` — connects top-bottom (rotatable to left-right)
- `ELBOW` — connects two perpendicular directions (L-shape)
- `EMPTY` — no connections, dot indicator

### Path Detection
Uses **Breadth-First Search (BFS)** starting from the SOURCE tile. Each step checks if two adjacent tiles have matching open connection directions. If BFS reaches the GOAL tile, the puzzle is solved.

### Rotation System
Each tile stores a `rotation` value (0–3). Open directions are computed by rotating the base direction array 90° per rotation step.

---

## Known Issues
- Button label may appear slightly offset on very small screens
- EndCard background is transparent (no solid overlay) — cosmetic only
- Puzzle has one fixed solution; a generic solver is not implemented (out of scope per PRD)

---

## What I Would Improve With More Time
- Add smooth rotation animation (tween) on tile tap
- Add water-flow particle effect along the connected path
- Add background music and tap sound effects
- Support multiple puzzle levels
- Add a start screen with game instructions
- Make the end card background a solid panel for better readability
