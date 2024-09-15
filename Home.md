# **~~Revolutionize~~ Simplify Sunless Sea modding with Sunless Data Loading Simplified**

## The Proper Channels

Have something to say? Here's where you can say it:

- **Bugs and issues:** [GitHub Issues](http://github.com/MagicJinn/SDLS/issues) or [Nexusmods Bugs](https://www.nexusmods.com/sunlesssea/mods/51?tab=bugs) <sub>(Github preferred, or both)</sub>
- **Discussion:**
  - [My Discord Server](http://discord.gg/bQvtauxXWp) or [The Failbetter Discord](https://discord.gg/failbettergames) <sub>(either preferred)</sub>
  - [GitHub Discussions](http://github.com/MagicJinn/SDLS/discussions)
  - [Nexusmods Forum](https://www.nexusmods.com/sunlesssea/mods/51?tab=forum)
- **Questions or Feature requests:** [Nexusmods Posts](https://www.nexusmods.com/sunlesssea/mods/51?tab=posts)
- **Financial support:**
  - [Ko-fi](https://ko-fi.com/magicjinn) <sub>(preferred)</sub>
  - [Patreon](https://www.patreon.com/MagicJinn)
  - [Star ⭐ this repository](http://github.com/MagicJinn/SDLS) <sub>(appreciated!)</sub>

## What is SDLS?

Sunless Data Loading Simplified (SDLS) is both a modders tool and a clientside mod that allows for Sunless Sea mod creation and loading, without (most of) the jank. About 60.6% of the fields in a Sunless Sea .json are unused, and this mod allows you to safely remove them!

### For players

#### Current features

SDLS allows players to load .sdls mods natively*, meaning mod authors can distribute the SDLS mod without having to convert it to a .json file.

<sub>* *SDLS is a compatibility layer, meaning the mods are converted to .json files before being loaded into the game.*</sub>

#### Planned features

SDLS will allow for merging of SDLS mods, which will combine all mod JSON into a single JSON file, enhancing compatibility for mods that touch the same areas, edit the same qualities, add new shops, etc.

Currently, adding new events to a location or new shops to the game overwrites existing content, causing compatibility issues between mods. SDLS will address this by allowing:

- New events to be added to locations without overwriting existing ones (at said location).
- New shops to be added to the game without overwriting (**all**) existing shops.
- Logging of conflicts to make diagnosing issues easier.
- And more!

With these future updates in mind, I urge mod creators to adopt SDLS and provide .sdls files alongside .json files. I also encourage players to use SDLS for mod loading, easing the transition to mod merging when it launches.

**SDLS does not touch the game's files, so regular mods can still be used alongside SDLS mods. As of 1.5.0, SDLS runs async, meaning it won't freeze your game while loading.**

### For modders

#### Current features

- Mod creation simplified: SDLS allows mod authors to create mods without having to include unused fields, reducing the mod size (and thus complexity) by about 60%. This includes:
  1. Top-level objects: Some fields are completely unused, while others are not always necessary but crash your game if left blank.
  2. Nested objects: The game requires certain fields to be present, but does not use their values.
- .sdls to .json conversion: SDLS automatically converts .sdls files to .json files when you launch the game, so you can still distribute the .json files for anyone who doesn't have SDLS installed.

See below an example of the difference between a basegame JSON quality and an SDLS JSON quality.

<details> <summary>Basegame JSON</summary>

![SnowChildJSON](images/SnowChildJSON.png)

</details>

<details> <summary>SDLS JSON</summary>

![SnowChildSDLS](images/SnowChildSDLS.png)

</details>

#### Planned Features

- Skeleton Key modding: A way to mod existing (basegame or other mods) JSON files without overwriting all values, but instead creating a skeleton path of the JSON, only changing what is necessary. This allows for targeted modifications to specific elements within the JSON structure. Here's an example demonstrating how this would work:

<details>
<summary>Example: Changing an image nested 3 levels deep in an event</summary>

![SkeletonKeyModdingExample](images/SkeletonKeyModdingExample.png)

</details>

## What SDLS DOESN'T do

**SDLS does not:**

- Create a new mod format. SDLS *simplifies* mod creation by allowing you to ommit unused fields, but the mod format stays the same.
- Modify the game's files. SDLS is a compatibility layer, meaning it runs *before* the game is loaded, and does not touch the game's files at all.
- Change the experience for an end user (currently). Installing this mod without any SDLS mods will not do anything.
- Improve performance. The loaded .json files are equally bulky as they always were. The .json compilation process can also take a second, though this is run async in 1.5.0+, and shouldn't cause slowdown.
- Fix mistakes you make, or assume default values when you don't enter one. Some values such as BaseHullDamage have been defaulted to 0 in SDLS, but do not rely on this.

## Future plans

- Mod merging. The ability to merge all mods into a single mod interally, allowing for compatibility between mods that touch the same areas, edit the same qualities, add new shops, etc.
- Additional official loaded data support. Currently, I only officially support Qualities and Events, but the other 14 moddable JSONs will be refined.

**Special thanks:**

- [Desblat](http://next.nexusmods.com/profile/desblat) and [CleverCrumbish](http://next.nexusmods.com/profile/CleverCrumbish) for helping me with realizing and refining the concept.
- The people in the [BepInEx Discord](http://discord.gg/MpFEDAg)
