Display near creative blocks like barriers.
***
**Index:**
- [Settings](#Settings)
- [Groups](#Groups)
***
## Settings
```
Settings:
  Distance: 10
  Cooldown:
    Interval: 60
    Message: false
```
* **Distance** - The blocks searching range.
* **Cooldown**
  * **Interval** - The cooldown ticks.
  * **Message** - The cooldown message.
***
## Groups
> Permission: barrierplus.see.MATERIAL or barrierplus.see.*
```
Groups:
  Barrier:
    Enable: true
    Creative: false
    Particle:
      Type: BARRIER
      Amount: 1
      Times: 1
      Interval: 10
    Types:
      - BARRIER
    Location:
      - world
```
* **Creative** - Enable the feature if player is creative mode.
* **Particle**
  * **Type** - The display [particle type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).
  * **Amount** - The amount of particle.
  * **Times** - The repeat times of display particle.
  * **Interval** - The repeat interval.
* **Types** - The block types. 
* **Location** - The location of worlds. More information: "[Location](https://github.com/momoservertw/BarrierPlus/wiki/Location)".
***