> [!NOTE]
> This wiki is currently in the process of being migrated to a new host. You can find the new wiki at: https://modded.wiki/w/Mod:Scorchful

> [!NOTE]
> This wiki reflects the content of Scorchful as of the latest 1.21.1 release. Some content shown here may not appear in game if you are on an older version (such as 1.20.1). There are NO PLANS to backport any features to 1.20.1. 

# For Players

## 🌡️ Survival

* [Temperature System](./Temperature-System): ⭐ How Temperature works with Scorchful, and how to not die.
* [Sandstorms](./Sandstorms)*
* [Heat Visions](./Heat-Visions)

## 🎒 Items

* [Water Skin](./Water-Skin)
* [Bottle of Cactus Juice](./Bottle-of-Cactus-Juice)*
* [Turtle Armor](./Turtle-Armor)
* [Sun Hat](./Sun-Hat)

## 🧊 Blocks

* [Nether Lillies](./Nether-Lillies)*
* [Sand Pile](./Sand-Pile)*
* [Sand Cauldrons](./Sand-Cauldrons)*

## 🏰 Structures

* [Warped Lily Farm](./Warped-Lily-Farm)*

## 🪄 Enchantments and Status Effects

* [Rehydration Enchantment](./Rehydration)*
* [Heat Stroke Status Effect](./Heat-Stroke)
* [Fear Status Effect](./Fear)

# ⚙️ For Mod Pack makers and developers

> [!WARNING]
> This section has moved to https://scorchful.thedeathlycow.com/

* [Config file](./Config-File)
* [Datapack Tags](./Tags)
* [Temperature Effects](https://github.com/TheDeathlyCow/thermoo/wiki): Note this is documentation for Thermoo temperature effects, which Scorchful uses. For the effects that are actually in Scorchful see [Temperature System](./Temperature-System#temperature-effects).
* [Custom Temperature Effects](./Custom-Temperature-Effects)
* [Mod Integrations](./Mod-Integrations.md)*: A summary of the integrations provided by Scorchful


\* This page is not yet started

^ This page has been started, but is not complete

# Compatibility

While this mod is designed to be as compatible as possible with other mods, it is inevitable that issues will arise. Specific incompatibilities will be documented here as they become known.

* [Hephaestus / Tinker's Construct](https://github.com/Alpha-s-Stuff/TinkersConstruct): Temperature bar not showing up. **FIX:** set `extraHeartRenderer` to `false` in the `mantle-client.toml` config.

## Other Temperature Mods

Most other temperature mods do not work with Scorchful's temperature system and likely never will. Running Scorchful with these mods is redundant as they also add their own temperature system in addition to Scorchful. These mods may technically run together, however if you want to have a cold temperature system with Scorchful I would recommend using [Frostiful](https://modrinth.com/mod/frostiful) instead, as Scorchful was made to work together with Frostiful.

All of the following temperature mods should not be used with Scorchful (note that this list is not exhaustive, these are just the ones I've heard of):
* PyroFrost
* EnvironmentZ
* Thermite
* Tough as Nails
* Cold Sweat
* Homeostatic
* Metabolism

For the mods that add thirst - [Dehydration](https://modrinth.com/mod/dehydration) is integrated with Scorchful and does not add a temperature system.