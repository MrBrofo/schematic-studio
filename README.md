<p align="center">
  <a href="https://github.com/MrBrofo/schematic-studio/releases/latest"><img src="docs/banner.jpg" alt="Schematic Studio: view, edit and walk through Minecraft schematics on your PC" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/MrBrofo/schematic-studio/releases/latest"><img src="https://img.shields.io/github/v/release/MrBrofo/schematic-studio?label=Download&style=for-the-badge&color=2468d4" alt="Download the newest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20and%2011-2b303a?style=for-the-badge" alt="For Windows 10 and 11">
  <img src="https://img.shields.io/badge/Minecraft-1.7.10%20to%2026.3-2b303a?style=for-the-badge" alt="For Minecraft 1.7.10 to 26.3">
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#install">Install</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#minecraft-versions">Minecraft versions</a> ·
  <a href="https://github.com/MrBrofo/schematic-progress">Progress mod</a>
</p>

A free Windows app for Minecraft schematics. It uses the blocks and textures from your own game, so your modded builds look right too.

## Walk through a build before you build it

Press **G** and you are inside. Jump, sneak, climb, swim, and right-click doors, chests, levers and chairs.

![Walking through the front door of a build in Schematic Studio](docs/walk.webp)

## Build like in creative mode

While you walk, left-click breaks and right-click places. Press **E** for the inventory, with a tab for every mod and a search. Double-tap Space to fly.

![The creative inventory open while walking through a build, on the tab of the Create mod](docs/creative.jpg)

## What it does

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/progress.jpg" alt="A build with the missing blocks lit up"><br><b>See what is left to build</b><br>With the <a href="https://github.com/MrBrofo/schematic-progress">Schematic Progress</a> mod, Studio compares the build with your real world. Green is missing, yellow is the wrong block, red is in the way.</td>
    <td width="50%" valign="top"><img src="docs/materials.jpg" alt="The materials list next to a build"><br><b>Know what to gather</b><br>Every block, or the raw materials behind them, counted in stacks. Search by kind, such as flower, light or chair. Click a name for its recipe and to light it up in the build.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/compare.jpg" alt="Two builds side by side with a slider"><br><b>Compare two builds</b><br>Drag the line to switch between two builds, or between a build and its older saves.</td>
    <td width="50%" valign="top"><img src="docs/light.jpg" alt="A build at night with light numbers on the floors"><br><b>Find the dark spots</b><br>See the build by day or night, with light numbers on every floor where monsters can spawn.</td>
  </tr>
</table>

### Shapes and mirror

Pick two corners and get a roof, stairs, arch, circle, cylinder, dome or sphere, solid or hollow. You see it before you place it. With the mirror on, everything you build on one side also appears on the other.

![A roof being placed on two mirrored houses](docs/shapes.jpg)

### And more

- **Edit it.** Place, break and swap blocks, copy and paste areas, undo and redo.
- **Any schematic.** Opens `.litematic`, `.schem`, `.schematic` and `.nbt`. Saves `.litematic` and `.schem`, or `.schematic` for Minecraft 1.12 and older.
- **Your mods.** Reads the blocks of every mod in your mods folder by itself.
- **All your builds in one place.** Home shows a picture of each one.

![The Home page with all your builds](docs/home.jpg)

## Install

1. You need Windows 10 or 11, and Minecraft started at least once.
2. Download the zip from [the newest release](https://github.com/MrBrofo/schematic-studio/releases/latest) and unzip it where you want to keep it.
3. Open **Schematic Studio.exe** in that folder. Keep it there. Windows may warn you because the app is not signed: choose More info, then Run anyway.
4. For shortcuts, and to open `.litematic` files with a double-click, right-click `app\shortcuts.ps1` and choose Run with PowerShell.

The first start finds your most recently played game folder and reads its mods. To use a different one, change the paths in `config.json`.

## Controls

| Key | What it does |
| --- | --- |
| Drag, right-drag, wheel | Turn, slide, zoom |
| <kbd>F</kbd> | Fly |
| <kbd>G</kbd> | Walk. <kbd>Esc</kbd> leaves |
| <kbd>E</kbd>, <kbd>1</kbd> to <kbd>9</kbd> | While walking: inventory, hotbar |
| <kbd>Ctrl</kbd>, or <kbd>W</kbd> twice | While walking: sprint |
| <kbd>Space</kbd> twice | While walking: fly, or stop flying |
| <kbd>H</kbd> | Shapes |
| <kbd>N</kbd> | Mirror |
| <kbd>V</kbd> <kbd>B</kbd> <kbd>X</kbd> <kbd>R</kbd> <kbd>M</kbd> | Look, place, break, swap, select an area |
| Middle-click | Hold the block you point at |
| <kbd>[</kbd> <kbd>]</kbd> | One layer down or up |
| <kbd>L</kbd> | Show only one layer |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undo |

The full list is in **Help** in the app. **Change keys** there lets you pick your own.

## Let your AI build for you

AI assistants that can run commands on your PC, such as Claude Code or Codex, can make and change builds with Studio. In the app, open **Tools**, choose **Connect your AI**, and paste what it copied into your AI.

It then reads [AGENTS.md](AGENTS.md), which explains everything. It makes normal `.litematic` files with the blocks of your own game, mods included. Rate the builds in the **Teach** tab, so it learns what you like.

## Updates

From version 1.2.0 on, Studio updates itself. It looks for a new release on GitHub when you open it and every half hour while it is open, downloads it, and tells you when it is ready. Press **Update now**, or just open Studio again later. Your builds and settings stay. If a new version doesn't start, the old one comes back by itself.

To turn it off, untick **Update automatically** at the bottom of **Help**. If you have an older version, download the new zip once.

## Share a build

Press **Share**, then paste (Ctrl+V) in Discord or any message. It sends the build as a normal `.litematic` file. The other person downloads it, then double-clicks it, drops it on the window, or copies it and presses Ctrl+V on the Home page.

They need the same mods to see modded blocks.

## Good to know

- Your builds stay on your PC and there is no account. Studio only goes online to ask GitHub for a new version.
- Every save keeps the old version in `backups`.
- Blocks that a mod draws with code are only exact with the Schematic Progress mod. Without it they are a close guess or a plain shape.
- Mobs inside a schematic show as plain boxes.

## Minecraft versions

Made for Minecraft 26.3. Older versions work too, with Forge, NeoForge, Fabric or no mods: Studio reads the blocks from the game and the mods folder you point it at. Tried with 1.7.10, 1.8.9, 1.12.2, 1.13.2 to 1.18.2, 1.20.1 and 1.21.

- Packs for 1.12 and older also need any Minecraft from 1.13 up on the same PC, started once.
- Modded blocks from 1.7.10 and older can't be shown. Those mods have no model files to read.
- `.schematic` can't hold modded blocks. Save old modded builds as `.litematic`.
- A few modded blocks show as a pink or plain cube.
- The Schematic Progress mod itself is for NeoForge 26.3.

## License

Free to use, but not open source. Please share the link to this page, not the files. See [LICENSE](LICENSE) and [THIRD-PARTY.md](THIRD-PARTY.md). Not an official Minecraft product.
