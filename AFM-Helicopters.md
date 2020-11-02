A list of helicopters which currently support the **Advanced Flight Model**, as well as how well they support it and other things such as fast-roping compatibility.  

- This list is only important for the helicopters we, the players, will use. What the AI uses does not matter.
- Standard helicopters are marked with a :helicopter:, they should be used primarily as per the SOP.
- It is noted how well they support AFM (refer to [compatibility legend below](#compatibility-legend)), as well as their support for fast-roping.
- It is noted in what types of missions each category may be used in the [mission category preference below](#mission-category-preference).
- If you believe this list is outdated, then you can bring it up in the `#dev-missions` channel or contact `jonpas` directly on Slack - note the helicopter in question and it will be tested and updated or added.

Mod & Name | AFM | Fast-Roping | Notes
---- | :-: | :---------: | -----
**Vanilla** | **P** | **Realistic**
AW101 Merlin | P | 2 ropes
AW159 Wildcat | P | 2 ropes, FRIES
CH47I Huron | P | 2 ropes
Ka-60 Kasatka | P | 2 ropes
MH-6 / AH-6 Little Bird <sub>_(use MELB)_</sub> | P | 0 ropes
Mi-290 Taru / CH-54 Skycrane (Bench) | P | 4 ropes
Mi-290 Taru / CH-54 Skycrane (Transport) | P | 2 ropes
UH-80 Ghost Hawk <sub>_(use CUP MH-60/UH-60)_</sub> | P | 2 ropes, FRIES
**CUP** | **Mixed** | **Realistic**
AW159 Wildcat | INOP | 2 ropes, FRIES
Mi-24/Mi-35 | P | 0 ropes
-> Mi-24 Superhind | INOP |
MH-60(S/L) / UH-60(M/L) :helicopter: | P | 1 or 2 rope(s), FRIES
MH-47E | INOP | 0 rope(s) (2 in >1.12.0) | no sounds
SA-330 Puma HC(1/2) | INOP | 2 ropes
UH-1Y Venom | FC+ | 0 ropes | bump on entry
-> UH-1Y Venom Transport | FC+ | 2 ropes, FRIES | bump on entry
**MELB** | **P** | **Realistic**
AH-6M :helicopter: <sub>_(Theseus variant)_</sub> |  P | 0 ropes
H-6M :helicopter: <sub>_(Theseus variant)_</sub> | P | 0 ropes
MH-6M :helicopter: <sub>_(Theseus variant)_</sub> | P | 2 ropes

_Last updated: 2020-11-02_

---

## Mission Category Preference

_The following are preferences, they may not be followed exactly to the word, this shows ideal situation (except Explodey category, which is banned in all cases)._

Designation | Short | Campaigns | Contracts | Non-Contracts
----------- | :---: | :-------: | :-------: | :-----------:
**Perfect** | **P** | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**Feature-Complete+** | **FC+** | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**Feature-Complete** | **FC** | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark:
**Incompatible** | **INOP** | :x: | :x: | :heavy_minus_sign:
**Explodey** | :boom: | :x: | :x: | :x:

- **All:**
  - **Explodey (:boom:)** is BANNED, exploding helicopters are useless, switching to SFM is easily forgotten.
- **Campaigns:**
  - **Feature-Complete+ (FC+)** or higher.
- **Contracts:**
  - **Feature-Complete (FC)** or higher.
  - Not ideal for campaigns, avoid if possible.
- **Non-Contracts:**
  - **Incompatible (INOP)** or higher. Avoid if possible. Allowed because it does not require the pilot to manually switch the setting to SFM (it is automatically used).

---

## Compatibility Legend

Designation | Short | Features | Handling | Misc
----------- | :---: | :------: | :------: | :--:
**Perfect** | **P** | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:
**Feature-Complete+** | **FC+** | :heavy_check_mark: | :heavy_minus_sign: | :x:
**Feature-Complete** | **FC** | :heavy_check_mark: | :x: | :x:
**Incompatible** | **INOP** | :x: | :x: | :x:
**Explodey** | :boom: | :boom: | :boom: | :boom:

- **Perfect (P):** All features work, all advanced handling features present (VRS, rotor damage/loss and RPM limits), auto-hover stable, pilot animations correct.
- **Feature-Complete+ (FC+):** All features work, some advanced handling elements present (VRS, rotor damage/loss or RPM limits).
- **Feature-Complete (FC):** All features work, no advanced handling elements present (no VRS, rotor damage/loss or RPM limits).
- **Incompatible (INOP):** One or more AFM features (analog throttle, gauges) does not work or is missing.
- **Explodey (:boom:):** Helicopter explodes on entry if player/client has AFM enabled.