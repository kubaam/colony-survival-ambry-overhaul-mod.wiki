# Building from Source

Everything the mod shows is generated: models, clips, textures and sounds come from the Python and Blender scripts in `render/`, and `mod/build.py` assembles the drop-in folder.

## Tools
- Windows with **Colony Survival 0.18**
- **Python 3.12+** with `numpy`, `scipy`, `Pillow`
- **Blender 5.3** for models and preview sheets
- The .NET Framework 4 C# compiler (`csc.exe`), which ships with Windows
- Git Bash for the `.sh` scripts

## Environment
| Variable | Meaning |
|---|---|
| `CS_GAME` | The Colony Survival folder (contains `colonyserver_Data`) |
| `AMBRY_WORK` | The repository root, used as the work folder |
| `AMBRY_TYPES` | Optional: a dump of the game's block types, used by `palette.py` and `furniture.py` |

## Build
```bash
export CS_GAME="C:/Program Files (x86)/Steam/steamapps/common/Colony Survival"
export AMBRY_WORK="$PWD"
bash render/meshes.sh      # block and furniture models (Blender)
bash mod/make.sh           # clips, zombies, server DLL and the mod folder
bash mod/client/build.sh   # optional client add-on
```
The result is `mod/AmbryColonists/`, ready to copy into `gamedata/mods/`.

## Layout
| Path | Content |
|---|---|
| `mod/src/` | Server mod (C# 5): colonists, standing spots, buildings, crafting, events, defence |
| `mod/client/` | Client add-on: sky, picture, grass, sounds, FPS counter |
| `render/anim.py` | Skeleton, poses and work clips |
| `render/gen.py`, `jobkit.py` | Colonist bodies and job outfits |
| `render/furniture.py`, `eramodels.py` | Block and furniture models |
| `render/textures.py` | Procedural block textures |
| `render/era.py`, `erabuild.py` | Industrial era items, recipes, research and quests |
| `render/sounds.py` | Procedural tool sounds |

> The scripts were written for one machine and are shared as they are. Expect to adjust a path or two.
