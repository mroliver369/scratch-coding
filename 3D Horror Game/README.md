# 3D Horror Game 🔦🪨👾

A first-person 3D raycaster horror game built in Scratch 3.0!

## 📂 Files in This Folder

- **`3D Horror Game.sb3`** — 3D raycaster engine with wall collision, distance fog shading, keyboard + D-pad controls, and **3D AI Horror Entities**.
- **`3D Horror Game (Fixed WASD).sb3`** — Full-featured version with:
  - **Fixed `WASD` Controls**: Walk forward/backward (`W`/`S`) and strafe left/right (`A`/`D`) smoothly along walls.
  - **Mouse-Look Aiming**: Hold **Left-Click** and drag the mouse left/right to turn your camera.
  - **First-Person Slingshot & 3D Flying Rocks**: Hold **Left-Click** to pull back and aim, release **Left-Click** to shoot a 3D rock down the hallway.
  - **3D Horror Entities with Unpredictable AI**: Entities roam the hallways, stalk toward you, sometimes miscalculate and sprint off randomly, and scatter in panic when you shoot near them with your slingshot!

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **`W`** / **Up Arrow** | Walk forward |
| **`S`** / **Down Arrow** | Walk backward |
| **`A`** / **`D`** | Strafe left / right |
| **Left / Right Arrow** | Turn camera left / right |
| **Hold Left-Click + Drag Mouse** | Pull back slingshot & aim camera left/right |
| **Release Left-Click** | Fire slingshot rock forward (scares away nearby entities!) |
| **On-Screen D-Pad** | Touch/click movement buttons (bottom-right corner) |

---

## 🧠 How the 3D Engine & Entity AI Work

1. **2D Map & Collision (`Player` & `Level`)**:
   - The map (`Level`) and player movement happen in 2D with `ghost` effect set to `100` (invisible).
   - Wall sliding splits X and Y movement (`try move dx dy`) so you slide smoothly along walls instead of getting stuck.
2. **Raycasting & Line-of-Sight Entity Detection (`Raycaster`)**:
   - Casts `480 / RES` rays across your field of view (`FOV = 60°`) until touching either `Level` or `Entities`.
   - Because rays stop at walls (`Level`) first, entities behind walls are **automatically occluded (hidden)**!
   - When a ray hits `Entities`, it draws a crimson 3D slice and records `entity visible = 1`, `entity screen x = x`, and `entity dist = distance`.
3. **Entity AI (`Entities` & `Monster 3D` Sprites)**:
   - Spawns 3 entities across different hallways (`(85, 5)`, `(-85, -35)`, and `(20, -125)`).
   - **Stalk Mode (`ai mode = 0`, 65% chance)**: Points toward `Player` and walks steadily toward you (`1.0` step/frame) using the **`Stalking`** 3D costume.
   - **Miscalculate & Run Off Mode (`ai mode = 1`, 35% chance)**: Tries to aim at `Player`, miscalculates its angle by `-135°` to `+135°`, switches to the **`Erratic Run`** costume (flailing arms & wild eyes), and sprints off randomly (`1.8` steps/frame)!
   - **Wall Bounce & Slingshot Scare**: If an entity bumps into a wall (`Level`) or you fire the slingshot nearby, it turns away at a random angle and sprints off!
