## Blocking
Whenever a player blocks an attack, a `PlayerBlockEvent` is called. Like any other mitigation event, it can be cancelled. You may change the amount of damage blocked using `event.setPower(double)`. The specified double parameter must be between 0 and 1, 0 being no damage blocked and 1 being the attack fully blocked.

Blocking an attack displays a nice gray particle effect which looks like a shield around the player and sends a configurable message to the player.

## Dodging and parrying
Dodging and parrying are really similar. When dodging an attack, the player dashes backwards whereas when parrying an attack, the player deals knockback to the attacker. The entire attack damage is nulled. These actions fire `PlayerDodgeEvent` and `PlayerParryEvent` which can be cancelled.

Parrying/dogding also emit some particles and send a configurable message to the player.