[[/Images/TACResources/tacr_Icon.png]]

---
**Theseus Resources** is a collection of resources, such as images and sound files, that mission makers can use for their missions without having to increase the size of the mission itself.

This wiki page will have previews of the different files the mod adds, as well as the paths and classnames so they are easy to copy-paste into your missions.

---

# Images
To add an image to an object, such as a sign or a whiteboard, the easiest way is to open the object's attributes, and then at the bottom insert the image path.

[[/Images/TACResources/tacr_Example01.png]]

---

## Maps
### Whiteboard maps
These images are intended to be used on the whiteboard object, and may not show up correctly if used on other objects.
<details><summary>Bukovina</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_bukovina.paa`

[[/Images/TACResources/previews/maps/wb_bukovina.png]]
</details>

<details><summary>Bystrica</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_bystrica.paa`

[[/Images/TACResources/previews/maps/wb_bystrica.png]]
</details>

<details><summary>Chernarus</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_chernarus.paa`

[[/Images/TACResources/previews/maps/wb_chernarus.png]]
</details>

<details><summary>Chernarus Winter</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_chernaruswinter.paa`

[[/Images/TACResources/previews/maps/wb_chernaruswinter.png]]
</details>

<details><summary>Dingor</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_dingor.paa`

[[/Images/TACResources/previews/maps/wb_dingor.png]]
</details>

<details><summary>Hellanmaa</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_hellanmaa.paa`

[[/Images/TACResources/previews/maps/wb_hellanmaa.png]]
</details>

<details><summary>Ihantala</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_ihantala.paa`

[[/Images/TACResources/previews/maps/wb_ihantala.png]]
</details>

<details><summary>Ihantala Winter</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_ihantalawinter.paa`

[[/Images/TACResources/previews/maps/wb_ihantalawinter.png]]
</details>

<details><summary>Isla Abramia</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_abramia.paa`

[[/Images/TACResources/previews/maps/wb_abramia.png]]
</details>

<details><summary>Isla Duala</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_duala.paa`

[[/Images/TACResources/previews/maps/wb_duala.png]]
</details>

<details><summary>Lingor</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_lingor.paa`

[[/Images/TACResources/previews/maps/wb_lingor.png]]
</details>

<details><summary>Lythium</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_lythium.paa`

[[/Images/TACResources/previews/maps/wb_lythium.png]]
</details>

<details><summary>Panthera</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_panthera.paa`

[[/Images/TACResources/previews/maps/wb_panthera.png]]
</details>

<details><summary>Panthera (Winter)</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_pantherawinter.paa`

[[/Images/TACResources/previews/maps/wb_pantherawinter.png]]
</details>

<details><summary>Proving Grounds</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_provinggrounds.paa`

[[/Images/TACResources/previews/maps/wb_provinggrounds.png]]
</details>

<details><summary>Ruha</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_ruha.paa`

[[/Images/TACResources/previews/maps/wb_ruha.png]]
</details>

<details><summary>Shapur</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_shapur.paa`

[[/Images/TACResources/previews/maps/wb_shapur.png]]
</details>

<details><summary>Takistan</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_takistan.paa`

[[/Images/TACResources/previews/maps/wb_takistan.png]]
</details>

<details><summary>Takistan Mountains</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_takistanmountains.paa`

[[/Images/TACResources/previews/maps/wb_takistanmountains.png]]
</details>

<details><summary>Zargabad</summary>

**Path:**  
`x\tacr\addons\images\maps\wb_zargabad.paa`

[[/Images/TACResources/previews/maps/wb_zargabad.png]]
</details>

---

## Signs
<details><summary>Armory</summary>

**Path:**  
`x\tacr\addons\images\signs\armory.paa`

[[/Images/TACResources/previews/signs/armory.png]]
</details>

<details><summary>Armory & Briefing</summary>

**Path:**  
`x\tacr\addons\images\signs\armorybriefing.paa`

[[/Images/TACResources/previews/signs/armorybriefing.png]]
</details>

<details><summary>Briefing</summary>

**Path:**  
`x\tacr\addons\images\signs\briefing.paa`

[[/Images/TACResources/previews/signs/briefing.png]]
</details>

<details><summary>Reminder</summary>

**Path:**  
`x\tacr\addons\images\signs\reminder.paa`

**Note:** This image is for a whiteboard.

[[/Images/TACResources/previews/signs/reminder.png]]
</details>

---

## Loading Screens
These images are intended to replace the mission loading screen and should be set via the `loadScreen` attribute in `MissionTemplate/template/admin/description.ext`.

```sqf
// Mission Settings
onLoadIntroTime = 1;
onLoadMissionTime = 1;
loadScreen = "x\tacr\addons\images\general\MissionLoad.paa";
```

<details><summary>Default</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad.png]]
</details>

<details><summary>Non-Contract</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoadNC.paa`

