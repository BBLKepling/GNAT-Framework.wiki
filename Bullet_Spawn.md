This is an alternative projectile thingClass for Bullet, exactly the same except that is uses the preExplosion nodes to spawn Things. Only spawns when hitting open ground, hitting pawns, walls, or shields will always cause the projectile to "break".

Change the projectile `thingClass` to:
```
<thingClass>GNATFramework.Bullet_Spawn</thingClass>
```

Add these nodes to `projectile` node
```
      <preExplosionSpawnChance>float</preExplosionSpawnChance>
      <preExplosionSpawnThingCount>int</preExplosionSpawnThingCount>
      <preExplosionSpawnThingDef>ThingDef</preExplosionSpawnThingDef>
```

There is also a mod setting to turn this behavior off so the user is not forced to use it.

There is some support to spawn stuffable things, but it's a WIP.

Athena Framework has a similar projectile that you may want to check out as they have different behavior. [Link](https://github.com/SmArtKar/AthenaFramework/wiki/Spawner-Projectiles)

Code Lineage: Combat Extended was referenced, which is an open source mod.
[Source](https://github.com/CombatExtended-Continued/CombatExtended/blob/Development/Source/CombatExtended/CombatExtended/Projectiles/ProjectileCE.cs) Lines 1207 to 1229
[CE License](https://creativecommons.org/licenses/by-nc-sa/4.0/)