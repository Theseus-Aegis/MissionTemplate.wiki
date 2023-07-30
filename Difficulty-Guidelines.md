This page is a general guideline as to how to balance difficulty in a mission. Mission makers should take care to create a challenging but not impossible mission, the idea is to make the players feel accomplished by finishing it and not to ensure you kill everybody.

---

## Intelligence
The briefing intelligence section now has new fields required to be filled out. This section will explain this.

**Breaching**    
This is an indicator of locked doors in missions, they don't have to be mission critical doors just an indicator that doors have in fact been locked.
- No
- Yes

Mission Example with locked doors:    
`Locked Doors: Yes`

---

**EOD**    
This is for us to understand if EOD is required and what kind of EOD, contracts with tripwires/mines indoors where the bot can't reach should require Defusal kits too.
- Not Required
- EOD Bot
- EOD Bot + Defusal Kit

Mission Example with mines indoors and outdoors:    
`EOD Required: EOD Bot + Defusal Kit`

---

**Enemy Count**    
This is an estimation of AI numbers, not an exact amount.
- Fire Team Sized Element (2-4)
- Squad Sized Element (8 -16)
- Platoon Sized Element (32 - 50)
- Company Sized Element (100-150)
- Battalion Sized Element (300+)

Mission Example with 70 Enemies:    
`Est. Enemy Force: 2x Platoon Sized Elements (32-50)`

---

**Enemy Vehicles**    
This is for us to know what to expect when fighting enemy vehicles.

- No Armour Capabilities (Transports and Civilian Technicals)
- Improvised Armored Capabilities (Offroads (Armoured))
- Light Armored Support Capabilities (Light APCs and armored transports [M-ATV, Fennek, Karatel])
- Heavy Armored Support Capabilities (Heavy APCS [Pandur, Namer, Leopard 2SG])

Mission Example with Offroads and Pandur APCs:    
`Enemy Vehicle Composition: Heavy Armoured Support Capabilities`

You're only required to write the 'level' that you hit in your mission, anything below that is already covered.

This also covers whether AT is required and how much of it.
- No Armour: Unneccesary
- Improvised: Optional
- Light: AT is required in smaller amounts.
- Heavy: Heavy AT in large amounts.

---

**Enemy Capability**    
- Militia: No body armour, basic rifles and RPGs
- Organised: Armour, Helmets & More advanced weapons
- Near Peer: Heavy Armour & Theseus Equivalent armaments

Faction examples of the above:
- Militia:
    - Somali Pirates
    - Revolutionaries
    - Taliban Militia
- Organised:
    - Taliban Veterans
    - Northern Africa
    - Greek Cartel
- Near Peer:
    - Eastern Europe
    - Northern Asia
    - Southern Africa
    - Seven Rings
    - Vanguard

Template Example:    
`Enemy Capabilities: Near Peer`

---

**Est. Time frame**    
This is literally the mission makers estimate of how long this mission will take to complete. Theseus does not require a mission to last 2 and a half hours. It's perfectly acceptable to make something aimed for 1 hour playtime, allowing us to run something afterwards for those interested.

Nobody should ever take this as an exact time, it does not count briefing/debriefing or organisation. It's entirely possible it could be over faster or take far longer depending on how events play out.

Example:    
`Est. Time frame: 1 hour`