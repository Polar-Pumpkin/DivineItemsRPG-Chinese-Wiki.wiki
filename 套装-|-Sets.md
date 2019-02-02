## 关于套装

*套装*功能允许你添加一套装备, 在穿上指定数量后给予Buff.

**你可以创建无限个套装！只要你想！**

如果物品名字和套装设置的名字匹配，在物品上添加***%SET%***变量来显示套装Buff，更多信息可以前往**Sets.yml**查看.

## 文件

- [**Setting.yml**](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%A5%97%E8%A3%85-%7C-Sets#settingyml)
- [**Sets.yml**](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%A5%97%E8%A3%85-%7C-Sets#setsyml)

### Setting.yml

```yaml
DynamicLore: true
```

启用/禁用动态更新(自动切换颜色)的Lore.

```yaml
ItemHave: '%c%- %name% &a✓'
```

当套装的某部分被装备时显示.

```yaml
ItemMiss: '%c%- %name% &c✗'
```

当套装的某部分并没有被装备时显示.

```yaml
LoreHeader: '&1&2&3&r&7Set Info:'
```

设置套装Lore的顶部. ***不能重复且不能为空.*** 这个字符串用于标识套装物品.

```yaml
LoreFooter: '&1&2&3&r&7&8&8&8'
```

设置套装Lore的底部. ***不能重复且不能为空.*** 这个字符串用于标识套装物品.

```yaml
Lore:
  - '&7The %set%:'
  - '%parts%'
  - '%effects%'
```

设置Lore的格式.

#### 变量

- **%parts%** - 套装的部位.
- **%effects%** - 套装的Buff.
- **%set%** - 套装的名字.

### Sets.yml

#### 基础

```yaml
Name: 'Wild Cat Set'
```

套装的名字.

```yaml
Prefix: '&a'
```

套装的前缀. ***不可重复.***

```yaml
Suffix: 'of Wild Cat'
```

套装的后缀. ***不可重复.***

#### 颜色

```yaml
Have: '&a'
```

当套装的一部分被装备时显示的颜色.

```yaml
Miss: '&8'
```

当套装的一部分缺失时显示的颜色.

#### 部位

可用的部位类型:

- **HELMET**(头盔)
- **CHESTPLATE**(胸甲)
- **LEGGINGS**(腿甲)
- **BOOTS**(鞋子)
- **MAIN_HAND**(主手)
- **OFF_HAND**(副手)

```yaml
Enable: true
```

启用/禁用套装的指定部位.

```yaml
Material: GOLD_HELMET
```

部位的准确物品.

```yaml
Name: '%prefix%Helmet %suffix%'
```

物品名字.

##### 变量

- **%prefix%** - 套装前缀.
- **%suffix%** - 套装后缀.

##### 如何使用

1. 给物品的Lore添加一个变量***%SET%***.
2. 如果此物品的名字和套装中某部位的名字相同, ***%SET%***将会替换为套装的Lore和Buff.
3. 如果不匹配, ***%SET%***将会自动删除.

##### 一个栗子

- 一个套装的前缀是 **"&aSuper"** , 后缀是 **"of the Gods"**.
- 你设置了 **HELMET** 部位的名字为 **"%prefix% Helmet %suffix%"**.
- 当一个Lore中包含 **%SET%** 变量并且名字是 **"&aSuper Helmet of the Gods"** 的头盔存在, 它将会显示此套装的Lore和Buff.

##### Buff添加

###### 数量设置

```yaml
Parts:
  '2':
```

**"2"** 键代表穿上这个数量的装备后将会给予的Buff.

###### Lore设置

```yaml
Lore:
  - '%c%&o&nSet effects (2/4):'
  - '%c%Grants +25% Damage'
  - '%c%and Speed I effect.'
```

Buff的Lore.

**Lore可用的变量**

- **%c%** - 套装Buff激活或否的颜色代码.

###### 属性设置

```yaml
Attributes:
  DAMAGE:

```

**DAMAGE** 键应该写一个有效属性名字.

你可以在[这里](http://dirpg.wikia.com/wiki/Attributes)找到所有的可用属性.

**将不会生效的属性**

- **MOVEMENT_SPEED**(移动速度)
- **ATTACK_SPEED**(攻击速度)
- **MAX_HEALTH**(最大生命值)

###### Action代码设置

```yaml
Action: PLUS

```

Action 代码.

**可用类型**

- **PLUS**
- **MINUS**

###### 数值设置

```yaml
Value: 25%

```

_(译注:应该是属性的)_数值. 添加 **"%"** 变为百分比数值.

###### 药水效果设置

```yaml
Effects:
  - 'SPEED:1'

```

药水效果.

***格式: <效果>:<等级>*** 

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)找到所有可用的药水效果.