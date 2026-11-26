# ImperatorMoreFoodInvictus

Rebalances per-unit food consumption and food storage so armies can stay in the field longer.

**Game:** Imperator: Rome 2.0.5 · **Workshop ID:** `3482917855`

## What it changes

Overrides all twelve `common/units/army_*.txt` files with retuned supply values:

- `army_light_infantry.txt`: `food_consumption = 0.10`, `food_storage = 8`.
- `army_supply_train.txt`: `food_consumption = 0.05`, `food_storage = 150`.
- `army_engineer_cohort.txt`: `food_consumption = 0.05`, `food_storage = 15`.
- Every other unit type gets its `food_*`, `attrition_loss`, `attrition_weight` and
  `morale_damage_taken` values retuned alongside.

`army_supply_train.txt` and `army_engineer_cohort.txt` keep the mandatory definitions the game
needs to attach those cohorts to armies; the file comments say so.

## Notes

- Tuned around the unit roster of the **Invictus** mod, hence the name. The files load without
  it, but the balance assumes its stats.
- Full-file overrides: conflicts with any other unit-stat mod.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Imperator\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.
