A copy of Verb_ShootOneUse that inherits from Verb_LaunchProjectile instead of Verb_Shoot. The reason for this is because Verb_Shoot counts as a shot for pawn records and increases shooting XP. There is support to check the pawns inventory for a new weapon, which is skipped if Simple Sidearms is installed. If Simple Sidearms is installed then a Harmony patch will run to add support between the systems.

Just change the verbClass to use:
```
<verbClass>GNATFramework.Verb_LaunchProjectileOneUse</verbClass>
```

Code Lineage: The Simple Sidearms Harmony patch for Verb_LaunchProjectileOneUse is an exact copy of the patch from Simple Sidearms for Verb_ShootOneUse. Since it's for compatibility between mods I'm not sure how to not directly copy in this case.