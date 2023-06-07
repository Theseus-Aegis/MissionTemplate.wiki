This page will explain the usage of the Respirator Effects function.


---

```sqf
/*
 * Author: Alganthe, Mike
 * Specified masks protect from a contamination zone while providing HUD/Sound effects.
 * Requires a marker covering an area named for damage to take effect. Can be used for multiple marker zones.
 * Provides Burn damage on Head/Torso if inside a zone without a mask.
 *
 * Call from initPlayerLocal.sqf
 *
 * Arguments:
 * 0: Player <OBJECT>
 * 1: Markers <ARRAY>
 *
 * Return Value:
 * None
 *
 * Example:
 * [_player, ["MyMarker"]] call MFUNC(respiratorEffects)
 * [_player, ["MyMarker", "MyMarkerTwo"]] call MFUNC(respiratorEffects)
 */
```

---

## Usage
This function adds an overlay and sound effects when wearing gas masks from contact DLC. It only functions once the mask is equipped.

This function takes an array of markers which are dangerous zones, only within these zones will you take damage without a respirator.

This function deals Burn damage to the Head/Torso.

If you wanted a visual area for these zones it works well with the [Contamination Gas](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Contamination-Gas) function.

The selection of masks can be changed mid-mission or beforehand in `initPlayerLocal.sqf`    
(Note: classnames placed here must be lower case.)
```sqf
MGVAR(respiratorMasks) = ["g_airpurifyingrespirator_01_f"];
```
This would overwrite the old list and only allow one type of mask to work. Any facewear can be used as a mask and the list can be updated at any point during the mission.

**Call from `initPlayerLocal.sqf`**

**Example:**
```sqf
[_player, ["marker_1", "marker_2", "marker_3"]] call MFUNC(respiratorEffects);
```