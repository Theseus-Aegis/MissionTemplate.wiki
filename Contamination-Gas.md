This page will explain the usage of the Contamination Gas function.


---

```sqf
/*
 * Author: Mike
 * Adds contamination gas within a marker radius.
 *
 * Call from initPlayerLocal.sqf.
 *
 * Arguments:
 * 0: Marker <STRING>
 * 1: Colour RGBA <ARRAY> (default: [1, 1, 0, 0.06])
 *
 * Return Value:
 * None
 *
 * Example:
 * ["MyMarker"] call MFUNC(contaminationGas)
 * ["MyMarker", [1, 1, 1, 0.04]] call MFUNC(contaminationGas)
 */
```

---

## Usage
This function adds gas to a pre-defined area, the gas colour can be altered from its default orange by using the second argument for RGBA colour. Changing the alpha from 0.04 is absolutely not recommended.

This works well in addition to [Respirator Effects](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Respirator-Effects).

**Call from `initPlayerLocal.sqf`**

**Example:**
```sqf
["MyMarker"] call MFUNC(contaminationGas);
```