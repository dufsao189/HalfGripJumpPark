# Half Grip: Jump Park

<img src="JumpPark/icon.png" width="96" align="right" alt="Jump Park icon">

A race map for **Half Grip Demo**, made with **[Half Grip MapKit](https://github.com/dufsao189/HalfGripMapKit)**, the
browser map editor. It's here to race, and as a starting point if you want to make your own.

A 1.6 km jump circuit on dusty flats, raced on half grip:

- **The crest:** the start straight climbs to a 10 m crest, with two kicker ramps on the way up to throw you over the top.
- **The gap jump:** on the back straight, a launch ramp sends you over a pair of the game's explosive barrels onto a landing ramp.
  Clip them and they go off.
- **The hairpins:** both ends are banked 22°, with barriers round the outside and cones marking the inside line at the east end.
- Floodlights along the start straight, and the JUMP PARK sign beside the start straight.

![Jump Park](docs/overview.png)

![The gap jump](docs/gap.png)

The map joins the run map's pool alongside the game's own tracks, with AI rivals, laps and time objectives. Five bots start with you
on a staggered grid. The AI knows where the jumps are, so it doesn't brake for the crests, and random drops never land on them.

## Install

You need [BepInEx 5](https://github.com/BepInEx/BepInEx) and [HalfGripTools](https://github.com/4l3x4nd3r0/HalfGripTools) 1.0.6 or
newer. The [HalfGripMods installer](https://github.com/4l3x4nd3r0/HalfGripMods) sets both up for you. This map also needs
**[MapKit](https://github.com/dufsao189/HalfGripMapKit/releases/latest) 1.0.1 or newer**, which builds MapKit maps in the game.

1. Download `MapKit.zip` from the [MapKit releases](https://github.com/dufsao189/HalfGripMapKit/releases/latest) and unzip it into
   `BepInEx/HalfGripMods/` in the game folder (once, for every MapKit map).
2. Download `JumpPark-<version>.zip` from the **[Releases page](https://github.com/dufsao189/HalfGripJumpPark/releases/latest)**
   and unzip it next to it, so you end up with `BepInEx/HalfGripMods/JumpPark/mod.json`.

HalfGripTools compiles MapKit the next time the game starts. The map itself is just data (`map.json`), with no code.

To remove the map, delete the `JumpPark` folder, or switch it off in the game's mod manager.

### Playing it straight away

Jump Park turns up on the run map like any other track. To race it now, set `TestMode = jumppark` in
`BepInEx/config/halfgrip.mapkit.cfg`: every race is then on this map. Empty it again for normal runs. (The game also writes a
`halfgrip.jumppark.cfg`; it stays empty, because maps have no settings of their own.)

## Make your own

Open the editor at **https://dufsao189.github.io/HalfGripMapKit/editor/** and pick *Jump Park* from the Examples menu to change this
map, or start from scratch. Export gives you a mod folder like this one. You can also open this repo's `JumpPark/map.json` there.

Feedback on the editor is very welcome: what was easy, what was confusing, what you'd like it to do. Open an issue on
[Half Grip MapKit](https://github.com/dufsao189/HalfGripMapKit/issues) or say so on the Discord.

## Licence

MIT, see [LICENSE](LICENSE). Half Grip is not mine: this is a fan-made map, not made or endorsed by the game's developers.
