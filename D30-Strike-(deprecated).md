**NOTE! This function has been deprecated and will be removed in a future modpack update!**

This page will explain the usage of the D30 Strike function. (Derivative of [Mortar Strike](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mortar-Strike))


---

```sqf
/*
 * Author: Mike, Jonpas
 * Modified version of mortarStrike for use with CUP D30 Artillery.
 *
 * Orders D30 to fire on an area.
 * If amount fired is 0 the amount is randomly selected between 1-8
 * Marker array can be set in init.sqf (See Example 2)
 * Marker array is randomly selected but all rounds fire on the same marker.
 * Ammo types are listed as HE (0), Cluster Smoke (1), Illumination (2).
 * Note that smoke and illumination rounds do not have whistling sound effects.
 * Barrage will have mortars select a new target for every round fired.
 * Do not use more than 3 cluster smoke rounds or graphics will cut smoke effects.
 * 1 Barrage will fire all shells at 1 target.
 *
 * Arguments:
 * 0: D30 <OBJECT>
 * 1: Marker Array <ARRAY>
 * 2: Amount <NUMBER>
 * 3: Ammo Type <NUMBER>
 * 4: Barrages <NUMBER>
 *
 * Return Value:
 * None
 *
 * Examples:
 * [D30_1, ["Marker1", "Marker2"], 0, 0, 2] call MFUNC(d30Strike)
 * [D30_1, tac_MarkerArray, 0, 0, 1] call MFUNC(d30Strike)
 */
```

---

## Usage
This function is designed for usage with the CUP D30 Artillery piece. It won't work with any others.

It takes the area of preplaced marker(s) and gets positions based on the outside of the radius. If you use 1 barrage for 10 shells all shells will land at the same point, if you want different landing zones you would do 1 barrage per shell.

For amount of rounds fired if you enter 0 it will randomly select an amount from 1-8.

It can also fire HE, Smoke and Illumination rounds. By default it will fire HE.

**Called globally from a trigger.**

**Example:**
```sqf
[My_D30, ["MyMarker"]] call TAC_Mission_fnc_d30Strike;
```

**Example without defaults and multiple positions**
```sqf
[My_D30, ["MyMarker", "MyMarker2"], 0, 0, 2] call TAC_Mission_fnc_d30Strike;
```