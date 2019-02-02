## 关于祝福粉末

魔法粉末可以提升一点你的宝石, 附魔, 属性宝石和能力宝石的镶嵌成功率.

**你可以为不同的魔法粉末设定不同的最大增加成功率.**

**你可以依据你自己的需要创建无数个属性宝石! **

## Settings.yml

### 材质

```yaml
Material: GLOWSTONE_DUST:0
```

祝福粉末的物品材质.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的英文ID.

#### 格式

<英文ID>:<附加值>

### 名字

```yaml
Display: '&e&lGemic Dust [%s]'
```

祝福粉末的名字.

#### 变量

- **%s** - 粉末的等级

### Lore

```yaml
Lore:
  - '&8&m-----------------------'
  - '&f> &7Type: &fMagic Dust'
  - '&f> &7Level: &f%level%'
  - '&8&m-----------------------'
  - '&7Increase the success rate'
  - '&7of &e&lGems&7 by &e&l%value%%&7.'
  - ''
  - '&7&l[Drag on &f&lItem &7&lto use]'
```

粉末的Lore.

#### 变量

- **%level%** - 粉末的等级.
- **%value%** - 粉末增加的成功率.

### (附魔效果)特效

```yaml
Enchanted: true
```

给物品添加一个被附魔的光辉特效.

### 等级

```yaml
MaxLevel: 30
```

最大等级.

```yaml
MaxSuccess: 75
```

最大增加成功率.

```yaml
Type: GEM
```

作用对象类型.

#### 可用类型

- **GEM** - 宝石.
- **ENCHANT** - 附魔.
- **RUNE** - 属性宝石.
- **ABILITY** - 能力宝石.
- **ANY** - 任何物品.

### 值

```yaml
Random: false
```

开启此项将会随机生成值.

```yaml
RandomRange: '1:3'
```

上一个选项的范围限定.

```yaml
Default: 1
```

当随机生成选项被禁用后, 生成宝石的默认值.

```yaml
PerLevel: 0.75
```

宝石每增加一级, 值对应的提升值.

### 使用宝石

```yaml
Sound: ENTITY_EXPERIENCE_ORB_PICKUP
```

声音.

<!-- xswl作者都懒得写一整句完整的描述了 -->

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)找到所有可用的声音.

```yaml
Effect: SPELL_WITCH
```

粒子效果.

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)找到所有可用的粒子效果.