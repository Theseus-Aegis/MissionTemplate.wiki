This page goes into details on how to make a Non-Contract mission for Theseus.  
First, make sure you've read and understood the [Mission Setup](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup) wiki page before continuing.  
If you have any questions, feel free to ask in the `#dev-missions` channel on Slack.  

#### Contents
- [Initial Setup](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Non-Contract-Missions#initial-setup)
- [Lobby Summary](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Non-Contract-Missions#lobby-summary)
- [Making a Spawn](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Non-Contract-Missions#making-a-spawn)
- [Making the Briefing](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Non-Contract-Missions#making-the-briefing)

---

## Initial Setup
Start by choosing the terrain you want to make a mission on, and load it through the EDEN editor from the main menu.  
From your `Custom Compositions`, put down the Contract Template. Units can be removed and replaced with ones of your own choosing.
Next, save the mission to generate a folder for the mission files you'll need.  
When saving the mission, make sure you follow the [Naming Convention](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#naming-convention) explained in the initial Mission Setup wiki page.  
So, for Non-Contract missions your mission name will be: `tac_ncoXX_MyMissionName` with _"XX"_ being the number of playable slots you have, and _"MyMissionName"_ being the name of the mission itself.  
Finally, you'll need to copy the mission files over to your newly saved mission, as described [here in the Mission Setup wiki page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#importing-and-editing-the-required-files-from-the-template).  
Don't forget to make sure you edit the `description.ext` file.

Finally, edit the `cba_settings.sqf` file and change `force tac_apollo_enabled = true;` from `true` to `false`. This will disable Apollo, allowing you to set the load-outs for the players.

---

## Lobby Summary
While not explicitly required, it's recommended for Non-Contract missions to have a lobby summary, as they help explain if the mission requires anything specific.  
To set the lobby summary, go to your `Attributes` menu at the top toolbar, then `Multiplayer`, and then under the second tab (`Lobby`) you have `Summary`.  
You can here include a very brief description of the mission, however most importantly you want to include specific slotting details. For example, if your mission requires en engineer to blow up something, or a pilot for transport, include that here. If something is just extra firepower, but not required for mission completion, don't include it.  
Additionally, while you should try and stick with helicopters that support AFM (`Advanced Flight Model`), _if_ your mission really needs something that doesn't support it, then you'll need to state in the summary which helicopter(s) doesn't support AFM.  
Refer to the [AFM Helicopters](https://github.com/Theseus-Aegis/MissionTemplate/wiki/AFM-Helicopters) wiki page to see which helicopters are AFM compatible.  
An example on how a summary could look:  
`NATO soldiers go blow stuff up | Slot transport pilot and engineers | UH-1D AFM incompatible`

---

## Making a Spawn
Since Non-Contract missions can vary greatly, It is up to you to decide what gear players get, how many units you have etc.  
That said, there are some rough guidelines you should follow.  

- When making units you need to keep in mind the order in which you place them down. This order matters, as the first unit/group is placed at the top of the lobby/role selection screen, with second unit/group as underneath and so on.  
In general, we want to divide it so we have leadership up top, their squad below them and vehicle/other specialized crews at the bottom. So for example, Ares Actual (Squad Lead) at top, 3 fireteams underneath, and then pilot/vehicle/special roles eg. HMG, Mortar crew etc.  
- Unit names need to be changed. You can do this by right clicking a unit, selecting `Attributes` and then under `Role Description` you can set a custom name for the unit. You can also add `@Group` to the end of a unit, to rename the lobby/role selection groups from `Alpha 1-1` etc. to a custom name such as `Ares Actual`, `Ares 1` and so on.  
Additionally vehicle crews need extra information. Vehicle crewmen will need the name of the vehicle they have acces to added to the end of the group name. If the vehicle is a transport vehicle, then include the number of slots the vehicle fits _including_ all crewmen (so the total amount of slots). For example, if you have a MH-6M littlebird helo in your mission, you'll need a Pilot and Co-Pilot unit with the following names: `Pilot@Helios (MH-6M [8])` and    
`Co-Pilot@Helios (MH-6M [8])` (`[8]` being the number of slots supported).  
_Note: It is in general not required to have dedicated vehicle crews for light transport vehicles such as transport trucks, technicals etc._
- You need to make sure units have all the gear they need. This generally includes basic medical equipment, radios, ammo etc.  
- You also need to make sure your units have the proper roles, eg. medics need to have the medic role. You can either make sure you select a medic or engineer "preset" for your unit before customizing it, by using a NATO Combat Life Saver or NATO Engineer (as an example), or you can set a units role by opening the units `Attributes` and under `ACE Options` set it as medic or engineer.

#### An example on how to set up a spawn for a mission:  
We'll start by putting down a Squad Leader and a Medic and then grouping them together. Then we'll customize these two units, making sure they have all the necessary gear.  
Now we'll rename the units. The Squad Leaders `Role Description` will be set to `Squad Leader@Ares Actual`, and the Medic will be set to `Squad Medic@Ares Actual`.  
Next, we'll make a fireteam. We'll add a Team Leader, Autorifleman, Assistant Autorifleman and Rifleman (AT) to keep things small and simple, and then customize these units, and giving them proper names:  
`Fireteam Leader@Ares 1`, `Autorifleman@Ares 1`, `Asst. Autorifleman@Ares 1` and `Rifleman (AT)@Ares 1`.  
We'll copy and paste this fireteam twice, and name the second and third group `Ares 2` and `Ares 3` respectively.  
For our mission, we also want a UH-60 transport helicopter. The helicopter has 2 pilots, 2 gunner seats and 12 passenger seats, so we'll add 2 pilots and 2 crewmen and group them together, then name them:  
`Pilot@Helios (UH-60 [16])`, `Co-Pilot@Helios (UH-60 [16])` and the two crewmen `Gunner@Helios (UH-60 [16])`.  

Our spawn is now set and ready to go.

---

## Making the Briefing
As Non-Contract missions may not have a briefing on the contract page on the Theseus Website, these missions will need to use the `fn_briefing.sqf`.  
In your mission folder, go to `functions` and then edit `fn_briefing.sqf`. If players play as another side (OPFOR or Independent), then you need to move all three `_player createDiaryRecord ...` entries to the correct side.  
Edit each section so they have the necessary information:
- **Situation**  
Describe the basic situation here, and include details on friendly and enemy forces.
- **Objectives**  
Give a short rundown of the objectives here, and then under the `PRIMARY` and `SECONDARY` objectives, list them. Primary objectives are required for mission completion, while secondary objectives are optional extra objectives that should be completed if possible, but not a requirement.  
Include marker links when describing an objective, so that players know where they need to go.
- **Execution**  
Since Non-Contract missions can sometimes be played impromptu with little preparation, players need to be able to play through the mission without needing to ask the mission maker questions.  
Under Execution, you'll want to include basic details which whoever is planning the mission needs to keep in mind. An example could be if there is a minefield that you need to avoid, or a specific route to take when driving/flying.