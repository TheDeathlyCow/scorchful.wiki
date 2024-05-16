

Heat Stroke is a new status effect that affects players when they have a very high [temperature](./Temperature-System).

# Obtaining

Heat Stroke is not obtainable in potion form, it can only be obtained from having a high temperature. It does not affect the player when they also have Fire Resistance.

# Visual Effects

Heat Stroke applies a visual blur and wobble effect to affected players. 

[[/images/heat_stroke.gif]]

# Data values

Heat stroke's ID is `scorchful:heat_stroke`. It can technically have any amplifier, but higher amplifier values do nothing.

The visual effects can be modified with post processing shaders in a resource pack. 

The shader definition is `scorchful:shaders/post/heat_stroke`.

The shader uses the custom programs `minecraft:shaders/program/scorchful_periodic_blur` and `minecraft:shaders/program/scorchful_wobble`, and associated fragment shaders.

Information on shaders can be found here: https://github.com/McTsts/Minecraft-Shaders-Wiki 