**Index:**  
- [General](#General)
- [Buy](#Buy)
- [See](#See)
- [Place](#Place)
- [Destroy](#Destroy)
***
```
Config-Version: 6
Check-Updates: true
Debugging: false
```
* **Config-Version** - The configuration version. Don't change.
* **Check-Updates** - Check the plugin update when starting the server.
* **Debugging** - Enable the debug mode and show more information.
***
# General
```
General:
  Settings:
    Features:
      Hook:
        Vault: true
        PlaceHolderAPI: true
        Residence: true
        PlayerPoints: true
        ItemJoin: true
  Menu:
    ItemJoin: ""
    Item:
      Type: "PLAYER_HEAD"
      Name: "&e&lMy &6&lMenu"
  Location:
    NormalWorlds:
      Worlds:
        - world
    NetherWorlds:
      Worlds:
        - world_nether
    EndWorlds:
      Worlds:
        - world_the_end
    NormalBorder:
      Worlds:
        - world
      Area:
        S: 10000
    Bedrock_World:
      Worlds:
        - world
      Area:
        Y: ">= 5"
    Bedrock_Nether:
      Worlds:
        - world_nether
      Area:
        Y: "5 ~ 123"
```
* **Settings**
  * **Hook** - The supported plugins. Changed these options need to restart the server. More information: [Dependence](https://github.com/momoservertw/BarrierPlus/wiki/Dependence)
* **Menu** - The menu item for some events like showing blocks or destroying it.
  * **ItemJoin** - The item node of menu. Need: [ItemJoin](https://www.spigotmc.org/resources/itemjoin.12661/)
  * **Item**
    * **Type** - The item type of menu.
    * **Name** - If you don't have a menu in your server, you can set Item Name to "" to use a vanilla item.
* **Location** - Specifying the spawn locations. More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
***
# Buy
To buy blocks. Support money and points.  
More information: [Buy](https://github.com/momoservertw/BarrierPlus/wiki/Buy)  
***
# See
Display near creative blocks like barriers.   
More information: [See](https://github.com/momoservertw/BarrierPlus/wiki/See)  
***
# Place
These creative blocks will need permission to place.  
More information: [Place](https://github.com/momoservertw/BarrierPlus/wiki/Place)  
***
# Destroy
Control blocks destroy conditions. The creative blocks can be broken by the menu.  
More information: [Destroy](https://github.com/momoservertw/BarrierPlus/wiki/Destroy)  
***