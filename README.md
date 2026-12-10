# Best Minecraft Circle Generators (2026)

> Maintained by the author of [minecraftcirclegenerator.im](https://minecraftcirclegenerator.im/). Our own tool is listed first because we made it. Every other tool here was opened and tried by hand on December 10, 2026. Shapes, largest size, export options and cost come from each tool's own page, or from typing in a size until the tool stopped growing.

A Minecraft circle generator turns a diameter into a block-by-block pattern. You can then build round towers, walls, floors, domes and arenas without guessing where each block goes. This list covers tools that run in a web browser. WorldEdit, which places shapes inside the game, is covered at the end.

## At a glance

| Tool | Shapes | Largest size | Export | Cost |
|---|---|---|---|---|
| [Minecraft Circle Generator](https://minecraftcirclegenerator.im/) | Circle, oval, sphere, dome | 256 blocks | PNG, TXT | Free, no sign-up |
| [Plotz](https://www.plotz.co.uk/) | Sphere, ellipsoid, torus, ellipse | 256 blocks | None (on-screen view) | Free |
| [Donat Studios Pixel Circle Generator](https://donatstudios.com/PixelCircleGenerator) | Circle, oval | Still drawing at 1,000 × 1,000 | PNG, SVG | Free to use, open source (MIT) |
| [Mcgic Circle Generator](https://www.mcgic.com/circle-generator/) | Circle, ellipse, sphere layers | 512 × 512 | PNG, SVG, JSON, schematic | Free to use, no login |
| [BlockBlend](https://blockblend.app/circle) | Circle, sphere, dome, cylinder | Radius 128 (257 blocks across) | WorldEdit command, ASCII blueprint, JSON | Free |
| [MineCircles](https://www.minecircles.com/) | Circle, oval, star | 256 blocks | PNG | Free |
| [Nodecraft Circle Generator](https://nodecraft.com/tools/minecraft/circle-generator) | Circle, oval, sphere, dome, cylinder | 256 blocks | .schem | Free to use |
| [ZAP-Hosting Circle Generator](https://zap-hosting.com/en/tools/minecraft/circle-generator) | Circle, oval, sphere | 128 blocks | PNG, /fill commands, text pattern | Free, no sign-up |
| [Godlike.Host Circle Generator](https://godlike.host/minecraft-circle-generator/) | Circle, ellipse, sphere, dome, cylinder | 201 blocks (radius 100) | PNG, .schem | Free to use |

## Which one fits your build

- **Building by hand in survival, row by row:**
  - [Minecraft Circle Generator](https://minecraftcirclegenerator.im/): a written plan for every row, with a tick box on each.
  - Mcgic: Builder Mode.
  - MineCircles: Interactive Mode, a checklist you click through.
- **Pasting the shape with WorldEdit or Litematica:**
  - .schem or schematic files: Mcgic, Nodecraft, Godlike.Host.
  - Ready-made WorldEdit commands: BlockBlend.
  - `/fill` commands: ZAP-Hosting.
- **Spheres and domes, one layer at a time:** Minecraft Circle Generator, Plotz, BlockBlend, ZAP-Hosting. Mcgic steps through sphere slices.
- **Very large flat circles:** Donat Studios was still drawing at 1,000 × 1,000. Mcgic goes up to 512 × 512.

## The tools

### 1. Minecraft Circle Generator (minecraftcirclegenerator.im)

[minecraftcirclegenerator.im](https://minecraftcirclegenerator.im/)

- **Shapes:**
  - Circles from 1 to 256 blocks.
  - Ovals with width and height each from 1 to 256.
  - Spheres and domes on their own pages: [sphere generator](https://minecraftcirclegenerator.im/sphere-generator) and [dome generator](https://minecraftcirclegenerator.im/dome-generator).
- **Styles:**
  - Outline: one block wide.
  - Filled: a solid disc.
  - Thick wall: the wall grows inward, up to half the shorter side.
- **Downloads:** a high-resolution PNG and a TXT file. The TXT has the row plan with `[ ]` tick boxes and a `#` pattern.
- **Cost:** free, no sign-up. Everything runs in your browser and nothing you enter is uploaded.

**What's different:**
- **A written plan for every row.** The plan lists each row of the pattern as a line you can follow, for example `Row 1 · cols 8–14 · 7`.
- **A tick box on every row.** Ticked rows fade on the grid, and a counter shows rows done and blocks placed.
- **Ticks are saved.** They stay in your browser, so you can close the page and pick up where you left off.
- **Spheres and domes work the same way, by layer.** You tick off each finished layer. A 3D preview shows the layers below and above the one you are on.

**Also on the site:**
- A chart of 15 common circle sizes with block counts.
- A step-by-step guide: [how to make a circle in Minecraft](https://minecraftcirclegenerator.im/how-to-make-a-circle-in-minecraft).

### 2. Plotz

[plotz.co.uk](https://www.plotz.co.uk/)

A free HTML5 modeller for Minecraft.

- **Shapes:** spheres, ellipsoids, tori and flat ellipses, each up to 256 blocks across. It also has ready-made models: an observatory, a wizard tower, a lighthouse and a giant snowman.
- **Views:** switch between 2D and 3D. A slider picks the layer you are building. The 2D view counts the edge blocks on each curve.

Good for spheres and other curved 3D builds.

### 3. Donat Studios Pixel Circle Generator

[donatstudios.com/PixelCircleGenerator](https://donatstudios.com/PixelCircleGenerator)

Online since May 2012. The source code is on GitHub at [donatj/Circle-Generator](https://github.com/donatj/Circle-Generator) under the MIT license.

- **Shapes:** set a width and a height for an oval, or tick Force Circle. Borders can be thick, thin or filled.
- **Counts:** total blocks, stacks of 64 and stacks of 16.
- **Downloads:** PNG and SVG.
- **Size:** it was still drawing when we entered 1,000 × 1,000.

Good for quick flat circles and ovals.

### 4. Mcgic Circle Generator

[mcgic.com/circle-generator](https://www.mcgic.com/circle-generator/)

- **Shapes:** circles, ellipses and sphere slices, from 1 to 512 blocks wide.
- **Styles:** outline, filled, or thick outline (1 to 12 blocks).
- **Views:** an interactive 3D view (marked beta) and a Builder Mode that steps through the blocks.
- **Downloads:** PNG, SVG, JSON or schematic. It can also copy coordinates.
- **Cost:** free to use, no login.

Good for very large circles and for pasting a schematic.

### 5. BlockBlend

[blockblend.app/circle](https://blockblend.app/circle)

- **Shapes:** circles, spheres, domes and cylinders, filled or hollow.
- **Size:** set it by radius, diameter or width. The largest radius, 128, makes a shape 257 blocks across.
- **Views and counts:** 2D and 3D views, the total block count, the bounding box and a per-layer breakdown.
- **Export:** the matching WorldEdit command (`//sphere`, `//hsphere`, `//cyl` or `//hcyl`), a layer-by-layer ASCII blueprint, and JSON.

Good if you build with WorldEdit.

### 6. MineCircles

[minecircles.com](https://www.minecircles.com/)

- **Shapes:** circles, ovals and stars from 4 to 256 blocks.
- **Options:**
  - Filled shapes, or an outline 1 to 5 blocks thick.
  - A Force Odd Center option.
  - Guide lines every 5 or 10 blocks.
- **Presets:** six, from a 15 × 15 Lighthouse to a 65 × 65 Mega Dome.
- **Interactive Mode:** a checklist for building in survival. Your clicks are saved in the browser.
- **Counts and downloads:** block and stack counts, and a PNG download.

Good for quick outlines with a click-off checklist.

### 7. Nodecraft Circle Generator

[nodecraft.com/tools/minecraft/circle-generator](https://nodecraft.com/tools/minecraft/circle-generator)

- **Shapes:** circles and ovals (width and length up to 256), spheres, domes and cylinders.
- **Options:** set the wall thickness, pick a block, and explore the shape in 3D.
- **Download:** a .schem file you can paste with WorldEdit, or load in recent versions of Litematica. Their FAQ says it works on Java Edition 1.13 and later.

Good for pasting a schematic.

### 8. ZAP-Hosting Circle Generator

[zap-hosting.com/en/tools/minecraft/circle-generator](https://zap-hosting.com/en/tools/minecraft/circle-generator)

- **Shapes:** circles and ovals from 1 to 128 blocks, outline or filled, plus a sphere mode that shows the shape layer by layer.
- **Counts:** total blocks, radius and circumference.
- **Export:** ready-to-paste `/fill` commands for a block you choose, a text pattern, or a PNG.
- **Cost:** free, no sign-up.

Good if you can run commands in your world.

### 9. Godlike.Host Circle Generator

[godlike.host/minecraft-circle-generator](https://godlike.host/minecraft-circle-generator/)

- **Shapes:** circles, ellipses, spheres, domes and cylinders in 2D or 3D. The radius goes up to 100, which is 201 blocks across.
- **Editing:** paint and erase tools, mirror symmetry, and a quarter view.
- **Downloads:** PNG and .schem.

Good for editing a circle by hand before you build it.

## Placing shapes in the game with WorldEdit

If you play with the [WorldEdit](https://enginehub.org/worldedit) mod or plugin, you may not need a pattern at all:

- `//cyl` places a filled cylinder and `//hcyl` a hollow one. With a height of 1, either makes a flat circle.
- `//sphere` places a filled sphere and `//hsphere` a hollow one.

The .schem files and WorldEdit commands from the tools above are for the same setup.

## How this list was checked

- Each tool was opened in a desktop browser on December 10, 2026.
- **Largest size:** taken from the tool's own page where it states one (Plotz, Mcgic, MineCircles, ZAP-Hosting). For the others, we read the largest value the size control allows, or kept entering bigger sizes until the tool stopped growing.
- **Cost:** "Free" means the tool says so on its page. "Free to use" means we made shapes without signing in or paying.

## Corrections and additions

Tools change. If something here is out of date, or you made a circle generator that belongs on this list, open an issue with a link.

---

Minecraft is a trademark of Mojang AB. This list is not approved by or associated with Mojang or Microsoft. Other tool names belong to their owners.
