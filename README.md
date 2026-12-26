# CS2 practice configs

Four ready-made practice configs for Counter-Strike 2: grenades, aim, bot fights and exploring a map. Put them in one folder, then load the one you need with a single command.

Every command was checked against the command list in the CS2 game files (patch 1.42.0.2, 16 December 2026), because many practice configs online still use old CS:GO names.

| File | What it sets up | Load it with |
| --- | --- | --- |
| [`practice_nades.cfg`](practice_nades.cfg) | No bots, endless grenades, landing preview | `exec practice_nades` |
| [`practice_aim.cfg`](practice_aim.cfg) | Still bots, bullet marks, reload as normal | `exec practice_aim` |
| [`practice_bots.cfg`](practice_bots.cfg) | Bots move, shoot back and respawn | `exec practice_bots` |
| [`practice_explore.cfg`](practice_explore.cfg) | No bots, no fall damage, position on screen | `exec practice_explore` |
| [`practice_unbind.cfg`](practice_unbind.cfg) | Clears the four practice keys | `exec practice_unbind` |

## Install

1. Download the files: press Code, then Download ZIP.
2. Copy the `.cfg` files to `steamapps/common/Counter-Strike Global Offensive/game/csgo/cfg`.
3. In CS2, start a match in Play, Practice.
4. Open the console with `~` and type, for example, `exec practice_nades`.

Console not opening? [Turn it on first](https://consolecs.com/cs2-open-console.html).

## Keys

| Key | What it does |
| --- | --- |
| N | Fly through walls |
| J | Throw your last grenade again |
| K | Place a bot where you aim |
| L | Clear marks from the surface you aim at |

CS2 does not use these four keys by default. If you use them for something else, delete the lines under "Handy keys". When you finish, `exec practice_unbind` clears them.

## Good to know

- These only work on your own local server. Matchmaking does not accept `sv_cheats`.
- With `sv_infinite_ammo 1` you never reload. With `2` you still reload, which is better for spray practice.
- The grenade trail stops at 8 seconds and bullet marks at 10. Those are the highest values CS2 allows.
- Old names such as `sv_grenade_trajectory` and `cl_grenadepreview` are gone from CS2. See [what replaced them](https://github.com/consolecs/cs2-commands/blob/main/removed-commands.md).

## Make your own version

Pick your options and copy or download the file with the [practice config builder](https://consolecs.com/cs2-practice-commands.html). The same page explains the commands and shows which ones need `sv_cheats`.

Something not working after an update? Open an issue here.

Unofficial fan project. Not affiliated with Valve.
