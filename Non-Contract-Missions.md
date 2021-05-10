This page will detail out how to make a Non-Contract mission for Theseus.

Ensure that you have read and understood the [Starting Out](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Starting-Out) page.
If you have any questions feel free to ask in the `#mission-making` channel on Slack.

#### Contents
- [Initial Setup](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Non-Contract-Missions#initial-setup)
- [Making the Briefing](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Non-Contract-Missions#making-the-briefing)
- [Finalising the Mission](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Non-Contract-Missions#finalising-the-mission)

---

## **Initial Setup**

For Non-Contract missions, the setting is not required to be Theseus related whatsoever. If you have an understanding of how to setup team compositions then feel free to do it how you please. If you don't, simply placing the Contract Template is a good start as you can edit the names and loadouts of these units.

**Example:**    
We'll start by putting down a Squad Leader and a Medic and then grouping them together. Then we'll customize these two units, making sure they have all the necessary gear.

Now we'll rename the units. The Squad Leaders `Role Description` will be set to `Squad Leader@Ares Actual`, and the Medic will be set to `Squad Medic`.

Next, we'll make a fireteam. We'll add a Team Leader, Autorifleman, Assistant Autorifleman and Rifleman (AT) to keep things small and simple, and then customize these units, and giving them proper names:

`Fireteam Leader@Ares 1`, `Autorifleman`, `Asst. Autorifleman` and `Rifleman (AT)`.

We'll copy and paste this fireteam twice, and name the second and third group `Ares 2` and `Ares 3` respectively.

For our mission, we also want a UH-60 transport helicopter. The helicopter has 2 pilots, 2 gunner seats and 12 passenger seats, so we'll add 2 pilots and 2 crewmen and group them together, then name them:

`Pilot@Helios (UH-60 [16])`, `Co-Pilot (UH-60 [16])` and the two crewmen `Gunner (UH-60 [16])`.

After saving your mission and adding the template files to it, head into `cba_settings.sqf` and change the line that says `force tac_apollo_enabled = true;` to `force tac_apollo_enabled = false;`. This will disable the persistance and gear system and allows you to set custom loadouts.

---

## **Making the Briefing**

Every mission requires a briefing along for the website along with filling out the `fn_briefing.sqf` file.

This includes the `Situation`, `Objectives` and any `Intelligence` required.

Ensure as much detail as you can is placed into this briefing as this mission may be replayed.

---

## **Finalising the Mission**

Ensure that you read and understand whats written in [Your First Mission](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Your-First-Mission)

While it is designed for beginners, it still applies as general guidelines for both Contracts and Non-Contracts.


_[Next Page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Difficulty-Guidelines) | [Previous Page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Contract-Missions) | [Home](https://github.com/Theseus-Aegis/MissionTemplate/wiki)_