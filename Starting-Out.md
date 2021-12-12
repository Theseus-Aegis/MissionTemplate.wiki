This page will guide you on making your first mission with Theseus.


**Contents**
- [Working with External Files](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out#working-with-external-files)
- [The Template](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out#the-template)
- [Mission File](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out#mission-file)
- [Compositions](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out#compositions)
- [Scripts](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out#scripts)
- [Mission Making Guide](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out#mission-making-guide)
- [Binarizing and Layering](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out#binarizing-and-layering)

---
## **Working with External Files**
To open any files with the following extensions:
- `.cpp`
- `.ext`
- `.hpp`
- `.sqf`
- `.sqm`

Regular Notepad can work, but it is not recommended. There are multiple alternatives and two of the most common are [Notepad++](https://notepad-plus-plus.org/downloads/) or [Visual Studio Code](https://code.visualstudio.com/) if you're feeling adventurous.

These can help by utilising Syntax highlighting and code formatting features.

---

## **The Template**
Navigate to the [Template release](https://github.com/Theseus-Aegis/MissionTemplate/releases/latest) and download the Zip file.    

Once it has been downloaded keep it somewhere easily accessible until a new release. Unzip the file and inside you will see the following:    
[[/Images/MissionSetup/TemplateFolder.png]]    

---

## **Mission File**

To actually utilise the template you first need to have saved a mission. Then open the Editor on the map you wish to make your mission on, then `CTRL+S` and make sure you save it to `MPMissions` not just `Missions` to avoid confusion in the Wiki.

The next step is to Navigate again to your profile folder in your documents.    
`My Documents` > `Arma 3 - Other Profiles` > `Your%20Name` > `MPMissions` > `YourMissionName.MapName`

And inside the **Mission Template** folder you downloaded open the `Contract Template` folder. Here you will see a list of files:    

[[/Images/MissionSetup/ContractTemplate.png]]    
_Note: The file layout may change but the method will remain the same._

Copy every file and folder from inside here into your `MPMissions` > `YourMissionName.MapName` folder. The folder should only contain one file named `Mission.sqm` before you paste the template, **Do NOT** delete the `Mission.sqm` file.

---

## **Compositions**
The first folder inside the template is "Compositions" these make placing Theseus based assets easy to achieve. There are 2 sub-folders which are named
- Contract Compositions
- Extra Compositions

The "Contract Compositions" are the necessary ones, Extras are potentially useful tools.

[[/Images/MissionSetup/CompositionsFolder.png]]    

_Note: Over time the amount of compositions may change, but the steps will not._    

To be able to access these compositions in-game, Copy everything inside the `Contract Compositions` folder and navigate to    
`My Documents` > `Arma 3 - Other Profiles` > `Your%20Name` > `Compositions`    

Paste the files into here.

---

## **Scripts**

If you are brand new to making missions, this folder can be largely ignored for now as it is more "advanced".

For those who are more familiar with the editor and scripting, each file has an example of how it's utilised at the top of each file.

[[/Images/MissionSetup/ScriptExample.png]]

This tells you which file to call it from and the parameters it requires. If you get lost you can always ask on Slack or message a mission maker.

Additional Information for scripts can be found [here.](https://github.com/Theseus-Aegis/MissionTemplate/blob/master/README.md)

---

## **Mission Making Guide**

This itself is an actual mission you can open in-editor. It has comments, good practices and useful things to know with an example you can view for yourself. Simply copy the folder "Theseus_Mission_Making_Guide.VR" to your `MPMissions` folder and open it via the Editor.

---

## **Binarizing and Layering**

The game automatically binarizes the `mission.sqm` file upon saving. This **shall** be disabled, as removing mods from the modpack could result in you being unable to load your mission without redownloading and enabling the removed mods. Additionally it allows quick fixes to be made without opening the Editor.

Update 2.0 for Arma also added another setting named "Automatic Composition Layering" when placing the template this always messes up the role select by having some of the playable units in a layer and leaving the others out of it.

There are 2 methods of turning both settings off.

**Editor Method:**
When in the editor, navigate to the top bar > Settings > Preferences (Or CTRL+K) and uncheck "Binarize New Scenario Files" (_Note: this will not unbinarize any currently saved missions._) and "Automatic Composition Layering"

_To unbinarize a currently made mission file navigate to the top bar > Attributes > General > Uncheck "Binarize the Scenario File" then save the mission again._

**Profile Method:**
Navigate to your profile
`My Documents > Arma 3 - Other Profiles > Your%20Name >`
If you have been working with the editor before you will have a file named: `Your%20Name.3den.Arma3Profile`

Open this with a text editor, inside if you already have a `class EngineAttributes` line you can overwrite it with the code snippet below.
```
class EngineAttributes
{
	saveBinarized=0;
	placeCompositionInLayer=0;
};
```
---

After following these steps you are now ready to make your [first mission](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Your-First-Mission) for Theseus.

_[Next Page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Your-First-Mission) | [Home](https://github.com/Theseus-Aegis/MissionTemplate/wiki)_