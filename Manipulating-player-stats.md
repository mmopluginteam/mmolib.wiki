MMOLib stats API is designed on the spigot attribute modifiers API. Stat data from every numeric MMOItems/MMOCore stat is stored in a _StatMap_ accessible using `MMOData.get(OfflinePlayer).getStatMap()`. Using that class you can access _StatInstances_ which correspond to only one specific stat.

## Stat Instances
Just like spigot's attribute instances, stat instances feature a map that stores stat modifiers. There are two different types of stat modifiers:
- flat stat modifiers, which add a flat amount of some stat
- relative stat modifiers, which add a set percentage (basically multiply the final stat amount by a constant)

Using `statMap.addModifier(String key, StatModifier modifier)` you can add one stat modifier to the stat instance. The first string parameter is used as key to store that modifier inside the StatInstance map. If two stat modifiers happen to have the same key, the old one will be lost. This key system makes it really easy for extra plugins or addons to add temporary stats to players.\
These stat maps are not stored and reset when the server shuts down unlike spigot attribute modifiers.
- Using the StatModifier constructor, you can create new stat modifiers and specify if the stat modifier is relative or flat: `new StatModifier(double value, boolean relativeIfTrue)`
- Using `statMap.addModifier(String, double)` you can quickly add a flat stat modifier.
- Using `statMap.addTemporaryModifier(String, StatModifier, long)` you can add a *temporary* stat modifier and specify its duration in milliseconds.
- Using `statMap.getKeys()` returns all keys from active stat modifiers.

`getTotal()` returns the **final stat value** which takes into account both the **base stat value**, either calculated based on the player's class if you are running MMOCore or equal to 0 if not as well as **all of the stat modifiers**. `getTotal(double)` can be used to calculate the final stat value based on a different stat base value.