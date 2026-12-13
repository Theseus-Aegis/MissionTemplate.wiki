This page will explain the usage of the Artillery function.


---

```sqf
/*
 * Author: Mike, Jonpas
 * Orders any artillery to fire on a given target, each round will be fired on a different point on a random marker provided.
 * If the amount is 0 it will choose randomly between 1-8.
 * Ammo Types are HE (0), Smoke (1) and Illumination OR Cluster (3), Illumination is only available to D30 and Mortars. Cluster munitions are available to cannon based artillery.
 * Supersedes the old mortarStrike function.
 *
 * Call on the server.
 *
 * Arguments:
 * 0: Artillery <OBJECT>
 * 1: Marker Array <ARRAY>
 * 2: Rounds to fire <NUMBER>
 * 3: Ammo Type <NUMBER>
 * 4: Only impact perimeter <BOOL>
 *
 * Return Value:
 * 0: ETA (seconds) <NUMBER>
 * 1: Amount <NUMBER>
 *
 * Examples:
 * [Mortar, ["My_Marker", "My_Marker_1"], 5, 0] call MFUNC(artillery)
 * [Rocket_Artillery, GVAR(markerArray)] call MFUNC(artillery)
 */
```

---

## Usage
This function works the way `mortarStrike` used to, but it accepts more artillery types with delays between shots which should guarantee all rounds are fired.

Supported types and ammo types (Numbered from 0-2):
- Mortar - HE, Smoke & Illumination
- D30 - HE, Smoke & Illumination
- MLRS - HE
- Sholef Cannon - HE, Smoke & Cluster
- CSAT Sholef, same as above.
- MRL Launcher - HE

**Called from initServer.sqf**

Example:
```sqf
[Mortar, ["MyMarker"]] call MFUNC(artillery);
```

Advanced Example (Cannon Artillery firing Cluster munitions anywhere in the marker):
[CannonArtillery, ["MyMarker"], 4, 2, false] call MFUNC(artillery);
```

