# 🎮 坦克大战 · Tank Battle

> A classic two-player tank battle game built with pure HTML5 Canvas — no dependencies, just open and play!

![Game Screenshot](screenshot.png)

## 🕹️ How to Play

**First to 5 kills wins!**

| Action | Player 1 (Blue) | Player 2 (Red) |
|--------|:---------------:|:--------------:|
| Move   | `W` `A` `S` `D` | `↑` `←` `↓` `→` |
| Shoot  | `F` | `/` |
| Start / Restart | `Space` | `Space` |

## ✨ Features

- 🎨 **Canvas-rendered** — smooth 60fps gameplay with grid-based map
- 💥 **Explosion effects** — particle bursts, screen shake, and sound effects
- 🧱 **Destructible walls** — shoot through brick walls to create new paths
- ❤️ **Health system** — 3 HP per tank with respawn and invincibility frames
- 🔊 **Sound effects** — Web Audio API generated sounds (no audio files needed)
- 🏆 **Score tracking** — first to 5 kills wins the match
- 🎯 **Bullet collisions** — bullets can destroy each other mid-air
- 🌟 **Visual polish** — animated tank treads, glowing effects, scanlines overlay

## 🚀 Quick Start

```bash
# Just open the file in your browser!
open index.html

# Or serve with any HTTP server
python -m http.server 8000
# Then visit http://localhost:8000
```

## 🛠️ Tech Stack

- **HTML5 Canvas** — Game rendering
- **Web Audio API** — Sound effects generation
- **Vanilla JavaScript** — Game logic, collision detection, particle system
- **Zero dependencies** — No frameworks, no libraries, no build steps

## 📁 Project Structure

```
tank-battle/
├── index.html    # The complete game (HTML + CSS + JS)
└── README.md     # This file
```

## 🎯 Game Mechanics

- **Map**: Grid-based arena with indestructible borders and destructible brick walls
- **Combat**: Shoot bullets to damage enemy tanks; bullets destroy on wall/tank contact
- **Respawn**: Destroyed tanks respawn after ~1.3 seconds with brief invincibility
- **Victory**: First player to reach 5 kills wins the match

---

Made with ❤️ using HTML5 + Canvas
