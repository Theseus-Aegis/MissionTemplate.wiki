This page covers the basics of setting up Theseus missions. At this moment, there's no guides here on how to actually use the EDEN editor to make your mission (such as setting up triggers, objectives etc.), however the internet is full of guides, so you can search around. Additionally, you can also ask in the `#dev-missions` channel on Slack.

#### Contents
- [Initial Setup](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#initial-setup)
- [Importing and editing the required files from the template](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#importing-and-editing-the-required-files-from-the-template)
- [Naming Convention](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#naming-convention)
- [Disabling Apollo / Persistence](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#disabling-apollo--persistence)
- [Mission Autotest](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#mission-autotest)


## Initial Setup
To start, first download the latest version of the Mission Template:  
https://github.com/Theseus-Aegis/MissionTemplate/releases/latest  
Once downloaded, extract the files from the zip. You should have a folder named `TAC-Mission-Template`. Within this folder, you'll see 4 more folders: `compositions`, `Contract Template` and `Non-Contract Template` and `Zeus Template`.
Copy the contents of the `compositions` folder (`TAC%20Contract%20Template` and `TAC%20Non-Contract%20Template` etc.) to your Arma 3 compositions folder. The default path should be:  
`C:\Users\*USERNAME*\Documents\Arma 3 - Other Profiles\*A3 PROFILE*\compositions\`  
Now ingame, you can open your custom composition menu, where you'll see some template entries:  

[[/Images/MissionSetup/setup_example01.png]]  
`TAC Contract Template` is used for regular persistent contract missions. It contains all the units for the spawning, a respawn marker, Spectator screen etc.  
NOTE: The respawn marker is required for respawning to work correctly. This marker is only visible in the map screen of the editor. Make sure this marker is there, and that it is placed wherever you want players to respawn if they die.  

`TAC Non-Contract Template` is for non-persistent missions. This only contains the 3 headless clients, as well as a Game Master module set up for Zeus.  

You can now start working on your mission.



## Importing and editing the required files from the template
Theseus missions will need some required files found in the template, such as `description.ext`, `initPlayerLocal.sqf` etc., before they are complete.  
These files are found inside the `Contract Template` or `Non-Contract Template` folders, mentioned earlier:  

[[/Images/MissionSetup/setup_example02.png]]  
You'll first need to save your mission before you can move these files into your mission directory (make sure you follow the [naming convention](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#naming-convention) when saving your mission).  
When your mission is saved, copy the files from either the Contract or Non-Contract template, depending on what type of mission you're making.  
Then, paste the files into your mission directory where you saved the mission. The default directory is:
`C:\Users\*USERNAME*\Documents\Arma 3 - Other Profiles\*A3 PROFILE*\missions\` (or `mpmissions`, if you saved there instead).  

Once the files have been copied over, you'll need to edit some of them.  
First you'll want to open `description.ext`.  
Edit the `OnLoadName` to have the name of your mission.  
Edit the `OnLoadMission` to have a small summary. This is the text under the loading image. Keep it short, make a pun or whatever.  
Now edit the `author` line to have your name, eg. `K.Kresky, Theseus Inc.`  
Additionally, if you're making a Non-Contract mission you will need to edit the `maxPlayers` line. Replace `XX` with the number of playable slots _including_ headless clients. So if your mission has 10 playable slots, then with the headless clients the maxPlayers should be set to 13.

Next, go to your `functions` folder and open `fn_briefing.sqf`.
Edit BLUFOR briefing (and/or any other relevant sides) to contain all required information. While technically it's not required to edit this file, it is still a good idea to have your briefing here, as it means you won't have to minimize the game to check certain details for the mission.    
It is however required to fill out the briefing.sqf for Non-Contract missions, as the details would rarely be available on the website.  

The Non-Contract template has an additional entry in the briefing file, `Execution`. Due to the nature of these missions, this field is where you as the mission maker can give some rough guidelines / rules for the mission.



## Naming Convention
When saving a mission, try and follow this naming convention, as it makes it easier for server admins to sort through and figure out which mission is which:  
- **Campaign missions:** `tac_ca_CampaignNameXX_MissionName`  
Replace CampaginName with the name of your campaign. XX indicates which number the mission is in the campaign (1st mission would be 01, 2nd is 02, and so on). MissionName is the name of the mission itself.
- **Contract missions:** `tac_co_MissionName`  
Contracts are normal one-off missions that still uses Apollo, the persistence system we use.
- **Non-Contract missions:** `tac_ncoXX_MissionName`  
Non-Contracts are missions that do not use Apollo, and as such aren't persistent. They can be more specialized missions where we take a different role than our normal PMC stuff, or it can simply be backup missions in case the original planned contract cannot be done for whatever reason.  
These missions should be playable without the mission maker being available, and as such doesn't utilize Zeus.  
Replace XX with the number of max player slots in the mission (not including Headless Clients).
- **Zeus missions:** `tac_zcoXX_MissionName`  
Very similar to Non-Contract missions, except these missions do utilize Zeus.  
As with Non-Contracts, replace XX with the number of max player slots.
- **Gimmicks:** `tac_gimXX_MissionName`  
These are gimmicky gamemodes, and can be anything from racing to wild west shooting.    
As with Non-Contracts, replace XX with the number of max player slots.

For both Non-Contracts and Gimmicks, you'll need to replace XX with the number of slots your mission supports (eg, if your mission has 20 playable slots, then the mission name would be `tac_nco20_MissionName`. Remember that Headless Clients are not included here, but they should be included when setting the max player counter in the `description.ext`).  
This helps admins instantly know how many slots the mission supports.  
It is not required to do this for regular contract missions, as they would be using our normal spawn template which has a set amount of units already.    
If you wish, you can also include the version after the mission name, like so:    
`tac_nco12_SomeName_v2`    
This can help to let us know if we're using the latest version of a mission or not (in case you decide to make some updates to your mission).



## Disabling Apollo / Persistence
Apollo is the persistence system we use. It allows us to save your current position as well as loadout across missions. It even allows us to save vehicles, and their contents!  
However, for some mission types (Non-Contracts & Gimmicks) you'll want to disable Apollo.  
To do this, open your mission directory, then find and edit `cba_settings.sqf`.  
Change `force tac_apollo_enabled = true;` from `true` to `false`.  
Do remember that you'll now need to assign gear to units yourself.  
NOTE: By default, the `Contract` and `Non-Contract` files from the template already has Apollo enabled/disabled properly.



## Mission Autotest
The Mission Autotest can be used to check if there's any immediate issues with your mission.  
To use, go to your top menu bar, under `TAC` select `Autotest`, and a window will pop up.  

[[/Images/MissionSetup/setup_example03.png]]  
The autotest tool is not a way to fully "test" your mission, but rather a way to help find any immediate issues with your `description.ext` settings, as well as minor init warnings.  
Some warnings, especially init field ones, are also only potential issues, and may not actually cause harm. It can help find mistakes you might've missed, but if you know what you are doing, you can also ignore some of the warnings, depending on what the issue is. Another example would be the Apollo warning. If you're making a Non-Contract or Gimmick mode, which doesn't use Apollo, then you can of course safely ignore the warning for Apollo.