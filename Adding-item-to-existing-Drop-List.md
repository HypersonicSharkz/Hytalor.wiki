Adds chance for Skeleton_Archer to drop 1-2 Adamantite bars when killed.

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