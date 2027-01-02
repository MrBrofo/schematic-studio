<p align="center">
  <a href="https://github.com/MrBrofo/schematic-studio/releases/latest"><img src="docs/banner.jpg" alt="Schematic Studio: view, edit and walk through Minecraft schematics on your PC" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/MrBrofo/schematic-studio/releases/latest"><img src="https://img.shields.io/github/v/release/MrBrofo/schematic-studio?label=Download&style=for-the-badge&color=2468d4" alt="Download the newest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20and%2011-2b303a?style=for-the-badge" alt="For Windows 10 and 11">
  <img src="https://img.shields.io/badge/Minecraft-1.7.10%20to%2026.3-2b303a?style=for-the-badge" alt="For Minecraft 1.7.10 to 26.3">
</p>

Schematic Studio opens Minecraft schematics on your PC so you can look at them, edit them and walk around inside before you place a single block. It's free, and it's for Windows.

It reads the blocks and textures straight from your own game. So if you play with mods, your modded builds show up too.

![Walking through the front door of a build in Schematic Studio](docs/walk.webp)

## Walking and building

Press G and you're standing in the build. You can jump, climb, swim, sprint, sit in chairs, and open doors and chests. It's a good way to notice that a hallway is too narrow or a ceiling is too low.

You can also build while you're in there, same as creative mode. Left-click breaks, right-click places, E opens the inventory (every mod gets its own tab), and double-tapping Space lets you fly.

![The creative inventory open while walking through a build, on the tab of the Create mod](docs/creative.jpg)

Roofs and circles are annoying to do by hand, so there's a shape tool for those. Pick two corners and it makes a roof, stairs, arch, circle, cylinder, dome or sphere. You see it before it gets placed. Turn on the mirror and whatever you build on one side shows up on the other side too.

![A roof being placed on two mirrored houses](docs/shapes.jpg)

## Finding blocks

You don't have to know what a block is called. Type `flower` and you get poppies, lilacs and dandelions. `chair`, `light`, `food` and `red` work the same way. In the Materials tab it only looks through blocks that are in your build.

![Searching for flower in the block list](docs/search.jpg)

## Gathering materials

The Materials tab counts every block in stacks, and can break them down to raw materials if you'd rather know how many logs to chop. Click one to see its recipe and where it goes in the build. You can type in how many you already have.

Or let the game count for you. With my [Schematic Progress](https://github.com/MrBrofo/schematic-progress) mod, Studio knows what's in your inventory, your backpack and any chest you pick, and the list only shows what you still have to get.

![The raw materials of a build, showing what the andesite is used for](docs/materials.jpg)

## Seeing what's left

If you build it in survival, get my [Schematic Progress](https://github.com/MrBrofo/schematic-progress) mod too. It checks the schematic against your real world. Missing blocks show up green in Studio, wrong ones yellow, and anything in the way is red.

![A build with the missing blocks lit up](docs/progress.jpg)

## Other things it does

The Home page has all your builds in one place, with a picture of each.

![The Home page with all your builds](docs/home.jpg)

Compare shows two builds with a slider between them, or one build next to an older save of itself.

![Two builds side by side with a slider](docs/compare.jpg)

Switch to night and it puts light numbers on the floors, so you can see where monsters would spawn.

![A build at night with light numbers on the floors](docs/light.jpg)

It opens `.litematic`, `.schem`, `.schematic` and `.nbt` files. It saves `.litematic` and `.schem`, or `.schematic` for 1.12 and older. When you save over a build, the old version goes into the `backups` folder.

To send a build to a friend, press Share and paste it in Discord. They can drop the file on their own Studio window. They need the same mods to see the modded blocks.

## Install

You need Windows 10 or 11, and you have to have started Minecraft at least once.

1. Download the zip from the [latest release](https://github.com/MrBrofo/schematic-studio/releases/latest) and unzip it somewhere you'll keep it.
2. Open **Schematic Studio.exe**. Leave it in its folder, it needs the other files.
3. Windows will probably warn you, because the app isn't signed. Click More info, then Run anyway.

It uses whichever game folder you played last. If it picks the wrong one, change the paths in `config.json`.

If you want shortcuts, and `.litematic` files that open with a double-click, right-click `app\shortcuts.ps1` and choose Run with PowerShell.

Updates install themselves (since 1.2.0). Studio tells you when one is ready and your builds and settings stay put. You can turn that off at the bottom of Help.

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

The rest are under Help in the app. Don't like one? Click Change keys there.

## Using it with an AI

If you use Claude Code, Codex or something else that can run commands on your PC, it can make builds for you. Go to Tools, click Connect your AI, and paste what it copied into your AI. The builds are normal `.litematic` files with blocks from your own game. Rate them in the Teach tab and it reads that before the next one. [AGENTS.md](AGENTS.md) is the guide the AI follows.

## Minecraft versions

I made it for 26.3, so that's where it works best. I've also tried it with 1.7.10, 1.8.9, 1.12.2, 1.13.2 to 1.18.2, 1.20.1 and 1.21, with Forge, NeoForge, Fabric or no mods at all.

Older versions have some limits:

- For 1.12 and older you also need any version from 1.13 up on the same PC, started once.
- Modded blocks from 1.7.10 and older won't show. Those mods don't have model files to read.
- `.schematic` files can't hold modded blocks, so save those builds as `.litematic`.

Even on 26.3 you'll run into a modded block now and then that's just a plain or pink cube. Some mods draw their blocks with code, and Studio can only guess at those unless you have the Schematic Progress mod. Mobs inside a schematic are plain boxes.

## Privacy

There's no account and your builds stay on your PC. The only thing Studio goes online for is checking GitHub for updates.

## License

Free to use, but not open source. If you want to share it, send people the link to this page instead of the files. The details are in [LICENSE](LICENSE), and [THIRD-PARTY.md](THIRD-PARTY.md) lists what other people made.

Not an official Minecraft product.

Something broken? [Open an issue](https://github.com/MrBrofo/schematic-studio/issues) and say which Minecraft version and mods you use.
