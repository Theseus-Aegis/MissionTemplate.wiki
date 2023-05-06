This page will explain the usage of the Disable AI function.

---

```sqf
/*
 * Author: Mike
 * Faster method of using enableAI command with groups.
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
 * [[My_Group_One, My_Group_Two], "PATH"] call MFUNC(enableAI)
 * [[My_Group_One, My_Group_Two], "AUTOCOMBAT"] call MFUNC(enableAI)
 */
```

## Usage
The disable AI function allows you to easily enable certain [types](https://community.bistudio.com/wiki/disableAI) of group AI behaviour via the function instead of using the forEach loops.

Example:
```sqf
[[My_Group_One, My_Group_Two], "PATH"] call TAC_Mission_fnc_enabbleAI;
```

This should be called globally from trigger or via `init.sqf`