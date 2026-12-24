Each page has its own limits at the end. These are the ones to know before you start.

## Which game

| Game | Read | Make mods |
|---|---|---|
| Xbox Series 1.0.2.1 | Yes | Yes |
| PS5 01.002.001 | Yes, archives and textures | No |
| PC | There's no PC version yet | |

For the PS5 version, add `--exe` with its decrypted `eboot.bin`. A few of its textures use a layout that hasn't been tried.

A newer Xbox build should open too, because vicerpf looks for the keys by their shape and not at a fixed address. That hasn't been tried.

vicerpf doesn't come with any game files. You need your own copy.

## Mods

- The game needs [the mod loader](The-mod-loader) to use a mod.
- Story mode only.

## What you can change

| Kind of file | Limit |
|---|---|
| Any resource with graphics data in it | The new contents need the same length, unless you give it a whole resource file with its header |
| Text tables | Under 32 MiB |
| [Textures in a store](Textures) | Flat pictures only, in their own size or a size the store already has. A store stays under 4 GiB and 65,535 textures. |
| [Data files](Data-files) | You can change values, and add or take out items. You can't change what an item points at. Since 0.10.0, you can change a text it points at, to any length. |
| [Models](Models) | They come back from glTF into the model you exported |

- In an older kind of data file you can change values, but not add items.
- Some values show as hex, because their type isn't known. You can still change them.
- Cube maps, texture arrays and volumes convert out, but don't come back in.
- vicerpf writes a store's textures with zlib, not with the Xbox's own BCPack. The game reads both.

[`vicerpf mod check`](How-a-mod-is-laid-out) shows most of these before anything is written.

## Mods from GTA V

- Weapons and scripts don't convert. [What converts](GTA-5-mods-in-GTA-6-what-converts-what-doesn-t) has the whole list.
- One converted map can be in the game at a time.
- The game has room for 23 more cars.

## What you can look at

- Clothes on a person you put together show in stand-in colours, not the ones the game mixes for them. Skin can differ between the head and the hands.
- Of the 357,115 textures in the stores, one doesn't convert. Eight volume textures in dictionaries don't either.
- `verify` doesn't check the small hash each file carries. The game doesn't check it either.

[Tested in the game](Tested-in-the-game) lists what has been seen working, and what hasn't been tried.
