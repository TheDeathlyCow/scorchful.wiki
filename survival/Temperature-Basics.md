

Scorchful expands on the freezing temperature system in [Frostiful](https://github.com/TheDeathlyCow/frostiful) with warm temperatures and overheating. Frostiful is itself an expansion of Powder Snow freezing; so internally temperature in Scorchful is very similar to Powder Snow. 

There are essentially two ways of getting warm in Scorchful: [passive heating](#passive-heating) from the environment, an [active heating](#other-heat-sources) from combat activities like fire and fire charges. Passive heating is primarily soured from the Sun in the Overworld, and from Block Light and the Lava Ocean in The Nether. 

As you get hotter, you will face negative [effects](#temperature-effects) such as slowness, mining fatigue, hunger, and eventually overheating damage.  

To counteract heat, you need to cool off. Cooling can come from a few sources, but the primary source is from [wetness](#cooling). Standing out in the rain, swimming in water, or splashing yourself with a splash potion are all ways you can directly get wet. 

Another way to get wet is by [Sweating](#thirst). When you drink water, you gain the ability to lose that water to sweat. This allows you to carry water to places it cannot normally be placed, like The Nether. 

# Passive Heating 

## Overworld 

In the Overworld, passive heating primarily comes from the Sun. During the day, when the player is exposed to the Sun in a warm biome, they will slowly gain heat over time. This heat is increased in Scorching biomes. 

Biomes with a temperature over `0.95`, or that belong to the tag `scorchful:warm_biomes`, are considered to be warm and are given a base temperature increase of 1 point per tick (equivalent to being ~30°C). This includes Jungles, Savannas, Deserts, Badlands, Stony Peaks, Mushroom biomes, Mangrove Swamps, Beaches, Warm Oceans. 

Temperature is based on the `temperature` field of a [custom biome](https://minecraft.wiki/w/Custom_biome). This is the temperature used for snow and grass colour, not the temperature used for noise generation.

Biomes that belong to the tag `scorchful:scorching_biomes` are considered to be Scorching biomes and provide an additional +1 temperature point per tick during the day (for a total of +2 temperature per tick, equivalent to being ~40°C). This includes only Desert and Badlands.


# Cooling

# Thirst

# Temperature Effects

# Other Heat Sources

