This example adds a new category at the beginning of the Arcane Bench categories.
Make sure Id is unique, and Icon & Name are valid

```json
{
  "_BaseAssetPath": "Server/Item/Items/Bench/Bench_Arcane.json",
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