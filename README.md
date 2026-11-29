# Falling

A vertical climbing game: start on the jungle floor and climb a tower of floating
platforms 2000 m into the sky, through ten strange worlds. There is no safety net.
One bad jump can send you all the way back down, so take your time and don't look down.

## Download and play

1. Go to the **[latest release](../../releases/latest)** and download **Falling-windows.zip**.
2. Unzip it anywhere, for example on your Desktop.
3. Double-click **Falling.exe**.
   - Windows may show *"Windows protected your PC"*, because the game isn't signed.
     Click **More info**, then **Run anyway**.
4. The first start takes a little longer while your graphics card prepares its shaders.

**You need:** Windows 10 or 11 (64-bit), a graphics card with Vulkan support (a GTX 1060,
RX 580 or better runs it well), and about 1 GB of free disk space.

## Controls

| Key | Action |
|---|---|
| W A S D | Move |
| Mouse | Look around |
| Space | Jump (hold it to jump higher) |
| Shift | Sprint |
| Mouse wheel | Zoom the camera in and out |
| Esc | Pause menu (options, restart, quit) |
| R | Go back to your last checkpoint (after a fall) |
| M | Turn the jungle sounds on and off |
| F11 | Fullscreen |

**Ledges:** jump at a wall and you grab its edge. Press **Space** or **W** to climb up, or
**S** to let go. Low edges you just pull yourself onto.

**Checkpoints:** some zones begin on a platform with a big red button. Step on it to save a
checkpoint. If you fall, press **R** (or use *Restart from checkpoint* in the menu).

## The climb

| Height | Zone |
|---|---|
| 0 to 185 m | **The Jungle**: giant trees, ruins, rope bridges, bamboo |
| 185 to 385 m | **The Toy Box**: giant building bricks, slides, rolling balls, swinging hammers, spinners |
| 385 to 585 m | **Clown Circus**: a human cannon, jack-in-the-box clowns, pie catapults, balloon platforms |
| 585 to 785 m | **Fruit Paradise**: giant fruit, banana slides that throw you, grapes that drop, juicers |
| 785 to 985 m | **Broken Lunapark**: an abandoned fun-fair still turning: an octopus ride, a pirate ship, a drop tower |
| 985 to 1185 m | **Construction Site**: turning beams, rolling pipes, crane hooks, collapsing scaffolds |
| 1185 to 1385 m | **The Junkyard**: wrecked cars, a magnet crane, a car press, a shredder |
| 1385 to 1585 m | **Sweets & Cakes**: melting chocolate, bouncing jelly, sticky caramel, a chocolate river |
| 1585 to 1785 m | **Flower Falls**: waterfalls, nodding sunflowers, closing tulips, dandelion puffs that carry you |
| 1785 to 2000 m | **The Dark Forest**: a dead forest at night, where only the floating lights show you the way |

Something is waiting for you at the top.

## Saves

Your progress is saved automatically (Esc menu, then *Continue*). Save files live in
`%APPDATA%\Godot\app_userdata\Falling`. Delete that folder to start completely fresh.

## Feedback and bugs

Found a bug, got stuck, or think a part is unfair? Open an **[Issue](../../issues)** and include:

- the height (top-left corner) and what you were doing,
- a screenshot if you can (Windows + Shift + S).

## Credits

- Textures, HDRI skies and many scanned models: [Poly Haven](https://polyhaven.com) (CC0).
- Character animations: [Mixamo](https://www.mixamo.com) (Adobe).
- Music and sound effects: original, made for this game.
- Wrecked cars, sweets, flowers and dark-forest models: free models from
  [Sketchfab](https://sketchfab.com) under CC BY 4.0. Every author is listed in
  **CREDITS.md** inside the download.
