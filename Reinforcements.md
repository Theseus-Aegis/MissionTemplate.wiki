This page will explain the usage of the Reinforcements function.


---

```sqf
/*
 * Author: Jonpas, Mike
 * Sets visibility of units, simulation and AI behaviour of a group along with any vehicles manned by the group.
 * Call from initServer.sqf
 *
 * Arguments:
 * 0: Group <GROUP>
 * 1: Disable <BOOL>
 * 2: Distance <NUMBER> (default: 0)
 * 3: Move to Nearest Player <BOOL> (default: false)
 * 4: Distance to search for player <NUMBER> (default: 1000)
 *
 * Return Value:
 * None
 *
 * Example:
 * [Test_Group_1, true] call MFUNC(reinforcements)
 * [Test_Group_1, false] call MFUNC(reinforcements)
 * [Test_Group_1, false, 50] call MFUNC(reinforcements)
 * [Test_Group_1, false, 0, true, 2000] call MFUNC(reinforcements)
 */
```

---

## Usage
This function will hide or unhide a group of units for use later, preserving behaviour, loadouts and waypoints. Will also do the same to vehicles provided a group member is inside one.

Upon unhiding units you can add a "distance" check for nearby players, if they are closer than the number specified they will not be unhidden. The distance check parameter should never be used for hiding units on mission start, only unhiding them.

When unhiding units you can also immediately have them "hunt" for players instead of relying on waypoints.

**Call from trigger with Server check or `initServer.sqf`**

**Examples:**
```sqf
[My_Group, true] call MFUNC(reinforcements); // Will hide units.
```

```sqf
if (!isServer) exitWith {};
[My_Group, false] call TAC_Mission_fnc_reinforcements; // Will unhide units via Trigger
```

**Multiple Groups**
```sqf
// Hiding Groups
{
    [_x, true] call MFUNC(reinforcements);
} forEach [My_Group_One, My_Group_Two, My_Group_Three];

// Unhiding Groups (via Trigger)
if (!isServer) exitWith {};
{
    [_x, false] call TAC_Mission_fnc_reinforcements;
} forEach [My_Group_One, My_Group_Two, My_Group_Three];
```

**Staggered unhiding**    
Note: the 10/20 in the waitAndExecute function is done in seconds, and the delay is from when the trigger is activated, not the last thing that ran.

While activating 1 or 2 groups will not be noticeable the more you activate at once the more noticeable it will become. i.e 5 groups of 10 men at once is noticeable. 2 groups is not. In this case the example below should **always** be used.

Alternatively you can also use the [Reinforcement Waves](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Reinforcement-Waves) function, it will stagger out unhiding the units every X seconds you wish. (See alternative example, will unhide all 6 groups 2 seconds apart.)    

**Example:**

```sqf
if (!isServer) exitWith {};
{
    [_x, false] call TAC_Mission_fnc_reinforcements;
} forEach [Example_Group_1, Example_Group_2];

[{
    {
        [_x, false] call TAC_Mission_fnc_reinforcements;
    } forEach [Example_Group_3, Example_Group_4];
}, [], 10] call CBA_fnc_waitAndExecute;

[{
    {
        [_x, false] call TAC_Mission_fnc_reinforcements;
    } forEach [Example_Group_5, Example_Group_6];
}, [], 20] call CBA_fnc_waitAndExecute;
```

**Alternative Example:**
```sqf
if (!isServer) exitWith {};
[[Example_Group_1, Example_Group_2, Example_Group_3, Example_Group_4, Example_Group_5, Example_Group_6], 2] call TAC_Mission_fnc_reinforcementWaves;
```

**Distance Checking**
```sqf
if (isServer) then {
    [Example_Group_1, false, 500] call TAC_Mission_fnc_reinforcements;
};
```

**Hunting**    
This codeblock will "look" for players within a 1000m radius and hunt the nearest ones.
```sqf
if (isServer) then {
    [Example_Group_1, false, 100, true, 2000] call TAC_Mission_fnc_reinforcements;
};
```