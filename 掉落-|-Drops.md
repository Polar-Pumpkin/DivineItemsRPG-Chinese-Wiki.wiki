决定某个世界的指定区块掉落哪些物品.

每个模块的设置可以不同.

## 设置

### 全局

```yaml
Chance: 15.25
```

全局掉落物品纪律.

```yaml
Multipliers:
  VIP: 1.25
  Premium: 1.5
  Gold: 1.75
```

组倍数器. 增加得到物品的几率.

```yaml
Worlds:
- world
- world_nether
- world_the_end
```

世界, 哪里可以掉落物品.

```yaml
NoDropInRegions:
  Reverse: false
  List:
  - mob_arena
```

不会掉落物品的黑/白名单.

**需要前置:** WorldGuard

```yaml
EntityTypes:
  - ALL
```

怪物, 可以掉落物品的怪物种类.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)找到所有可用的怪物类型.

**特殊值:**

- **HOSTILE** - 只有敌对生物.
- **PASSIVE** - 只有友善生物.
- **ALL** - 所有生物.

```yaml
MythicMobs:
- SkeletonKing
```

可以掉落物品的 MythicMobs 生物.

**需要前置:** MythicMobs

```yaml
PreventFrom:
- EGG
- DISPENSE_EGG
- SPAWNER
- SPAWNER_EGG
- SLIME_SPLIT
```

由列表之一的原因生成的怪物将不会掉落物品.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html)找到所有可用的怪物生成原因.

```yaml
BiomesWhitelist:
  Reverse: false
  List:
  - ANY
  - PLAINS
  - BIOME_NAME
```

怪物可以掉落物品的生物群系.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html)找到所有可用的生物群系名字.

## 物品

```
<ITEM>:
  Chance: 100
  Worlds:
    world:
      levels: '1-2'
    world_nether:
      levels: '2-3'
    world_the_end:
      levels: '3-5'
  NoDropInRegions:
    Reverse: false
    List:
      mob_arena:
        levels: '0-0'
  EntityTypes:
  - HOSTILE
  MythicMobs: # The same as above
  - SkeletonKing

```

 **<ITEM>** 是物品的ID. 各个配置组之间应该互不相同.

**举个例子:** 你配置了一个 **宝石** 在配置文件内的ID是 **Emerald**, 那么你关于此物品的掉落物配置应该是这样的:

```
Emerald:
  Chance: 100
  Worlds:
    world:
      levels: '1-2'
    world_nether:
      levels: '2-3'
    world_the_end:
      levels: '3-5'
  NoDropInRegions:
    Reverse: false
    List:
      mob_arena:
        levels: '0-0'
  EntityTypes:
  - HOSTILE
  MythicMobs:
  - SkeletonKing

```

**TIP:** 你可以设置名字为 **Random** 来随机掉落物品:

```yaml
Random:
  Chance: 100
  Worlds:
    world:
      levels: '1-2'
    world_nether:
      levels: '2-3'
    world_the_end:
      levels: '3-5'
  NoDropInRegions:
    Reverse: false
    List:
      mob_arena:
        levels: '0-0'
  EntityTypes:
  - HOSTILE
  MythicMobs: # The same as above
  - SkeletonKing

```

**TIP:** 你可以在等级(levels)配置选项中使用**数学表达式**. 但是必须用**<>**括起来.

**TIP-2:** 这里有一些等级(levels)配置选项可以用的变量:

- **%mob.lvl%** - 怪物等级. 指的是 MythicMobs.
- **%player.lvl%** - 玩家等级.

**举个例子:**

```
Worlds:
  world:
    levels: '<1+3>-<(10-2)/2>' # 结果为 4-4.
Worlds:
  world:
    levels: '<%mob.lvl%-2>-10'

```