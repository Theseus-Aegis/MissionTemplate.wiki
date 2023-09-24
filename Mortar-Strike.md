This page will explain the usage of the Mortar Strike function.


---

```sqf
/*
 * Author: Mike, Jonpas
 * Orders mortars to fire on an area.
 * If amount fired is 0 the amount is randomly selected between 1-8
 * Markers must be either Area Markers (Ellipse or Rectangle)
 * Marker array can be set in init.sqf (See Example 2)
 * Marker array is randomly selected but all rounds fire on the same marker.
 * Ammo types are listed as HE (0), Smoke (1), Ilumination (2)
 * Barrage will have mortars select a new target for every round fired.
 * 1 Barrage will fire all shells at 1 target.
 * Using this script requires "force ace_mk6mortar_useAmmoHandling = false;" in cba_settings.sqf
 * This function also covers the use of D30 Artillery.
 *
 *
 * Arguments:
 * 0: Mortar <OBJECT>
 * 1: Marker Array <ARRAY>
 * 2: Amount <NUMBER>
 * 3: Ammo Type <NUMBER>
 * 4: Barrages <NUMBER>
 *
 * Return Value:
 * None
 *
 * Examples:
 * [Mortar1, ["Marker1", "Marker2"], 0, 0, 2] call MFUNC(mortarStrike)
 * [Mortar1, tac_MarkerArray, 0, 0, 1] call MFUNC(mortarStrike)
 */
```

---

## Usage
This function is designed for usage with the standard vanilla Mortar. It won't work with any others.

It takes the area of preplaced marker(s) and gets positions based on the outside of the radius. If you use 1 barrage for 10 shells all shells will land at the same point, if you want different landing zones you would do 1 barrage per shell.

For amount of rounds fired if you enter 0 it will randomly select an amount from 1-8.

It can also fire HE, Smoke and Illumination rounds. By default it will fire HE.

The amount of barrages must be 1 or more, 0 will not fire.

**Called globally from a trigger.**

**Example:**
```sqf
[My_Mortar, ["MyMarker"]] call TAC_Mission_fnc_mortarStrike;
```

**Example without defaults and multiple positions**
```sqf
[My_Mortar, ["MyMarker", "MyMarker2"], 0, 0, 2] call TAC_Mission_fnc_mortarStrike;
```
