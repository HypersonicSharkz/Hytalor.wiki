This Patch adds a small chance to get an Adamantite bar when killing a Skeleton Archer.

```json
{
  "_BaseAssetPath": "Server/Drops/NPCs/Undead/Drop_Skeleton_Archer.json",
  "Container": {
    "Containers": [
      {
        "_op": "add",
        "Type": "Choice",
        "Weight": 5,
        "Containers": [
          {
            "Type": "Single",
            "Item": {
              "ItemId": "Ingredient_Bar_Adamantite",
              "QuantityMin": 1,
              "QuantityMax": 2
            }
          }
        ]
      }
    ]
  }
}
```

Now lets say we want to add this chance when killing ANY skeleton. Instead of making a patch for every Skeleton Drop Asset, we can apply wildcards!
```json
{
  "_BaseAssetPath": "Server/Drops/NPCs/Undead/*Skeleton*.json",
  "Container": {
    "Containers": [
      {
        "_op": "add",
        "Type": "Choice",
        "Weight": 5,
        "Containers": [
          {
            "Type": "Single",
            "Item": {
              "ItemId": "Ingredient_Bar_Adamantite",
              "QuantityMin": 1,
              "QuantityMax": 2
            }
          }
        ]
      }
    ]
  }
}
```

`Server/Drops/NPCs/Undead/*Skeleton*` means it will apply to any asset inside Drops/NPCs/Undead which contains the substring `Skeleton`, so in practice, every single skeleton type.