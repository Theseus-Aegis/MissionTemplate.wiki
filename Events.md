## Events

These events are designed for when locality will be an issue, call them only on one machine using the examples provided, target event can be done on a group or unit.
- `allowFleeing`
```sqf
[QMGVAR(allowFleeing), [_hunters, 0], _hunters] call CBA_fnc_targetEvent;
```

- `disableAI`
```sqf
[QMGVAR(disableAI), [_unit, "PATH"], _unit] call CBA_fnc_targetEvent;
```


- `doArtilleryFire`
```sqf
[QMGVAR(doArtilleryFire), [_gunner, [_position, _ammo, 1]], _gunner] call CBA_fnc_targetEvent;
```


- `doMove`
```sqf
[QMGVAR(doMove), [_unit, position _nearest], _unit] call CBA_fnc_targetEvent;
```


- `enableAI`
```sqf
[QMGVAR(enableAI), [_unit, "PATH"], _unit] call CBA_fnc_targetEvent;
```


- `say3D`
```sqf
[QMGVAR(say3D), [_unit, "tacr_kamikaze"]] call CBA_fnc_globalEvent;
```


- `setCombatMode`
```sqf
[QMGVAR(setCombatMode), [_hunters, "RED"], _hunters] call CBA_fnc_targetEvent;
```


- `setSpeedMode`
```sqf
[QMGVAR(setSpeedMode), [_unit, "FULL"], _unit] call CBA_fnc_targetEvent;
```


- `setUnitPos`
```sqf
[QMGVAR(setUnitPos), [_unit, "UP"], _unit] call CBA_fnc_targetEvent;
```


- `setVehicleAmmo`
```sqf
[QMGVAR(setVehicleAmmo), [_mortar, 1], _mortar] call CBA_fnc_targetEvent;
```