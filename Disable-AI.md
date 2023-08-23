This page will explain the usage of the Disable AI function.

---

```sqf
/*
 * Author: Mike
 * Faster method of using disableAI command with groups.
 *
 * Types are on the wiki https://community.bistudio.com/wiki/disableAI
 *
 * Call from init.sqf
 *
 * Arguments:
 * 0: Groups <ARRAY>
 * 1: Type <STRING>
 *
 * Return Value:
 * None
 *
 * Example:
 * [[My_Group_One, My_Group_Two], "PATH"] call MFUNC(disableAI)
 * [[My_Group_One, My_Group_Two], "AUTOCOMBAT"] call MFUNC(disableAI)
 */
```

## Usage
The disable AI function allows you to easily disable certain [types](https://community.bistudio.com/wiki/disableAI) of group AI behaviour via the function instead of using the forEach loops.

Example From External Files:
```sqf
[[My_Group_One, My_Group_Two], "PATH"] call MFUNC(disableAI);
```

Example From Trigger:
```sqf
[[My_Group_One, My_Group_Two], "PATH"] call TAC_Mission_fnc_disableAI;
```

This should be called globally from trigger or via `init.sqf`