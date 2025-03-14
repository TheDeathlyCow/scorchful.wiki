> [!WARNING]
> This page has moved to https://scorchful.thedeathlycow.com/temperature_effect_types/

Scorchful adds a few new temperature effect types. These are further variants of the temperature effect types provided by Thermoo. Consider this page an extension of the Thermoo page for temperature effects, which you can find the full version of here: https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Effects-(Mods-and-Datapacks)

# Scorchful Temperature Effect Types

---

## Sound

Plays a sound event on an interval.

### Config JSON format

If the `type` is `scorchful:sound`, the `config` has the following format:

- `sound`: Identifier, the ID of the sound event to be played (e.g., `minecraft:entity.wolf.pant`)
- `category`: Enum. The category to play the sound in. For example: `master`, `ambient`, `voice`. See the Minecraft Wiki for full list: https://minecraft.wiki/w/Sound#Categories
- `volume`: Float provider, the range of the sound.
- `pitch`: Float provider, the pitch to play the sound at.
- `interval`: Integer, how many ticks between playing the sound.
- `only_play_to_source`: Boolean, if true, the sound is only played to the player it this effect is active for. OPTIONAL: Defaults to `false`, playing for all nearby entities.

---

## Change Temperature

Changes the entity's temperature on an interval.

### Config JSON format

If the `type` is `scorchful:change_temperature`, the `config` has the following format:

- `temperature_change`: Integer, how much to change the entity's temperature by.
- `interval`: Positive integer, how many ticks between the changing of the entity's temperature.
- `heating_mode`: Enum, what [mode](https://github.com/TheDeathlyCow/thermoo/wiki/Commands-(Datapacks)#add-and-remove) to apply the temperature change in. Must be one of `absolute`, `active`, or `passive`. OPTIONAL: defaults to `absolute`
  
---
