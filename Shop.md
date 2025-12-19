# Intro
Shop configs are used for all in-game vendors, whether it's your traditional walk-in grocery store, food booth or a vending machine.

These config files are parsed on launch and automatically converted into a form used by the shop system. There's no additional setup required beyond triggering the shop menu with proper store ID.

Shop config files are located at:
`/assets/shops/<filename>.cfg`

# Template
```
id="shop_ID"
products=["item_ID_1", "item_ID_2"]
```

# Explanation
- **id** - string used to identify this specific shop in the database. [Mandatory, String]
- **products** - array of item id's available as products in this specific shop. They have to correspond with an item existing in game's database. [Mandatory, String]