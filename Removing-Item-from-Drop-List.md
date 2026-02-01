The Drop_Skeleton_Archer droplist contains a chance to give Fire Essence, lets say we want to remove this drop.

The base asset looks something like this: (Only showing the Fire Essence Drop and one other to keep it short)
```json
{
  "Container": {
    "Type": "Multiple",
    "Containers": [
      {
        "Type": "Choice",
        "Weight": 100,
        "Containers": [
          {
            "Type": "Single",
            "Item": {
              "ItemId": "Ingredient_Fabric_Scrap_Cindercloth",
              "QuantityMin": 1,
              "QuantityMax": 3
            }
          }
        ]
      },
      {
        "Type": "Choice",
        "Weight": 100,
        "Containers": [
          {
            "Type": "Single",
            "Item": {
              "ItemId": "Ingredient_Fire_Essence",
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

So what we need is a remove operation for the drop which has a container with "Ingredient_Fire_Essence" as the ItemId. 
We will use JsonPath queries for this, as it is both simpler and less cluttered. 
Using the index is also possible, however if another mod were to modify the same Drop List, the index might not point to the right element anymore, so I recommend using the Query approach.

The Patch would then look like this:

```json
{
  "_BaseAssetPath": "Server/Drops/NPCs/Undead/Drop_Skeleton_Archer.json",
  "$.Container.Containers": [
    {
      "_op": "remove",
      "_find": "$[?(@..Item.ItemId == 'Ingredient_Fire_Essence')]"
    }
  ]
}
```

Using `..` means "Look through this object and EVERYTHING inside it, no matter how deeply nested.". 

So the `_find` query means: "Find any container where, somewhere inside it, there is an item with ID Ingredient_Fire_Essence."

After the Patch is applied, the drop list no longer contains an Ingredient_Fire_Essence drop:
```json
{
  "Container": {
    "Type": "Multiple",
    "Containers": [
      {
        "Type": "Choice",
        "Weight": 100,
        "Containers": [
          {
            "Type": "Single",
            "Item": {
              "ItemId": "Ingredient_Fabric_Scrap_Cindercloth",
              "QuantityMin": 1,
              "QuantityMax": 3
            }
          }
        ]
      }
    ]
  }
}
```

