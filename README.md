# Dungeon Quest 3D

[Play in your browser](https://dh1011.github.io/dungeon-quest-3d/)

You have 45 seconds and three shields. String together goblets to raise your multiplier, take a detour for a chest, or grab a corner sword to turn the tables on the monsters.

## Run a booth

Download the repository ZIP and extract it. Keep the assets folder beside index.html and open index.html in a WebGL browser. The game includes its own fonts and renderer and works offline. For a stable local address across sessions, run `python -m http.server 8000 --bind 127.0.0.1` in the extracted folder and open http://127.0.0.1:8000/.

| Action | Control |
| --- | --- |
| Start or play again | Space or the on-screen button |
| Steer | Arrow keys, WASD, swipe, or touch pad |
| Change view | C or the camera button |
| Orbit in Full Arena | Drag across the maze |
| Save a score | Type three initials and press Enter |

A round ends when the timer reaches zero or all three shields break. The board starts with three sample scores and keeps the best five in this browser. If browser storage is blocked, scores last until the page closes. Scores never leave the device.

## Test the handoff

1. Start a round. Collect several goblets, then press C to change views.
2. When the round ends, enter initials and save. Check the highlighted row if the score placed.
3. Press Space. The next run opens in the top-down view with three shields, a fresh maze, and 45 seconds.
4. Finish another run and check the board. Press Space at the initials prompt to skip saving.

## Source and credits

The maze, models, game logic, and Web Audio effects are in [index.html](index.html). The HTML was formatted and inspected with IntelliJ IDEA Community Edition. The [inspection profile](.idea/inspectionProfiles/Booth.xml) includes checks for broken HTML references, duplicate IDs, and form labels.

Game code is available under the [MIT license](LICENSE). Bundled dependencies retain their own licenses.

- [Three.js r128](assets/three-LICENSE.txt) under MIT
- [Cinzel](assets/cinzel-LICENSE.txt) and [Rajdhani](assets/rajdhani-LICENSE.txt) Latin web fonts under the SIL Open Font License 1.1
