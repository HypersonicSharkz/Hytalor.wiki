This Patch adds a small chance to get an Adamantite bar when killing a Skeleton Archer.

```json
{
  "BaseAssetPath": "Drops/NPCs/Undead/Drop_Skeleton_Archer",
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