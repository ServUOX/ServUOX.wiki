First the name changes in the DamageTypes
```
SetDamageType(ResistanceType.Physical, 100);
SetDamageType(ResistanceType.Fire, 100);
SetDamageType(ResistanceType.Cold, 100);
SetDamageType(ResistanceType.Poison, 100);
SetDamageType(ResistanceType.Energy, 100);
```
Converted To:

```
SetDamage(ResistType.Phys, 100);
SetDamage(ResistType.Cold, 100);
SetDamage(ResistType.Fire, 100);
SetDamage(ResistType.Pois, 100);
SetDamage(ResistType.Engy, 100);
```
Then `SetDamage(Min,max);` 

was combined with 
`SetDamageType(ResistType.Phys, 100, 0 ,0 ,0);`

Here Examples of the new SetDamage
```
SetDamage(ResistType.Phys, min, max, dmgmin, dmgmax);
SetDamage(ResistType.Phys, 50, 100, 12, 24);
```

```
SetDamage(ResistType.Phys, min);
SetDamage(ResistType.Phys, 100);
```

```
SetDamage(ResistType.Phys, min, max);
SetDamage(ResistType.Phys, 50, 100);
```

```
SetDamage(ResistType.Phys, min, max, dmgmin, dmgmax);
SetDamage(ResistType.Phys, 0, 0, 12, 24);
```

```
SetDamage(ResistType.Phys, min, max, dmgmin, dmgmax);
SetDamage(ResistType.Phys, 100, 0, 12, 24);
```

```
SetDamage(ResistType.Phys, min, max, dmgmin);
SetDamage(ResistType.Phys, 50, 100, 12);
```

all kinds of ways to use the new SetDamage.