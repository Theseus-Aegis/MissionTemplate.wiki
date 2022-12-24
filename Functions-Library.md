This page has direct links to all functions currently available in the library for immediate use with headers and usage examples. This has replaced functions being in the template although new custom ones can be added to a specific mission. The only exception from the library is `fn_briefing`.

---

## Macro usage
Functions INSIDE a mission file are still accessed via `FUNC(myFunction)` or `TAC_Scripts_fnc_myFunction`    
Anything from the functions library are accessed via `MFUNC(reinforcements)` or `TAC_Mission_fnc_reinforcements`

Variable Macros are also:    
Mission Template: `GVAR(myVar)` (`TAC_Scripts_MyVar`) or `QGVAR(myVar)` (`"TAC_Scripts_MyVar"`)
Functions Library: `MGVAR(myVar)` or `QMGVAR(myVar)`

---

## Available Functions:
* [Reinforcements](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Reinforcements)