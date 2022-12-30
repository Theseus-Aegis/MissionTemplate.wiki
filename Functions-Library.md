This page has direct links to all functions currently available in the library for immediate use with headers and usage examples. This has replaced functions being in the template although new custom ones can be added to a specific mission. The only exception from the library is `briefing`.

---

## Macro Usage
Functions INSIDE a mission file are still accessed via `FUNC(myFunction)` or `TAC_Scripts_fnc_myFunction`    
Anything from the functions library are accessed via `MFUNC(reinforcements)` or `TAC_Mission_fnc_reinforcements`

Variable Macros are also:    
**Mission Template:**
* `GVAR(myVar)` > `TAC_Scripts_MyVar`    
* `QGVAR(myVar)` > `"TAC_Scripts_MyVar"`   
  
**Functions Library:**
* `MGVAR(myVar)` > `TAC_Mission_myVar`    
* `QMGVAR(myVar)` > `"TAC_Mission_myVar"`

---

## Available Functions
* [Base Spectator](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Base-Spectator)
* [Bomber](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Bomber)
* [Caves](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Caves)
* [Collect Intel](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Collect-Intel)
* [Connect Battery To Defusable](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Connect-Battery-To-Defusable)
* [D30 Strike](https://github.com/Theseus-Aegis/MissionTemplate/wiki/D30-Strike)
* [Force Shooting](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Force-shooting)
* [Hunt](https://github.com/Theseus-Aegis/MissionTemplate/wiki/hunt)
* [Monitor Units](https://github.com/Theseus-Aegis/MissionTemplate/wiki/monitor-units)
* [Mortar Strike](https://github.com/Theseus-Aegis/MissionTemplate/wiki/mortar-strike)
* [Reaction](https://github.com/Theseus-Aegis/MissionTemplate/wiki/reaction)
* [Reinforcements](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Reinforcements)
* [Respirator Effects](https://github.com/Theseus-Aegis/MissionTemplate/wiki/respirator-effects)
* [Surrender](https://github.com/Theseus-Aegis/MissionTemplate/wiki/surrender)
* [Switch Action](https://github.com/Theseus-Aegis/MissionTemplate/wiki/switch-action)
* [Teleport](https://github.com/Theseus-Aegis/MissionTemplate/wiki/teleport)
* [Toggle Lights](https://github.com/Theseus-Aegis/MissionTemplate/wiki/toggle-lights)

---

## Custom Scripts

This section describes how to make changes to the existing library scripts or create your own specific to your mission. General scripts useful to more missions should be added to the Functions Library at least eventually, while scripts specific to the mission should live in the mission itself.

- Copy the desired script file to your mission's `functions` folder.
- Add the script to `CfgFunctions.hpp`.
- Follow the instructions found inside the specific script for how to use it (eg. where to call it from).

#### Example
- Copy `fnc_teleport.sqf` to `my_mission.Map/functions/fnc_teleport.sqf`.
- Add `DFUNC(teleport)` to `CfgFunctions.hpp`.
- Following the instructions in the script, add `[tpObj, tpPos, "Teleport"] call FUNC(teleport);` to `initPlayerLocal.sqf`.


### Development

Development defines are available in `script_component.hpp` which you can uncomment:
- `DEBUG_MODE_FULL` to enable debug mode for all functions in the template.
- `RECOMPILE` to recompile the functions in-game **without reloading (or even restarting)** the mission.