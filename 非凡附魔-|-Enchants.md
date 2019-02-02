非凡附魔有点像原版附魔, 但是需要物品上的槽位来附魔(就像宝石).

你可以通过在附魔台上附魔书来获得非凡附魔书.

**注意:** 你并不能创建自己的附魔.

## 文件

- [附魔列表](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E9%9D%9E%E5%87%A1%E9%99%84%E9%AD%94-%7C-Enchants#%E9%99%84%E9%AD%94%E5%88%97%E8%A1%A8)
- [Enchants.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E9%9D%9E%E5%87%A1%E9%99%84%E9%AD%94-%7C-Enchants#enchantsyml)
- [Settings.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E9%9D%9E%E5%87%A1%E9%99%84%E9%AD%94-%7C-Enchants#settingsyml)

### 附魔列表

- **斩首 - Executioner (武器)** - 有几率在杀死敌人时**拿到它的头**.
- **冰冻 - Leg Grab (武器)** - 有几率使敌人获得**缓慢**的效果.
- **剧毒 - Venom (武器)** - 有几率使敌人获得**中毒**的效果.
- **凋零 - Wither (武器)** - 有几率使敌人获得**凋零**的效果.
- **致盲 - Eye Burn (武器)** - 有纪律使敌人获得**失明**的效果.
- **疲劳 - Exhaust (武器)** - 有几率使敌人获得**虚弱**的效果.
- **瘫痪 - Paralyze (武器)** - 有几率使敌人**无法攻击**.
- **天罚- Justice (武器)** - 有几率**雷轰**敌人并造成额外伤害.
- **经验猎手 - Exp Hunter (武器)** - 有几率在杀死怪物的时候**获得更多经验值**.
- **净化 - Magic Implosion (武器)** - 有几率**移除敌人的所有Buff效果**.
- **扒手 - Grand Thief Money (武器)** - 有几率从敌人身上**偷到钱**.
- **怒火 - Flame Spray (武器)** - 有几率在**受到伤害时点燃敌人**.
- **冲击波 - Punishing Wave (护甲)** - 有几率在**受到伤害时推开周围的敌人**并造成额外伤害.
- **祝福 - Prayer of Victory (护甲)** - 有几率在**受到伤害时移除自身的所有Debuff效果**.
- **偷袭 - Ambush (护甲)** - 有几率在**受到伤害时传送到敌人身后**并造成额外伤害.
- **永恒 - Eternal Denial (护甲)** - 有几率在**受到伤害时雷轰敌人**.
- **岩浆行者 - Lava Walker (护甲)** - 可以**在岩浆上行走**并有几率无视火焰伤害.
- **爆炸弓 - Malice Joke (弓)** - 有几率**发射一个TNT**而不是箭矢.
- **连发 - Minigun (弓)** - 有几率**一次性发射 3 支箭**(每级 +1 支).
- **失重 - No Gravity (弓)** - 你的箭矢**不再受到重力影响**.
- **弹射 - Ricochet (弓)** - 你的箭矢会**弹开周围的实体**.
- **幸运 - Lucky Miner (稿)** - 有几率**获得双倍/三倍矿物掉落**(可以与精准采集共用).
- **刷怪笼 - Divine Touch (稿)** - 有几率**获得所挖种类的刷怪笼**.

### Enchants.yml

```yaml
Enabled: true
```

启用/禁用附魔系统.

```yaml
Name: '斩首 %rlevel%'
```

附魔的名字.

**变量:**

- **%level%** - 附魔等级(阿拉伯数字)
- **%rlevel%** - 附魔等级(罗马数字)

```yaml
Desc: 
- '&c%value%% &7的几率在杀死时获得对方的头颅'
```

附魔的描述.

**变量:**

- **%value%** - 激活附魔的几率
- **%level%** - 附魔等级(阿拉伯数字)
- **%rlevel%** - 附魔等级(罗马数字)

```yaml
Value: 9
```

激活附魔的几率(或者其他).

```yaml
ValuePerLvl: 1.5
```

根据等级增加/减少上一个配置选项的值.

**计算公式:** 最终值 = 初始值 + 每等级变动值(ValuePerLvl) * (附魔等级 - 1)

```yaml
PlayerTableLevel: 20
```

这个选项决定玩家可以在附魔台上附魔到此附魔的最小等级.

```yaml
TableChance: 0.17
```

从附魔台上得到此附魔的几率.

```yaml
ItemTypes:
- WEAPON
```

可以被附魔的物品种类.

你可以在这里找到所有可用的物品英文ID.

**特殊值:**

- **WEAPON** - 只允许武器.
- **ARMOR** - 只允许护甲.
- **TOOL** - 只允许工具.
- **ALL** - 所有物品.

**其他:** 你也可以使用一些限定词, 比如 **SWORD(剑)** 或者 **WOOD(木制的)**.

### Settings.yml

#### 物品

```yaml
Materials:
- 'BOOK:0'
```

附魔书的材质.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的物品英文ID.

**格式:** <物品英文ID>:<附加值>

```yaml
Display: '&c&l[Enchant] %s'
```

附魔书的显示名.

```yaml
Lore:
- '&8&m-----------------------'
- '&f> &7Type: &fDivine Enchant'
- '&f> &7Level: &f%rlevel%'
- '&f> &7Sucess: &a&l%s%% &8| &7Failure: &c&l%d%%'
- '&8&m-----------------------'
- '%desc%'
- ''
- '&7&l[Drag on &f&lItem &7&lto enchant]'
```

附魔书的Lore.

**变量:**

- **%rlevel%** - 附魔等级(罗马数字).
- **%level%** - 附魔等级(阿拉伯数字).
- **%s%** - 成功率.
- **%d%** - 失败率.
- **%desc%** - 附魔描述.
- **%type%** - 可附魔物品种类.

```yaml
ItemFlags:
- HIDE_ENCHANTS
- HIDE_ATTRIBUTES
```

附魔书的物品标识.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)找到所有可用的物品标识.

```yaml
SetUnbreakable: false
```

设置附魔书是否不可破坏.

#### 附魔

```yaml
MinSuccessChance: 10
```

决定附魔的最小成功率.

```yaml
MaxSuccessChance: 75
```

决定附魔的最大成功率.

```yaml
DestroyType: CLEAR
```

决定附魔失败时的损坏类型.

**可用类型:**

- **CLEAR** - 清除物品上的所有附魔.
- **ITEM** - 损坏物品.
- **SOURCE** - 损坏附魔书.
- **BOTH** - 物品和附魔书都损坏.

#### 特效

```yaml
Enabled: true

```

决定在附魔时是否启用特效.

```yaml
Failure: VILLAGER_ANGRY

```

附魔失败时的粒子效果.

```yaml
Success: VILLAGER_HAPPY

```

附魔成功时的粒子效果.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)找到所有可用的粒子效果.

#### 提示音

```yaml
Enabled: true

```

决定在附魔时是否启用提示音.

```yaml
Failure: BLOCK_ANVIL_DESTROY

```

附魔失败时的提示音.

```yaml
Success: ENTITY_EXPERIENCE_ORB_PICKUP

```

附魔成功时的提示音.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)找到所有可用的声音.

#### 设计

这一节决定附魔书Lore的格式.

```yaml
Header: '&4ᚐᚑᚒᚓᚔᚍᚎᚏ &c&lEnchants &4ᚏᚎᚍᚔᚓᚒᚑᚐ'

```

表示附魔槽的页眉. 在附魔槽位之前显示.

```yaml
EmptySlot: '&c○ (Slot) Enchant'

```

空槽位的显示格式.

```yaml
FilledSlot: '&c◉ Enchant: &f'

```

已附魔槽位的显示格式.

#### 附魔台

```yaml
Enabled: true

```

启用/禁用通过附魔台获取非凡附魔.

```yaml
ChanceToGet: 0.1

```

获得非凡附魔的全局几率.