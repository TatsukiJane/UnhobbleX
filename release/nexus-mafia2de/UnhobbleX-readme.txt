UnhobbleX for Mafia II: Definitive Edition 1.0.0

Runs the game's PhysX particles and cloth on several CPU threads.
The physics results stay the same as in the original game.

REQUIREMENTS
- Steam version of Mafia II: Definitive Edition, 64-bit Windows.
- APEX PhysX turned on in the game's display settings.
On any other build of the game the mod changes nothing.

INSTALL
1. Close the game.
2. Extract the archive into the game folder, the one that contains "pc"
   (Steam: right-click the game > Manage > Browse local files).
   version.dll must end up in "pc", next to
   "Mafia II Definitive Edition.exe".
3. Start the game as usual.
If "pc" already has a version.dll from another mod, the two can't be used
together: don't overwrite it.

CHECK
Open pc\physx_loader.log after starting the game. It should say:
  particles hooked, cloth hooked, 8 threads
"this exe is not the supported build" means your version isn't supported.

SETTINGS
pc\physx_par.txt holds the number of threads (2 to 32, never more than your
CPU has). 0 turns the mod off. Restart the game after changing it.

UNINSTALL
Delete version.dll, physx_par.txt, physx_loader.log and
unhobblex_working.txt from "pc", and this readme and
UnhobbleX-LICENSE.txt from the game folder.

CREDITS
UnhobbleX is by villevu: https://github.com/villevu/UnhobbleX
Definitive Edition support by TatsukiJane:
https://github.com/TatsukiJane/UnhobbleX (branch "mine")
MIT license, see UnhobbleX-LICENSE.txt.
