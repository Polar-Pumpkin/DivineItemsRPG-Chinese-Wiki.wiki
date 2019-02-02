食物模块允许你创建可以获得属性加成的自定义食物/药水用来吃, 还有冷却时间.

## 文件

- [Settings.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E6%B6%88%E8%80%97%E5%93%81-%7C-Consumables#settingsyml)
- [Consumables.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E6%B6%88%E8%80%97%E5%93%81-%7C-Consumables#consumablesyml)

### Settings.yml

#### 全局

```yaml
PreventEatIfFullHP: true
```

当玩家的生命值满的时候无法吃.

```yaml
PreventEatIfFullHunger: true
```

当玩家的饥饿值满的时候无法吃.

### Consumables.yml

```yaml
Cooldown: 10
```

在下一次吃之前的冷却时间.

```yaml
Material: 'SKULL_ITEM:3'
```

物品的材质.

**格式:** <英文物品ID>:<附加值>

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的物品英文ID.

```yaml
Display: '&6&l盘装汉堡'
```

物品的显示名.

```yaml
Lore:
- '&8&m-----------&f 信息 &8&m-----------'
- '&f> &7种类: &f食物'
- '&7这个汉堡看起来很开胃.'
- '&8&m-----------&f 属性 &8&m-----------'
- '&f> 生命值: &6+5❤&7.'
- '&f> 饥饿值: &6+5☕&7.'
- '&f> 伤害抗性 I: &645 秒&7.'
```

物品的Lore.

#### 额外选项

```yaml
Color: '240,240,20'
```

药水的颜色.

**格式:** R,G,B*

```yaml
Enchanted: false
```

让物品看起来有被附魔的光辉.

```yaml
SkullHash: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjZkM2E3ZTA3ZjVkYWRkNDdiYWRiMTM4MmE1YjE2Mjc4MThlZTE2YTE5YTdjMGJmMjc2OGFlNjI2MjczN2I2In19fQ==\'
```

为头颅物品准备的自定义材质.

你可以在[**这里**](https://minecraft-heads.com/)找到所有可用的头颅材质.

```yaml
Flags:
- HIDE_ENCHANTS
- HIDE_ATTRIBUTES
```

物品的标识.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)找到所有可用的物品标识.

```yaml
Unbreakable: true
```

使物品不可破坏.

#### 效果

```yaml
Health: 5
```

回复的生命值数量.

```yaml
Hunger: 5
```

回复的饥饿值数量.

```yaml
Actions:
- '[POTION] ABSORPTION 1 45 @Self'
```

当使用时执行的动作代码.

你可以在[**这里**](http://dirpg.wikia.com/wiki/Actions)找到所有可用的动作代码.

#### 合成

```yaml
Workbench.Enabled: true
```

启用工作台合成.

```yaml
Workbench.Template:
- 'AIR:0 , BREAD:0 , AIR:0'
- 'CARROT_ITEM:0 , COOKED_BEEF:0 , POTATO_ITEM:0'
- 'AIR:0 , BREAD:0 , AIR:0'
```

工作台合成配方.

```yaml
Furnace.Enabled: false

```

启用熔炉熔炼.

```yaml
Input: 'ROTTEN_FLESH:0'

```

**格式:** <物品英文ID>:<附加值>