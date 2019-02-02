隔绝宝石使你可以移除物品上的灵魂绑定, 宝石, 非凡附魔, 属性石或者能力宝石来清空插槽.

**你可以依据你自己的需要创建无数个隔绝宝石! **

## Setting

```yaml
Material: <物品英文ID>:<附加值>
```

隔绝宝石的材质.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的物品英文ID.

```yaml
Display: '&9&l隔绝宝石 - 灵魂绑定'
```

隔绝宝石的显示名.

```yaml
Lore:
- '&8&m-----------------------'
- '&f> &7种类: &f隔绝宝石'
-  '&f> &7作用于: &f灵魂绑定'
- '&8&m-----------------------'
- '&7移除物品上的 &9&l灵魂绑定&7.'
- ''
- '&7&l[拖到 &f&l物品 &7&l上来使用]'
```

隔绝宝石的Lore.

```yaml
Enchanted: <true/false>
```

让隔绝宝石看起来有被附魔的光辉特效.

```yaml
Type: SOULBOUND
```

隔绝宝石的作用种类. 它决定隔绝宝石将从物品上移除什么.

**可用种类:**

- **GEM** - 宝石.
- **ENCHANT** - 非凡附魔.
- **RUNE** - 属性石.
- **ABILITY** - 能力宝石.
- **SOULBOUND** - 灵魂绑定.

```yaml
Amount: 1
```

决定多少个指定物品会被移除.

## OnUse

```yaml
Sound: ITEM_FIRECHARGE_USE
```

当使用的时候播放的提示音.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)找到所有可用的声音.

```yaml
Effect: SMOKE_NORMAL
```

当使用的时候播放的粒子效果.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)找到所有可用的粒子效果.