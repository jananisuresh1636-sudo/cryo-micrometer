# CRYO MICROMETER

**CRYO MICROMETER — Deep Freeze Protocol** is a browser-based 2D survival game. Dodge hazards in a failing cryogenic facility, collect energy and coins, and clear each sector to advance.

## Features

- Five progressively challenging levels, including the distinct Cavern sector.
- Responsive movement, jumping, and double jumping.
- Three-point health system with an animated health bar and a Game Over screen.
- Collectible cryo cells (**+100 points**) and coins (**+50 points**).
- Shield, speed boost, and temporary invincibility power-ups.
- Pause menu with Resume, Restart Level, and Main Menu options.
- Synthesized background music and sound effects, with separate sound/music toggles, master mute, and volume control.
- Score, coin count, high score, level progress, and power-up indicators.

## Controls and Instructions

| Action | Laptop / desktop | Mobile |
| --- | --- | --- |
| Move left or right | `←` / `→` or `A` / `D` | Tap and hold the left or right control; dragging across the game area also steers |
| Jump / double jump | `Space`, `↑`, or `W` | Tap **JUMP**; tap again in midair to double jump |
| Pause | Select **Ⅱ PAUSE** during gameplay | Tap **Ⅱ PAUSE** during gameplay |

Avoid falling ice and other hazards. Collect cryo cells and coins to increase your score. Each hazard hit costs one health point; reach zero health and the run ends. Power-ups can protect or assist you temporarily.

While paused, choose **RESUME RUN**, **RESTART LEVEL**, or **MAIN MENU**. Restarting begins the current level again without refreshing the browser.

## Levels and Gameplay

Each sector is cleared by reaching its distance target. Hazards fall faster and appear more frequently as the challenge progresses.

| Level | Sector | Distance target | Gameplay |
| --- | --- | ---: | --- |
| 1 | Easy | 240 m | Introduction to movement, collectibles, and hazards |
| 2 | Cavern | 270 m | A distinct cave setting with drifting crystal hazards |
| 3 | Medium | 300 m | Increased speed and hazard frequency |
| 4 | Hard | 330 m | Faster, more demanding hazard patterns |
| 5 | Extreme | 360 m | The most challenging sector |

Score carries forward between sectors. The opening screen acts as the main menu, and a new run can be started from it or by restarting after Game Over. The Main Menu button is also available after pausing or completing a sector.

## Mobile Compatibility

The game runs in modern mobile browsers and adapts its layout to smaller screens. Touch controls provide left, right, and jump actions; touch-drag steering is also available on the game area. The pause menu, audio controls, and HUD are designed to remain usable on mobile.

## Technologies

- HTML5
- CSS
- JavaScript
- HTML Canvas for game rendering
- Web Audio API for synthesized music and sound effects

The project is self-contained in `index.html` and requires no package installation or external assets.

## How to Run

1. Download or clone the project.
2. Open `index.html` in a modern desktop or mobile browser.
3. Select **START GAME**. Audio starts after the game is started and can be adjusted using the audio controls.

Alternatively, serve the project with any static web server. For example, from the project directory:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
