# Troubleshooting

## The game rejects the mod

Confirm all three version requirements:

- Minecraft 26.1.2
- NeoForge 26.1.2.84 or a newer compatible 26.1.2 build
- Java 25

Do not rename a project folder to a JAR. Use the built **swaggia-26.1.2.jar** file.

## Multiplayer connection fails

The server and every player need the same Swaggia build and compatible NeoForge version. Swaggia contains content and networking on both sides.

## Custom biomes or structures are missing

World generation only affects new chunks. Travel beyond already explored terrain or test in a new world.

Useful structure commands:

- **/locate structure swaggia:occluded_ruin1**
- **/locate structure swaggia:occluded_watchtower**
- **/locate structure swaggia:occlusion_labyrinth**
- **/locate structure swaggia:prismalyte_arena**

There are no separately locatable **occluded_ruins2** or **occluded_ruins3** structures. They are visual templates selected by **occluded_ruin1**.

## The portal does not activate

- Use Runic Stone Bricks for the entire rectangular frame.
- Leave an empty interior at least 2 blocks wide and 3 blocks tall.
- Use an Accursed Apple directly on or beside the completed frame.
- Remove blocks obstructing the interior.

## Bottled Fog cannot be collected

Collection requires all of the following:

- The player is inside The Occlusion.
- Occlusion fog is visibly active.
- A Glass Bottle is held in either hand.
- The player right-clicks the air.

Ordinary Overworld weather does not count.

## Sun Strikes do not occur

Natural player-targeted Sun Strikes require daytime, The Occlusion, Y 144 or higher, open sky, and a player who is not wearing a complete Suntouched armor set.

## Reporting a bug

Open an issue at [CalEatsLasagna/swaggia-public](https://github.com/CalEatsLasagna/swaggia-public/issues) and include:

- Swaggia, Minecraft, NeoForge, and Java versions
- Singleplayer or dedicated server
- Reproduction steps
- Relevant latest.log excerpt
- Screenshot or video when the issue is visual

