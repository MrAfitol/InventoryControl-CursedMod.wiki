`RoleType` - Role type, list of roles [here](https://github.com/MrAfitol/InventoryControl-CursedMod/wiki/RoleType).

`keep_items` - An option that determines whether to keep items at their defaults.

`ItemType` - Item type, item list [here](https://github.com/MrAfitol/InventoryControl-CursedMod/wiki/ItemType).

```
RoleType:
   keep_items: true/false
   items:
      ItemType: Chance
```

`RankName` - The name of the rank, for example `owner`, the name of the rank is specified in the file `config_remoteadmin.txt`

![image](https://user-images.githubusercontent.com/76150070/227763719-23ae98da-cd6d-4dd5-a8d9-0576744a3cde.png)
```
RankName:
   RoleType:
      keep_items: true/false
      items:
         ItemType: Chance
```