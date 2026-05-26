# Rush Hour — MASM x86 Taxi Game

A classic console-based **"Rush Hour"** taxi driving arcade game implemented in **MASM x86 Assembly** (`Project1/main.asm`) using the **Irvine32** library and Windows multimedia audio APIs (`PlaySoundA` / `winmm.lib` and `Beep`).

## Gameplay & Features

- **20×20 Night-City Grid (`BOARD_SIZE = 20`):** Procedurally populated roads, buildings, trees/obstacles, moving NPC traffic, pedestrians, collectible bonus tokens (`$`), waiting passengers, and highlighted green drop-off zones.
- **Three Game Modes:**
  1. **Career Mode:** Reach **100 points** (`CAREER_WIN_SCORE = 100`) to win.
  2. **Time Attack Mode:** Score as many points as possible within **120 seconds** (`TIME_MODE_LIMIT = 120`).
  3. **Endless Mode:** Open-ended play with no time limit.
- **Selectable Taxis (`TaxiSelection`):**
  - **Red Taxi (`R`):** Base loop delay `10 ms`, `-2` pts on static obstacle hit, `-3` pts on NPC car collision.
  - **Yellow Taxi (`Y`):** Faster base loop delay `5 ms`, `-4` pts on static obstacle hit, `-2` pts on NPC car collision.
  - **Random (`A`):** Randomly assigns Red or Yellow taxi.
- **Dynamic Difficulty Scaling:** Every 2 successful passenger drop-offs reduces loop delay by `1 ms`, progressively increasing traffic pace.
- **Save / Load & Persistent Leaderboard:** Save and resume game state to disk and track the **Top 10 high scores** in `Project1/highscores.txt`.
- **Background Music & Sound Effects:** Asynchronous `.wav`/`.mp3` playback for background music, game start, passenger pickup/drop-off, bonus pickups, pause/resume, crashes, and end-of-game events.

---

## Controls & Scoring

### Controls
| Key | Action |
| :--- | :--- |
| **Arrow Keys** | Move taxi (Up / Down / Left / Right) |
| **Spacebar** | Pick up an adjacent waiting passenger (Manhattan distance = `1`) or complete drop-off at destination |
| **`P`** | Pause / Resume game (while paused: **`S`** saves progress, **`Q`** quits to menu) |
| **`Q`** / **`Esc`** | Return to the Main Menu |

### Scoring Rules
| Event | Points |
| :--- | :---: |
| Successful passenger drop-off | `+10` |
| Collect bonus item (`$`) | `+10` |
| Hit pedestrian | `-5` |
| Hit static obstacle | `-2` (Red) / `-4` (Yellow) |
| Hit NPC car | `-3` (Red) / `-2` (Yellow) |

---

## Repository Structure

```text
Rush-Hour-Taxi-Game-Assembly-/
├── Project1.sln                                     # Visual Studio solution file
├── .gitignore
└── Project1/
    ├── main.asm                                     # Full MASM x86 game source (~3,050 lines)
    ├── Project1.vcxproj                             # MSBuild x86/Win32 MASM project configuration
    ├── Project1.vcxproj.filters                     # Visual Studio solution explorer filters
    ├── highscores.txt                               # Persistent Top-10 leaderboard storage
    ├── merx-market-song-33936.wav                   # Background music loop
    ├── game-start-317318.wav                        # Game start sound effect
    ├── game-bonus-02-294436.wav                     # Bonus/pickup sound effect
    ├── mixkit-game-success-alert-2039.wav           # Drop-off / win alert sound
    └── mixkit-player-select-notification-2037.mp3   # Menu selection sound
```

---

## Prerequisites & Visual Studio Build Guide

### Requirements
- **Windows OS**
- **Visual Studio** (v143 toolset / Visual Studio 2022) with **Desktop development with C++** and **MASM (`masm.props`)** enabled
- **Irvine32 Library** (`Irvine32.inc` and `Irvine32.lib`) plus standard Windows `kernel32.lib` and `winmm.lib`

### Build & Run Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/deepudeepudeepu/Rush-Hour-Taxi-Game-Assembly-.git
   ```
2. Open `Project1.sln` in Visual Studio.
3. Select the **`x86` (`Win32`)** platform configuration (`Debug | Win32` or `Release | Win32`).
4. Verify your **Irvine32** paths under **Project > Properties** (by default `Project1.vcxproj` points MASM include paths to `C:\Irvine` and linker library directories to `C:\Irvine (1)\irvine`; update both if your Irvine32 folder is located elsewhere).
5. Build the solution (**Ctrl + Shift + B**) and run (**Ctrl + F5**) with the working directory set to `Project1/` so `highscores.txt` and the `.wav` audio assets load properly.
