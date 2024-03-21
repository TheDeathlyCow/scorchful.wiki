

Scorchful expands on the freezing temperature system in [Frostiful](https://github.com/TheDeathlyCow/frostiful) with warm temperatures and overheating. Frostiful is itself an expansion of Powder Snow freezing; so internally temperature in Scorchful is very similar to Powder Snow. It uses an integer point system where 0 is the minimum temperature and 6,300 is the maximum. 6,300 was chosen as it is a suitably high multiple of 140 - the vanilla maximum freezing ticks value for Powder Snow.

Your body temperature is displayed as a burning heart overlay on your health bar. When you reach the maximum body temperature, the hearts become enguled, similar to frozen hearts (engulfed hearts do not currently work with health bar rework mods like Colourful Hearts).



[[/images/burning_hearts.png]]
<center>The temperature bar just over half of max temperature.</center>

[[/images/engulfed_hearts.png]]
<center>A full temperature bar.</center>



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


## The Nether

In The Nether, due to the lack of Sun, the passive heating system is a little different. Heat is sourced from the Lava Ocean and from artificial light.

Being close to the Lava Ocean now provides up to +3 temperature points per tick (equivalent to +50C), however this drops off by 1 point every 5 blocks you move up from y = 30. 

Similarly, block light can provide up to +3 temperature points per tick from a maximum light source. This drops off 1 point for every 4 blocks you move away from the light source (using Manhattan distance). 

These two sources are *not* additive, only the max of the two will be taken. The player can only ever get a maximum of +3 temperature per tick in The Nether.

# Cooling

## Wetness

Swimming in water, standing out in the rain, being hit with a Splash Potion, and stepping on a [Crimson Lily](./Nether-Lillies) are all ways you can increase your wetness. Wetness also works on a similar point scale to temperature, with a minimum of 0 and a maximum of 600. 

Swimming in water and standing in rain both increase wetness by 1 point per tick. Going underwater or being soaked by a Crimson Lily fully soaks the player by immediately setting their wetness to the full amount (600). Being hit by a Splash Potion increase it by half of the maximum (300). 

When wetness is not increased, then wetness will instead *decrease* by 1 point per tick. The amount it decreases by is increased by standing near light sources or being on fire.

When you are both warm and wet, then the water will take 6 points of heat from you each tick. This amount is decreased to just 1 point per tick in humid biomes, which is defined by biomes with the tag `scorchful:humid_biomes`. Humid biomes include Jungles, Swamps, Lush Caves, Oceans, and Rivers. This simulates the effect of high [wet bulb temperatures](https://en.wikipedia.org/wiki/Wet-bulb_temperature). 

# Thirst

# Temperature Effects

# Other Heat Sources

