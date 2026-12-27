# Button Color Changer

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/HTML-CSS-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML + CSS">
  <img src="https://img.shields.io/badge/Dependencies-zero-success?style=flat-square" alt="Zero dependencies">
</p>

An interactive web toy built with vanilla JavaScript. A giant button changes to a random color on every click, with automatic contrast-aware text coloring. Includes rapid-fire "spam" mode, continuous color cycling, and dark mode.

![Button Color Changer](docs/screenshots/demo.png)

## Features

- **Random color on click** — The main button picks a new random RGB background color each time it's clicked.
- **Contrast-aware text** — Text color is computed from the background's relative luminance, automatically switching between light and dark variants for readability.
- **💥 Spam mode** — Rapidly cycles through 6 random colors with a staggered `setTimeout` for a rainbow-flash effect.
- **🔁 Loop mode** — Toggles a continuous color-cycling interval (250 ms per tick). Toggles to 🛑 when active.
- **🌙 Dark mode** — Toggle the page background between white and dark `#121212`. Starts in dark mode.
- **Responsive** — Media queries scale the button and font size across screen widths (1200 px, 800 px, 600 px breakpoints).

## Technology Stack

- HTML5
- CSS3 (embedded styles)
- Vanilla JavaScript (ES6)

## Getting Started

Open `index.html` directly in any modern browser — no build step, no dependencies.

Or serve locally:

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

Then open `http://localhost:8080`.

## Usage

| Control | Action |
|---|---|
| **CLICK ME** | Changes the button to a new random color |
| **💥** (top-left) | Fires a rapid 6-color rainbow flash |
| **🔁** (top-center) | Starts/stops continuous color cycling |
| **🌙 / ☀️** (top-right) | Toggles page dark mode |

## How It Works

`randomColor()` generates random RGB values (0–255) for the background. `randomTextColor()` then calculates the background's brightness using the standard relative luminance formula (`(r×299 + g×587 + b×114) / 1000`) and picks a dark or light text variant accordingly — ensuring the label always stays readable against whatever color the button becomes.

## Project Structure

```
btn-colorchange/
├── index.html              # Entry point (inline CSS + HTML)
├── script.js               # Color generation, spam/loop/dark-mode logic
└── docs/
    └── screenshots/
        └── demo.png        # Screenshot of the application
```

## Notes

A small interactive web experiment exploring DOM event handling, `setInterval`/`setTimeout` timing, and perceptual color contrast. Built as part of my web development learning journey.
