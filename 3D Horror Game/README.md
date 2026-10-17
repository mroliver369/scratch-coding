# 3D Horror Game 🔦🪨

A first-person 3D raycaster game built in Scratch 3.0!

## 📂 Files in This Folder

- **`3D Horror Game.sb3`** — The original 3D raycaster engine with 2D wall collision, fisheye correction, distance fog shading, and keyboard + on-screen D-pad controls.
- **`3D Horror Game (Fixed WASD).sb3`** — Enhanced version with:
  - **Fixed `WASD` Controls**: Walk forward/backward (`W`/`S`) and strafe left/right (`A`/`D`) smoothly along walls.
  - **Mouse-Look Aiming**: Hold **Left-Click** and drag the mouse left/right to turn your camera.
  - **First-Person Slingshot & 3D Flying Rocks**:
    - Hold **Left-Click** to pull back the slingshot elastic band with a stone loaded in the pouch.
    - Drag the mouse left/right while holding to aim with the crosshair.
    - Release **Left-Click** to snap the slingshot and launch a 3D rock down the hallway that shrinks with perspective until it hits a wall!

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **`W`** / **Up Arrow** | Walk forward |
| **`S`** / **Down Arrow** | Walk backward |
| **`A`** / **`D`** | Strafe left / right |
| **Left / Right Arrow** | Turn camera left / right |
| **Hold Left-Click + Drag Mouse** | Pull back slingshot & aim camera left/right |
| **Release Left-Click** | Fire slingshot rock forward into the 3D world |
| **On-Screen D-Pad** | Touch/click movement buttons (bottom-right corner) |

---

## 🧠 How the 3D Engine Works

1. **2D Map & Collision (`Player` & `Level`)**:
   - The map (`Level`) and player movement happen in 2D with `ghost` effect set to `100` (invisible).
   - Wall sliding splits X and Y movement (`try move dx dy`) so you slide smoothly along walls instead of getting stuck.
2. **Raycasting (`Raycaster`)**:
   - Casts `480 / RES` rays across your field of view (`FOV = 60°`).
   - Uses cosine correction (`distance * cos(ray_angle - camera_dir)`) so walls look flat instead of curved like a fisheye lens.
   - Draws vertical Pen slices with `height = 4000 / distance` and darkens walls farther away (`brightness = 120 - distance / 1.5`).
   - Records `center distance` for the middle ray so 3D projectiles know how far away the wall in front of your crosshair is.
3. **3D Projectiles (`Slingshot` & `Rock`)**:
   - The `Rock` sprite steps `rock dist` forward each frame and scales its screen size (`1500 / rock dist`) and height (`-1100 / rock dist`) until `rock dist > target dist`, where it triggers a wall splat!
