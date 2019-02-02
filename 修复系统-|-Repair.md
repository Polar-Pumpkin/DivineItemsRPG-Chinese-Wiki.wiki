## 关于修复系统

修复系统使你可以通过使用铁砧或者是修复宝石来给坏掉的物品修复可自定义的耐久值.

**你可以禁用铁砧/修复宝石修复物品.**

## 铁砧修复

```yaml
Enabled: true
```

开关铁砧的修复方式.

```yaml
Action:
  Click: RIGHT
  isShiftOnly: true
```

对铁砧进行指定的点击动作来打开可自定义的修复系统GUI.

```yaml
Currency:
  EXP: true
  Material: true
  Vault: true
```

开关指定的修复方式.

```yaml
RepairCost:
  EXP: 0.1
  MATERIAL: 0.02
  VAULT: 1.25
```

对应修复方式的花费.

### 修复耐久值计算公式

花费 * (最大耐久 - 目前耐久)

### 材料修复设置

```yaml
MaterialsTable:
  DIAMOND:
  - 'DIAMOND_*'
  IRON_INGOT:
  - 'IRON_*'
  GOLD_INGOT:
  - 'GOLD_*'
  STONE:
  - 'STONE_*'
  LOG:
  - 'WOOD_*'
  STICK:
  - 'BOW'
```

材料表格. 当想通过材料修复的方式修复一个物品的时候, 不同物品需要的材料.

## 修复宝石

### 开关

```yaml
Enabled: true
```

开关修复宝石的修复方式.

### 材质

```yaml
Material: 'FIREWORK_CHARGE:0'
```

宝石材料.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的英文ID.

#### 格式

<英文ID>:<数据值>

### 显示名

```yaml
Display: '&d&lRepair Gem [%s]'
```

宝石的名字.

#### 变量

- **%s** - 宝石等级.

### Lore

```
Lore:
  - '&8&m-----------------------'
  - '&f> &7Type: &fRepair Gem'
  - '&f> &7Level: &f%level%'
  - '&f> &7Durability: &d&l+%s%%'
  - '&8&m-----------------------'
  - ''
  - '&7&l[Drag on &f&lItem &7to repair]'
```

宝石的Lore.

#### 变量

- **%level%** - 宝石等级.
- **%s%** - 修复耐久的百分比.

### 物品Flag

```yaml
ItemFlags:
  - HIDE_ENCHANTS
  - HIDE_ATTRIBUTES
```

宝石的物品Flag.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)找到所有可用的物品Flags.

```yaml
SetUnbreakable: false
```

要确定宝石有不可损坏标签.

### 修复模式

```yaml
RepairMode: 0
```

**0** - 修复的耐久值基于当前耐久值计算.

**1** - 修复的耐久值基于最大耐久之计算.

```yaml
Levels:
  1: 10
  2: 20
  3: 30
  4: 40
  5: 50
```

宝石的等级列表.

#### 格式

<等级>:<修复百分比>