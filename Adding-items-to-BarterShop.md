This Patch adds two new trades to the Kweebec Merchant.

```json
{
  "_BaseAssetPath": "Server/BarterShops/Kweebec_Merchant.json",
  "TradeSlots": [
    {
      "_op": "add",
      "Type": "Fixed",
      "Trade": {
        "Output": { "ItemId": "Ingredient_Fibre", "Quantity": 3 },
        "Input": [{ "ItemId": "Ingredient_Life_Essence", "Quantity": 1 }],
        "Stock": 10
      }
    },
    {
      "_op": "add",
      "Type": "Fixed",
      "Trade": {
        "Output": { "ItemId": "Ingredient_Flour", "Quantity": 1 },
        "Input": [{ "ItemId": "Ingredient_Life_Essence", "Quantity": 5}],
        "Stock": 10
      }
    }
  ]
}
```