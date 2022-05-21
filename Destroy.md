Control blocks destroy conditions. The creative blocks can be broken by the menu.
***
**Index:**
- [Settings](#Settings)
- [Groups](#Groups)
***
## Settings
```
Settings:
  Help-Message: true
  Menu-Break:
    Cooldown:
      Interval: 60
      Message: false
  Default:
    Menu:
      Break: true
      Drop: true
    Vanilla:
      Break: false
      Drop: false
    Explode:
      Break: false
      Drop: false
```
* **Help-Message** - Showing the help message if player is trying to break a block which is disabled vanilla break.
* **Menu-Break**
  * **Cooldown**
    * **Interval** - The cooldown ticks.
    * **Message** - The cooldown message.
* **Default**
  * **Menu**
    * **Break** - Enable "breaking blocks by menu".
    * **Drop** - Enable "dropping items which destroyed by menu".
  * **Vanilla**
    * **Break** - Enable "breaking blocks by normal way".
    * **Drop** - Enable "dropping items which destroyed by normal way".
  * **Explode**
    * **Break** - Enable "breaking blocks by explosion".
    * **Drop** - Enable "dropping items which destroyed by explosion".
***
## Groups
> Permission: barrierplus.destroy.MATERIAL or barrierplus.destroy.*
```
Groups:
  Bedrock:
      Enable: true
      Types:
        - BEDROCK
      Menu:
        Break: true
        Drop: true
      Vanilla:
        Break: false
        Drop: false
      Explode:
        Break: false
        Drop: false
      Location:
        - world
      Conditions:
        - "%server_name%=lobby"
      Prevent:
        Location:
          - Bedrock_World
          - Bedrock_Nether
        Conditions:
        - "%block_type%=STONE"
      
```
* **Bedrock** - The custom group name.
* **Types** - The [block types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
* **Location** - The location of worlds. More information: "[Location](https://github.com/momoservertw/CorePlus/wiki/Location)".
* **Conditions** - The conditions of the event. More information: "[Conditions](https://github.com/momoservertw/CorePlus/wiki/Conditions)".
* **Prevent**
  * **Location** - The location where can not break the blocks.
  * **Conditions** - The conditions which would not break the blocks.
***