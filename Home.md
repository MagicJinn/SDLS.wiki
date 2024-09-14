# **~~Revolutionize~~ Simplify Sunless Sea modding with Sunless Data Loading Simplified**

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

**SDLS does not touch the game's files, so regular mods can still be used alongside SDLS mods.**

### For modders

Current features:

- Mod creation simplified: SDLS allows mod authors without having to include the unused fields, reducing the mod size (and thus complexity) by about 60%. 

<details>
<summary>Basegame JSON</summary>
```{
    "RelationshipCapable": false,
    "OwnerName": "",
    "Description": "Every day, it melts a little more.",
    "Image": "snowchild",
    "Notes": null,
    "Tag": "Plot - Sacks and Snow",
    "Cap": null,
    "HimbleLevel": 0,
    "UsePyramidNumbers": false,
    "PyramidNumberIncreaseLimit": 50,
    "AvailableAt": null,
    "PreventNaming": false,
    "CssClasses": null,
    "World": null,
    "Ordering": 0,
    "IsSlot": false,
    "LimitedToArea": null,
    "AssignToSlot": null,
    "Persistent": false,
    "QualitiesWhichAllowSecondChanceOnThis": [],
    "Visible": true,
    "Enhancements": [{
        "Level": 1,
        "AssociatedQuality": {
            "RelationshipCapable": false,
            "OwnerName": "",
            "Description": "",
            "Image": null,
            "Notes": null,
            "Tag": null,
            "Cap": null,
            "HimbleLevel": 0,
            "UsePyramidNumbers": false,
            "PyramidNumberIncreaseLimit": 50,
            "AvailableAt": null,
            "PreventNaming": false,
            "CssClasses": null,
            "World": null,
            "Ordering": 0,
            "IsSlot": false,
            "LimitedToArea": null,
            "AssignToSlot": null,
            "Persistent": false,
            "QualitiesWhichAllowSecondChanceOnThis": [],
            "Visible": true,
            "Enhancements": [],
            "EnhancementsDescription": null,
            "AllowsSecondChancesOnChallengesForQuality": null,
            "GivesTrophy": null,
            "UseEvent": null,
            "DifficultyTestType": "Broad",
            "DifficultyScaler": 60,
            "AllowedOn": "Character",
            "Nature": "Unspecified",
            "Category": "Unspecified",
            "LevelDescriptionText": null,
            "ChangeDescriptionText": null,
            "LevelImageText": null,
            "Name": null,
            "Id": 102897
        },
        "AssociatedQualityId": 0,
        "QualityName": null,
        "QualityDescription": null,
        "QualityImage": null,
        "QualityNature": null,
        "QualityCategory": null,
        "QualityAllowedOn": null,
        "Id": 9403
    }],
    "EnhancementsDescription": null,
    "AllowsSecondChancesOnChallengesForQuality": null,
    "GivesTrophy": null,
    "UseEvent": null,
    "DifficultyTestType": "Broad",
    "DifficultyScaler": 60,
    "AllowedOn": "Character",
    "Nature": "Thing",
    "Category": "Curiosity",
    "LevelDescriptionText": null,
    "ChangeDescriptionText": "1|You have brought the Snow Child aboard.~0|The Snow Child has departed.",
    "LevelImageText": null,
    "Name": "The Snow Child",
    "Id": 123537
}```
</details>
<details>
<summary>SDLS JSON</summary>
{
    "Description": "Every day, it melts a little more.",
    "Image": "snowchild",
    "Tag": "Plot - Sacks and Snow",
    "Enhancements": [
      {
        "Level": 1,
        "AssociatedQuality": {
          "Id": 102897
        },
        "AssociatedQualityId": 0,
        "Id": 9403
      }
    ],
    "AllowedOn": "Character",
    "Nature": "Thing",
    "Category": "Curiosity",
    "ChangeDescriptionText": "1|You have brought the Snow Child aboard.~0|The Snow Child has departed.",
    "Name": "The Snow Child",
    "Id": 123537
  }
</details>