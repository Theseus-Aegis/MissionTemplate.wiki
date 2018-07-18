This page covers the basics of setting up Theseus missions. At this moment, there's no guides here on how to actually use the EDEN editor to make your mission (such as setting up triggers, objectives etc.), however the internet is full of guides, so you can search around. Additionally, you can also ask in the `#dev-missions` channel on Slack.

#### Contents
- [Initial Setup](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#initial-setup)
- [Copying and pasting the template into your mission](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#copying-and-pasting-the-template-into-your-mission)
- [Importing and editing the required files from the template](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#importing-and-editing-the-required-files-from-the-template)
- [Naming Convention](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#naming-convention)
- [Disabling Apollo / Persistence](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#disabling-apollo--persistence)
- [Saving the template as a custom composition](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#saving-the-template-as-a-custom-composition)
- [Mission Autotest](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#mission-autotest)


## Initial Setup
To start, first download the latest version of the Mission Template:  
https://github.com/Theseus-Aegis/MissionTemplate/releases/latest  
Once downloaded, extract the files from the zip. You should have a folder named `TAC-Mission-Template`. Within this folder, you'll see 3 more folders: `compositions`, `Contract Template` and `Non-Contract Template`.
Copy the contents of the `compositions` folder (`TAC%20Contract%20Template` and `TAC%20Non-Contract%20Template`) to your Arma 3 compositions folder. The default path should be:  
`C:\Users\*USERNAME*\Documents\Arma 3 - Other Profiles\*A3 PROFILE*\compositions\`  
Now ingame, you can open your custom composition menu:  

![](https://box.saurusrex.net/public/TAC/TAC_Wiki_Imgs/MissionSetup/setup_example01.png?)



## Copying and pasting the template into your mission
Hop in game and open the Eden Editor, then load the downloaded template.  
You should now have a mission that looks somewhat like this:  

![Mission Template](https://i.imgur.com/5ovWcxb.png)  
Open your map (default key `M`), then click and drag to select everything. You need to do this from the map, as markers are not visible in the 3D editor, and you need to make sure the Respawn marker is selected.  
From here, you can copy everything (`CTRL+C`).  
Once you've copied everything, you can then start a new mission on the map you want. Once loaded, paste (`CTRL+V`) the template in. Confirm that you got everything (Units, Headless Client modules, Zeus/Game Master module, Spectator Screen & the Respawn Marker)



## Importing and editing the required files from the template
Theseus missions will need the required files found in the template, such as `description.ext`, `initPlayerLocal.sqf` etc., before they are complete.  
Make sure you've saved your mission first, as otherwise there won't be a mission folder for you to copy these files into.  
Go to wherever you've saved the Mission Template, and select everything except for the `mission.sqm` file:  

![Selection of files](https://i.imgur.com/lvrSpEz.png)  
Copy these files and then paste them into your new mission you are making. (Remember, you need to save your mission before it has a folder. The folder will be in your Arma 3 mission directory, as explained in the [initial setup](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#initial-setup)).

Once the files have been copied over, you'll need to edit some of them.  
First you'll want to open `description.ext`.  
Edit the `OnLoadName` to have the name of your mission.  
Edit the `OnLoadMission` to have a small summary. This is the text under the loading image. Keep it short, make a pun or whatever.  
Finally, edit the `author` line to have your name, eg. `K.Kresky, Theseus Inc.`

Next, go to your `functions` folder and open `fn_briefing.sqf`.
Edit BLUFOR briefing (and/or any other relevant sides) to contain all required information. While technically it's not required to edit this file, it is still a good idea to have your briefing here, as it means you won't have to minimize the game to check certain details for the mission. This is especially true for Non-Contracts / Backup missions where there may not be a briefing page on the website.



## Naming Convention
When saving a mission, try and follow this naming convention, as it makes it easier for server admins to sort through and figure out which mission is which:  
- **Campaign missions:** `tac_ca_CampaignNameXX_MissionName`  
Replace CampaginName with the name of your campaign. XX indicates which number the mission is in the campaign (1st mission would be 01, 2nd is 02, and so on). MissionName is the name of the mission itself.
- **Contract missions:** `tac_co_MissionName`  
Contracts are normal one-off missions that still uses Apollo, the persistence system we use.
- **Non-Contract missions:** `tac_ncoXX_MissionName`  
Non-Contracts are missions that do not use Apollo, and as such aren't persistent. They can be more specialized missions where we take a different role than our normal PMC stuff, or it can simply be backup missions in case the original planned contract cannot be done for whatever reason.  
- **Gimmicks:** `tac_gimXX_MissionName`  
These are gimmicky gamemodes, and can be anything from racing to wild west shooting.  

For both Non-Contracts and Gimmicks, you'll need to replace XX with the number of slots your mission supports (eg, if your mission has 20 playable slots, then the mission name would be `tac_nco20_MissionName`. Remember that Headless Clients are not included here, but they should be included when setting the max player counter in the `description.ext`).  
This helps admins instantly know how many slots the mission supports.  
It is not required to do this for regular contract missions, as they would be using our normal spawn template which has a set amount of units already.



## Disabling Apollo / Persistence
Apollo is the persistence system we use. It allows us to save your current position as well as loadout across missions. It even allows us to save vehicles, and their contents!  
However, for some mission types (Non-Contracts & Gimmicks) you'll want to disable Apollo.  
To do this, open your mission directory, then find and edit `cba_settings.sqf`.  
Change `force tac_apollo_enabled = true;` from `true` to `false`.  
Do remember that you'll now need to assign gear to units yourself.



## Saving the template as a custom composition
Instead of loading the mission template and copy-pasting every time you want to make a new mission, you can instead save the template as a custom composition. To do this, start by selecting everything (don't forget the Respawn marker!).  
With everything selected, go to `Compositions` _(1)_ -> `Custom Compositions` _(2)_ and then `Save New Composition` _(3)_. Once saved, you can now go to your custom compositions, select the saved template, and then put it in your mission.  

![Save Custom Composition](https://i.imgur.com/7TgwTZ8.png)  
Note: If you do it this way, then you may need to update the saved composition when a new version of the mission template is uploaded.  
Additionally, the composition doesn't save the files such as `description.ext`, `initPlayerLocal.sqf` etc., so they will still need to be manually copied into your missions.



## Mission Autotest
The Mission Autotest can be used to check if there's any immediate issues with your mission.  
To use, go to your top menu bar, under `TAC` select `Autotest`, and a window will pop up.  

![Autotest Example](https://i.imgur.com/U81SLrX.png)

The autotest tool is not a way to fully "test" your mission, but rather a way to help find any immediate issues with your `description.ext` settings, as well as minor init warnings.  
Some warnings, especially init field ones, are also only potential issues, and may not actually cause harm. It can help find mistakes you might've missed, but if you know what you are doing, you can also ignore some of the warnings, depending on what the issue is. Another example would be the Apollo warning. If you're making a Non-Contract or Gimmick mode, which doesn't use Apollo, then you can of course safely ignore the warning for Apollo.