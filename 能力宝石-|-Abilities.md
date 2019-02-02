## 文件

- [Abilities.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E8%83%BD%E5%8A%9B%E5%AE%9D%E7%9F%B3-%7C-Abilities#abilitiesyml)
- [Settings.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E8%83%BD%E5%8A%9B%E5%AE%9D%E7%9F%B3-%7C-Abilities#settingsyml)

### Abilities.yml

能力宝石配置.

**你可以依据你自己的需要创建无数个能力宝石! **

```yaml
Enabled: [布尔值]
```

决定这个能力是否启用.

```yaml
Material: [字符串]:[数值]
```

**格式:** <物品英文ID>:<附加值>

决定宝石的材质.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的物品英文ID.

```yaml
Name: [字符串]
```

能力的名字.

**变量:**

- %level% - 宝石等级(阿拉伯数字)
- %rlevel% - 宝石等级(罗马数字)

```yaml
Desc: [列表]
```

能力的Lore.

**变量:**

- %var_**x**% - 变量(到下方查看更多介绍)
- %level% - 宝石等级(阿拉伯数字)
- %rlevel% - 宝石等级(罗马数字)

```yaml
Variables: [Map]
```

为动作代码准备的自定义变量. 你想创建多少个就创建多少个.

```yaml
VariablesLvl: [Map]
```

根据宝石等级自动更改变量值.

```
Actions: [列表]
```

当使用能力的时候执行的动作.

你可以在[**这里**](http://dirpg.wikia.com/wiki/Actions)找到所有可用的动作代码.

```yaml
Cooldown: [数值]
```

在下一次使用之前的冷却时间.

```yaml
CooldownLvl: [数值]
```

根据宝石等级自动更改冷却时间.

```yaml
MinLevel: [数值]
```

宝石的最小等级.

```yaml
MaxLevel: [数值]
```

宝石的最大等级.

### Settings.yml

#### 物品

```yaml
Display: [字符串]
```

能力宝石的名字.

**变量:**

- **%s** - 能力的名字.

```yaml
Lore: [列表]
```

能力宝石的Lore.

**变量:**

- **%key%** - 能力的激活按键.
- **%shift%** - 是否需要潜行.
- **%s%** - 成功率.
- **%d%** - 失败率.
- **%type%** - 允许的物品种类.

```yaml
ItemFlags: [列表]
```

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)找到所有可用的物品标识.

```yaml
SetUnbreakable: [布尔值]
```

决定物品是否不可破坏.

#### 镶嵌

```yaml
MinSuccessChance: [数值]
```

决定镶嵌的最小成功率.

```yaml
MaxSuccessChance: [数值]

```

决定镶嵌的最大成功率.

```yaml
DestroyType: [字符串]

```

决定镶嵌失败时的损坏类型.

**可用类型:**

- **CLEAR** - 清除物品上的所有该种宝石.
- **ITEM** - 损坏物品.
- **SOURCE** - 损坏宝石.
- **BOTH** - 物品和宝石都损坏.

#### 特效

```yaml
Enabled: [布尔值]

```

决定在宝石镶嵌时是否启用特效.

```yaml
Failure: [粒子]

```

镶嵌失败时的粒子效果.

```yaml
Success: [粒子]

```

镶嵌成功时的粒子效果.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)找到所有可用的粒子效果.

#### 提示音

```yaml
Enabled: [布尔值]

```

决定在宝石镶嵌时是否启用提示音.

```yaml
Failure: [声音]

```

镶嵌失败时的提示音.

```yaml
Success: [声音]

```

镶嵌成功时的提示音.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)找到所有可用的声音.

#### 设计

这一节决定能力宝石Lore的格式.

```yaml
Header: [字符串]

```

表示能力宝石槽的页眉. 在宝石槽之前显示.

```yaml
EmptySlot: [字符串]

```

空插槽显示格式.

```yaml
FilledSlot: [字符串]

```

插槽已镶嵌显示格式.

```yaml
RightClick: [字符串]

```

右键点击显示格式.

```yaml
LeftClick: [字符串]

```

左键点击显示格式.

```yaml
Shift: [字符串]

```

潜行键显示格式.

```yaml
Cooldown: [字符串]

```

冷却时间显示格式.

**变量:**

- **%s** - 冷却时间(秒).