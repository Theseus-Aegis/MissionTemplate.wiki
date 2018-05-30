_Work in progress_
#### Contents
- [Initial Setup](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Mission-Setup#initial-setup)
## Initial Setup
To set up your mission, first download the latest version of the Mission Template:  
https://github.com/Theseus-Aegis/MissionTemplate/releases  
Once downloaded, extract the files from the zip. You should have a folder named `TAC_Mission_Template_vXXX.VR` (XXX being the version number). Put this folder into your Arma 3 mission directory:  
`C:\Users\*USERNAME*\Documents\Arma 3 - Other Profiles\*A3 PROFILE*\missions\`  
(You can also choose `mpmissions` folder instead. Additionally, I usually put the template inside it's own folder named `_Templates` in order to seperate it from the rest of the missions saved here)

## Copying and pasting the template into your mission
Hop in game and open the Eden Editor, then load the downloaded template.  
You should now have a mission that looks somewhat like this:  
![Mission Template](https://i.imgur.com/5ovWcxb.png)  
Open your map (default key `M`), then click and drag to select everything. You need to do this from the map, as markers are not visible in the 3D editor, and you need to make sure the Respawn marker is selected.  
From here, you can copy everything (`CTRL+C`).  
Once you've copied everything, you can then start a new mission on the map you want. Once loaded, paste (`CTRL+V`) the template in. Confirm that you got everything (Units, Headless Client modules, Zeus/Game Master module, Spectator Screen & the Respawn Marker)

## Saving the template as a custom composition
Instead of loading the mission template and copy-pasting every time you want to make a new mission, you can instead save the template as a custom composition. To do this, start by selecting everything (don't forget the Respawn marker!).  
With everything selected, go to `Compositions` _(1)_ -> `Custom Compositions` _(2)_ and then `Save New Composition` _(3)_. Once saved, you can now go to your custom compositions, select the saved template, and then put it in your mission.  
![Save Custom Composition](https://i.imgur.com/7TgwTZ8.png)  
Note: If you do it this way, then you may need to update the saved composition when a new version of the mission template is uploaded.
Additionally, the composition doesn't save the files such as `description.ext`, `initPlayerLocal.sqf` etc., so they will still need to be manually copied into your missions.