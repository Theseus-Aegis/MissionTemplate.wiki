This page will explain the usage of the Ping function.

---

```sqf
/*
 * Author: Mike
 * Creates a sonar-like marker ping on a specific location.
 * The ping will remain at the location it started on.
 * List of available colours can be found at: https://community.bistudio.com/wiki/Arma_3:_CfgMarkerColors
 *
 * Only run on the server.
 *
 * Arguments:
 * 0: Location <OBJECT>
 * 1: Marker Name (must be unique unless tracking the same object) <STRING>
 * 2: Max size of ping <NUMBER> (default: 60, max 120)
 * 3: Colour <STRING> (default: "ColorRed")
 *
 * Return Value:
 * None
 *
 * Examples:
 * [MyObject, "UniqueName"] call MFUNC(ping)
 */
```

---

## Usage
The Ping function requires an object to be the origin of the ping along with a unique name. It can be expanded on to have a longer "ping time" up to 120. The ping increases every 0.1s until it hits the maximum size (default at 60, max 120). The colour of the ping can also be changed using the list provided [here](https://community.bistudio.com/wiki/Arma_3:_CfgMarkerColors).

If this is added to an ACE Action, the object the ping comes from can be checked with `MyObject getVariable [QMGVAR(pingInProgress), false]`. It will return true only after the ping has begun, false after it ends.

The ping will not run again if it's already running once.

The ping will disappear if the location object is deleted.

**Example:**
```sqf
[MyObject, "MyUniqueName"] call MFUNC(ping);
```

**Extended Example:**
```sqf
[MyObject, "MyOtherUniqueName", 120, "ColorPink"] call MFUNC(ping);
```