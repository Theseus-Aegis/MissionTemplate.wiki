This page will detail what goes into the "Quality Checklist"

You should move through this list yourself and ensure it is fully ready by the time it is submitted.

---

**Contents**
  * [Naming Convention](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#Naming-Convention)
  * [Description](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#description)
  * [Briefing](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#briefing)
  * [Autotest](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#autotest)
  * [Triggers](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#triggers)
  * [Scripts](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#scripts)
  * [Slot Order](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#slot-order)
  * [DLC](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Quality-Checklist#dlc)

---

## **Naming Convention**
Every mission submitted should follow the naming convention with no exceptions.

**Note:** When editing your mission folder to utilise the naming convention do **NOT** delete the `.MapName` part at the end. This tells the game what map the mission is for.

- **Campaign Missions:**   
`tac_ca_CampaignNameXX_MissionName`

Replace `CampaignName` with the name of your campaign, the XX indicates which number the mission is in the campaign starting from 01.

`MissionName` is the mission name itself.

- **Contract Missions**    
`tac_co_MissionName`

Contracts are normal one-off missions that utilises Apollo, the persistence system we use.

- **Non-Contract Missions**    
`tac_ncoXX_missionName`

Non-Contracts are missions that do not use Apollo, and as such aren't persistent. They can be more specialized missions where we take a different role than our normal PMC stuff, or it can simply be backup missions in case the original planned contract cannot be done for whatever reason.

Ideally Non-Contracts should have 32 player slots.

- **Zeus Missions**    
`tac_zcoXX_MissionName`

Very similar to Non-Contract missions, except these missions do utilize Zeus. As with Non-Contracts, replace XX with the number of max player slots.

- **Gimmick Missions**    
`tac_gimXX_MissionName`

These are gimmicky gamemodes, and can be anything from racing to wild west shooting. As with Non-Contracts, replace XX with the number of max player slots.

- **Special Operations**    
`tac_specXX_MissionName`

These are missions which use the "Special Operations" modpack and will be played on the Special Operations server, replace XX with the number of max player slots.

---

## **Description**
Once your mission is completed, navigate to your mission folder and open the `Description.ext` file.

In here you will find 3 lines in particular that need to be edited.

```sqf
OnLoadName = "MISSION NAME";
OnLoadMission = "MISSION SUMMARY";
author = "YOUR NAME, Theseus Inc.";
```

- The "MISSION NAME" is whatever you decided to call your mission.
- The "MISSION SUMMARY" is a short tagline that appears under the map when loading in.
- The "YOUR NAME, Theseus Inc." Should be your full name i.e "Tyrone Woods, Theseus Inc."

You should not remove lines, or edit any other part of this file.

### **Limited-Slot Non-Contracts**

If your mission is designed based around a small team and **the current mission master has allowed it**, you must navigate to `admin\Description.ext`

In here you will find the following lines
```sqf
class Header {
    gameType = "COOP";
    minPlayers = 1;
    maxPlayers = 36;
};
```

- `minPlayers` should never be changed, the minimum player is always 1.
- `maxPlayers` should be changed to accomodate however many slots you are allowing in the mission, i.e 15 player missions + 1 headless client means the `maxPlayers` would be 16.

---

## **Briefing**

The briefing must be filled out fully before the mission is submitted. To do this navigate into `functions\fn_briefing.sqf`

Here you will find the `Intelligence`, `Equipment`, `Objectives` & `Situation` sections.

Each section needs to have complete information as this will be what is posted to the details on the website.

Under Equipment, if you have 6 Arcadian GTs and 1 MH-60 you should have the following:
```
<br/><font color='#0ECE68'>GROUND ASSETS:</font color>
<br/>- 6x Arcadian GT
<br/>
<br/><font color='#0ECE68'>AIR ASSETS:</font color>
<br/>- 1x MH-60
```

If the mission has a lot of equipment adding a newline with `<br/>` is a line break.

The **only** sections allowed to be removed are stated as such in the briefing file itself.

---

## **Autotest**

The mission autotest will help detect any issues in your current mission, ideally this should all read with green checkmarks within reason.

[[/Images/MissionSetup/AutotestPass.png]]    

This states that there are no outstanding issues.

[[/Images/MissionSetup/AutotestWarn.png]]    

This states in the findings that there is a warning, this may be ignored or the mission master may explain how you can correct this.

If any of the boxes have failed this must be corrected before the mission is submitted for review.

---

## **Triggers**

Any triggers utilised in the mission will be checked to ensure that they will function when the time comes. However, triggers should not be enormously big if it is not necessary as stated in the [Your First Mission](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Your-First-Mission) page.

Unless a trigger is repeatable, delete it after use. (Ensure the `deleteVehicle` is wrapped in `if (isServer) then {`
```sqf
if (isServer) then {
    [{
        deleteVehicle MY_TRIGGER;
    }, [], 5] call CBA_fnc_waitAndExecute;
};
```

---

## **Scripts**

If you have included any scripts you found online, but did not ask if its acceptable to utilise it, do not be surprised if you're told to remove it. Performance in Theseus missions is key.

---

## **Slot Order**

When previewing your mission in multiplayer the role selection screen should immediately select Blufor and list the playable slots. These should be in order.

- Actual
- Ares 1
- Ares 2
- Ares 3
- Helios

If role select is blank and it hasn't "pre-selected" blufor, go back to the editor and copy (CTRL+C) the headless client module that came with the template. Delete them, then paste (CTRL+V) them back in. This will make blufor the primary role select instead of the headless client.

---

## **DLC**

If any mission is going to require any DLCs beside Apex it must be noted somewhere in the mission parameters.

If specific slots require a specific DLC simply add it to the role description; `Rifleman (Contact DLC)`

---
## **Final Note**

Once your mission is submitted, it is submitted. If you submit another version it will be re-checked. If something is placed back into the mission file after you were told to remove it, the mission will not be played.

The review on your mission is not negotiable, if you are told something will not work or is not acceptable then it is final.

Causing multiple issues or frequently submitting incomplete missions will simply end with your missions being extremely low priority or you will be prevented from making any. Reviewing them takes time and it is unfair on the current mission master to expect them to constantly tell you it's not ready.


_[Next Page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Useful-Commands) | [Previous Page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/TAC-Resources) | [Home](https://github.com/Theseus-Aegis/MissionTemplate/wiki)_
