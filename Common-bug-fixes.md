**I'm getting a buttload of errors! And my F4 menu is broken!**

_**Tested on Linux, got these errors, heres the fix.**_

If your console pops up with the following errors, follow my easy steps to fix it:

***

`[ERROR] gamemodes/liquidrp/gamemode/sv_gamemode_functions.lua:725: attempt to index field 'Access' (a nil value)`

`1. Call - gamemodes/liquidrp/gamemode/sv_gamemode_functions.lua:725`

`2. PlayerSpawn - gamemodes/base/gamemode/player.lua:274`

`3. PlayerSpawn - gamemodes/sandbox/gamemode/init.lua:41`

`4. unknown - gamemodes/liquidrp/gamemode/sv_gamemode_functions.lua:617`


***


`[ERROR] gamemodes/liquidrp/gamemode/showteamtabs.lua:810: bad argument #1 to 'pairs' (table expected, got nil)`

`1. pairs - [C]:-1`

`2. unknown - gamemodes/liquidrp/gamemode/showteamtabs.lua:810`


***


`[ERROR] gamemodes/liquidrp/gamemode/fadmin_darkrp.lua:283: attempt to index field 'Access' (a nil value)`

`1. v - gamemodes/liquidrp/gamemode/fadmin_darkrp.lua:283`

`2. unknown - lua/includes/modules/hook.lua:84`


***



_23:10 - [SAS]TGP1994: That is really strange, it's like FAdmin is only partially loaded._

Right. FAdmin is the only thing that actually loaded. So whats the simple solution to this? Delete FAdmin.
To do so, don't delete the fadmin folder, however, go to gamemode/liquidrp/sh_liquidrp.lua in the gamemode's base folder, at the top of the file set `UseFadmin` to `false`
