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

<details>
<summary>Basegame JSON</summary>
<div style="background-color: ##181818; border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; overflow: auto; font-family: monospace; font-size: 80%;">
{<br>
"RelationshipCapable": false,<br>
"OwnerName": "",<br>
"Description": "Every day,<br> it melts a little more.",<br>
"Image": "snowchild",<br>
"Notes": null,<br>
"Tag": "Plot - Sacks and Snow",<br>
"Cap": null,<br>
"HimbleLevel": 0,<br>
"UsePyramidNumbers": false,<br>
"PyramidNumberIncreaseLimit": 50,<br>
"AvailableAt": null,<br>
"PreventNaming": false,<br>
"CssClasses": null,<br>
"World": null,<br>
"Ordering": 0,<br>
"IsSlot": false,<br>
"LimitedToArea": null,<br>
"AssignToSlot": null,<br>
"Persistent": false,<br>
"QualitiesWhichAllowSecondChanceOnThis": [],<br>
"Visible": true,<br>
"Enhancements": [{<br>"Level": 1,<br>
"AssociatedQuality": {<br>"RelationshipCapable": false,<br>
"OwnerName": "",<br>
"Description": "",<br>
"Image": null,<br>
"Notes": null,<br>
"Tag": null,<br>
"Cap": null,<br>
"HimbleLevel": 0,<br>
"UsePyramidNumbers": false,<br>
"PyramidNumberIncreaseLimit": 50,<br>
"AvailableAt": null,<br>
"PreventNaming": false,<br>
"CssClasses": null,<br>
"World": null,<br>
"Ordering": 0,<br>
"IsSlot": false,<br>
"LimitedToArea": null,<br>
"AssignToSlot": null,<br>
"Persistent": false,<br>
"QualitiesWhichAllowSecondChanceOnThis": [],<br>
"Visible": true,<br>
"Enhancements": [],<br>
"EnhancementsDescription": null,<br>
"AllowsSecondChancesOnChallengesForQuality": null,<br>
"GivesTrophy": null,<br>
"UseEvent": null,<br>
"DifficultyTestType": "Broad",<br>
"DifficultyScaler": 60,<br>
"AllowedOn": "Character",<br>
"Nature": "Unspecified",<br>
"Category": "Unspecified",<br>
"LevelDescriptionText": null,<br>
"ChangeDescriptionText": null,<br>
"LevelImageText": null,<br>
"Name": null,<br>
"Id": 102897
},<br>
"AssociatedQualityId": 0,<br>
"QualityName": null,<br>
"QualityDescription": null,<br>
"QualityImage": null,<br>
"QualityNature": null,<br>
"QualityCategory": null,<br>
"QualityAllowedOn": null,<br>
"Id": 9403
}],<br>
"EnhancementsDescription": null,<br>
"AllowsSecondChancesOnChallengesForQuality": null,<br>
"GivesTrophy": null,<br>
"UseEvent": null,<br>
"DifficultyTestType": "Broad",<br>
"DifficultyScaler": 60,<br>
"AllowedOn": "Character",<br>
"Nature": "Thing",<br>
"Category": "Curiosity",<br>
"LevelDescriptionText": null,<br>
"ChangeDescriptionText": "1|You have brought the Snow Child aboard.~0|The Snow Child has departed.",<br>
"LevelImageText": null,<br>
"Name": "The Snow Child",<br>
"Id": 123537
}<br></div>
</details>
<details>
<summary>SDLS JSON</summary>
<div style="background-color: ##181818; border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; overflow: auto; font-family: monospace; font-size: 80%;">
{<br>
"Description": "Every day,<br> it melts a little more.",<br>
"Image": "snowchild",<br>
"Tag": "Plot - Sacks and Snow",<br>
"Enhancements": [
{<br>"Level": 1,<br>
"AssociatedQuality": {<br>"Id": 102897
},<br>
"AssociatedQualityId": 0,<br>
"Id": 9403
}<br>],<br>
"AllowedOn": "Character",<br>
"Nature": "Thing",<br>
"Category": "Curiosity",<br>
"ChangeDescriptionText": "1|You have brought the Snow Child aboard.~0|The Snow Child has departed.",<br>
"Name": "The Snow Child",<br>
"Id": 123537<br>
}<br>
</div>
</details>

#### Planned Features

- Skeleton Key modding: A way to mod existing (basegame or other mods) JSON files without overwriting all values, but instead creating a skeleton path of the JSON, only changing what is necessary. This allows for targeted modifications to specific elements within the JSON structure. Here's an example demonstrating how this would work:

<details>
<summary>Example: Changing an image nested 3 levels deep in an event</summary>
<div style="background-color: ##181818; border: 1px solid #e1e4e8; border-radius: 6px; padding: 16px; overflow: auto; font-family: monospace; font-size: 80%;">
{<br>
"Id": 1,<br>
"ChildBranches":{<br>
"Id": 2,<br>
"ChildBranches":{<br>
"Id": 3,<br>
"Image": "image"<br>
}<br>
}<br>
}<br>
</div>
</details>

## What SDLS DOESN'T do

- SDLS does not modify the game's files. SDLS is a compatibility layer, meaning it runs *before* the game is loaded, and does not touch the game's files at all.
- Change the experience for an end user (currently). Installing this mod without any SDLS mods will not do anything.
- Improve performance. The loaded .json files are equally bulky as they always were. The .json compilation process can also take a second, though this is run async in 1.5.0+, and shouldn't cause slowdown.
- Fix mistakes you make, or assume default values when you don't enter one. Some values such as BaseHullDamage have been defaulted to 0 in SDLS, but do not rely on this.

## Future plans

- Mod merging. The ability to merge all mods into a single mod interally, allowing for compatibility between mods that touch the same areas, edit the same qualities, add new shops, etc.
- Additional official loaded data support. Currently, I only officially support Qualities and Events, but the other 14 moddable JSONs will be refined.

**Special thanks:**

- [Desblat](http://next.nexusmods.com/profile/desblat) and [CleverCrumbish](http://next.nexusmods.com/profile/CleverCrumbish) for helping me with realizing and refining the concept.
- The people in the [BepInEx Discord](http://discord.gg/MpFEDAg)
