This page is for utilising fun or immersive things in missions.

#### Contents
- [AI](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Useful-Commands#AI)

---

## A.I
This section is dedicated to things you can do with AI.

### Disable Movement
the `disableAI` command is worthwhile to use for multiple purposes.

This is designed for preventing moving, firing, cover etc. The use cases are available on the [wiki](https://community.bistudio.com/wiki/disableAI)

For the example we'll be disabling AI Pathing. They can't move, but can still turn and aim. (Disabling Move also disables turning)

The example on the wiki is
`_soldier1 disableAI "PATH";`

This would disable the soldiers ability to move. But if you wish to disable a full groups to hold a garrison position you would want the command to be ran on all of them. Give the AI group a variable name, i.e `Example_Group_1` and then in `init.sqf` you can do
```sqf
{
    {
        _x disableAI "PATH";
    } forEach (units _x);
} forEach [Example_Group_1];
```

This disables the path on every unit inside `Example_Group_1` and you can expand this for as many groups as you like by changing
`} forEach [Example_Group_1];` to `} forEach [Example_Group_1, Example_Group_2, Example_Group_3];`

Ensure that you have a comma between each group variable otherwise it will give you an error.

This example works with all of the available AI behaviours. And if you wish to re-enable any of the ones you disable, you can use the same example as above but using `enableAI` instead of `disableAI`