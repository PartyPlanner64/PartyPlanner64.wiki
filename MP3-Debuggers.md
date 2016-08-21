These are just some notes about debugger code in Mario Party 3.

At `0x8007F048` (ROM `0x0007FC48`), the USA *release* ROM makes several checks for different debugger units.
* Calls `0x8007F82C`, which tries to read `KMC` from some region of memory, which would probably be populated by the N64 Dev Kit if it was attached.
  * Calls `0x8007F6EC` if succeeded and returns.
* Calls `0x8007F070` if the above failed, which also seems to try to read `KMC` in a slighly different manner. (Different dev kit version?)
  * Calls `0x8007F31C` if succeeded and returns.
* Calls `0x80081580`, which tries to read `IS64`. This is apparently a known technique also used by the Zelda debug ROMs to detect the IS Viewer 64, a dev kit/debugger by Intelligent Systems.
  * This causes read errors in Nemu64.
  * Calls `0x80081768` if succeeded and returns.

PartyPlanner64 wipes out the debugger checks because they can cause emulators
to complain. It would be interesting to try and get debugger print output from
these though.
