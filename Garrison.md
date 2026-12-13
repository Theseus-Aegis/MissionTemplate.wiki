This page will explain the usage of the Garrison function.


---

```sqf
/*
 * Author: Mike
 * Garrisons groups into nearby buildings
 * Handles spacing of unit positions, no position occupied can have another position within the spacing radius.
 *
 * Call from initServer.sqf
 *
 * Arguments
 * 0: Groups <ARRAY>
 * 1: Radius <NUMBER> (default: 50)
 * 2: Spacing <NUMBER> (default: 1)
 *
 * Return Value:
 * None
 *
 * Example:
 * [[Group_1, Group_2]] call FUNC(garrison)
 */
```

## Usage
The function finds garrisonable positions in nearby buildings within the provided radius. Moves the AI to it, disabling pathing. In editor multiplayer testing it will inform you if there aren't enough available positions in the radius for all the units, otherwise they'll be nearby standing around.

Has a configurable radius between garrisoned positions (usually prevents 2 AI from occupying the same immediate space).

**Called from initServer.sqf**

Example:
```sqf
[[MyGroup_1, MyGroup_2]] call MFUNC(garrison);
```

Advanced Example (2 Groups, smaller radius with bigger separation of units)
```sqf
[[MyGroup_1, MyGroup_2], 40, 0.5] call MFUNC(garrison);
```
