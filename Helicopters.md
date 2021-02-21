A list of helicopters and their allowed use in Theseus operations, how well they support **Advanced Flight Model (AFM)**, ACE3 fast-roping and other information.

- Only important for the helicopters players use (what the AI uses does not matter).
- Standard helicopters are marked with a :helicopter:, they should be used in Contracts as per the Theseus SOP.
  - Compositions with standard helicopters are available in the Mission Template.
- Mouse over the helicopter name to see the class name form.
- _If a helicopter is missing, leave a message in `#mission-making` channel on Slack._

---

- :heavy_check_mark: All features work, all advanced handling elements _(VRS, rotor loss, RPM limits)_, stability and animations are present.
  - **Ideal** choice everywhere.
- :heavy_plus_sign: All features work, but advanced handling elements, stability or animations are not present.
  - **Good** choice everywhere.
- :heavy_minus_sign: One or more features (analog throttle, gauges, sounds) does not work or is missing.
  - **Non-Contracts only!** Avoid if possible _(allowed as switch to SFM is automatic)_.
  - **Must be noted in the mission briefing if used!**
- :boom: Helicopter explodes on entry if player/client has AFM enabled.
  - **Banned!** Exploding helicopters are useless, switching to SFM is easily forgotten.

Helicopter <sup>Mod</sup> | AFM | Ropes | Notes
---------- | :-: | :---: | -----
:helicopter: [AH-6M](a "*MELB*AH6M*") <sup>MELB</sup> | :heavy_check_mark: | 0 | :copyright: Theseus variant
:helicopter: [H-6M](a "*MELB*H6M*") <sup>MELB</sup> | :heavy_check_mark: | 0 | :copyright: Theseus variant
:helicopter: [MH-6M](a "*MELB*MH6M*") <sup>MELB</sup> | :heavy_check_mark: | 2 | :copyright: Theseus variant
:helicopter: [MH-60(S/L)](a "CUP*MH60**") / [UH-60(M/L)](a "CUP*UH60*") <sup>CUP</sup> | :heavy_check_mark: | 1/2 (FRIES)
AW101 Merlin <sup>Vanilla</sup> | :heavy_check_mark: | 2
[AW159 Wildcat](a "I_Heli_light_03*F") <sup>Vanilla</sup> | :heavy_check_mark: | 2 (FRIES)
CH-47I Chinook <sup>Vanilla</sup> | :heavy_check_mark: | 2
Ka-60 Kasatka <sup>Vanilla</sup> | :heavy_check_mark: | 2
MH-6 / AH-6 Little Bird <sup>Vanilla</sup> | :heavy_check_mark: | 0 | **Prefer** <sup>MELB</sup>
Mi-24 / Mi-35 <sup>CUP</sup> | :heavy_check_mark: | 0 | **Not** Mi-24 Superhind <sup>CUP</sup> (separate below)
Mi-290 / CH-54 Skycrane <sup>Vanilla</sup> | :heavy_check_mark: | 2/4
UH-80 Ghost Hawk <sup>Vanilla</sup> | :heavy_check_mark: | 2 (FRIES) | **Prefer** MH-60/UH-60 <sup>CUP</sup>
UH-1Y Venom <sup>CUP</sup> | :heavy_plus_sign: | 0/2 (FRIES) | Bump on entry
[AW159 Wildcat](a "CUP*AW159*") <sup>CUP</sup> | :heavy_minus_sign: | 2 (FRIES) | **Prefer** AW159 Wildcat <sup>Vanilla</sup>
CH-47F <sup>CUP</sup> | :heavy_minus_sign: | 3
Mi-24 Superhind <sup>CUP</sup> | :heavy_minus_sign: |
MH-47E <sup>CUP</sup> | :heavy_minus_sign: | 2 | No internal sounds
SA-330 Puma HC(1/2) <sup>CUP</sup> | :heavy_minus_sign: | 2
CH-53E <sup>CUP</sup> | :boom: | 2

- _Last updated: 2020-11-22_
- _`*` indicates any character or nothing._

_[Next Page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/TAC-Resources) | [Previous Page](https://github.com/Theseus-Aegis/MissionTemplate/wiki/Difficulty-Guidelines)_