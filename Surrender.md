This page will explain the usage of the Surrender function.


---

```sqf
/*
 * Author: Mike
 * Random chance of an enemy surrendering when being suppressed.
 * Fires everytime a bullet passes close to an enemy.
 * Call from init.sqf
 *
 * Arguments:
 * 0: Group <GROUP>
 * 1: Chance <NUMBER> (default: 10)
 *
 * Return Value:
 * None
 *
 * Example:
 * [My_Group, 50] call MFUNC(surrender)
 */
```

---

## Usage
This function will give the AI a chance for surrendering when being suppressed. Even lower chances such as 10% will still often result in AI surrendering due to overwhelming fire.

The recommended value for regular AI would be around 1-5%.

**Call from `init.sqf`**

**Example:**
```sqf
[My_Group, 1] call MFUNC(surrender);
```

**Extended Example:**
```sqf
{
    [_x, 1] call MFUNC(surrender);
} forEach [My_Group_One, My_Group_Two, My_Group_Three];
```