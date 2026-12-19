# Battleship Game

A **classic two-player Battleship** implementation in vanilla **HTML5, CSS3, and JavaScript**. Features drag-and-drop ship placement, turn-based gameplay, localStorage persistence, and zero dependencies — runs entirely in the browser.

## 🎮 Demo

Open `battleship-welcome.html` in any modern browser to play.

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Two-Player Local** | Pass-and-play on same device |
| **Drag-to-Place Ships** | Click & drag to position ships horizontally/vertically |
| **Standard Fleet** | 1×4, 2×3, 3×2, 4×1 (classic Battleship rules) |
| **Overlap Prevention** | Cannot place ships on top of each other |
| **Turn Management** | Auto-switches boards between players |
| **Hit/Miss Visuals** | Red = hit, X = miss, distinct colors per player |
| **Win Detection** | Alerts winner when all opponent ships sunk |
| **Persistent State** | localStorage saves progress between reloads |
| **Zero Dependencies** | No frameworks, no build step, no CDN |
| **Mobile Friendly** | Touch-compatible drag interactions |

## 🎯 Game Flow

```
┌─────────────────┐
│  Welcome Screen │  ← Enter player names
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Phase    │  ← Player 1 places fleet (drag on grid)
│  (Player 1)     │     Auto-switches to Player 2
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Phase    │  ← Player 2 places fleet
│  (Player 2)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Battle Phase   │  ← Alternating turns
│  (Turn-based)   │     Click enemy grid to fire
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Victory!       │  ← Winner announced
└─────────────────┘
```

## 📁 Project Structure

```
battleship-game/
├── battleship-welcome.html    # Entry point — player names
├── battleship-setup.html      # Ship placement (both players)
├── battleship-game.html       # Battle phase — firing grids
├── battleship-script.js       # All game logic (~400 lines)
├── battleship-style.css       # Styling (~30 lines)
├── battleship-assets/         # (Reserved for images/sounds)
└── README.md
```

## 🚀 Quick Start

### Option 1: Direct Open

```bash
# Linux
xdg-open battleship-welcome.html

# macOS
open battleship-welcome.html

# Windows
start battleship-welcome.html
```

### Option 2: Local Server (Recommended for localStorage)

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000/battleship-welcome.html`

> **Note**: localStorage requires HTTP/HTTPS (not `file://` protocol in some browsers). Use a local server for full persistence.

## 🎮 How to Play

### 1. Welcome Screen
- Enter **Player 1** and **Player 2** names (3–15 chars, alphanumeric + underscore)
- Click **"Zapocni igru"** (Start Game)

### 2. Ship Placement (Setup Phase)
- **Your fleet** (shown on right):
  - 1× **Carrier** (4 cells)
  - 2× **Battleship** (3 cells)
  - 3× **Destroyer** (2 cells)
  - 4× **Submarine** (1 cell)
- **Drag** on the grid to place ships:
  - Horizontal drag → places horizontally
  - Vertical drag → places vertically
  - Single click → places 1-cell submarine
- **Rules**:
  - Ships cannot overlap
  - Ships cannot exceed 4 cells
  - Must place all ships before continuing
- After Player 1 finishes, board auto-switches to Player 2

### 3. Battle Phase
- **Your grid** (bottom) shows your ships
- **Enemy grid** (top) — click to fire
- **Visual feedback**:
  - 🔴 **Red cell** = Hit (ship part)
  - ❌ **X** = Miss
- Turns alternate automatically
- Game ends when one player loses all ships

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Markup** | HTML5 (semantic tables for grids) |
| **Styling** | CSS3 (minimal, ~859 bytes) |
| **Logic** | Vanilla ES5 JavaScript (no modules) |
| **Storage** | localStorage (names, grids, game state) |
| **Architecture** | 4-page SPA-style flow |

## 🔧 Core JavaScript API

| Function | Purpose |
|----------|---------|
| `Setting()` | Save names, start setup |
| `generate()` | Initialize empty 10×10 grids |
| `mousdwn/mousup` | Drag detection for placement |
| `colorrow/colorcol` | Paint ship cells (horizontal/vertical) |
| `savematrix/savematrix2` | Persist grids to localStorage |
| `restorematrix` | Load grids on battle phase |
| `fire/fire2` | Handle shots, hit/miss logic |
| `winner()` | Check win condition |
| `reset()` | Clear localStorage (welcome screen) |

## 📱 Browser Support

| Browser | Version | Notes |
|---------|---------|-------|
| Chrome | 60+ | Full support |
| Firefox | 55+ | Full support |
| Safari | 11+ | Full support |
| Edge | 79+ | Full support |
| Mobile Chrome/Safari | Current | Touch drag works |

## 🎨 Customization

### Colors

Edit `battleship-style.css`:

```css
/* Ship colors during placement */
#pl1 td[style*="red"] { background: #e74c3c !important; }  /* Player 1 */
#pl2 td[style*="green"] { background: #27ae60 !important; } /* Player 2 */

/* Hit / Miss */
.hit { background: #c0392b; }
.miss { background: #7f8c8d; }
```

### Fleet Configuration

In `battleship-script.js`, modify initial counts:

```javascript
var pl14polja=1  // 4-cell ships (Carrier)
var pl13polja=2  // 3-cell ships (Battleship)
var pl12polja=3  // 2-cell ships (Destroyer)
var pl11polja=4  // 1-cell ships (Submarine)
```

### Grid Size

Change the 10×10 loops in `generate()` and table HTML (both setup & game pages).

## 🐛 Known Limitations

- **No AI opponent** — strictly two human players
- **No ship rotation button** — drag direction determines orientation
- **localStorage only** — no export/import of games
- **No sound effects** — `battleship-assets/` folder reserved for future
- **Typo in setup** — line 210 has `mousu2p` instead of `mousup2` (minor)

## 📦 Deployment

### GitHub Pages
1. Push to `main` branch
2. Settings → Pages → Deploy from `main` branch
3. Access at `https://dobrosav.github.io/battleship-game/battleship-welcome.html`

### Netlify / Vercel / Any Static Host
```bash
# Drag folder or:
netlify deploy --prod --dir .
vercel --prod .
```

## 📄 License

MIT — Free to use, modify, and distribute.

## 🙋 Author

**Dobrosav Vlašković**  
[GitHub](https://github.com/Dobrosav) • [LinkedIn](https://linkedin.com/in/dobrosav-vlaskovic-239965212)

---

*Classic naval combat — no install, just open and play.*