# Changelogs in reverse chronological order

## 1.5.0 📚🏎️

- Significant performance improvements. SDLS JSON compilation takes 50% less time. (9 seconds -> 4 seconds, with basegame events.json and qualities.json as a benchmark)
- SDLS now runs async, so it doesn't cause the game to freeze when loading.
- Added cleanup config option, which will delete the files SDLS created when the game is closed (enabled by default).
- Debug timers, which will log the time it takes to compile the JSON files (disabled by default).
- Added support for constants (combatconstants.json, navigationconstants.json)
- Fixed SwitchToSetting.json not having default values.

## 1.0.1

- Fixed QualitiesRequired not having a default for "VisibleWhenRequirementFailed"

## 1.0.0 🗑️

- Initial release 🥳
