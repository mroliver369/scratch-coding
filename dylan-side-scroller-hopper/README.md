# Backyard Grasshopper Hopper 🦗🌿

A side-scrolling endless backyard hopper game built in Scratch 3.0! Click the mouse button repeatedly to keep your grasshopper airborne as a procedurally generated backyard scrolls past.

## 📂 Project File

- **`Backyard Grasshopper Hopper.sb3`** — Complete playable Scratch 3.0 game with custom vector graphics, synthesized sound effects, procedural obstacle & collectible generation, and progressive speed scaling.

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **Left Mouse Click** *(repeatedly)* | Kick hind legs & hop upward into the air |
| **Spacebar** *(repeatedly)* | Alternative key to hop upward |
| **Click / Space on Game Over** | Instantly restart a new run |

*(Holding the mouse button down won't keep you floating—you have to release and click repeatedly for each hop!)*

---

## 🌻 Game Features & How It Works

1. **Grasshopper Physics (`Grasshopper` Sprite)**:
   - Uses a `vel y` vertical velocity variable with constant gravity (`change vel y by -0.68`).
   - Each fresh mouse click (`click ready = 1`) sets `vel y` to `9.5`, switches to the **`Hop`** costume (wings open, hind legs kicked down), and plays a rising chirp sound.
   - Smoothly tilts its body angle (`direction = 90 - vel y * 2.5`) so it noses upward when hopping and noses downward when diving.

2. **Procedural Backyard Generation (`Obstacle` Sprite)**:
   - Every `1.25` to `1.75` seconds (`pick random`), the generator spawns a new clone at the right edge of the screen (`x = 240`).
   - Each clone picks a **random backyard obstacle pair** (`pick random 1 to 3`):
     1. **Vines & Reeds** — Hanging tree branch/vines above + giant grass & cattail reeds below.
     2. **Birdhouse & Hose** — Hanging wooden birdhouse above + upright green garden hose & brass nozzle below.
     3. **Lantern & Sunflower** — Hanging garden lantern above + tall yellow sunflower stalk below.
   - Each clone also picks a **random vertical gap height** (`y = pick random -65 to 65`), so every run is completely different!
   - Passing an obstacle adds **`+1` to `Score`**, updates **`High Score`**, and increases **`Scroll Speed`** (`-0.12` faster per obstacle).

3. **Bonus Collectibles (`Dewdrop` Sprite)**:
   - Glowing water dewdrops spawn at random heights (`y = pick random -85 to 105`).
   - Catching a dewdrop in mid-air plays a chime sound and awards **`+2` bonus points**!
