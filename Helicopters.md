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

Helicopter <sup>Mod</sup> | AFM | Lift | Ropes | Notes
---------- | :-: | :---:| :---: | -----
:helicopter: [AH/H/MH-6M](a "*MELB*H6M*") <sup>MELB/Services</sup> | :heavy_check_mark: | 500 | 0/2 | :copyright: Theseus variant
:helicopter: [AW159 Wildcat](a "I_Heli_light_03*F / *Wildcat*Theseus*") <sup>Vanilla/Services</sup> | :heavy_check_mark: | 2000 | 2 (FRIES) | :copyright: Theseus variant
:helicopter: [AW101 Merlin](a "I_Heli_Transport_02*F / *Mohawk*Theseus*") <sup>Vanilla/Services</sup> | :heavy_check_mark: | 5000 | 2 | :copyright: Theseus variant
CH-47I Chinook <sup>Vanilla</sup> | :heavy_check_mark: | 12000 | 2
Ka-60 Kasatka <sup>Vanilla</sup> | :heavy_check_mark: | 2000 | 2
MH-6 / AH-6 Little Bird <sup>Vanilla</sup> | :heavy_check_mark: | 500 | 0 | **Prefer** <sup>MELB</sup>
Mi-290 / CH-54 Skycrane <sup>Vanilla</sup> | :heavy_check_mark: | 13500 | 2/4
[MQ-12 Falcon](a "*_T_UAV_03_*_F") <sup>Vanilla</sup> | :heavy_check_mark: | 0 | 0 | UAV
UH-80 Ghost Hawk <sup>Vanilla</sup> | :heavy_check_mark: | 4000 | 2 (FRIES)
|  |
**CUP** |
[MH-60(S/L)](a "CUP*MH60**") / [UH-60(M/L)](a "CUP*UH60*") <sup>CUP</sup> | :heavy_check_mark: | ? | 1/2 (FRIES)
[Mi-24(D/P/V)](a "CUP*Mi24*Dynamic*") / [Mi-35](a "CUP*Mi35_Dynamic_CZ*") <sup>CUP</sup> | :heavy_check_mark: | ? | 0 | **Not** Mi-24 Superhind <sup>CUP</sup> (separate below)
[Ka-50](a "CUP*Ka50_DL*") <sup>CUP</sup> | :heavy_plus_sign: | ? | 0
[Mi-24 Superhind](a "CUP*Mi24_Mk*") <sup>CUP</sup> | :heavy_plus_sign: | ? | 0 | Rotor damage explosion
[UH-1Y Venom](a "CUP*UH1Y*USMC") <sup>CUP</sup> | :heavy_plus_sign: | ? | 0/2 (FRIES) | Bump on entry
[AW159 Wildcat](a "CUP*AW159*") <sup>CUP</sup> | :heavy_minus_sign: | ? | 2 (FRIES) | **Prefer** AW159 Wildcat <sup>Vanilla</sup>
CH-47F <sup>CUP</sup> | :heavy_minus_sign: | ? | 3
[UH-1H](a "CUP*UH1H*") / [UH-1D](a "CUP*UH1D*GER_KSK*") <sup>CUP</sup> | :heavy_minus_sign: | ? | 2 (FRIES)
[Mi-8(AMT/MT/MTV3)](a "CUP*Mi8* / CUP*Mi17*") <sup>CUP</sup> | :heavy_minus_sign: | ? | 0/1/2
MH-47E <sup>CUP</sup> | :heavy_minus_sign: | ? | 2 | No internal sounds
SA-330 Puma HC(1/2) <sup>CUP</sup> | :heavy_minus_sign: | ? | 2
CH-53E <sup>CUP</sup> | :boom: | ? | 2

- _`*` indicates any character or nothing._

<details>
<summary><b>A list of common objects and the ability to lift them</b></summary>

Object | Liftable by | Notes
---------- | :-: | -----
Ammo Cache | 300
Basic Ammo  | 500
Basic Weapons  | 500
Equipment Box  | 20
Equipment Cache | 100
Explosives  | 500
Grenades  | 500
Launchers  | 500
Special Weapons  | 500
Supply Box  | 500
Support  | 500
Uniforms Box  | 20
Vehicle Ammo  | 1500
Weapon Cache | 100
Assault Boat | 565 |
Fennek Variants | 9700 |
HEMTT Variants | ~11000
KamAZ Variants | ~13000 | MRL & Fuel variants not slingloadable.
Karatel Variants | ~8500 |
LSV Mk. II Variants | ~4000
M-ATV Variants | ~8400
Offroad Variants | ~1500
Offroad UP Variants | ~2500
Polaris DAGOR Variants | 3413.35
Quad Bike | 280.831
SDV | 2600
Speedboat Minigun | 9002.62
Truck | 2400.04
Typhoon Variants | ~13400 | Ammo, Fuel & Transport variants not slingloadable
UGV Stomper Variants | 4266.54
Van Transport/Cargo | ~4700
Wiesel 2 Variants | ~4900
</details>