This example adds two new categories, one at the beginning, and the other at the end of the Arcane Bench categories. \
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
        },
        {
          "_op": "addAfter",
          "Id": "Custom_Category2",
          "Icon": "Icons/CraftingCategories/Arcane/CustomIcon2.png",
          "Name": "server.benchCategories.customCategory2"
        }
      ]
    }
  }
}
```