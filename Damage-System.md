Any attack has a specific set of damage types. There are 5 different damage types although an attack may only have up to 3 damage types:
- **physical** or **magic** damage
- **projectile damage**
- **weapon** or **skill** damage

__e.g:__ a bow deals weapon-physical-projectile damage. An ice crystall spell deals projectile-magic-skill damage.

Attack damage can be increased by several stats including Physical/Magical/Projectile/Weapon/Skill damage, but also other damage stats including **PvE/PvP/Undead Damage** which rather depend on the entity you are attacking.

Weapons may deal **critical strikes** which by default multiply damage dealt by 2 (configurable using config.yml) and display firework particles around the target. Skills may deal **skill critical strikes** which displays totem particles around the target while multiplying damage dealt by 1.5 (configurable as well).

## API
A class called `AttackResult` is instanced everytime a player deals damage to another entity. This class contains info about the attack including the damage value and the attack damage types. It can be fully manipulated using multiple straight forward getters and setters, for instance:
```
@EventHandler
public void onAttack(PlayerAttackEvent event) {
    AttackResult attack = event.getAttack();
    attack.multiplyDamage(3).addDamage(10);
}
```
This multiplies any player attack damage by 3 and then adds 10 to the total attack damage. Using a temporary listener, you can setup for instance an ability which temporarily increases the player's attack damage. You may also add any type of on-hit effects for skills or weapons by checking the attack type!

_AttackResult_ instances can also be used to register damage from a player to an entity. Using the following method, you can make a player deal X physical/magic/... damage to another target:
`new AttackResult(10, DamageType.MAGIC, DamageType.SKILL).damage(player, livingEntity);`