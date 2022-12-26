This page has direct links to all functions currently available in the library for immediate use with headers and usage examples. This has replaced functions being in the template although new custom ones can be added to a specific mission. The only exception from the library is `fnc_briefing`.

---

## Macro usage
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

## Available Functions:
* [Base Spectator](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Base-Spectator)
* [Bomber](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Bomber)
* [Caves](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Caves)
* [Collect Intel](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Collect-Intel)
* [Connect Battery To Defusable](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Connect-Battery-To-Defusable)
* [D30 Strike]()
* [Force Shooting]()
* [Hunt]()
* [Monitor Units]()
* [Mortar Strike]()
* [Reaction]()
* [Reinforcements](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Reinforcements)
* [Respirator Effects]()
* [Surrender]()
* [Switch Action]()
* [Teleport]()
* [Toggle Lights]()