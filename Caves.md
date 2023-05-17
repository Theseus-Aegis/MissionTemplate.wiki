# This function no longer works as it should do NOT use it. Pending rewrite.


This page will explain the usage of the Caves function.


---

```sqf
/*
 * Author: Mike
 * Handles night-time cycle in caves, removes Map & MicroDAGR if player has one.
 * Will check an array of markers instead of running multiple per frame handlers on players.
 *
 * Call from initPlayerLocal.sqf.
 *
 * Arguments:
 * 0: Player <OBJECT>
 * 1: Markers <ARRAY>
 * 2: Time <NUMBER> (Optional: Default 23)
 * 3: Custom Signal <ARRAY> (Optional: Default [0.05, -70])
 *
 * Return Value:
 * None
 *
 * Example:
 * [_player, ["Marker_1"]] call MFUNC(caves);
 * [_player, ["Marker_1", "Marker_2"]] call MFUNC(caves);
 */
```

---

## Usage
_Note: This function does NOT provide a way to enter a cave system, see [Teleport](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Teleport) function.)_

This function is designed for editor-made cave systems. This checks each player locally if they are inside a marker (or markers) and set the time of day to night time. (This has no effect on anybody except the people inside the marker)

It will also remove a MicroDAGR GPS, Watch and ruin Radio signals too.

**Call from `initPlayerLocal.sqf`**

Example:
```sqf
[_player, ["Marker_1"]] call MFUNC(caves);
[_player, ["Marker_1", "Marker_2"]] call MFUNC(caves);
```

This will always require the marker or markers to be inside an array. Using
```sqf
[_player, "Marker_1"] call MFUNC(caves);
```
Will not work.
