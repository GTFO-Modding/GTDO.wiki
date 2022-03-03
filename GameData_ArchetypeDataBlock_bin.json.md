# Archetype Datablock
The Archetype Datablock is used to assign stats and metadata to bulletweapons, including their ingame name and description. Fundamentally, the archetype is the core of every gun in GTFO.

The Archetype Datablock is referenced via it's PersistentID by the PlayerOfflineGearDataBlock.

***

# Datablock Fields:

## MetaData:

### PublicName - String
The primary name of the weapon (eg: Assault Rifle). Displayed in the lobby screen and the inventory.

### Description - String
The description of the weapon as displayed in the lobby screen.

## Weapon Properties:

### Firemode - eWeaponFireMode
The firing mode of the weapon.

### RecoilDataID - uint
The persistent ID of the RecoilDataBlock entry for this weapon to use.

### DamageBoosterEffect - AgentModifier
Determines which booster effect types should benefit (or detriment) the stats of this weapon.

## Weapon Damage:

### Damage - Float
The amount of raw damage this weapon deals. For reference, in vanilla a Striker has 20 HP, and a Shooter has 30 HP. In practice, the effective damage value of a weapon is heavily impacted by the DamageFalloff, PrecisionDamageMulti, and the WeakSpotMulti of the enemy you are attacking.

### DamageFalloff - Vector2
Controls how much damage the weapon does over distances. The damage of your gun will slope linearly from it's raw value to 1.0 over the range of your damage falloff.
* x: The range in meters at which damage falloff begins
* y: The range in meters at which the damage drops to 1.0

### StaggerDamageMulti - Float
Damage multiplier for stagger damage. Enemies have a separate healthbar for stagger damage, which causes a hitstun when it reaches 0. This healthbar is decremented by your weapons damage multiplied by the StaggerDamageMulti when hit.

###PrecisionDamageMulti - Float
Damage multipler for hits on enemy weakspots. Enemies have a WeakSpotMulti that controls the damage you deal when hitting their weakspots (Generally the head or tumors). The damage dealt to a particular enemy when shot in a weakspot is the product of your weapons damage, PrecisionDamageMulti, and the enemy's WeakSpotMulti.

## Weapon Ammo:

### DefaultClipSize - Int
The default maximum number of bullets in the weapon's magazine.

### DefaultReloadTime - Float
The default amount of time in seconds that it takes to complete the weapon's reload animation.

### CostOfBullet - Float
Controls the maximum amount of ammo that your weapon can store in it's reserve capacity, and the amount of ammo provided by ammopacks. This value is used as a divisor for the PlayerDataBlock's AmmoMaxCap based on which slot the weapon is equipped in. I still have no fucking idea why they made it work this way, sorry. By default, AmmoStandardMaxCap is 460, and AmmoSpecialMaxCap is 230.

In order to calculate the CostOfBullet for a given reserve capacity, divide the desired ammo value by the AmmoMaxCap. For example, for 100 bullets in a primary weapon, you would need a CostOfBullet of 4.6.

### ShotDelay - Float
The amount of time in seconds between shots. (Note: for burst weapons, the amount of time between distinct bursts is controlled by BurstDelay, not ShotDelay).

## Weapon Pierce:

### PiercingBullets - Bool
Determines whether or not your bullets can pierce enemies.

### PiercingDamageCountLimit - Int
The number of enemies a piercing bullet is allowed to hit. At a value of 1, your bullet will only hit 1 enemy and not pierce.

Note: The limit for pierce is 6 enemies, but in practice, bullets are capable of hitting the same enemy multiple times without dealing additional damage, which increases the pierce counter, and in turn greatly reduces the amount of enemies you're actually able to hit with piercing weapons. Even at a cap of 6, you will rarely shoot through more than 3 enemies.

## Weapon Accuracy:

### HipFireSpread - Float
The amount of inaccuracy when firing from the hip.

### AimSpread - Float
The amount of inaccuracy when firing while aiming down sights.

## Weapon Animations:

### EquipTransitionTime - Float
The amount of time in seconds for the equip animation to complete.

