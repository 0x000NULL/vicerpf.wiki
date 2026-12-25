Each command of vicerpf with all its options, as `--help` gives them, and the page that shows how to use it.

## Options every command takes

| Option | What it does |
|---|---|
| `--exe <EXE>` | The game executable the keys are read from (default: the game's executable above the archive). |
| `--names <NAMES>` | The name list (default: `VICERPF_NAMES`, else names.txt in the vicerpf data folder). |
| `--json` | Output JSON: one object per line for lists, one object for summaries. |
| `--layer <LAYER>` | The layer the game runs under, for the default mods folder: victory (the default), larp, darner or vodka [possible values: victory, larp, darner, vodka]. |

## `vicerpf info`

Header and table-of-contents summary of an archive.

Since 0.1.0. How to use it: [Look inside the archives](Look-inside-the-archives#the-commands).

```
vicerpf info [OPTIONS] <PATH>
```

## `vicerpf ls`

List the entries of an archive.

Since 0.1.0. How to use it: [Look inside the archives](Look-inside-the-archives#the-commands).

```
vicerpf ls [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `-r, --recursive` | Also list inside nested archives. |
| `-l, --long` | Sizes, location and how each entry is stored. |

## `vicerpf convert`

Convert entries to formats other tools read: PSIN and RBF0 files (menu and HUD layouts) and other PSO resources to XML, text tables to JSON, textures to PNG/DDS (also loose .ttpf stores), AWC audio to Ogg Opus (PCM sounds and impulse responses to WAV, XMA2 sounds to XMA), models to glTF, menus to SWF.

Since 0.2.0. How to use it: [Convert files](Convert-files#convert-files).

```
vicerpf convert [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | An entry, or an archive (all its entries). |
| `-o, --out <OUT>` | [default: out]. |
| `-r, --recursive` | Also inside nested archives. |
| `--dds` | Write each texture as DDS, with all its levels, instead of PNG (a format without a PNG form always is: BC2, BC6H and the floats DXGI 10 and 41). `mod pack` takes it back as it is. Since 0.2.1. |
| `--wav` | Write each Opus sound as a 16-bit WAV at 48 kHz instead of Ogg Opus (PCM sounds are WAV anyway). `mod pack` takes a WAV, Ogg Vorbis, FLAC or MP3 back and encodes it as the sound is held. Since 0.5.0. |
| `--join <PATTERN>` | Write the models of the archive whose name matches (`*` and ?) into one glTF, named after the pattern, on the bones of --skeleton: a ped's parts (`"cs_name_*+hi.zdd"`) as one model with one armature. Give it several times to pick the parts (head, shirt, trousers, ...); `"<archive>/<pattern>"` takes parts of another archive (the arms of `metapeds_hand.rpf`); a pattern that matches no model is an error. A part whose shaders name no base colour gets a stand-in: the one a kit lists for it (a skin tone), else its texture set's albedo (`<set>_c0_000_ab`), not the colours the game composes. Since 0.3.0. |
| `--skeleton <ENTRY>` | With --join: the entry that holds the skeleton, by its full path. A ped's is a fragment (.zft) of `metaped_fragments.rpf`; a part's bones meet its bones by the hash of their name. Since 0.3.0. |
| `--clip <ENTRY>` | An animation clip (a .zcd or .zad entry, by its full path) to add to each model written, as a glTF animation: the bone rotations and translations of the bones the model has (a ped's walk on its skeleton). Since 0.5.0. |
| `--face` | Add the expressions of a ped's head to its model as shape keys (glTF morph targets): `expression 0` and on, one for each weight the game gives a face. With --join the head of the whole ped gets them. Since 0.15.0. |

## `vicerpf script`

A script program (a .zscript entry) as C-like text, to standard output: its functions with if/else, loops and switches, natives by name (`VICERPF_NATIVES`), calls into other programs by their program's name. It reads every program of the entry's archive (calls, types and vtables come from the others), which takes a few seconds. A function whose stack effects are not all known comes out as its listing.

Since 0.9.0. How to use it: [Read the game's scripts](Read-the-game-s-scripts#read-the-games-scripts).

```
vicerpf script [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | The program, by its full path (`.../story000_script.rpf/<nested>.rpf/<name>.zscript`). |
| `--function <FUNCTION>` | Only the function that starts at this code offset (`f_1a2b` or 0x1a2b). |

## `vicerpf toc`

Write an archive's header and table of contents, decrypted, to standard output (for a hex editor: docs/rpf9.hexpat is an ImHex pattern for it).

Since 0.2.0. How to use it: [Look inside the archives](Look-inside-the-archives#the-commands).

```
vicerpf toc [OPTIONS] <PATH>
```

## `vicerpf cat`

Write one entry, decoded, to standard output.

Since 0.1.0. How to use it: [Look inside the archives](Look-inside-the-archives#the-commands).

```
vicerpf cat [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `--raw` | The stored bytes, not decrypted or decompressed. |
| `--loose` | A resource (a model, a texture dictionary) as a loose streamed file for the mod loader: the decoded entry under its 16-byte RSC8 header (`loose\<mod>\stream\<file>` in the mods folder). Since 0.6.0. |

## `vicerpf extract`

Extract entries, decoded, into a folder (named entries go to their own paths).

Since 0.1.0. How to use it: [Look inside the archives](Look-inside-the-archives#the-commands).

```
vicerpf extract [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `-o, --out <OUT>` | Output folder [default: out]. |
| `-p, --pattern <PATTERN>` | Only entries whose name matches (`*` and ?) [default: `*]`. |
| `-r, --recursive` | Extract the contents of nested archives instead of the archives themselves. |

## `vicerpf find`

Search every archive under a folder (nested ones included) for entries matching a pattern; instant once `index` has been run.

Since 0.1.0. How to use it: [Search](Search#search).

```
vicerpf find [OPTIONS] <DIR> <PATTERN>
```

## `vicerpf tui`

Browse a package or an archive in the terminal: folders and archives, a preview of each entry, a filter (/), and marked entries (Space) extracted with x.

Since 0.2.0. How to use it: [In a terminal or a web browser](In-a-terminal-or-a-web-browser#in-a-terminal).

```
vicerpf tui [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | A game folder or one archive. |
| `-o, --out <OUT>` | Where x extracts to [default: out]. |

## `vicerpf mount`

Serve the package as a read-only WebDAV share: archives are folders, entries files decoded when read. Map it as a drive (Windows: net use V: http://127.0.0.1:8090/) or open it in a file manager.

Since 0.2.0. How to use it: [Look inside the archives](Look-inside-the-archives#the-commands).

```
vicerpf mount [OPTIONS] <DIR>
```

| Argument or option | What it does |
|---|---|
| `--port <PORT>` | [default: 8090]. |

## `vicerpf mcp`

Serve the package to AI agents over the Model Context Protocol (stdio): list, info, read, find, convert, refs and hash tools; with --out (outside the game folder) also extract, convert's `out`, check, pack and patch, which read and write only below that folder.

Since 0.2.0. How to use it: [Use it from an AI agent](Use-it-from-an-AI-agent#use-it-from-an-ai-agent).

```
vicerpf mcp [OPTIONS] <DIR>
```

| Argument or option | What it does |
|---|---|
| `--out <OUT>` | The folder the agent may write below (made when it is first written to); without it the agent can write nothing. Since 0.3.0. |

## `vicerpf index`

Save a list of every entry of the package, which `find` then searches instead of the archives.

Since 0.2.0. How to use it: [Search](Search#search).

```
vicerpf index [OPTIONS] <DIR>
```

## `vicerpf grep`

Entries whose decoded contents contain a string.

Since 0.2.0. How to use it: [Search](Search#search).

```
vicerpf grep [OPTIONS] <PATH> <PATTERN>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | A folder of archives, or one archive. |
| `-i, --ignore-case` | ASCII case-insensitive. |
| `--max-mb <MAX_MB>` | Skip entries larger than this many MB [default: 64]. |

## `vicerpf diff`

Entries added, removed and changed between two builds (folders) or two archives, by name; an entry has changed when its digest or size has, so no data is read.

Since 0.2.0. How to use it: [Compare two builds](Compare-two-builds#compare-two-builds).

```
vicerpf diff [OPTIONS] <OLD> <NEW>
```

| Argument or option | What it does |
|---|---|
| `--changelog <CHANGELOG>` | Also write the changes as a Markdown changelog (per archive and type, then every entry). Since 0.3.0. |
| `--mods [<MODS>]` | Also name the installed mods (in this mods folder, or the default one with an empty value) that change entries the new build changed or removed: they need checking and `mod redeploy`. Since 0.3.0. |
| `--things` | Compare what the builds hold instead of their entries: vehicles, weapons, clothing and other items, text labels and natives (two game folders; Xbox against PS5 works). Since 0.7.0. |

## `vicerpf replace`

Write a copy of an archive with one entry's contents replaced (nested archives included).

Since 0.2.0. How to use it: [Change an archive by hand](Change-an-archive-by-hand#the-commands).

```
vicerpf replace [OPTIONS] --out <OUT> <PATH> <FILE>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | The entry: archive.rpf/inner.rpf/name.ext. |
| `<FILE>` | Its new contents. |
| `-o, --out <OUT>` | The archive to write (a copy of the outermost archive). |

## `vicerpf delete`

Write a copy of an archive with an entry taken out (nested archives included).

Since 0.5.0. How to use it: [Change an archive by hand](Change-an-archive-by-hand#the-commands).

```
vicerpf delete [OPTIONS] --out <OUT> <PATH>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | The entry: archive.rpf/inner.rpf/name.ext. |
| `-o, --out <OUT>` | The archive to write (a copy of the outermost archive). |

## `vicerpf rename`

Write a copy of an archive with an entry renamed: it keeps its contents.

Since 0.5.0. How to use it: [Change an archive by hand](Change-an-archive-by-hand#the-commands).

```
vicerpf rename [OPTIONS] --out <OUT> <PATH> <NAME>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | The entry: archive.rpf/inner.rpf/name.ext. |
| `<NAME>` | Its new name, with its extension (`setup2.xml`, `foo.zmt`): it stays in its folder. With a folder (`data/foo.zmt`) it is the whole path in the archive, and `/foo.zmt` puts it in no folder. |
| `-o, --out <OUT>` |  |

## `vicerpf add`

Write a copy of an archive with a file added (or the entry of that name replaced).

Since 0.2.0. How to use it: [Change an archive by hand](Change-an-archive-by-hand#the-commands).

```
vicerpf add [OPTIONS] --out <OUT> <ARCHIVE> <NAME> <FILE>
```

| Argument or option | What it does |
|---|---|
| `<ARCHIVE>` | The archive (nested ones included). |
| `<NAME>` | The entry's name, with its type's extension (`data/foo.zmt`) or its own (`setup2.xml`). |
| `-o, --out <OUT>` |  |
| `--like <LIKE>` | Take the other columns of this entry of the archive, of the same type (a stock prop's, for a new prop). Since 0.10.0. |
| `--textures <TEXTURES>` | The model's texture list, by name or 16-digit hash (default: the textures the model names). Since 0.10.0. |

## `vicerpf repack`

Write a copy of an archive with every file under a folder added or replaced (their paths relative to the folder are the entry names, as `extract` writes them).

Since 0.2.0. How to use it: [Change an archive by hand](Change-an-archive-by-hand#the-commands).

```
vicerpf repack [OPTIONS] --out <OUT> <ARCHIVE> <DIR>
```

| Argument or option | What it does |
|---|---|
| `-o, --out <OUT>` |  |
| `--only` | The folder's files are the only entries: a new archive, laid out (columns, encryption) as `archive` is. Since 0.5.0. |
| `--like <LIKE>` | Added entries take the other columns of this entry of `archive`, of the same type (a stock prop's, for new props). Since 0.10.0. |

## `vicerpf verify`

Check archives: signatures, entry layout, names against their joaat, with --data that every entry decodes, with --deep also that it reads as what it is. Exits non-zero when anything fails.

Since 0.2.0. How to use it: [Check the game's files](Check-the-game-s-files#check-the-games-files).

```
vicerpf verify [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | An archive (nested ones included), a folder of them, or a texture store (.ttpf). |
| `--data` | Also decode every entry (every texture of a store). |
| `--deep` | Also decode every entry and read each of a kind vicerpf reads (text tables, PSIN and PSO, RBF0, texture dictionaries, AWC, models) as `convert` does: about three times as long as --data. Since 0.3.0. |

## `vicerpf names`

Build or inspect the name list.

Since 0.2.0.

### `vicerpf names build`

Collect names from the game's own files (the executable and every entry's contents) and add the ones that match an entry to the name list.

Since 0.2.0. How to use it: [Names and hashes](Names-and-hashes#the-commands).

```
vicerpf names build [OPTIONS] <DIR>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The game folder. |
| `--max-mb <MAX_MB>` | Skip entries larger than this many MB [default: 32]. |
| `--no-scan` | Skip reading the archives' contents (only the lists and the loose files). |
| `--add <ADD>` | Also add the names in these files that match an entry (other name lists: any text, one or more names per line, such as `name`, `name<TAB>source` or `0xHASH name`). |
| `--offline` | Do not download ViceViewerVI's public name list (MIT, github.com/rpfexplorer/ViceViewerVI), which is otherwise added as with --add. Since 0.2.1. |
| `--with-source <FILE>` | Also write each name the build found with how it found it, `name<TAB>how` (a game file, or a rule of the names build: format, number, letter, ...; gzip when FILE ends in .gz); names/vicerpf-names.tsv.gz is this file for the package alone (--offline, from an empty list). Since 0.5.0. |

### `vicerpf names textures`

Label the texture stores' textures whose names the build left out, from where the game uses them (vehicle stickers and liveries by their vehicle, textures by the models that name them), and write the labels beside the name list (texture-labels.tsv); the viewer and convert show them next to the hash.

Since 0.9.2. How to use it: [Names and hashes](Names-and-hashes#the-commands).

```
vicerpf names textures [OPTIONS] <DIR>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The game folder. |

### `vicerpf names stats`

How many entries of each archive the name list names; with --unnamed, which archives and entry types have the most entries it does not name.

Since 0.2.0. How to use it: [Names and hashes](Names-and-hashes#the-commands).

```
vicerpf names stats [OPTIONS] <DIR>
```

| Argument or option | What it does |
|---|---|
| `--unnamed` | List archives and entry types by number of unnamed entries, most first. Since 0.3.0. |

### `vicerpf names export`

Write the name list as ViceViewerVI's list is laid out (gzip, `name<TAB>source` lines): names only, no game data; to share names with other tools.

Since 0.3.0. How to use it: [Names and hashes](Names-and-hashes#the-commands).

```
vicerpf names export [OPTIONS] <OUT>
```

| Argument or option | What it does |
|---|---|
| `<OUT>` | The file to write (.gz: compressed). |
| `--missing-from <MISSING_FROM>` | Only the names this list (any layout, .gz or not) does not have: what yours adds to it. |
| `--all` | Every name, each with its source (the third-party list's file, or vicerpf); without this only the names no list under the data folder's `third_party` holds. |

## `vicerpf refs`

Which entries mention a name (as text, joaat or name64; a 32-bit hash as the joaat of the names that have it), and which an entry mentions (for a model also the textures its shaders name, every map, and where each is held); `refs <game> build` first reads the package once.

Since 0.3.0. How to use it: [Search](Search#search).

```
vicerpf refs [OPTIONS] <DIR> <WHAT>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The game folder. |
| `<WHAT>` | A name (picador), an entry path, a name64 or a 32-bit hash (0x...); "build" builds the index. |
| `--all` | Also list, among the names an entry uses, joaat matches and text matches of names under 6 characters or shared by more than 8 entries (some are chance matches). |
| `--max-mb <MAX_MB>` | With build: skip entries larger than this many MB [default: 64]. |

## `vicerpf refs-native`

Every call of a native in the game's scripts, with its arguments: by name (with `VICERPF_NATIVES`, ViceHook's native table) or by its id (0x and 16 hex digits).

Since 0.7.0. How to use it: [Search](Search#search).

```
vicerpf refs-native [OPTIONS] <DIR> <NATIVE>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The game folder. |
| `<NATIVE>` | The native: NAME, NAMESPACE::NAME or its id. |

## `vicerpf search`

Entries whose path or decoded text (PSIN and RBF0 as XML, text tables, texture names, text files) holds all the words, or a "quoted phrase", each with the line that matched; `search <game> build` first builds the full-text index.

Since 0.3.0. How to use it: [Search](Search#search).

```
vicerpf search [OPTIONS] <DIR> <QUERY>...
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The game folder. |
| `<QUERY>...` | Words, or "build" to build the index. |
| `--max-mb <MAX_MB>` | With build: skip entries larger than this many MB [default: 64]. |
| `--resources` | With build: also index the XML of the PSO resources that are not text tables (map files, vehicle metadata ...), which are otherwise found by their path only. |

## `vicerpf lang`

A whole language of the game's text tables as one PO file for translators, and back as a mod.

Since 0.5.0.

### `vicerpf lang export`

Write every text table of a language (`data.rpf/data/lang/<language>_final.rpf`) as one PO file: msgctxt `<table>/0x<label` hash`>`, msgid the --source language's text, msgstr this language's.

Since 0.5.0. How to use it: [Text and languages](Text-and-languages#the-commands).

```
vicerpf lang export [OPTIONS] --out <OUT> <GAME> <LANGUAGE>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `<LANGUAGE>` | The language: american, german, chinesesimp, ... (its archive's name without `_final.rpf`). |
| `-o, --out <OUT>` | The PO file to write. |
| `--source <SOURCE>` | The language whose texts go in msgid, for the translator to read (default: the language itself). |

### `vicerpf lang import`

Make a mod folder of the texts a PO file (from `lang export`) changes: one JSON a table, as `convert` writes them, for `mod init`, `mod pack` and `mod install`.

Since 0.5.0. How to use it: [Text and languages](Text-and-languages#the-commands).

```
vicerpf lang import [OPTIONS] --out <OUT> <GAME> <PO>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `<PO>` | The PO file. |
| `-o, --out <OUT>` | The mod folder to write into. |

## `vicerpf car`

Makes a car mod: `copy` adds one of the game's cars again under a new name.

Since 0.10.0.

### `vicerpf car copy`

Write a mod that adds one of the game's cars again under a new name, with its own handling, class and shown name and the same models, sound and parts; every car of the game stays as it is.

Since 0.10.0. How to use it: [Car commands](Car-commands#car-commands).

```
vicerpf car copy [OPTIONS] --game <GAME> --out <OUT> <CAR> <NAME>
```

| Argument or option | What it does |
|---|---|
| `<CAR>` | The car to copy, by its model name (banshee). |
| `<NAME>` | The new car's name: 1 to 15 of a-z, 0-9 and `_`. |
| `--game <GAME>` | The game folder. |
| `-o, --out <OUT>` | The mod folder to write, for `mod install`: a new one, or an empty one. |
| `--shown <SHOWN>` | The name players see (default: the new car's name). |
| `--mods <MODS>` | The mods folder whose mods may not have the new name (default: the --layer's, as for `mod install`). |

## `vicerpf gta5`

Turns GTA V mods into GTA VI ones: `ls` lists what is in a mod, `model` and `car` write a .glb, and the others convert it.

Since 0.9.7.

### `vicerpf gta5 ls`

Every file in a mod, with its kind, size and resource version, and where an .oiv package puts it.

Since 0.9.7. How to use it: [Car commands](Car-commands#car-commands).

```
vicerpf gta5 ls [OPTIONS] <PATH>
```

| Argument or option | What it does |
|---|---|
| `<PATH>` | An .oiv package, an .rpf archive that isn't encrypted, a folder, or a single file. |

### `vicerpf gta5 handling`

The cars of a GTA V handling.meta as a mod for the GTA VI cars of the same name, or one car's for the car --to names.

Since 0.9.7. How to use it: [Car commands](Car-commands#car-commands).

```
vicerpf gta5 handling [OPTIONS] --out <OUT> <META>
```

| Argument or option | What it does |
|---|---|
| `<META>` | The handling.meta. |
| `--to <TO>` | The GTA VI car that gets one car's values, by its handling name (banshee). |
| `--car <CAR>` | With --to: the car in the handling.meta, when it has more than one. |
| `--game <GAME>` | The game folder: converts every car that GTA VI has too. It is only read. Since 0.10.0. |
| `--exact` | With --game: only cars with the same name in both games, no guesses from names that are alike. Since 0.10.0. |
| `--pair <NAME=GTA6NAME>` | With --game: this GTA V car goes on this GTA VI car (dominator2=dominator7); give it once for each pair. Since 0.10.0. |
| `-o, --out <OUT>` | The mod folder to write, for `mod init` and `mod pack`. |

### `vicerpf gta5 model`

A GTA V model (.ydr) as a .glb, with the diffuse textures and normal maps that are inside it. Static models only: a prop or a piece of a building, not a ped or a car. What is not converted is listed.

Since 0.10.0. How to use it: [Map and model commands](Map-and-model-commands#map-and-model-commands).

```
vicerpf gta5 model [OPTIONS] --out <OUT> <YDR>
```

| Argument or option | What it does |
|---|---|
| `<YDR>` | The .ydr. |
| `-o, --out <OUT>` | The .glb to write. |
| `--collision <COLLISION>` | Also write the collision inside it to this .glb, its triangles only. |

### `vicerpf gta5 car`

A GTA V car (.yft) as a .glb: its body on its bones, each wheel in its place, every level, and the doors and extras by name. Most cars have their textures in a .ytd, and the ones inside the .yft come with it. What is not converted is listed.

Since 0.10.0. How to use it: [Car commands](Car-commands#car-commands).

```
vicerpf gta5 car [OPTIONS] --out <OUT> <YFT>
```

| Argument or option | What it does |
|---|---|
| `<YFT>` | The .yft. |
| `--hi <HI>` | The car's `_hi.yft`, which has the most detailed level. |
| `-o, --out <OUT>` | The .glb to write. |

### `vicerpf gta5 body`

A GTA V car's or motorbike's body on a stock GTA VI one, the donor: its `_hi`, `_mid` and far files, for a mod's stream folder. The donor keeps its materials and the collision of its body. A car's wheels go where the car has them, in the car's sizes, and a bike's stay. What is left out and what will look wrong is listed.

Since 0.10.0. How to use it: [Car commands](Car-commands#car-commands).

```
vicerpf gta5 body [OPTIONS] --game <GAME> --out <OUT> <YFT>
```

| Argument or option | What it does |
|---|---|
| `<YFT>` | The .yft. |
| `--hi <HI>` | The car's `_hi.yft`, which has the most detailed level. |
| `--donor <DONOR>` | banshee, zion2, feroci (for a car with four doors) or boxville (for a van), or double for a motorbike. Without it vicerpf picks the double for a bike, the feroci for a car with rear doors, and the banshee or zion2 for any other car, whichever has the closer wheelbase. |
| `--game <GAME>` | The game folder, where the donor's files are read. |
| `--name <NAME>` | The name of the files, for a car added next to the donor. Without it they replace the donor. |
| `-o, --out <OUT>` | The folder to write the three files in. |

### `vicerpf gta5 prop`

Puts the shape of a static GTA V model (.ydr) in the place of a stock GTA VI prop, as a mod folder for `mod pack`. The prop keeps its own textures, collision and draw distance.

Since 0.10.0. How to use it: [Map and model commands](Map-and-model-commands#map-and-model-commands).

```
vicerpf gta5 prop [OPTIONS] --game <GAME> --into <INTO> --out <OUT> <YDR>
```

| Argument or option | What it does |
|---|---|
| `<YDR>` | The .ydr. |
| `--game <GAME>` | The game folder. |
| `--into <INTO>` | The prop that gets the shape, by its path in the game folder (`levels.rpf/.../<prop>.zdr`); it has to have one part. |
| `-o, --out <OUT>` | The mod folder to write. |

### `vicerpf gta5 ped`

A GTA V ped's body in a part of a GTA VI ped, moved onto that ped's bones and weighted to them, so that it walks with the game's animations. All of it goes in one place of the donor's part, and the rest of the part is emptied.

Since 0.11.0. How to use it: [Ped commands](Ped-commands#ped-commands).

```
vicerpf gta5 ped [OPTIONS] --donor <DONOR> --skeleton <SKELETON> --out <OUT> <YDD>
```

| Argument or option | What it does |
|---|---|
| `<YDD>` | The .ydd. |
| `--yft <YFT>` | The ped's .yft, which has the bones. Without it vicerpf takes the .yft of the same name next to the .ydd. |
| `--donor <DONOR>` | The part of the GTA VI ped that is written over, a .zdd from `cat --loose`. |
| `--skeleton <SKELETON>` | The skeleton of the GTA VI ped, a .zft from `cat --loose`. |
| `--empty <EMPTY>` | Another part the GTA VI ped wears, written with nothing in it next to --out under its own name; can be given more than once. |
| `--picture <PICTURE>` | Writes the ped's textures as one PNG of 1024 x 1024 for the donor's colour picture, and puts the body's texture coordinates on it. |
| `--ytd <YTD>` | The ped's textures, for --picture. Without it vicerpf takes the .ytd of the same name next to the .ydd. |
| `-o, --out <OUT>` | The .zdd to write. |

### `vicerpf gta5 addon-ped`

A GTA V ped as one more ped of GTA VI, under its own name: its body goes on the bones of one of the game's peds, so it walks with the game's animations, and no ped of the game changes.

Since 0.11.0. How to use it: [Ped commands](Ped-commands#ped-commands).

```
vicerpf gta5 addon-ped [OPTIONS] --game <GAME> --out <OUT> <PED>
```

| Argument or option | What it does |
|---|---|
| `<PED>` | The ped mod as you downloaded it: a .zip, an .oiv, a dlc.rpf, a folder with any of them in it, or the ped's .ydd with its .ytd and .yft beside it. |
| `--pick <PICK>` | Which ped of the mod, when it has more than one: the name the error lists. |
| `--all` | Every ped of the mod, each under its own name; the ones that can't be made are listed. |
| `--to <TO>` | The game's ped to build it on: its bones, walk and voice. Any ped with the right build, man or woman (default: a woman of the game when the mod's name for the ped says so, like `a_f_y_beach_01`, else `cs_ricardo_diaz`). |
| `--name <NAME>` | The new ped's name: 1 to 24 of a to z, 0 to 9 and `_` (default: its name in the mod). |
| `--wear <WEAR>` | A part for the ped to wear, like `uppr_003_u`, for a ped with a choice of them; can be given more than once. Without it the lowest number of each kind is taken that goes with the rest. |
| `--yft <YFT>` | The ped's .yft, which has the bones (default: the one of the same name next to the .ydd). |
| `--ytd <YTD>` | The ped's textures (default: the .ytd of the same name next to the .ydd). |
| `--game <GAME>` | The game folder. |
| `-o, --out <OUT>` | The folder to write; one with peds this command or `ped copy` wrote gets the ped added to it. |
| `--install` | Also put it in your mods folder, ready to play. Close the game first. |
| `--mods <MODS>` | The mods folder for --install (default: the --layer's, as for `mod install`). |

### `vicerpf gta5 addon-map`

A GTA V map mod as one more place in GTA VI: its models under names of their own, its collision and its maps, in one pack at a spot you choose. No model of the game changes.

Since 0.11.0. How to use it: [Map and model commands](Map-and-model-commands#map-and-model-commands).

```
vicerpf gta5 addon-map [OPTIONS] --game <GAME> --name <NAME> --at <AT> --out <OUT> <FOLDER>
```

| Argument or option | What it does |
|---|---|
| `<FOLDER>` | The folder with the mod's .ymap, .ytyp, .ydr, .ytd and .ybn files, taken out of its .rpf. |
| `--game <GAME>` | The game folder. |
| `--gta5 <GTA5>` | A folder with files you exported from your own GTA V (.ydr, .ytyp, .ytd, .ybn and gtxd.meta or gtxd.ymt), for the models, pictures and collision that the mod uses and does not have. Only the ones it needs are taken. Since 0.12.0. |
| `--name <NAME>` | The new map's name, which every new file starts with: 1 to 24 of a to z, 0 to 9 and `_`. |
| `--at <AT>` | Where it goes: x,y,z. |
| `--from <FROM>` | The point of the GTA V map that lands on --at, x,y,z; without it the middle of the map, at its lowest height. |
| `--turn <TURN>` | Degrees to turn it, anticlockwise seen from above [default: 0]. |
| `--skip <SKIP>` | A folder or file of the mod to leave out, by its name, such as changed copies of GTA V's own maps. Can be given more than once. |
| `--lamp <LAMP>` | Hang one of the game's ceiling lamps here, x,y,z in GTA VI, for a room that is dark. Can be given more than once. |
| `--no-lamps` | Hang no lamps. Without this and --lamp, one hangs at each light of the mod that is right under a ceiling of its own model, and more in rooms that are still dark. Since 0.12.0. |
| `--whole-ground` | Keep all of the mod's ground. Without this only what is within about 1 m of its models goes in, and yards with this ground on most sides. Since 0.14.0. |
| `-o, --out <OUT>` | The new folder to write, not in the game folder. |

### `vicerpf gta5 collision`

GTA V collision (a .ybn, or what is inside a .ydr) as GTA VI's (.zbn): triangles, boxes, spheres, capsules and cylinders, with their materials.

Since 0.11.0. How to use it: [Map and model commands](Map-and-model-commands#map-and-model-commands).

```
vicerpf gta5 collision [OPTIONS] --out <OUT> <FILE>
```

| Argument or option | What it does |
|---|---|
| `<FILE>` | The .ybn, or a .ydr with collision inside. |
| `--into <INTO>` | A GTA VI model (.zdr, from `vicerpf cat --loose` or a sized resource file) to put the collision inside, as a placed prop has it; -o is then the .zdr to write. |
| `-o, --out <OUT>` | The .zbn to write. |
| `--from <FROM>` | Moves it: the point of the GTA V map that lands on --at, x,y,z. `gta5 place` prints the one it used. For the collision in a .ydr it's 0,0,0, the model's own zero point. |
| `--at <AT>` | Where that point goes: x,y,z. |
| `--turn <TURN>` | Degrees to turn it about that point, anticlockwise seen from above [default: 0]. |

### `vicerpf gta5 map`

What a GTA V map file places (.ymap), or what a .ytyp describes: models and interiors.

Since 0.11.0. How to use it: [Map and model commands](Map-and-model-commands#map-and-model-commands).

```
vicerpf gta5 map [OPTIONS] <FILES>...
```

| Argument or option | What it does |
|---|---|
| `<FILES>...` | The .ymap and .ytyp files. |

### `vicerpf gta5 place`

GTA V map files (.ymap and .ytyp) as GTA VI's (.zmap, .ztyp and .zmt), at a new spot: models, and interiors with their rooms and portals. What is left out is listed.

Since 0.11.0. How to use it: [Map and model commands](Map-and-model-commands#map-and-model-commands).

```
vicerpf gta5 place [OPTIONS] --game <GAME> --name <NAME> --at <AT> --out <OUT> <FILES>...
```

| Argument or option | What it does |
|---|---|
| `<FILES>...` | The .ymap and .ytyp files, in the folder with the models: the names come from the files there. |
| `--game <GAME>` | The game folder: the new files start from small ones of the game. |
| `--name <NAME>` | The name of the new files: a to z, 0 to 9 and `_`. Pick one the game doesn't have: that isn't checked. |
| `--at <AT>` | Where it goes: x,y,z. |
| `--from <FROM>` | The point of the GTA V map that lands on --at, x,y,z; without it the middle of the map, at its lowest height. |
| `--turn <TURN>` | Degrees to turn it, anticlockwise seen from above [default: 0]. |
| `-o, --out <OUT>` | The folder to write the files to, not in the game folder. |

### `vicerpf gta5 textures`

A GTA V texture dictionary (.ytd) as a GTA VI one (.ztd), or with --map its textures for GTA VI's texture stores, where a car's body textures are; textures GTA VI has no match for are listed.

Since 0.10.0. How to use it: [Car commands](Car-commands#car-commands).

```
vicerpf gta5 textures [OPTIONS] --out <OUT> <YTD>
```

| Argument or option | What it does |
|---|---|
| `<YTD>` | The .ytd, or a .ydr or .yft with textures inside. |
| `-o, --out <OUT>` | The .ztd to write: at its place in a mod folder, `mod pack` puts it in the archive. With --map: the mod folder. |
| `--map <MAP>` | A text file that says which texture replaces which, one a line: GTA V name, GTA VI name (or its 16 hex digits). |
| `--game <GAME>` | With --map: the game folder, where the store of each texture is looked up. |

### `vicerpf gta5 addon`

Write a mod that adds a GTA V add-on car or motorbike as a new one: its converted body, its own handling and the values of its vehicles.meta, on a copy of one of the game's cars, which lends its seats, wheels, parts and sound. A mod that replaces a car has only the body, so everything else is the game car's.

Since 0.10.0. How to use it: [Car commands](Car-commands#car-commands).

```
vicerpf gta5 addon [OPTIONS] --to <TO> --game <GAME> --out <OUT> <DIR>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The car's folder, with its .yft and .meta files anywhere in it. |
| `--to <TO>` | The game's car to build it on, by its model name: one of about the same size and doors, without a folding roof (banshee), and double for a motorbike. |
| `--body <BODY>` | A folder with three models you converted yourself (`mycar.zft`, `mycar_mid.zft`, `mycar_hi.zft`). Without it the car's own .yft files are converted, and --to is banshee, feroci for a car with four doors, boxville for a van, or double for a motorbike. |
| `--car <CAR>` | The car in the folder, by its model name, when it has more than one. |
| `--name <NAME>` | The new car's name: 1 to 15 of a-z, 0-9 and `_` (default: its model name). |
| `--shown <SHOWN>` | The name players see (default: the new car's name). |
| `--colour <COLOUR>` | The body colour, as RRGGBB (default: the game car's). |
| `--game <GAME>` | The game folder. |
| `-o, --out <OUT>` | The mod folder to write, for `mod install`: a new one, or an empty one. |
| `--mods <MODS>` | The mods folder whose mods may not have the new name (default: the --layer's, as for `mod install`). |

## `vicerpf texture`

A texture by itself, with no game folder: `encode` makes its stored bytes from a PNG.

Since 0.8.0.

### `vicerpf texture encode`

The stored bytes of an Xbox texture with a PNG at level 0 and every other level made from it (block compression and tiling included), as `replace` writes them into an archive: for a tool that writes a texture into the running game. Its size, format and layout come from the texture object's header as it is in memory.

Since 0.8.0. How to use it: [Textures](Textures#for-tools-that-work-on-the-stored-bytes).

```
vicerpf texture encode [OPTIONS] --out <OUT> <IMAGE>
```

| Argument or option | What it does |
|---|---|
| `<IMAGE>` | The PNG, at the texture's size. |
| `--header <HEADER>` | The texture object's bytes from its start, at least 0x48 (width +0x38, height +0x3A, format code +0x3F, tile mode +0x40, levels +0x42, stored size u32 +0x08 times u16 +0x0C & 0xFFF). |
| `--store <STORE>` | Instead of --header: a texture store (.ttpf); with --key, -o is a folder that gets each of the texture's chunks inflated, as `<file` `offset>.bin`, and chunks.json. |
| `--key <KEY>` | With --store: the texture's key, 16 hex digits or its name, as `convert` names it. |
| `--stored <STORED>` | The texture's current stored bytes: what the image leaves alone keeps them; without it, zeros. |
| `-o, --out <OUT>` | Where the stored bytes go; - writes them to standard output and nothing else. |

### `vicerpf texture chunks`

The chunks of a store's texture as the game reads them: each one's file offset, stored size, codec (stored, zlib or bcpack), the size it inflates to and the levels it holds; with --offset, the texture and chunk that hold a file offset.

Since 0.8.0. How to use it: [Textures](Textures#for-tools-that-work-on-the-stored-bytes).

```
vicerpf texture chunks [OPTIONS] <STORE> [KEY]
```

| Argument or option | What it does |
|---|---|
| `<STORE>` | The texture store (.ttpf). |
| `[KEY]` | The texture's key: 16 hex digits or its name. |
| `--offset <OFFSET>` | A file offset (0x hex or decimal), instead of a key. |

## `vicerpf hash`

The game's hashes of text: joaat (32-bit: labels, script and model names) and name64 (64-bit: archive entry names, of the lowercase name without its extension). A first word `joaat`, `murmur` or `name64` followed by texts prints only that hash, one bare line per text: `hash joaat <text>...`.

Since 0.3.0. How to use it: [Names and hashes](Names-and-hashes#the-commands).

```
vicerpf hash [OPTIONS] [TEXTS]...
```

## `vicerpf whatis`

The names whose joaat or name64 is a hash (hex, or decimal: negative for a signed joaat; eight or sixteen digits of 0 to 9 are looked up both ways), from the name list and, with --exe, the executable's strings; a hash no name has is looked up in the full-text indexes (`search build`).

Since 0.3.0. How to use it: [Names and hashes](Names-and-hashes#the-commands).

```
vicerpf whatis [OPTIONS] <HASH>
```

## `vicerpf catalog`

Catalogs of the game's things from its metadata: `weapons` (each weapon's display name and base model), `items` (every item the game names, by kind), `peds` (the peds' base fragments by kind), `props` (every prop model by category), `interiors` (every interior, unique or instanced, with its count of models).

Since 0.5.0. How to use it: [Lists of weapons, cars and people](Lists-of-weapons-cars-and-people#lists-of-weapons-cars-and-people).

```
vicerpf catalog [OPTIONS] <KIND> <DIR> [WHAT]...
```

| Argument or option | What it does |
|---|---|
| `<KIND>` | What to list: weapons, items, peds, props or interiors; export writes weapons, vehicles, peds, clothing, kits, parts, paints and shop items with stable keys (JSON and CSV) into --out; glb writes one vehicle's, weapon's, ped's or clothing item's model by its key as a .glb to make a thumbnail from (catalog glb `<game>` vehicle `<key>` -o car.glb). |
| `<DIR>` | The game folder. |
| `[WHAT]...` | With glb: the kind (vehicle, weapon, ped or clothing) and the key, as catalog export gives them. |
| `--glb <GLB>` | Also convert each named weapon's model (each ped, each prop, or each interior's models together) into this folder as a .glb, to make its picture from. |
| `-o, --out <OUT>` | With export: the folder for `<kind>.json` and `<kind>.csv`; with glb: the .glb file. Since 0.7.0. |

## `vicerpf fit`

A new model in a donor prop's place: `convert`'s .glb of the donor with its vertices moved to draw MODEL (a .glb or an .obj), written to --out for `mod pack` to put back. The donor's vertex and triangle counts stay, so the donor needs at least as many triangles that share no corner as the model has triangles; the rest are folded into the model's centre.

Since 0.6.0. How to use it: [Models](Models#use-a-new-shape).

```
vicerpf fit [OPTIONS] --out <OUT> <DONOR> <MODEL>
```

| Argument or option | What it does |
|---|---|
| `<DONOR>` | The donor's .glb, as `convert` wrote it. |
| `<MODEL>` | The model to draw: a glTF binary or a Wavefront OBJ. |
| `-o, --out <OUT>` | Where the fitted .glb goes (name it `<entry>.glb` in the mod folder). |

## `vicerpf update`

Whether a newer vicerpf is out; with your yes (or --yes) its archive for this computer, checked against the release's SHA256SUMS, saved into --out. Nothing is checked unless you run this, and nothing is replaced.

Since 0.5.0. How to use it: [Install and update vicerpf](Install-and-update-vicerpf#update-vicerpf).

```
vicerpf update [OPTIONS]
```

| Argument or option | What it does |
|---|---|
| `--yes` | Download without asking. |
| `-o, --out <OUT>` | Where to save the archive [default: .]. |

## `vicerpf map`

The world map: `build` reads every map file of the package once into map.bin in the vicerpf data folder (each entity's position, archetype, map file and layer), which the desktop window's Map draws; `export` writes map.bin's entities as CSV: world x, y, z, model name and hash, layer and map file.

Since 0.5.0. How to use it: [Map edits](Map-edits#make-a-list-of-everything-on-the-map).

```
vicerpf map [OPTIONS] <WHAT> <DIR>
```

| Argument or option | What it does |
|---|---|
| `<WHAT>` | What to do: build or export. |
| `<DIR>` | The game folder. |
| `--out <OUT>` | build: write the index here instead of the data folder; export: write the CSV here instead of standard output. |

## `vicerpf gui`

A desktop browser for the package: preview (text, hex, tables, PSIN, textures, audio), extract (drag entries out), replace (drop files on entries, textures and sounds) and build a mod.

Since 0.3.0. How to use it: [The window](The-window#open-it).

```
vicerpf gui [OPTIONS] <DIR>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The game folder. |
| `--work <WORK>` | Where staged changes are kept (default: vicerpf/gui-work in the local data folder). |
| `--mods <MODS>` | The mods folder mods are installed into (default: the --layer's; without one, the launcher picked in the window, else VIctory's). |
| `--browser` | Open in the web browser instead of a window. |
| `--serve` | Only serve it (print the address; open it in any browser). |
| `--stop-on-stdin-close` | With --serve: end when standard input closes, after a change to the mods that is under way is through. Since 0.10.0. |

## `vicerpf mod`

Mods for the mod loader (`vicerpf_mods.dll`, github.com/0x000NULL/vicerpf-modloader).

Since 0.2.0.

### `vicerpf mod pack`

Rebuild the archives that a folder of loose files goes into (laid out like the package: common.rpf/data/version.txt, nested archives included) into the mods folder. Files as `convert` writes them go back into their entries: `<entry>.xml` (PSIN and RBF0 files, other PSO resources), `<entry>.json` (text tables, .mrf, .zfd, .zft and .zpt files), `<entry>.ztd/<texture>.png` or .dds, `<store>.ttpf/<texture>.png` or .dds (texture stores), `<entry>.opus` or `<entry>/<NNN_hash>.opus`, or .wav for a PCM sound (AWC sounds), `<entry>.glb` (models: the moved vertices, normals and texture coordinates of a .glb that `convert` wrote).

Since 0.2.0. How to use it: [How a mod is laid out](How-a-mod-is-laid-out#the-commands).

```
vicerpf mod pack [OPTIONS] --out <OUT> <GAME> <SRC>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `<SRC>` | The loose files. |
| `-o, --out <OUT>` | Where the rebuilt archives go: the rpf folder beside the mod loader (with --loose, a folder for the loose files). |
| `--loose` | Write the files as the mod loader reads them loose, `<mount>/<path>` (common for common.rpf, platform for data.rpf, audio for audio.rpf) and `g/<path>` for a whole archive or texture store, nothing rebuilt in place: the data/ of a mod package with loose files (ViceHook's docs/PACKAGE.md). Since 0.6.0. |

### `vicerpf mod check`

Check a mod folder without writing anything: every file names an entry or a converted form of one, converted files go back (image sizes, labels, sound channels), raw files keep their entry's kind and a resource's physical block and read as its format (a file for a nested archive as an archive that passes verify's table checks). Lists every problem; exits non-zero on errors.

Since 0.3.0. How to use it: [How a mod is laid out](How-a-mod-is-laid-out#the-commands).

```
vicerpf mod check [OPTIONS] <GAME> <SRC>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `<SRC>` | The mod folder. |
| `--mods <MODS>` | The mods folder it is for: also say when the mod loader is not there, or too old for a mod with its own pack. |

### `vicerpf mod init`

Write a mod's manifest (vicerpf-mod.json), listing every file in the folder (but those at its top, and with --game those in no folder named as one of the game's archives or texture stores).

Since 0.3.0. How to use it: [How a mod is laid out](How-a-mod-is-laid-out#the-commands).

```
vicerpf mod init [OPTIONS] --name <NAME> <DIR>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The mod folder (files laid out as for `mod pack`). |
| `--name <NAME>` |  |
| `--version <VERSION>` | [default: 1.0]. |
| `--author <AUTHOR>` | [default: ""]. |
| `--description <DESCRIPTION>` | [default: ""]. |
| `--build <BUILD>` | The game version it is for (default: the game folder's, from --game). |
| `--game <GAME>` | The game folder, for the version. |
| `--order <ORDER>` | The place in the load order the mod asks for (1 = first, lowest priority), which `mod install` gives it (`mod order` still moves it); without it, it goes last. |

### `vicerpf mod install`

Install a mod (a folder with vicerpf-mod.json, or a zip of one) at the place in the load order its manifest asks for, else at the end, or upgrade it in place, and rebuild for the mod loader the archives it goes into, from every installed mod's files for them; all or nothing: when anything fails the mods folder is as it was.

Since 0.3.0. How to use it: [Install mods from a command line](Install-mods-from-a-command-line#the-commands).

```
vicerpf mod install [OPTIONS] <GAME> <SRC>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `<SRC>` | The mod folder, or the .zip the mod came in. |
| `--mods <MODS>` | The mods folder (default: the --layer's; VIctory's, `VICTORY_HOME\mods` or %LOCALAPPDATA%\victory\mods, without one). |
| `--force` | Install a mod made for another game version. |

### `vicerpf mod loader`

Put the mod loader (`vicerpf_mods.dll`) into the mods folder, so the game opens rebuilt archives: the release this vicerpf names, downloaded from github.com/0x000NULL/vicerpf-modloader after asking and checked against its SHA-256, or a file you give with --from.

Since 0.3.0. How to use it: [The mod loader](The-mod-loader#get-it).

```
vicerpf mod loader [OPTIONS]
```

| Argument or option | What it does |
|---|---|
| `--mods <MODS>` | The mods folder (default: the --layer's; VIctory's, `VICTORY_HOME\mods` or %LOCALAPPDATA%\victory\mods, without one). |
| `--from <FROM>` | The loader file to copy, instead of downloading it (a build of your own). Since 0.4.0. |
| `--yes` | Download without asking. Since 0.4.0. |

### `vicerpf mod uninstall`

Remove an installed mod and rebuild (or delete) the archives it went into.

Since 0.3.0. How to use it: [Install mods from a command line](Install-mods-from-a-command-line#the-commands).

```
vicerpf mod uninstall [OPTIONS] <GAME> <NAME>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `--mods <MODS>` |  |

### `vicerpf mod list`

The installed mods in load order (later ones win), and the entries more than one changes.

Since 0.3.0. How to use it: [Install mods from a command line](Install-mods-from-a-command-line#the-commands).

```
vicerpf mod list [OPTIONS]
```

| Argument or option | What it does |
|---|---|
| `--mods <MODS>` |  |
| `--game <GAME>` | The game folder: warn when the game has been updated since the mods were built. |

### `vicerpf mod live`

Pack a mod folder for the mod loader, then watch it: edits that keep an entry's size are written into the rebuilt archives while the game runs (it sees them when it next reads the entry).

Since 0.3.0. How to use it: [Live edits](Live-edits#start-it).

```
vicerpf mod live [OPTIONS] <GAME> <SRC>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `<SRC>` | The mod folder. |
| `-o, --out <OUT>` | Where the rebuilt archives go (default: rpf in the mods folder; there the installed mods are packed with it, and get their own archives back when it stops). |

### `vicerpf mod reads`

Which entries of the rebuilt archives the game read in its last run (from the mod loader's log), and which of those mods changed: whether a mod was used.

Since 0.3.0. How to use it: [A mod doesn't work](A-mod-doesn-t-work#the-game-runs-but-the-mod-does-nothing).

```
vicerpf mod reads [OPTIONS] <GAME>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `--mods <MODS>` |  |
| `--dstorage <DSTORAGE>` | VIctory's DirectStorage request log (`VICTORY_DSTORAGE_LOG`) as well: the textures of rebuilt stores the game read, and whether it read the bytes mods changed. Since 0.5.0. |
| `--all` | List every entry of the rebuilt archives the game read, not only the changed ones. Since 0.5.0. |

### `vicerpf mod redeploy`

Rebuild the installed mods from the game as it is now (after a game update).

Since 0.3.0. How to use it: [Install mods from a command line](Install-mods-from-a-command-line#the-commands).

```
vicerpf mod redeploy [OPTIONS] <GAME>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `--mods <MODS>` |  |

### `vicerpf mod zip`

A mod folder as one zip to share: its manifest (checked) at the top and the files it lists, as `mod install` takes it.

Since 0.5.0. How to use it: [How a mod is laid out](How-a-mod-is-laid-out#the-commands).

```
vicerpf mod zip [OPTIONS] <DIR>
```

| Argument or option | What it does |
|---|---|
| `<DIR>` | The mod folder (with vicerpf-mod.json). |
| `-o, --out <OUT>` | The zip to write (default: `<name>-<version>.zip` beside the folder). |

### `vicerpf mod order`

Move a mod in the load order (1 = first, lowest priority) and rebuild.

Since 0.3.0. How to use it: [Load order](Load-order#change-the-order).

```
vicerpf mod order [OPTIONS] <GAME> <NAME> <POSITION>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `--mods <MODS>` |  |

## `vicerpf ped`

Add peds to the game under names of their own.

Since 0.11.0.

### `vicerpf ped install`

Put the peds in a folder `ped copy` or `gta5 addon-ped` made in your mods folder. Close the game first.

Since 0.11.0. How to use it: [Ped commands](Ped-commands#ped-commands).

```
vicerpf ped install [OPTIONS] <GAME> <DIR>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game folder. |
| `<DIR>` | The folder with the peds (their -o). |
| `--mods <MODS>` | The mods folder (default: the --layer's, as for `mod install`). |

### `vicerpf ped copy`

Copy a ped of the game under a new name, with a body and picture of your own if you give them.

Since 0.11.0. How to use it: [Ped commands](Ped-commands#ped-commands).

```
vicerpf ped copy [OPTIONS] --out <OUT> <GAME> <DONOR> <NAME>
```

| Argument or option | What it does |
|---|---|
| `<GAME>` | The game's folder. |
| `<DONOR>` | The ped to copy, like `cs_ricardo_diaz`. |
| `<NAME>` | The new ped's name: a to z, 0 to 9 and `_`. |
| `-o, --out <OUT>` | The folder to write; one this command wrote gets the ped added to it. |
| `--body <DIR>` | A folder with the donor's piece at its three levels of detail, with a body of your own in them. |
| `--picture <PNG>` | The new ped's picture: a PNG of 1024x1024, opaque. |
| `--install` | Also put it in your mods folder, ready to play. Close the game first. |
| `--mods <MODS>` | The mods folder for --install (default: the --layer's, as for `mod install`). |
