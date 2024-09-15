# Sunless Sea JSON Reference

# Sunless Sea JSON Reference

## Qualities

Qualities represent goods, statuses, progression, ships, and much more. Basically, if you can "have" it, it's a quality.

| Field | Description |
|-|-|
| Id | Unique ID of the quality. Vanilla IDs are all below 600000. |
| Name | Name of the quality. Some names are used as identifiers, so changing them may cause issues. Examples include: `Luck`, `Memoirs: Your Past`, `Addressed As`, `A stranger`, `Memoirs: Quality of Lodgings`, `Hull`, `Terror`, `Almost Safe`. Possibly more.|
| Description | The description shown when hovering over the quality in the Gazetteer. Can have formatting like `\r\n` for line breaks and `[text]` for green text. |
| Image | Name of the image file in the images folder, excluding the extension and context-specific suffixes like 'gaz' or 'small', which are automatically added by the game. |
| Notes | Unused. Can be used for personal notes. |
| Tag | Used to tag DLC for display on account management screen. Useful for organizing. |
| Cap | Maximum possible level for a quality. Not supported for Goods category. Examples include Stats and Terror. |
| AvailableAt | Adds a tooltip to the quality viewable on hover. Example: Unrecruited officers. |
| Ordering | Determines position in lists. Lower numbers come first. |
| LimitedToArea | Area where quality can be equipped/unequipped. |
| AssignToSlot | Slot to which quality can be assigned. |
| Persistent | Whether quality persists between captains. |
| Enhancements | List of qualities whose values this quality alters when equipped. |
| UseEvent | Event triggered by interacting with this quality. |
| DifficultyTestType | Determines success chance calculation method (Broad or Narrow). |
| DifficultyScaler | Used in success chance calculations. |
| AllowedOn | Determines what kind of possessor can hold this quality (User or Character). |
| Nature | The general class of a quality (Thing, Status, Unspecified). |
| Category - Status | More specific classification of quality type when Nature is "Status". Possible values:<br> - Unspecified<br> - Circumstance <sup>Example: [Romance: an Affair with...](https://sunlesssea.fandom.com/wiki/Romance:_an_Affair_with...)</sup><br> - Story<br> - Progress <sup>Example: [Progress Of A Nation](https://sunlesssea.fandom.com/wiki/Progress_Of_A_Nation)</sup><br> - Quest <sup>Only used by [Searching for a Hero](https://sunlesssea.fandom.com/wiki/Scrimshander:_Ivory_Archives:_Searching_for_a_Hero)</sup><br> - Accomplishment <sup>Example: [Scion](https://sunlesssea.fandom.com/wiki/Scion)</sup><br> - BasicAbility <sup>Example: [Crew](https://sunlesssea.fandom.com/wiki/Crew)</sup><br> - SpecificAbility <sup>Only used by [Luck](https://sunlesssea.fandom.com/wiki/Luck)</sup><br> - MinorLateral <sup>Only used by [Addressed As](https://sunlesssea.fandom.com/wiki/Addressed_As)</sup><br> These will determine certain attributes of the quality, such as where it is displayed. |
| Category - Thing | More specific classification of quality type when Nature is "Thing". Possible values:<br> - Companion<br> - Goods<br> - Ship<br> - Curiosity<br> These will determine certain attributes of the quality, such as whether it takes up hold space. |
| LevelDescriptionText | Provides unique descriptions for different quality levels. |
| ChangeDescriptionText | Text displayed when quality changes. |
| LevelImageText | Changes the image based on level. Format: `"level\|image~level\|image"`. Example: [Memoirs: Your Own Sweet Skin](https://sunlesssea.fandom.com/wiki/Memoirs:_Your_Own_Sweet_Skin) |
| UsePyramidNumbers | Attaches levelling system to qualities. Not supported for Goods category. Example: [Favours: Antiquarian](https://sunlesssea.fandom.com/wiki/Favours:_Antiquarian) |
| PyramidNumberIncreaseLimit | Linked to UsePyramidNumbers. Level cap past which quality must increase by the level cap per level gained. |
| IsSlot | Determines if quality is a slot for other qualities (You most likely won't use this). |

