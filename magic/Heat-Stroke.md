> [!WARNING]
> This page has been moved to https://modded.wiki/w/Scorchful:Heat_Stroke

Heat Stroke is a new status effect that affects players when they have a very high [temperature](./Temperature-System).

# Obtaining

Heat Stroke is not obtainable in potion form, it can only be obtained from having a high temperature. It does not affect the player when they also have Fire Resistance.

# Visual Effects

Heat Stroke applies a visual blur and wobble effect to the screens of affected players. 

[[/images/heat_stroke.gif]]

If the player is outside during the day in a Desert or Badlands, they will also experience [Heat Visions](./Heat-Visions).

# Data values

Heat stroke's ID is `scorchful:heat_stroke`. It can technically have any amplifier, but higher amplifier values do nothing.

The visual effects can be modified with post processing shaders in a resource pack. 

The shader definition is `scorchful:shaders/post/heat_stroke`.

The shader uses the custom programs `scorchful:shaders/program/periodic_blur` and `scorchful:shaders/program/wobble`, and associated fragment shaders. In Scorchful 0.7.1 and below these are instead located at `minecraft:shaders/program/scorchful_periodic_blur` and `minecraft:shaders/program/scorchful_wobble`.

Information on shaders can be found here: https://github.com/McTsts/Minecraft-Shaders-Wiki 

Scorchful Shaders also rely on Satin API, which you can find more about here: https://modrinth.com/mod/satin-api/