[[/Images/TACResources/previews/missionloads/MissionLoadNC.png]]
</details>

<details><summary><strong>Terrain</strong></summary>

<details><summary>Arid</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad10.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad10.png]]
</details>

<details><summary>Coast</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad11.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad11.png]]
</details>

<details><summary>Desert</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad12.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad12.png]]
</details>

<details><summary>Highland</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad13.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad13.png]]
</details>

<details><summary>Mediterran</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad14.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad14.png]]
</details>

<details><summary>Snow</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad15.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad15.png]]
</details>

<details><summary>Tropical</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad16.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad16.png]]
</details>

<details><summary>Woodland</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad17.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad17.png]]
</details>

<details><summary>Underground</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad3.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad3.png]]
</details>

</details>

<details><summary><strong>Urban</strong></summary>

<details><summary>Eastern Europe</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad1.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad1.png]]
</details>

<details><summary>Airport</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad21.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad21.png]]
</details>

<details><summary>Industrial</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad22.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad22.png]]
</details>

<details><summary>Mediterran</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad23.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad23.png]]
</details>

<details><summary>Middle East</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad24.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad24.png]]
</details>

<details><summary>Middle East (Modern)</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad25.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad25.png]]
</details>

<details><summary>Seaport</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad26.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad26.png]]
</details>

<details><summary>Tropcial</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad27.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad27.png]]
</details>

</details>

<details><summary><strong>Special</strong></summary>

<details><summary>Boat</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad2.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad2.png]]
</details>

<details><summary>Chemical</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad4.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad4.png]]
</details>

<details><summary>EOD</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad5.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad5.png]]
</details>

<details><summary>Paradrop</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad6.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad6.png]]
</details>

<details><summary>Helicopter</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad7.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad7.png]]
</details>

<details><summary>APC</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad8.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad8.png]]
</details>

<details><summary>Training</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad9.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad9.png]]
</details>

</details>

<details><summary><strong>Time & Weather</strong></summary>

<details><summary>Dawn</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad18.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad18.png]]
</details>

<details><summary>Night</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad19.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad19.png]]
</details>

<details><summary>NVG</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad20.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad20.png]]
</details>

<details><summary>Clear</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad28.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad28.png]]
</details>

<details><summary>Fog</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad29.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad29.png]]
</details>

<details><summary>Overcast</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad30.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad30.png]]
</details>

<details><summary>Rain</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad31.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad31.png]]
</details>

<details><summary>Storm</summary>

**Path:**  
`x\tacr\addons\images\general\MissionLoad32.paa`

[[/Images/TACResources/previews/missionloads/MissionLoad32.png]]
</details>

</details>

---

# Sounds

