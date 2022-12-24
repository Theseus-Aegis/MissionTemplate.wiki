This page has direct links to all functions currently available in the library for immediate use with headers and usage examples. This has replaced functions being in the template although new custom ones can be added to a specific mission. The only exception from the library is `fn_briefing`.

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
* [baseSpectator]()
* [bomber]()
* [caves]()
* [collectIntel]()
* [connectBatteryToDefusable]()
* [d30Strike]()
* [forceShooting]()
* [hunt]()
* [monitorUnits]()
* [mortarStrike]()
* [reaction]()
* [Reinforcements](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Reinforcements)
* [respiratorEffects]()
* [surrender]()
* [switchAction]()
* [teleport]()
* [toggleLights]()