> [!WARNING]
> This page has been moved to https://modded.wiki/w/Scorchful:Fear

Fear is a status effect that can be used to control the minds of mobs and players.

# Obtaining

Fear is obtained from the Potion of Paranoia, which is brewed by adding a Wither Rose to an Awkward Potion. The Potion of Paranoia gives both Fear and [Darkness](https://minecraft.wiki/w/Darkness) for 3 minutes. If Redstone Dust is added to the Potion, then the duration is extended to 8 minutes.

# Visual Effects

Fear desaturates and darkens the players screen. Fear also has an animated "Bat" particle that is used in place of the default bubble particle.

[[/images/fear.gif]]

# Gameplay Effects

Fear will cause hostile mobs to flee from the target they are currently aggroed on. Similar to how Creepers flee Cats.

For players and passive mobs, Fear will cause them to become much more visible to mobs. Hostile mobs will be able to see the Feared target from twice as far away, and through walls.

Ender Dragons, Withers, Wardens, Elder Guardians, Phantoms, are immune to Fear. This is controlled with the entity type tag `#scorchful:immune_to_fear`. Furthermore, non-path aware mobs like Ghasts are also immune to fear, as they cannot flee from targets like other mobs can.

# Data values

Heat stroke's ID is `scorchful:fear`. It can technically have any amplifier, but higher amplifier values do nothing.

The visual effects can be modified with post processing shaders in a resource pack. 

The shader definition is `scorchful:shaders/post/fear`.

The shader uses the custom program `scorchful:shaders/program/fear_color_convolve.json` and fragment shader `scorchful:shaders/program/color_convolve_hsv.fsh`.

Information on shaders can be found here: https://github.com/McTsts/Minecraft-Shaders-Wiki 

Scorchful Shaders also rely on Satin API, which you can find more about here: https://modrinth.com/mod/satin-api/