This page will explain the usage of the Reaction function.


---

```sqf
/*
 * Author: Mike
 * Adds reaction EventHandlers to AI for Patrols or Static Units
 * Types are: "Patrol", "Static" or "All"
 * Static will increase AI knowledge of shooter immediately to full for quicker return fire.
 * Patrol will have any AI moving give up their waypoints and move to engage the shooter.
 * All does both of the above.
 *
 * Call from init.sqf
 *
 * Arguments:
 * 0: Type <STRING>
 * 1: Groups <ARRAY>
 *
 * Return Value:
 * None
 *
 * Example:
 * ["Static", [My_Group_One, My_Group_Two]] call MFUNC(reaction)
 * ["Patrol", [My_Group_One]] call MFUNC(reaction)
 * ["All", [My_Group_One]] call MFUNC(reaction)
 */
```

---

## Usage
This function will make AI more reactive to fire. It has 3 modes "Static", "Patrol" and "All".
- Static mode is for AI with movement disabled, increasing AI knowledge of who is firing at them immediately for faster returned fire.
- Patrol mode is for any moving AI to give up their waypoints and move directly to engage the shooter.
- All will add both of the above.

**Call from `init.sqf`**

**Example:**
```sqf
["Static", [My_Group_One]] call MFUNC(reaction);
```

**Extended Example:**
```sqf
{
    ["All", [_x]] call MFUNC(reaction);
} forEach [My_Group_One, My_Group_Two, My_Group_Three];
```