### EquipSequence - WeaponAnimSequenceItem List
The animation sequence to play when equipping your weapon. See WeaponAnimSequenceItem for more info.

### AimTransitionTime - Float
The amount of time in seconds for the aim down sights animation to complete.

### AimSequence- WeaponAnimSequenceItem List
The animation sequence to play when aiming down the sights of your weapon. See WeaponAnimSequenceItem for more info.

## Weapon Special Properties:

### BurstDelay - Float
The amount of time in seconds between each distinct burst of a burst-fire weapon. The amount of time between each shot of the burst is controlled by ShotDelay.

### BurstShotCount - Int
The number of shots to fire for each distinct burst of a burst-fire weapon.

### ShotgunBulletCount - Int
The number of shots to fire if this weapon is a shotgun.

### ShotgunConeSize - Int
The size of the cone to fire if this weapon is a shotgun. NOTE: This value is _not_ a float, it must be a whole number or your game will halt at startup. I have no idea why they did this, because the code literally casts this value to a float anyway as soon as they use it. I wish I was joking

### ShotgunBulletSpread - Int
The distance between each shot of the shotgun blast within the cone. Once again, this value is an int, _not_ a float. It must be a whole number. :(

### SpecialChargeupTime - Float
The amount of time in seconds it takes for your weapon to charge up before firing. On automatic and burst weapons, this is only applied when you start firing.

### SpecialCooldownTime - Float
The amount of time in seconds it takes for your weapon to wind down after firing. On automatic and burst weapons, this is only applied when you stop firing.

### SpecialSemiBurstCountTimeout - Float
The amount of time in seconds it takes for semiburst weapons to reset their burst count.

## Weapon SentryGun Properties

### Sentry_StartFireDelay - Float
The amount of time in seconds it takes for your sentrygun to begin firing.

### Sentry_RotationSpeed - Float
The speed that your sentrygun can change it's point of aim when firing at enemies.

### Sentry_DetectionMaxRange - Float
The maximum distance in meters that your sentry can detect enemies.

### Sentry_DetectionMaxAngle - Float
The maximum angle that your sentrygun can target enemies within.

### Sentry_FireTowardsTargetInsteadOfForward - bool
If true, the sentrygun's bullets will fire directly towards the enemy it's targeting instead of the direction the sentrygun is facing.

### Sentry_LongRangeThreshold - Float
The distance in meters at or above which the 'Long Range Sentry Damage' booster effect will trigger.

### Sentry_ShortRangeThreshold - Float
The distance in meters below which the 'Short Range Sentry Damage' booster effect will trigger.

### Sentry_LegacyEnemyDetection - bool
If true, the sentrygun will use the older, simpler targeting code.

### Sentry_FireTagOnly - bool 
If true, the sentrygun will _only_ fire towards enemies which are tagged with the biotracker.

### Sentry_PrioTag - bool
If true, the sentrygun will prioritize firing at enemies which are tagged with the biotracker.

### Sentry_StartFireDelayTagMulti - float
The multiplier for Sentry_StartFireDelay if the targeted enemy has been tagged with the biotracker.

### Sentry_RotationSpeedTagMulti - float
The multiplier for Sentry_RotationSpeed if the targeted enemy has been tagged with the biotracker.

### Sentry_DamageTagMulti - float
The multiplier for Damage if the targeted enemy has been tagged with the biotracker.

### Sentry_StaggerDamageTagMulti - float
The multiplier for StaggerDamageMulti if the targeted enemy has been tagged with the biotracker.

### Sentry_CostOfBulletTagMulti - float
The multiplier for CostOfBullet if the targeted enemy has been tagged with the biotracker. Frankly, I have no idea how this would even work but it sounds incredibly cursed.

### Sentry_ShotDelayTagMulti - float
The multiplier for ShotDelay if the targeted enemy has been tagged with the biotracker.

## Datablock info

### name - string
The internal name of this datablock entry. Not used ingame. This will cause spam in your BepInEx console if you use a duplicate name

### internalEnabled - bool
If false, this datablock will not be allowed to be referenced.

### persistentID - uint
The unique identifier of this ArchetypeDataBlock entry