## Sound Previews
[Sound Previews](https://www.youtube.com/watch?v=3_WQVP1r0V0)

_Note: May not contain all sounds, But does contain the more popular ones as of 06-11-2020_

## Ambience
There's different ways to use ambient sound effects. The most simple way to use them would be to use a trigger, which is set to play a selected SFX sound. SFX sounds automatically loop and are 3D positioned, so they're handy for ambience such as radio chatter coming from a radio object, without needing to write scripts that loop.
An example on how to use the radio chatter sound:
Place your "source" object emitting the sound (eg a radio), and a trigger with a radius of 25m inside the radio.
The radius can be changed, and you may consider doing it depending on where your object is. The sound doesn't care much about buildings, so if your radio is inside a house, you may want a smaller radius instead for example.

[[/Images/TACResources/tacr_Example02.png]]

Next, open the trigger settings.
Set the activation to `Any Player`, make it repeatable, and then in the condition put in `player in thisList`
Finally go to the bottom, under `Trigger: Effects` and under SFX choose the sound you want to be played.

[[/Images/TACResources/tacr_Example03.png]]

Now, when a player enters the trigger area, the sound will start playing. It will automatically loop when finished, and if the player leaves the trigger the sound will stop. Setting the trigger to repeatable means that if the player enters the area again, the sound will continue.
Note that the sound is local. If player A enters the trigger, and player B enters the trigger 10 seconds later, they will not hear the exact same thing. It could be possible to play around with something like [playSound3D](https://community.bistudio.com/wiki/playSound3D), which is executed on the server, however then you'll need to start making a script that loops by itself. For the simple purpose of something like radio chatter, the method explained above works fine.

### Classnames & Paths
- Radio Chatter - Chinese
`tacr_amb_radiochatter_chi`
`x\tacr\addons\sounds\ambience\radiochatter_chi.ogg`

- Radio Chatter - English
`tacr_amb_radiochatter_eng`
`x\tacr\addons\sounds\ambience\radiochatter_eng.ogg`

- Radio Chatter - Russian
`tacr_amb_radiochatter_rus`
`x\tacr\addons\sounds\ambience\radiochatter_rus.ogg`

## Effects
Effects can be used in similar ways as ambient sounds, as in you can set up a trigger to play the sound (Effect sounds will be under the `Sound` category, not the `SFX` category).
That said, it may be more ideal to use commands (such as [playSound](https://community.bistudio.com/wiki/playSound) or [playSound3D](https://community.bistudio.com/wiki/playSound3D)) to play a sound instead, as it can give more control.

### Classnames & Paths
- Banzai Attack
`tacr_sfx_banzai`
`x\tacr\addons\sounds\effects\banzai.ogg`

- Punji Trap
`tacr_sfx_punjitrap`
`x\tacr\addons\sounds\effects\punjitrap.ogg`

## Fun
"Fun" is essentially a category for sounds intended for gimmicky stuff. They are used in the same ways as "[Effects](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Resources#effects)" sounds are.

### Classnames & Paths
- Duck Hunt Theme
`tacr_fun_duckhunt`
`x\tacr\addons\sounds\fun\duckhunt.ogg`

- High Noon
`tacr_fun_highnoon`
`x\tacr\addons\sounds\fun\highnoon.ogg`

- Tetris 99
`tacr_fun_tetris99`
`x\tacr\addons\sounds\fun\tetris99.ogg`

- Wild West Theme
`tacr_fun_wildwest`
`x\tacr\addons\sounds\fun\wildwest.ogg`

---

## Alternative Sound Method
A different way of utilising sounds so they emit from an actual object is to utilise the command [createSoundSource](https://community.bistudio.com/wiki/createSoundSource)

This can be activated so it will continuously play the sound on a loop emitting from an object of your choosing, and later deleted with the `deleteVehicle` command.

`_soundSource = createSoundSource ["LittleDog", position player, [], 0]`

The example from the wiki uses `"LittleDog"` as the reference to the sound.
You can also replace "player" with any objects variable name to have it emit from that location.

An implementation from one of our previous missions:

`tac_soundAlarm = createSoundSource ["Sound_Alarm", position loudSpeaker, [], 0];`

To clear this alarm you can simply use
`deleteVehicle tac_SoundAlarm;`

**NOTE:** When utilising `createSoundSource` you must remember to only execute the sound on the server, otherwise it will execute for every player and duplicate the sound.

```sqf
if (isServer) then {
    tac_soundAlarm = createSoundSource ["Sound_Alarm", position loudSpeaker, [], 0];
};
```

**List of Vanilla sounds:**
- "Sound_Alarm"
- "Sound_Alarm2"
- "Sound_BattlefieldExplosions"
- "Sound_BattlefieldFirefight"
- "Sound_Fire"
- "Sound_SmokeWreck1"
- "Sound_SparklesWreck1"
- "Sound_SparklesWreck2"
- "Sound_Stream"

**List of Resources sounds:**
- "tacr_v_amb_radiochatter_chi" (Radio Chatter Chinese)
- "tacr_v_amb_radiochatter_eng" (Radio Chatter English)
- "tacr_v_amb_radiochatter_rus" (Radio Chatter Russian)
- "tacr_v_amb_generator" (Generator)
- "tacr_v_amb_jeering_crowd" (Jeering Crowd)
- "tacr_v_amb_stormwind_01" (Stormy Winds 01)
- "tacr_v_amb_stormwind_02" (Storm Winds 02)
- "tacr_v_amb_stormwind_03" (Storm Winds 03)
- "tacr_v_sfx_geigerhigh" (Geiger Counter - High)
- "tacr_v_sfx_geigernormal" (Geiger Counter - Normal)
- "tacr_v_sfx_geigerlow" (Geiger Counter - Low)
