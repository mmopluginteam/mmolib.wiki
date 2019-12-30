Any attack has a specific set of damage types. There are 5 different damage types although an attack may only have up to 3 damage types:
- **physical** or **magic** damage
- **projectile damage**
- **weapon** or **skill** damage

__e.g:__ a bow deals weapon-physical-projectile damage. An ice crystall spell deals projectile-magic-skill damage.

Attack damage can be increased by several stats including Physical/Magical/Projectile/Weapon/Skill damage, but also other damage stats including **PvE/PvP/Undead Damage** which rather depend on the entity you are attacking.

Weapons may deal **critical strikes** which by default multiply damage dealt by 2 (configurable using config.yml) and display firework particles around the target. Skills may deal **skill critical strikes** which displays totem particles around the target while multiplying damage dealt by 1.5 (configurable as well).

## (API) AttackResult instances
A class called `AttackResult` is instanced everytime a player deals damage to another entity. This class contains info about the attack including the damage value and the attack damage types. It can be fully manipulated using multiple straight forward getters and setters, for instance:
```
@EventHandler
public void onAttack(PlayerAttackEvent event) {
    AttackResult attack = event.getAttack();
    attack.multiplyDamage(3).addDamage(10);
}
```
This multiplies any player attack damage by 3 and then adds 10 to the total attack damage. Using a temporary listener, you can setup for instance an ability which temporarily increases the player's attack damage. You may also add any type of on-hit effects for skills or weapons by checking the attack type! Keep in mind this event is called **whenever a player damages another entity.**

_AttackResult_ instances can also be used to register damage from a player to an entity. Using the following method, you can make a player deal X physical/magic/... damage to another target:
`new AttackResult(10, DamageType.MAGIC, DamageType.SKILL).damage(player, livingEntity);`

## Using DamageManager
The _DamageManager_ class can be used to deal damage to entities while triggering the _PlayerAttackEvents_ with the right damage types. It can also be used to deal **no-knockback** damage using the following method:
```
DamageManager manager = MMOLib.plugin.getDamage();
manager.damage(player, livingEntity, new AttackResult(damage, DamageType.MAGIC, DamageType.SKILL), true);
```
Setting the boolean parameter to _true_ won't apply any knockback to the target (it temporarily sets its knockback resistance to 100%).

## Compatibility with other plugins which have a damage system
Other plugins with have a damage system need to register their damage info in MMOLib whenever an entity is damaged by a player, so that MMOLib knows that some custom damage is being applied. If MMOLib detects player damage but cannot find the source plugin, it is considered a weapon attack (this is what happens with melee/bow/trident attacks because that type of attack is handled by spigot).

In order to register that damage info in MMOLib, you need to create an instance of the _DamageHandler_ class and register it in the _DamageManager_ instance of MMOLib using the following method:
`MMOLib.plugin.getDamage().registerHandler(damageHandler);`\
A damage handler can be registered at any time **after MMOLib has loaded**.

