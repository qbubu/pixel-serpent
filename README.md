# Pixel Serpent

A retro arcade snake game in crisp pixel art, all in one self-contained HTML file (Canvas + vanilla JS + Web Audio). Nothing to install and no build step.

**Play:** open `index.html` in any modern browser and enter the password.

The game is password protected: `index.html` contains only an AES-256-GCM encrypted copy of the game (key derived from the password with PBKDF2-SHA256), which is decrypted in the browser when the right password is entered. Ticking "Remember me" remembers the password in that browser.

## Controls

| Action | Keys |
| --- | --- |
| Steer | Arrow keys, WASD, or swipe on touch screens |
| Start / pause / retry | Space, Enter, or tap |
| Mute | M, or the ♫ button |
| Map select screen | Q, the crown in the top-right corner, or **[Q] Maps** |
| New random map | R, or **[R] Randomize objects** |

Up to three turns are buffered, and reverse turns are ignored, so fast double-turns never make you crash into yourself.

## Features

- A map select screen opens first. CLASSIC, RANDOM and FORTRESS are playable now, and the other slots are marked WIP until more maps arrive.
- **FORTRESS** is a purple-brick arena with notched corners and a bulge halfway down each side. You collect cherries, the serpent is drawn as glowing line art whose colour slowly shifts between cyan and violet, and pink motes drift through the air.
- Every start and every resume begins with a 3-2-1 countdown banner. Pausing opens a yellow menu with sound, restart, exit to maps and play buttons.
- Each round switches to fullscreen when it starts. Where the browser doesn't allow that, such as on iPhone, the game fills the whole window instead.

- Original 16x16 pixel-art sprites: a cyan serpent (head with yellow tongue, ribbed body, corners, finned tail), notched brown walls, pillar obstacles and a strawberry.
- Each strawberry adds one segment and one point. The snake moves at one steady speed.
- Chiptune sound effects for eating, turning, starting and game over.
- Your best score and settings are saved in the browser with `localStorage`.
- **CLASSIC** mode uses a symmetric layout of six 2x2 clusters.
- **RANDOM** mode generates a new layout every game, with 0 to 12 mixed 1x1 and 2x2 blocks:
  - blocks never overlap, and never spawn in the safe zone around the snake's start and the path ahead;
  - a flood-fill check rejects any layout that leaves an unreachable area or a dead-end pocket;
  - strawberries only spawn on empty tiles that can be reached.
