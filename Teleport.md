This page will explain the usage of the Teleport function.


---

```sqf
/*
 * Author: Rory, Jonpas, Mike
 * Teleports the player from base (this) to teleport locations (objects).
 * Condition to show teleport action can be set.
 * Call from initPlayerLocal.sqf
 *
 * Arguments:
 * 0: Interaction object <OBJECT>
 * 1: Teleport target object <OBJECT>
 * 2: Teleport target display name <STRING>
 * 3: Condition <CODE> (default: {true})
 * 4: Icon Path <STRING> (default: "")
 *
 * Return Value:
 * None
 *
 * Example:
 * [tpObj, tpPos, "Teleport"] call MFUNC(teleport)
 * [tpObj, tpPos, "Teleport", {TAC_Example}] call MFUNC(teleport)
 */
```

---

## Usage
This function adds an ACE Action to an object, allowing you to teleport to a specified position of an object.

This function works well using invisible helipads. One as a helper object on a door. Another as the actual position to move to.

Note: This function is considered "one-way" so if you want a return teleport the other side must have a setup there too.

**Call from `initPlayerLocal.sqf`**

**Example:**
```sqf
[Action_Object_1, Position_Object_2, "Climb to Roof"] call MFUNC(teleport);
[Action_Object_2, Position_Object_1, "Go back to Ground"] call MFUNC(teleport);
```