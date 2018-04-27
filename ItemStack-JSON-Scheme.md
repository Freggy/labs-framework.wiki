Structure
---------
| Key      | Type       | Description                                                                |
|----------|------------|----------------------------------------------------------------------------|  
| name     | String     | Name of the item _(optional)_                                              |
| material | Material   | Material enum value (e.g `STONE_SWORD`)                                    |
| amount   | Integer    | Amount of items _(optional)_                                               |
| damage   | Short      | Damge the item has _(optional)_                                            |
| data     | Byte       | Byte which represents specific data. (e.g 15 for black wool)  _(optional)_ |
| lore     | JSON Array | JSON array where an entry represents each line of the lore _(optional)_    |

Example
-------

```JSON
{
  "name": "ExampleItem",
  "material": "STAINED_GLASS_PANE",
  "amount": 1,
  "damage": 0,
  "data": 5,
  "lore": [
    "line1",
    "line2"
  ]
}
```