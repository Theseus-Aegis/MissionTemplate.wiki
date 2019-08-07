## Creation:

#### Script Errors / Config pop ups

Upon loading into your mission script errors will either pop up in a black box with the specific problem, Or an UI box will pop up with an error. Both of these are unacceptable within a mission as it focuses your mouse and blocks gameplay, if triggered at an inopportune time it could even be fatal for some players.

#### RPT Config Errors

Long RPT config errors will slow down the game. It's easily checkable by testing your mission locally and checking your .RPT file, it's located within

`C:\Users\USER\Appdata\Local\ARMA3`

Look for the most recent date/time for the file ending in .RPT, open it with a text editor and scroll through, a very small config error in an RPT not caused directly by you is passable but ideally keep them to the bare minimum. Only look for an error AFTER the MOD/DLC list has passed. An example of a script error would be
`"Error: invalid expression"` or anything that has an Error/Warning in front of it.

## Curation:

#### Unit Spawning

As stated in the mission wiki, Spawning mid-mission should be kept to a minimum. This refers to Action Builder & Zeus as they are designed to expand upon your mission and not build it. Minimalistic spawning should be used and your mission should be thoroughly planned out to accomodate this.

When spawning units with Zeus/ActionBuilder try to keep it slow and minimalistic, Naturally when spawning units it causes Desync which every player can and more than likely will notice.