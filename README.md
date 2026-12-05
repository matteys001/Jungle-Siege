# Jungle Siege

A retro 8-bit run-and-gun game that runs in your web browser, with nothing to install.

Fight your way through a jungle at sunset, grab weapon pods, jump the river, and destroy the fortress gate at the end of the stage. The whole game is one file, `index.html`. It has no game engine, no downloads, and no dependencies.

> Jungle Siege is an original fan-made game inspired by classic 8-bit console shooters. It is not affiliated with, or endorsed by, any game publisher.

![Jungle Siege title screen](screenshots/title-screen.png)

---

## Screenshots

| | |
|:---:|:---:|
| ![Running through the jungle with the spread gun](screenshots/jungle-spread-gun.png) | ![Firing the laser at a rifleman and a turret](screenshots/laser-attack.png) |
| **Jungle run:** the spread gun fans out five shots at once | **Laser:** a piercing beam against riflemen and turrets |
| ![Boss fight at the fortress gate](screenshots/boss-gate.png) | ![Mission complete screen](screenshots/mission-complete.png) |
| **Boss fight:** take out both cannons and the red core | **Mission done:** the gate is destroyed and your score is saved |

The full game page in a browser, with the controls below the screen:

![The full Jungle Siege page with game screen and controls](screenshots/full-page.png)

---

## Install and play on your machine

You only need a modern web browser, such as Chrome, Edge, Firefox, or Safari. The game works on Windows, macOS, Linux, and Chromebooks.

### Option 1: Download the ZIP (easiest, no tools needed)

1. Open this repository on GitHub: https://github.com/matteys001/Jungle-Siege
2. Click the green **Code** button.
3. Click **Download ZIP**.
4. Find the ZIP in your **Downloads** folder and extract it:
   - **Windows:** right-click it and choose **Extract All…**, then click **Extract**.
   - **macOS:** double-click it.
   - **Linux:** right-click it and choose **Extract Here**.
5. Open the extracted folder `Jungle-Siege-main`.
6. Double-click **`index.html`**. The game opens in your default browser.

If the file opens in a text editor and not in a browser, right-click `index.html` and choose **Open with**, then pick your browser.

### Option 2: Download just the game file

1. In this repository, click **`index.html`**.
2. Click the **Download raw file** button (the down-arrow icon at the top right of the file view).
3. Double-click the downloaded `index.html` to play.

### Option 3: Clone with Git (for developers)

```bash
git clone https://github.com/matteys001/Jungle-Siege.git
cd Jungle-Siege
```

Then open `index.html` in your browser:

| System  | Command                  |
|---------|--------------------------|
| Windows | `start index.html`       |
| macOS   | `open index.html`        |
| Linux   | `xdg-open index.html`    |

If you'd like, you can serve it from a small local web server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000 in your browser.

### Playing offline

The game runs fully offline. With internet, it loads a pixel font from Google Fonts. Without internet, it falls back to a built-in font and plays exactly the same.

---

## How to play

Click the game screen once so it can hear your keyboard, then press **Enter** to start.

### Keyboard controls

| Action                        | Keys                          |
|-------------------------------|-------------------------------|
| Run left / right              | `←` `→` or `A` `D`            |
| Aim up / aim down / crouch    | `↑` `↓` or `W` `S`            |
| Jump                          | `Z`, `K`, or `Space`          |
| Fire (hold for auto-fire)     | `X` or `J`                    |
| Drop down from a ledge        | `↓` + Jump                    |
| Start / Pause / Resume        | `Enter` (or `P` to pause)     |

**Aiming:** hold **up + forward** to shoot diagonally up, and **down + forward** to shoot diagonally down. Hold **down** while standing still to lie flat and dodge bullets. Hold **down** in mid-air to shoot straight down.

### Phone and tablet controls

On touch screens, a control pad appears under the game:

- **Left circle:** slide your thumb to move and aim in 8 directions.
- **Jump** and **Fire** buttons on the right.
- Tap the game screen to start.

### Weapons

Shoot the flying silver pods to make them drop a gold medal. Run over the medal to pick it up.

| Medal | Weapon         | What it does                                   |
|-------|----------------|------------------------------------------------|
| **M** | Machine gun    | Fast continuous fire                           |
| **S** | Spread shot    | Five bullets in a fan, the crowd favourite     |
| **L** | Laser          | Powerful beam that pierces through enemies     |
| **R** | Rapid bullets  | Faster bullets and quicker fire for any gun    |

Losing a life resets you to the basic rifle.

### Enemies

- **Runners:** soldiers who charge at you along the ground.
- **Riflemen:** stand on ledges and fire at you.
- **Turrets:** armoured guns that rotate to track you.
- **Fortress gate (boss):** two cannons that lob shells, and a red core. Destroy all three to win.

### Scoring

| Target         | Points |
|----------------|--------|
| Runner         | 100    |
| Rifleman       | 200    |
| Weapon pod     | 300    |
| Turret         | 500    |
| Weapon pickup  | 500    |
| Gate cannon    | 1,000  |
| Gate core      | 5,000  |
| Mission bonus  | 10,000 |

You start with 4 lives. Your high score is saved in your browser.

### Tips

- Falling into the river costs a life, so jump the gaps early.
- Use the ledges to get above riflemen and turrets.
- The spread shot makes the boss much easier.
- Lie flat to duck under straight bullets.

---

## Project structure

```
Jungle-Siege/
├── index.html   # The complete game: HTML, CSS, and JavaScript in one file
├── README.md    # This guide
├── screenshots/ # Images used in this README
└── LICENSE      # MIT License
```

### How it works

- Draws all graphics as pixel art on an HTML5 `<canvas>` (384 × 216, scaled up), with no image files.
- Runs on a fixed 60 FPS game loop, so it plays at the same speed on fast and slow screens.
- Makes sound effects with the Web Audio API, with no audio files.
- Saves your high score in `localStorage`.

### Ideas for contributions

- 2-player co-op on one keyboard
- More stages (waterfall climb, snowfield, alien base)
- Background music
- Gamepad support

Pull requests are welcome.

---

## License

Released under the [MIT License](LICENSE).
