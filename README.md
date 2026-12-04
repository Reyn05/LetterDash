# Letter Dash

Letter Dash is a browser-based, Chrome Dino-inspired runner with a pixel stickman. In Jump Mode, obstacles show the key you need to press. In Word Shooter, type the word on an obstacle to shoot it apart one letter at a time.

Play online: [Letter Dash on GitHub Pages](https://reyn05.github.io/LetterDash/)

## Game modes

### Jump Mode

- Press the letter shown above an obstacle to jump.
- Tap briefly for a short hop, or hold the matching key for a higher jump.
- Special obstacles can require a double jump, a held duck, or a sequence of letters.
- On a phone, use the touch button labeled with the matching letter. It acts like pressing that key.

### Word Shooter

- Type the word displayed on the next obstacle.
- Each correct letter fires a shot and damages the target; finish the word to destroy it.
- If you enter a wrong letter, the current word progress resets.
- On a phone, tap the word-entry field to open the on-screen keyboard.

Words are drawn from a shuffled list, so they do not repeat until the list has cycled through.

## Difficulty and features

- Choose Relaxed or Challenge difficulty. Obstacles get faster and closer together as your score increases.
- Build streaks, earn score bonuses, and reach obstacle-clear milestones.
- Save a best score, toggle sound and dark mode, or pause the game.
- The game layout and touch controls support mobile browsers.

## Development progress

### Week 15 — Core runner and gameplay

- Built the canvas-based runner with a pixel stickman and randomized letter obstacles.
- Added matching-letter jumps, including short taps, higher jumps when holding a key, and the ability to jump before an obstacle is close.
- Added score and best-score tracking, streaks, milestones, and progressive speed and obstacle spacing.
- Added Relaxed and Challenge difficulties, plus double-jump, duck, and letter-sequence obstacles.
- Added pause, sound, and dark-mode options.

### Week 16 — New mode, mobile support, and release

- Added Word Shooter: each correct letter fires a shot, damages the word target, and helps break it apart.
- Expanded the word list and shuffled targets so they do not repeat until the list cycles through.
- Improved the pixel stickman running animation and added responsive mobile sizing and touch controls.
- Prevented the jump control from appearing or triggering in Word Shooter, where players type into the word-entry field.
- Published the game with GitHub Pages and added an automatic deployment workflow.

**Current status:** The game is playable online, with both Jump Mode and Word Shooter available.

## Controls

| Action | Control |
| --- | --- |
| Start or restart | Enter |
| Jump, duck, or enter a sequence | Matching letter key |
| Hold a key for a higher jump or to duck | Hold the matching key |
| Pause in Jump Mode | P key or the Pause button |
| Pause in Word Shooter | Pause button |
| Shoot in Word Shooter | Type the next correct letter in the word-entry field |

## Run locally

Open `index.html` in a modern web browser. The game uses the HTML canvas and does not require installing dependencies or running a server.

## Deployment

The site is deployed with GitHub Pages. The workflow in `.github/workflows/deploy-pages.yml` publishes the static game whenever changes are pushed to the `main` branch.
