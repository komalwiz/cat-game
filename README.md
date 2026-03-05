# 😼 Cat vs Objects — Multiplayer

A fun browser-based multiplayer game where a mischievous cat pushes objects off a shelf and players take turns catching them before they smash on the floor!

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## How to Play

1. **Add players** — Enter 2–4 player names on the setup screen.
2. **Configure settings** — Choose a timer duration (30s / 60s / 90s / 2min) and difficulty (Easy / Medium / Hard).
3. **Take turns** — Each player gets one round to catch as many falling items as possible by clicking on them.
4. **Build combos** — Catch items consecutively without missing to rack up combo multipliers (up to x5).
5. **Scoreboard** — After all turns are complete, a ranked scoreboard shows the winner.

## Features

- **Multiplayer turn-based gameplay** for 2–4 players
- **10 unique falling objects** — vases, cups, phones, diamonds, cakes, and more — each with different point values and physics
- **Combo system** — consecutive catches multiply your score (up to x5)
- **3 difficulty levels** — Easy (relaxed), Medium (balanced), Hard (full speed)
- **Configurable timer** — 30 seconds to 2 minutes per turn
- **Animated cat** with push animations, breathing, tail wagging, and whiskers
- **Particle effects & floating score text** for satisfying visual feedback
- **Urgency indicators** — items glow red as they approach the floor
- **Dynamic difficulty scaling** — spawn rate increases as the timer counts down
- **Fully self-contained** — single HTML file, no dependencies

## Getting Started

No build tools or dependencies required. Just open the file in a browser:

```bash
# Clone the repo
git clone https://github.com/<your-username>/cat-game.git
cd cat-game

# Open in your default browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or simply double-click `index.html`.

## Controls

| Action | Input |
|--------|-------|
| Catch an object | Click / tap on it |

## Object Types

| Emoji | Item | Points | Weight |
|-------|------|--------|--------|
| 🏺 | Vase | 10 | Normal |
| ☕ | Cup | 15 | Light |
| 📱 | Phone | 25 | Heavy |
| 🪴 | Plant | 10 | Normal |
| 🐟 | Fish Bowl | 20 | Heavy |
| 💎 | Diamond | 50 | Light |
| 🎮 | Controller | 30 | Medium |
| 🕰️ | Clock | 15 | Normal |
| 🧸 | Teddy | 20 | Light |
| 🍰 | Cake | 35 | Light |

## Tech Stack

- **HTML5 Canvas** for rendering
- **Vanilla JavaScript** — no frameworks or libraries
- **CSS3** with backdrop blur, gradients, and animations

## License

MIT
