> [!WARNING]
> This page has been moved to https://modded.wiki/w/Scorchful:Temperature_System

> [!TIP]
> **TL;DR**: You get hot from being outside during the day in the Overworld and from being close to the Lava Ocean in The Nether. Swimming in water and drinking water to sweat is how you cool down.

Scorchful expands on the freezing temperature system in [Frostiful](https://github.com/TheDeathlyCow/frostiful) with warm temperatures and overheating. Frostiful is itself an expansion of Powder Snow freezing; so internally temperature in Scorchful is very similar to Powder Snow. It uses an integer point system where 0 is the minimum temperature and 6,300 is the maximum. 6,300 was chosen as it is a suitably high multiple of 140 - the vanilla maximum freezing ticks value for Powder Snow.

There are essentially two ways of getting warm in Scorchful: [passive heating](#passive-heating) from the environment, and [active heating](#other-heat-and-cooling-sources) from combat activities like fire and fire charges. Passive heating is primarily sourced from the Sun in the Overworld, and from Block Light and the Lava Ocean in The Nether. 

As you get hotter, you will face negative [effects](#temperature-effects) such as slowness, mining fatigue, hunger, and eventually overheating damage.  

To counteract heat, you need to cool off. Cooling can come from a few sources, but the primary source is from [wetness](#cooling). Standing out in the rain, swimming in water, or splashing yourself with a splash potion are all ways you can directly get wet. 

Another way to get wet is by [Sweating](#sweating). When you drink water, you gain the ability to lose that water to sweat. This allows you to carry water to places it cannot normally be placed, like The Nether. 


| Table of Contents                                                 |
| ----------------------------------------------------------------- |
| [Temperature Display](#temperature-display-on-hud)                |
| [Wetness Display](#wetness-display-on-hud)                        |
| [Passive Heating / Exposure](#passive-heating)                    |
| [Cooling](#cooling)                                               |
| [Thirst and Sweating](#sweating)                                  |
| [Temperature Effects](#temperature-effects)                       |
| [Armor](#armor)                                                   |
| [Other heat and cooling sources](#other-heat-and-cooling-sources) |

# Temperature Display on HUD

Your body temperature is displayed as a burning heart overlay on your health bar. When you reach the maximum body temperature, the hearts become engulfed, similar to frozen hearts (engulfed hearts do not currently work with health bar rework mods like Colourful Hearts).

[[/images/burning_hearts.png]]<br/>
*The temperature bar just over half of max temperature.*

[[/images/engulfed_hearts.png]]<br/>
*A full temperature bar.*

<br/>

# Wetness Display on HUD 

Your wetness is also displayed on the HUD, as a checkerboard behind your hearts. Wetness is also displayed by drips of water falling off the player's body, with more drips meaning the player is wetter.

[[/images/wetness.png]]<br/>
*A full wetness bar*

# Passive Heating 

## Overworld 

In the Overworld, passive heating primarily comes from the Sun. During the day, when the player is exposed to the Sun in a warm biome, they will slowly gain heat over time. This heat is increased in Scorching biomes. 

Biomes that belong to the `warm` biome tag, are considered to be warm and are given a base temperature increase of 1 point per tick (equivalent to being ~30°C). This includes Jungles, Savannas, Deserts, Badlands, Stony Peaks, Mushroom biomes, Mangrove Swamps, Beaches, Warm Oceans. 

Biomes that belong to the `scorching` biome tag are considered to be Scorching biomes and provide an additional +1 temperature point per tick during the day (for a total of +2 temperature per tick, equivalent to being ~40°C). This includes only Desert and Badlands. This effect is cancelled if the player is wearing a [Sun Hat](./Sun-Hat).

If a biome belongs to the `normal` temperature tag, then it will not be warm at all for that season.

Biomes that belong to the [never warm tag](./Tags) will never be warm (this is different from the `normal` tag because it applies regardless of season).

The exact tags used here changes depending on the season, if a seasons mod is installed. For example, if the current season is Spring, then the spring tags will be used to define the normal, warm, and scorching biomes. If a seasons mod is not installed, then Scorchful will use the **Spring** tags by default.

<details>
<summary>Temperature Tags Default Definitions</summary>

| Tag ID                                   | Default Values (summarized)                                            |
| ---------------------------------------- | ---------------------------------------------------------------------- |
| `scorchful:temperature/spring/normal`    | [Empty]                                                                |
| `scorchful:temperature/spring/warm`      | Swamps, Jungles, Deserts, Badlands, Savannas, Stony Peaks, Warm Oceans |
| `scorchful:temperature/spring/scorching` | Deserts, Badlands                                                      |
| `scorchful:temperature/summer/normal`    | [Empty]                                                                |
| `scorchful:temperature/summer/warm`      | Temperate biomes like Plains, Forests, etc                             |
| `scorchful:temperature/summer/scorching` | All Warm *and* Scorching biomes from Spring                            |
| `scorchful:temperature/autumn/normal`    | [Empty]                                                                |
| `scorchful:temperature/autumn/warm`      | All Warm biomes from Spring                                            |
| `scorchful:temperature/autumn/scorching` | All Scorching biomes from Spring                                       |
| `scorchful:temperature/winter/normal`    | [Empty]                                                                |
| `scorchful:temperature/winter/warm`      | All Scorching biomes from Spring                                       |
| `scorchful:temperature/winter/scorching` | Empty                                                                  |

</details>

<br/>

> [!IMPORTANT]
> Scorchful does not add seasons by itself. You must install a Seasons mod like [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) or [Serene Seasons](https://modrinth.com/mod/serene-seasons) **AND** [Thermoo Patches](https://modrinth.com/mod/thermoo-patches) to make Scorchful aware of the seasons. If these mods are not installed, then Scorchful will use the **Spring** tags by default.


## The Nether

In The Nether, due to the lack of Sun, the passive heating system is a little different: heat is instead sourced from the Lava Ocean and from artificial light.

Being close to the Lava Ocean now provides up to +3 temperature points per tick (equivalent to +50C), however this drops off by 1 point every 5 blocks you move up from y = 30. 

Similarly, block light can provide up to +3 temperature points per tick from a maximum light source. This drops off 1 point for every 4 blocks you move away from the light source (using Manhattan distance). 

These two sources are *not* additive, only the max of the two will be taken. The player can only ever get a maximum of +3 temperature per tick in The Nether.

# Cooling

Swimming in water, standing out in the rain, being hit with a Splash Potion, and stepping on a [Crimson Lily](./Nether-Lillies) are all ways you can increase your wetness. Wetness also works on a similar point scale to temperature, with a minimum of 0 and a maximum of 600. 

Swimming in water and standing in rain both increase wetness by 1 point per tick. Going underwater or being soaked by a Crimson Lily fully soaks the player by immediately setting their wetness to the full amount (600). Being hit by a Splash Potion increase it by half of the maximum (300). 

When wetness is not increased, then wetness will instead *decrease* by 1 point per tick. The amount it decreases by is increased by standing near light sources or being on fire.

When you are both warm and wet, then the water will take 6 points of heat from you each tick. This amount is decreased to just 2 points per tick in humid biomes, which is defined by biomes with the tag `scorchful:humid_biomes`. Humid biomes include Jungles, Swamps, Lush Caves, Oceans, and Rivers. This simulates the effect of high [wet bulb temperatures](https://en.wikipedia.org/wiki/Wet-bulb_temperature). 

If you have Serene Seasons and Thermoo Patches installed, humidity will become more dynamic seasons. Specifically, the cooling will reduce to 1 point per tick during the Mid Wet Season, and increase to 3 points per tick during the Mid Dry Season. This will only occur in surface biomes that are considered to be both humid and tropical, so Lush Caves and Dripstone Caves are not affected. 

If the player is wearing armor enchanted with [Rehydration](./Rehydration), then some of the water lost to cooling in this way will be recycled as thirst.

# Sweating

An alternative to swimming, you can also drink water and sweat as a means of getting wet. You can get water from some foods, and also from [Potions](https://minecraft.wiki/w/Potion), [Water Skins](./Water-Skin), and [Cactus Juice](./Bottle-of-Cactus-Juice).

Internally, by water is also sorted on a point system from 0 to 600. However, when sweating, for every point of body water consumed, 2 points are added to wetness. Body water is not consumed unless the player has a temperature greater than 0.

Different foods and drinks provide different amounts of water. Datapacks can configure how much water a food or drink item provides with the item tags `scorchful:is_refreshing`, `scorchful:is_sustaining`, and `scorchful:is_hydrating`. By default these items provide 60, 120, and 300 body water points repectively. 

**NOTE:** If Dehydration is installed, this system is replaced with theirs. See the [Mod Integrations](./Mod-Integrations) page for more details. 

<details>
<summary><b>List of food and drink items that provide water by default in Scorchful</b></summary>

| Food or Drink item                     | Water provided   |
| -------------------------------------- | ---------------- |
| Water Bottles and Potions              | Hydrating (300)  |
| Water Skin                             | Hydrating (300)  |
| Bottle of Cactus Juice                 | Hydrating (300)  |
| Ominous Bottle                         | Hydrating (300)  |
| Bucket of Milk                         | Hydrating (300)  |
| Bottle of Milk (Farmer's Delight)      | Hydrating (300)  |
| Hot Cocoa (Farmer's Delight)           | Hydrating (300)  |
| Melon Juice (Farmer's Delight)         | Hydrating (300)  |
| Apple Cider (Farmer's Delight)         | Hydrating (300)  |
| Melon Slice                            | Sustaining (120) |
| Mushroom Stew                          | Sustaining (120) |
| Rabbit Stew                            | Sustaining (120) |
| Beetroot Soup                          | Sustaining (120) |
| Suspicious Stew                        | Sustaining (120) |
| Beef Stew (Farmer's Delight)           | Sustaining (120) |
| Chicken Soup (Farmer's Delight)        | Sustaining (120) |
| Vegetable Soup (Farmer's Delight)      | Sustaining (120) |
| Fish Stew (Farmer's Delight)           | Sustaining (120) |
| Pumpkin Soup (Farmer's Delight)        | Sustaining (120) |
| Baked Cod Stew (Farmer's Delight)      | Sustaining (120) |
| Noodle Soup (Farmer's Delight)         | Sustaining (120) |
| Soups and Stews from *most* other mods | Sustaining (120) |
| Apple                                  | Refreshing (60)  |
| Golden Apple                           | Refreshing (60)  |
| Enchanted Golden Apple                 | Refreshing (60)  |
| Raw Cod                                | Refreshing (60)  |
| Raw Salmon                             | Refreshing (60)  |
| Raw Tropical Fish                      | Refreshing (60)  |
| Pufferfish                             | Refreshing (60)  |
| Sweet Berries                          | Refreshing (60)  |
| Glow Berries                           | Refreshing (60)  |
| Carrot                                 | Refreshing (60)  |
| Golden Carrot                          | Refreshing (60)  |
| Potato (raw)                           | Refreshing (60)  |
| Beetroot                               | Refreshing (60)  |
| Melon Popsicle (Farmer's Delight)      | Refreshing (60)  |
| Vegetables from *most* other mods      | Refreshing (60)  |
| Fruits from *most* other mods          | Refreshing (60)  |
| Raw Fish from *most* other mods        | Refreshing (60)  |
| Berries from *most* other mods         | Refreshing (60)  |

</details>


# Temperature Effects

As you get hotter, all entities will face an increasing number of negative effects.

| Temperature Percent | Effect                                                                                             | Entities affected                                 |
| ------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| 50% and over        | Weakness I                                                                                         | Player only                                       |
| 75% and over        | Mining Fatigue I, Hunger I                                                                         | Player Only                                       |
| 99% and over        | Hunger II, Weakness II                                                                             | Player only                                       |
| 99% and over        | 1 point overheat damage per second                                                                 | All non-immune entities                           |
| 99% and over        | [Heat Stroke](./Heat-Stroke)                                                                       | Player only when they do not have Fire Resistance |
| 50% to 75%          | One heartbeat [sound effect](./Custom-Temperature-Effects) every 66 ticks (~3 seconds)               | Player only                                       |
| 75% to 90%          | One heartbeat [sound effect](./Custom-Temperature-Effects) every 22 ticks (~1 second)                | Player only                                       |
| 90.5% to 99%        | One heartbeat [sound effect](./Custom-Temperature-Effects) every 11 ticks (~0.5 seconds)             | Player only                                       |
| 99% and over        | One heartbeat [sound effect](./Custom-Temperature-Effects) every 6 ticks (~0.25 seconds)             | Player only                                       |
| 0% and over         | Extra speed (scales with temperature)                                                              | Striders only                                     |
| 99% and over        | Regeneration III                                                                                   | Striders only                                     |
| 25% and over        | Pant sound and [cooling](./Custom-Temperature-Effects) (panting sound gets faster with temperature) | Wolves and Dogs                                   |

# Armor 

Most armors reduce your ability to stay cool, some improve that ability, and some have no effect. Wearing armor by itself does not make you warmer, but instead increases the amount of heat you receive anytime you do get warmer. By default, ALL armors are assumed to provide a negative heat resistance penality. They must be explicitly added to one of the associated tags in order to change this.

The tags associated with heat resistance are `scorchful:heat_resistance/neutral`, `scorchful:heat_resistance/protective`, `scorchful:heat_resistance/very_protective`, and `scorchful:heat_resistance/very_harmful` (all others are by default harmful - so there is no tag for this level). Untagged items apply -0.5 heat resistance per worn piece. Neutral armors apply no heat resistance modifiers. Very harmful items apply -1 heat resistance per worn piece. Protective items add +0.5 heat resistance per worn piece. Very protective items add +1 heat resistance per worn piece.

For an explanation of how Heat Resistance works internally, see the [Thermoo Wiki](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Basics-(Datapacks)#resistances). **Note for mod pack makers**: The ID for heat resistance is `thermoo:generic.heat_resistance`. 

<details>
<summary><b>Default Item Heat Resistance List</b></summary>

| Item/Armor tier                            | Heat resistance modifier       |
| ------------------------------------------ | ------------------------------ |
| All Chainmail Armor                        | Neutral (0)                    |
| All Golden Armor                           | Neutral (0)                    |
| All Iron Armor                             | Harmful (-0.5 per piece)       |
| All Leather Armor                          | Harmful (-0.5 per piece)       |
| All Diamond Armor                          | Harmful (-0.5 per piece)       |
| All Fur Armor (Frostiful)                  | Very Harmful (-1 per piece)    |
| All Fur Padded Chainmail Armor (Frostiful) | Very Harmful (-1 per piece)    |
| Ice Skates (Frostiful)                     | Very Harmful (-1 per piece)    |
| Armored Ice Skates (Frostiful)             | Very Harmful (-1 per piece)    |
| Space Suit (Ad Astra)                      | Very Harmful (-1 per piece)    |
| All Netherite Armor                        | Protective (+0.5 per peice)    |
| Netherite Space Suit (Ad Astra)            | Protective (+0.5 per piece)    |
| Turtle Shell                               | Very Protective (+1 per piece) |
| All other [Turtle Armor](./Turtle-Armor)   | Very Protective (+1 per piece) |

</details>


# Other Heat and Cooling Sources

* **Fire**: Being on fire adds 24 heat per tick without [Fire Resistance](https://minecraft.wiki/w/Fire_Resistance), and 6 heat per tick with Fire Resistance. 
* **Fire balls**: Fire balls (e.g. from Blazes and Ghasts) instantly add 1000 heat when they damage you. 
* **Powder Snow**: Powder Snow *removes* 24 heat per tick when you're temperature is above 0. If Frostiful is *not* installed, this will also prevent Freezing Ticks from being applied until your temperature reaches 0.
* **Standing on heavy ice**: Standing on 'heavy ice', like Blue Ice and Packed Ice, removes 12 heat per tick, but only when the player is warm.
* [**Rehydration**](./Rehydration): An armor enchantment that can recycle water lost to cooling in order to provide even more cooling. 
