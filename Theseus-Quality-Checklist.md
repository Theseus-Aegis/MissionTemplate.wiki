## Creation

#### Script Errors / Config Pop-ups

Upon loading into your mission script errors will either pop up in a black box with the specific problem, or a UI box will pop up with an error. Both of these are unacceptable within a mission as it focuses your mouse and blocks gameplay, if triggered at an inopportune time it could even be fatal for some players.

#### RPT Errors

Long RPT config errors will slow down the game and other errors might break the mission or cause various unforeseen issues. It's easily checkable by testing your mission locally and checking your RPT file which is located in:

`C:\Users\USER\Appdata\Local\Arma3` (replace `USER` with your user name)

Look for the most recent date/time for the file ending in `.rpt`, open it with a text editor and scroll through, a very small config error in an RPT not caused directly by you is passable but ideally keep them to the bare minimum. Only look for an error AFTER the mod/DLC list has passed. An example of a script error would be `"Error: invalid expression"` or anything that has an "Error" or "Warning" in front of it.

---

## Curation

#### Unit Spawning

As stated in the mission wiki, spawning mid-mission should be kept to a minimum. This refers to Zeus as it's designed to expand upon your mission and not build it. Action Builder and Zeus spawning should be used minimally and your mission should be thoroughly planned out to accommodate this.

When spawning units with Zeus/Action Builder try to keep it slow and small, naturally when spawning units it causes desync which every player can and more than likely will notice.