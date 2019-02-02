## 关于属性宝石

属性宝石会在你穿戴上镶嵌有这种宝石的装备时给予你对应的药水效果.

就和宝石和附魔一样, 你的装备必须有对应的槽位来镶嵌宝石.

**你可以依据你自己的需要创建无数个属性宝石! **

## 目录

- [Settings.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%B1%9E%E6%80%A7%E5%AE%9D%E7%9F%B3-%7C-Runes#settingsyml)
- [Runes.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%B1%9E%E6%80%A7%E5%AE%9D%E7%9F%B3-%7C-Runes#runesyml)

### Settings.yml

#### 物品

```yaml
Display: '&b&l[Rune] %s'
```

宝石的名字.

#### Lore

```yaml
Lore:
  - '&8&m-----------------------'
  - '&f> &7Type: &fRune'
  - '&f> &7Level: &f%level%'
  - '&f> &7Sucess: &a&l%s%% &8| &7Failure: &c&l%d%%'
  - '&8&m-----------------------'
  - '%desc%'
  - ''
  - '&7&l[Drag on &f&lItem &7&lto enchant]'
```

宝石的Lore.

##### 变量

- **%rlevel%** - 宝石等级 (罗马数字).
- **%level%** - 宝石等级 (阿拉伯数字).
- **%s%** - 镶嵌成功率.
- **%d%** - 镶嵌失败率.
- **%desc%** - 宝石描述.
- **%type%** - 宝石种类.

#### 物品Flag

```
ItemFlags:
  - HIDE_ENCHANTS
  - HIDE_ATTRIBUTES
```

宝石的物品Flags.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)找到所有可用的物品Flags.

```yaml
SetUnbreakable: false
```

要确定宝石有不可损坏标签.

#### 镶嵌

```yaml
MinSuccessChance: 10
```

最低镶嵌成功率.

```yaml
MaxSuccessChance: 75
```

最高镶嵌成功率.

```yaml
DestroyType: CLEAR
```

当不成功时的惩罚模式.

##### 可用惩罚模式

- **CLEAR** - 清除物品上的所有属性宝石.
- **ITEM** - 被镶嵌的物品损毁.
- **SOURCE** - 镶嵌失败的宝石损毁.
- **BOTH** - 物品和宝石都损毁.

```yaml
StackLevels: true
```

允许叠加相同效果的属性宝石.

#### (粒子)特效

```yaml
Enabled: true
```

是否启用这个特效.

```yaml
Failure: VILLAGER_ANGRY
```

当镶嵌失败时的特效.

```yaml
Success: VILLAGER_HAPPY
```

当镶嵌成功时的特效.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)找到所有可用的粒子效果.

#### (声音)特效

```yaml
Enabled: true
```

是否启用这个特效.

```yaml
Failure: BLOCK_ANVIL_DESTROY
```

当镶嵌失败时播放的声音.

```yaml
Success: ENTITY_EXPERIENCE_ORB_PICKUP
```

当镶嵌成功时播放的声音.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)找到所有可用的声音.

#### (格式)设计

这些内容控制宝石Lore的格式.

```yaml
Header: '&3ᚐᚑᚒᚓᚔᚍᚎᚏ &b&lRunes &3ᚏᚎᚍᚔᚓᚒᚑᚐ'
```

顶部. 在槽位上一行显示.

```yaml
EmptySlot: '&b◇ (Slot) Rune'
```

空槽位的格式.

```yaml
FilledSlot: '&b◈ Rune: &f'

```

已镶嵌槽位的格式.

### Runes.yml

#### 开关

```yaml
Enabled: true

```

启用/禁用该属性宝石.

#### 材质

```yaml
Material: 'PRISMARINE_SHARD:0'

```

宝石的材质.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的英文ID.

##### 格式

<英文ID>:<属性值>

#### 名字

```yaml
Name: 'Strength %level%'

```

宝石的名字.

##### 变量

- **%level%** - 宝石等级 (阿拉伯数字).
- **%rlevel%** - 宝石等级 (罗马数字).

#### 描述

```yaml
Desc: 
  - '&7Grants &b&lStrength %level% &7effect'

```

宝石的描述.

##### 变量

- **%level%** - 宝石等级 (阿拉伯数字).
- **%rlevel%** - 宝石等级 (罗马数字).

#### 属性

```yaml
Effect: INCREASE_DAMAGE

```

属性宝石的药水效果.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)找到所有可用的药水效果.

##### 等级

```yaml
LevelMin: 1

```

宝石的最低等级.

```yaml
LevelMax: 3

```

宝石的最高等级.

##### 种类

```yaml
ItemTypes:
  - WEAPON

```

这个宝石可镶嵌在哪种装备上.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的英文ID.

###### 特殊值

- **WEAPON** - 武器物品
- **ARMOR** - 护甲物品
- **TOOL** - 工具物品
- **ALL** - 所有物品

**或者**: 你也可以使用限定修饰符, 比如 **SWORD** 或者 **WOOD**