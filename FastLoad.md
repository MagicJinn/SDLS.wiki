## What is fastload?

FastLoad is an optimization that reduces loadtimes by about 15-20 seconds<sup>[1]</sup> by frontloading the data repositories<sup>[2]</sup> asynchronously. Normally, when loading a save from the main menu, the data repositories are loaded and cached, which can take about 30 seconds to do, and will halt save loading while this process completes. FastLoad initiates this loading process in the background as soon as the game starts, allowing it to be complete by the time the player loads a save.

### Upsides

- Substantial load time reduction, saving about 15-20 seconds in total.
- Most game data is loaded at launch, meaning you can load up the game, walk away for a bit or do something else on your computer, and not have to worry about a second loading screen when you return.

### (Potential) Drawbacks

- Slightly increased initial startup time. FastLoad increases performance overall, but the initial startup time is slightly longer. The total time saved by using FastLoad typically outweighs this minor increase, so it should still leave you with a significant net performance gain.
- Rare save loading errors. If something goes catastrophically wrong and you load your save before the repositories initialize (this should never happen and has never occurred during testing), you may encounter an error. Don't panic; your save file should still be intact, the game just failed to load it properly. Disable FastLoad in the config and try again.
- If a mod is coded wrong or causes errors, the game freezes up while loading, instead of showing an error when loading a save.

### Notes

<sup>1: Based on limited personal testing. Please share your own benchmarks to improve the accuracy of this number.</sup><br>
<sup>2: Data repositories are the classes that manage, load, and store the game's data files. These load the JSON files in the PersistentDataDirectory (such as events.json, etc.) and convert them into a usable format for Sunless Sea.</sup>
