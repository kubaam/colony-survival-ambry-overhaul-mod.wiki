# FAQ

**Do I need a new world?**
No. Everything works in existing worlds.

**Does my friend need to install it?**
Only the server needs it. See [Multiplayer](Multiplayer).

**My friend sees normal colonists.**
The server is not running the mod. Check that `gamedata/mods/AmbryColonists/modInfo.json` exists on the server and restart it.

**A friend gets disconnected while joining.**
The first join after an update unpacks many models. Let them try again. It is faster the second time.

**Where is the adaptive crafting switch?**
Inventory → Colony, at the top of *Colony Overview*. See [Adaptive Crafting](Adaptive-Crafting).

**Workshops make things I don't want.**
Set a limit or a priority for that recipe. Your settings always win over the mod.

**My whole colony died at night.**
Monsters that reach the banner kill colonists. Put night guards and an [automatic crossbow](Working-Buildings) within about 10 blocks of the banner, and read the morning advisor's report. See [Defence and AI](Defence-and-AI).

**I don't see the Milky Way or the FPS counter.**
Run `ZAPNOUT-LEPSI-OBRAZ.cmd` with the game closed. See [Better Picture](Better-Picture).

**Can I remove the mod?**
Yes, but back up your world first: industrial-era blocks stop working without it.

**Can colonists have Czech names?**
Yes. Set `"language": "cs"` in `gamedata/mods/AmbryColonists/names.json` on the server and restart it. Names you typed yourself never change.
