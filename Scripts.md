# Scripts

Scripts now live in a Mission [Functions Library](Functions-Library) in [TAC Mods](https://github.com/Theseus-Aegis/Mods/tree/4b275506d4272f3cecf8710a9641fd36654c9c3e/addons/mission/functions).

This page describes how to make changes to those scripts or create your own.


## Usage

- Copy the desired function/script file to your mission's `functions` folder.
- Add the function/script to `CfgFunctions.hpp`.
- Follow the instructions found inside the specific script for how to use it (eg. where to call it from).

#### Example

Example using the teleport script:
- Copy `fnc_teleport.sqf` to `my_mission.Map/functions/fnc_teleport.sqf`.
- Add `DFUNC(teleport)` to `CfgFunctions.hpp`.
- Following the instructions in the script, add `[tpObj, tpPos, "Teleport"] call FUNC(teleport);` to `initPlayerLocal.sqf`.

---

### Debug

Uncomment `#define DEBUG_MODE_FULL` to enable debug mode for all functions in the template.

Uncomment `#define RECOMPILE` in `script_component.hpp` to recompile the functions in-game **without reloading (or even restarting)** the mission.
