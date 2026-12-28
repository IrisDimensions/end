![The End of Time: the clock face of The Last Hour with six obsidian pillars in its middle, and two broken towers in the purple sky behind it](.github/pictures/header.webp)

# The End of Time

The End of Time is an [Iris](https://github.com/VolmitSoftware/Iris) pack that generates a new End: a new main island for the dragon fight, and ten biomes and a shore on the islands beyond it. Made by [Brian](https://github.com/NextdoorPsycho).

It needs Iris 5.0.0 or newer.

## The main island

There are three main islands. The world's seed decides which one a world gets.

- Galaxy: long arms wind out from the middle.
- Maelstrom: rings of obsidian and purpur run around the middle.
- The Last Hour: a cracked clock face.

![The three main islands from left to right: Galaxy, Maelstrom and The Last Hour](.github/pictures/main-islands.webp)

Six obsidian pillars stand in a ring and lean in over the exit portal. Each one splits into three strands around an end crystal that heals the dragon, and the strands close again above it.

![The pillars seen from the exit portal, with an end crystal burning inside each one](.github/pictures/pillars.webp)

Beside the island float three obsidian towers: a hand, a ribcage and a broken tower. The first time the dragon dies, an end gateway opens in each tower. The seed also picks which tower stands where.

![The place of a gateway: a floor with steps between the fingers of an obsidian hand](.github/pictures/gateway.webp)

The dragon fight and the exit portal work as they do in Minecraft.

## The outer islands

| Biome | What it looks like |
|---|---|
| Starfall Shore | Bare end stone with craters and dark shards |
| Helix Reach | Tall spires twisted around each other |
| Violet Groves | Chorus trees and large coiled plants |
| Shattered Hours | A broken clock with its pieces floating around it |
| White Sails | Thin striped fins of pale stone on dark ground |
| Amethyst Rift | Cracked ground full of amethyst |
| Stillfall | Terraces with purple falls that hang still over the edge |
| The Dimming | Black curved thorns under a dark teal sky |
| The Orrery | Toothed rings floating around a dark centre |
| The Organ | A field of stone pipes of different heights |
| The Unmaking | An island coming apart into floating cubes |

![The eleven biomes in the order of the table, with a second view of The Unmaking at the end](.github/pictures/biomes.webp)

## End cities

The pack has its own End cities, and Minecraft's do not generate. Each one is a building that has come apart: a cube burst open around a glowing core, a tower cut into floating storeys, a black block with a lit crack, a folded band of rooms, or a tower beside its fading copies. They hold shulkers, shulker boxes, ender chests, End city loot and one elytra. Some folded bands end in an End ship.

Smaller places with a chest and a shulker box lie between them.

![Five End cities: a cube burst open around a glowing core, a tower cut into floating storeys, a black block with a lit crack, a folded band of rooms with a ship, a black tower beside its fading copies, and the End ship up close](.github/pictures/cities.webp)

## Dungeons

A dungeon is a square hole cut right through an island. The land that was in it hangs inside in pieces, with rooms in them. Stairs lead down to a treasure room at the bottom, where a tall column of light stands among the chests.

![Three dungeons from above, then the view up from the bottom, the treasure room and the view down from the edge](.github/pictures/dungeons.webp)

## Landmarks

Fifteen kinds of landmark stand on the islands or float between them, most of them 120 to 200 blocks high: a black slab with a missing cube, two mountains tip to tip, a doorway for a giant, an island on a chain. Each hides at least one chest.

![Nine landmarks: a black slab with a missing cube, land rising toward a black cube, a giant doorway, a chained island, two mountains tip to tip, a stair into the air, a broken ring, a tower with fading copies, and a tower of turned slices](.github/pictures/landmarks.webp)

## Install

1. Run `/iris download pack=end`.
2. Restart the server.

To install it by hand, download `end.zip` from the [latest release](https://github.com/IrisDimensions/end/releases/latest) and unpack it into the folder for your platform. `dimensions/end.json` has to be directly inside the `end` folder.

| Platform | Folder |
|---|---|
| Paper, Purpur, Folia, Spigot | `plugins/Iris/packs/end/` |
| Fabric, Forge, NeoForge | `config/irisworldgen/packs/end/` |

## Replace the End

This gives the server's own End new terrain, so End portals lead to this pack. It works on Paper, Purpur, Folia and dedicated Fabric, Forge and NeoForge servers. Plain Spigot cannot replace the End.

Back up the server first. Everything built in the old End is gone from the new one, and the dragon fight starts again. On Paper, Purpur and Folia, `settings.allow-end` in `bukkit.yml` must be `true`.

```text
/iris replace minecraft:the_end type=end seed=555
```

Restart the server to apply it. Choose your own seed, or leave out `seed=` to keep the one the End has now.

## Use it for a separate world

This keeps the End you have and adds a world beside it. End portals do not lead there.

| Platform | Create it | Go there |
|---|---|---|
| Paper, Purpur, Folia, Spigot | `/iris create name=my_end type=end seed=555` | `/iris tp my_end` |
| Fabric, Forge, NeoForge | `/iris create my_end end 555` | `/iris tp irisworldgen:my_end` |

More about both ways is in the Iris docs under [worlds](https://github.com/VolmitSoftware/docs/blob/master/iris/06-worlds-lifecycle.md) and [packs](https://github.com/VolmitSoftware/docs/blob/master/iris/25-pack-management.md).

## Releases

`/iris download pack=end` installs the newest stable release. To update the installed pack, run `/iris download pack=end overwrite=true` and restart. Worlds you already have keep their version of the pack until you [update them](https://github.com/VolmitSoftware/docs/blob/master/iris/25-pack-management.md#stage-a-production-world-update).

Every push to `main` replaces the `beta` prerelease. If the message of the newest commit contains `V+`, that commit becomes a stable release instead. The release takes its number from `version` in `dimensions/end.json`, so raise that number first: a number that is already released cannot be used again.

The `Publish V+ Pack Release` workflow can also be started by hand. It is a dry run unless you turn `dry_run` off.

## License

The pack is in the public domain under the [Unlicense](LICENSE.md).
