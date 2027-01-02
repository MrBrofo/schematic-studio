# Schematic Studio: guide for AI assistants

Schematic Studio is a Windows app that shows and edits Minecraft schematics. This folder also holds a small kit, so you can make builds with code. They come out as `.litematic` files that open in Studio and in Litematica.

You need to be able to run commands and write files on this PC. If you can't, say so: you can't connect to Studio from a plain web chat.

## When someone asks you to connect

1. Work from this folder. In the downloaded app, Node.js comes along: write `app\node.exe` where this guide says `node`.
2. Run `node kit/kit.mjs brief`. It lists the mods in their game and everything they have taught you so far. The first run can take a minute, because it reads the game.
3. If it can't find Minecraft, ask where it is installed and correct the paths in `config.json`.
4. Tell them it works, and ask what they want to build: how big, what it is for, and which style and blocks they like.

## Making a build

Write a script in `builds/` and run it with `node builds/<name>.mjs`:

```js
import { start } from '../kit/kit.mjs';
const K = start('Small hut', 9, 7, 9);                   // name, X (west to east), Y (up), Z (north to south)
K.fill(0, 0, 0, 8, 0, 8, 'stone_bricks');
K.walls(1, 1, 1, 7, 3, 7, [['spruce_planks', 4], ['stripped_spruce_wood', 1]]);
K.fill(0, 4, 0, 8, 4, 8, 'spruce_slab[type=bottom]');
K.door(4, 1, 1, 'spruce_door', 'south');
K.fill(3, 2, 7, 5, 2, 7, 'glass_pane');
K.set(2, 1, 6, 'crafting_table').set(3, 1, 6, 'chest[facing=north]').bed(6, 1, 5, 'red_bed', 'south');
K.set(4, 3, 4, 'lantern[hanging=true]');
K.room('Hut', 2, 1, 2, 6, 3, 6);
await K.finish();                                        // connects, checks and saves
```

Places start at 0. North is toward lower Z, east toward higher X.

| Call | What it does |
| --- | --- |
| `set(x, y, z, block)` | One block |
| `fill(x0, y0, z0, x1, y1, z1, block)` | A full box |
| `walls(x0, y0, z0, x1, y1, z1, block)` | The four sides of a box |
| `line([x, y, z], [x, y, z], block)` | A straight line |
| `disc(x, y, z, radius, block, hollow)` | A flat circle |
| `door(x, y, z, block, facing, hinge)` | Both halves of a door |
| `bed(x, y, z, block, facing)` | A bed. The place is its foot, the head goes toward `facing` |
| `copy(x0, y0, z0, x1, y1, z1)`, `paste(copy, x, y, z, { turns, flip })` | Repeat a part, turned or mirrored |
| `symmetric()` | Makes the east half a mirror of the west half |
| `get(x, y, z)`, `id(x, y, z)` | What is there now |
| `room(name, x0, y0, z0, x1, y1, z1)` | Names a room, so the check tells what is in it |
| `ent(id, x, y, z, look)`, `frame(x, y, z, look, item)` | A mob or armor stand, an item frame |

- **Blocks** use the game's names, such as `oak_stairs[facing=north,half=top]`. Modded ones need the mod in front: `create:brass_casing`. A wrong name stops the script and suggests close ones.
- A block can also be a list with weights for a random mix, or a function `(x, y, z) => block` that returns null to skip a place.
- Fences, walls, panes and stair corners connect by themselves in `finish()`.
- `air` means "break what is there". Use `structure_void` for places the builder should leave alone.

`finish()` refuses to save a build with mistakes, such as a torch that would pop off, a floating piece, or a dark floor where monsters spawn. Fix each line marked `FIX`. If one is on purpose, pass `{ allow: ['part of the message'] }`. The file goes into `library`. `{ toGame: true }` also puts it in the game's schematics folder, so ask before using that.

## Changing a build that exists

```js
import { start, load } from '../kit/kit.mjs';
const K = start('Small hut 2', await load('library/Small hut.litematic'));
K.fill(0, 0, 0, 8, 0, 8, 'mossy_stone_bricks');      // a new floor
await K.finish();
```

Give it a new name, so their own file stays as it was. Only use the old name if they ask for that.

## Other commands

- `node kit/kit.mjs find <words>` searches every block, mods included.
- `node kit/kit.mjs show "<file>" 0,1,2` prints floor plans of those layers, counted from 0.
- `node kit/kit.mjs check "<file>"` checks any schematic.

## Look at it, then show it

- Open it in the app for them: `& "app\Schematic Studio.exe" "library\<file>"` in PowerShell.
- To see it yourself, you need a browser tool. Start `node server.mjs` in the background, unless Studio is already open, and go to the address that `finish()` prints. In that page, `studio.view('front')` turns the camera (also `back`, `left`, `right`, `iso`, `top`), `studio.setTime(0 to 24)` sets the time of day and `studio.cut(1, low, high)` shows only some layers. Wait a few seconds before a screenshot.
- Without a browser tool, use `show`, and ask them how it looks.

## Learning what they like

They can rate a build and leave notes on blocks in Studio's **Teach** tab. `brief` prints all of it, with the blocks they changed by hand. Run it before every new build.

Keep what you learn in the `training` folder. It stays on their PC, and app updates leave it alone.

- `training/RULES.md`: what they like and don't like, in their words. Add to it when they correct you.
- `training/checks.mjs`: optional checks of their own. It exports a function that gets `{ b, B, notes, share, ... }` and adds lines to `notes`.

## Leave alone

Don't change the app's own files, and don't delete or overwrite anything in `library`, `backups` or the game folder unless they ask.
