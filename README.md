# The Perfect Guess (TPG) v5.2

**A story-driven, roast-filled number guessing game built solo in Python and Pygame.**

[Play on itch.io](https://drdev1123.itch.io/the-perfect-guess) · [Watch the trailer](https://youtu.be/wmpNIwv5Z0A)

It began as a small command-line exercise while I was learning Python. It grew into a full game with its own pixel art, music, voice lines, a host named Kate and a story hiding underneath. I made the code, art, music and writing myself.

## The game

The goal is simple: find the secret number. Kate reacts to how well (or badly) you do it, and she does not hold back.

| Mode | The challenge |
|---|---|
| **Normal** | Classic higher-or-lower. Choose Easy (1–100), Medium (1–500), Hard (1–1000) or your own range. |
| **Timebound** | The same hunt against a countdown of 10, 20, 30 or 40 seconds, with custom timers for custom ranges. |
| **Gaslight** | Kate sometimes lies. Decide which hints you can trust. |
| **???** | You'll have to earn this one. |

## The Customs Update (v5.2)

You decide how hard the hunt is.

- **Your own range:** in Normal and Timebound modes, pick the lowest and highest numbers the secret can fall between.
- **Your own timer:** when playing a custom range in Timebound, you can also set the countdown in seconds.
- **Edge cases with personality:** negative numbers and non-numbers are rejected, and a reversed range gets its own response instead of a crash.

Custom games show your range and attempts at the end, and don't count towards high scores.

## The Aftermath: endings that stick

Endgame is a one-time event. Win or lose, you don't get to replay it, and losing changes the game for good.

<details>
<summary><strong>Spoiler: what happens if you fail</strong></summary>

<br>

You lose Kate, permanently.

- The game closes after the final scene.
- The next time you open it, you're met with a one-time screen: *The Aftermath*.
- Kate is gone from Normal, Timebound and Gaslight modes, along with her roasts, reactions and rematch taunts.
- Jokingo takes her place in a different voice, with a plain dialogue box and no character on screen.

Restarting the game doesn't bring her back, because the outcome is saved to disk.

</details>

## Features

- Spoken dialogue through text-to-speech, plus recorded voice lines for key story moments
- Reactions that change with your performance and input, including invalid or negative numbers
- Hand-made pixel art with animated backgrounds, custom buttons and screen transitions
- Original soundtrack that shifts with the mode, including when Timebound reaches its last 10 seconds
- Best scores saved per difficulty in Normal and Gaslight modes
- Progress that persists between sessions, so the game remembers what you've done

## Built with

| Tool | Role |
|---|---|
| Python 3 | Game logic and state |
| Pygame | Rendering, input, animation and audio |
| pyttsx3 | Text-to-speech for in-game dialogue |
| `threading` | Countdown timer and music playback |
| Plain text files | Saving scores and story progress |
| Aseprite | Pixel art |
| BeepBox | Music |
| pydub | Editing audio assets |
| PyInstaller | Packaging the Windows build (`--onedir`) |

## Project structure

```
The Perfect Guess Game/
├── TPG 4.0/          # Earlier terminal version
└── TPG 5.0/          # Current Pygame version
    ├── main.py       # Entry point and menus
    ├── modes/        # Logic, dialogue and high scores for each mode
    ├── audio/        # Music, sound effects and voice lines
    ├── UI/           # Pixel art, fonts and button components
    ├── data/         # Shared prompts and saved state
    └── game_icon/    # Window and taskbar icons
```

## Play it

### Windows build

Download it from [itch.io](https://drdev1123.itch.io/the-perfect-guess) or the repository's Releases tab.

Windows may show a "Windows protected your PC" warning on first launch because the executable isn't signed with a verified certificate. If you trust the download, select **More info**, then **Run anyway**.

### Run from source

The game is designed for Windows and runs full screen.

```bash
git clone https://github.com/adityapawar1123/The-Perfect-Guess-Game--Python-Project.git
cd "The-Perfect-Guess-Game--Python-Project/The Perfect Guess Game/TPG 5.0"
pip install pygame pyttsx3
python main.py
```

To start the story over, follow the reset values in [`new_game.txt`](new_game.txt). It contains mild spoilers.

## Version history

| Version | Milestone |
|---|---|
| 1.0 | Command-line original |
| 2.0 | Voice |
| 3.0 | Expanded roasts |
| 4.0 | Timebound, Gaslight and Endgame modes |
| 5.0 | Pygame interface overhaul |
| 5.1 | The Aftermath Update: permanent consequences for the Endgame |
| 5.2 | The Customs Update: custom ranges and timers, plus final polish |

Versions 1.0 to 3.0 are in my [Mini-Projects](https://github.com/adityapawar1123/Mini-Projects) repository.

## Why I made this

This was my first real project, and I'm proud that I didn't quit. It taught me that finishing something is its own skill: building the art, sound, writing and code, then packaging it so other people can play.

If you're a developer or a gamer with an idea of your own, keep building.

*Kate would be proud. Probably.*

## Feedback

Found a bug or have a suggestion? Open an issue here, or message me on Instagram: [@aditya_pawar1123](https://instagram.com/aditya_pawar1123).

## License

MIT

**Aditya Pawar (Dr. Dev)**
