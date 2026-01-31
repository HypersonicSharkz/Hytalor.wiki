This example adds a new category at the beginning of the Arcane Bench categories.
Make sure Id is unique, and Icon & Name are valid

```json
{
  "BaseAssetPath": "Item/Items/Bench/Bench_Arcane",
  "BlockType": {
    "Bench": {
      "Categories": [
        {
          "_index": 0,
          "_op": "add",
          "Id": "Custom_Category",
          "Icon": "Icons/CraftingCategories/Arcane/CustomIcon.png",
          "Name": "server.benchCategories.customCategory"
        }
      ]
    }
  }
}
```