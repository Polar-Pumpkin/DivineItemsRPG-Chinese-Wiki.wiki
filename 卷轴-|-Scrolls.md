## 关于卷轴

卷轴 - 一个可以在使用后运行一些Actions脚本的神奇物品, 比如传送.

完全可自定义.

**你可以依据你自己的需要创建无数个卷轴!**

## 目录

- [Setting.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%8D%B7%E8%BD%B4-%7C-Scroll#settingyml)
- [Scrolls.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%8D%B7%E8%BD%B4-%7C-Scroll#scrollsyml)

### Setting.yml

#### 读条设置 - 进度条

<!-- 译注: 原文为 usage 但是我觉得翻译为 用法 好像怪怪的. -->

```yaml
Symbol: '-'
```

进度条的符号.

```yaml
FirstColor: '&b&m'
```

第一读条颜色(填充*(即加载条的已加载部分)*).

```yaml
SecondColor: '&8&m'
```

第二读条颜色(非填充*(即加载条的未加载部分)*).

#### 读条设置 - 取消

```yaml
OnMove: true
```

当读条的时候**移动**取消使用卷轴.

```yaml
OnInteract: true
```

当读条的时候**交互**取消使用卷轴.

```yaml
OnDrop: true
```

当读条的时候**扔东西**取消使用卷轴.

```yaml
OnInventory: true
```

当读条的时候**打开背包**取消使用卷轴.

### Scrolls.yml

#### 材质

```yaml
Material: EMPTY_MAP:0
```

卷轴的材质.

##### 格式

<英文ID>:<数据值>

你可以在[这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有的可用英文ID.

#### 名字

```yaml
Display: '&c&lScroll of Attack %rlvl%'
```

卷轴的名字.

##### 变量

- **%lvl%** - 卷轴等级 (阿拉伯数字)
- **%rlvl%** - 卷轴等级(罗马数字)

#### Lore

```yaml
Lore:
  - '&7Increases your attack damage'
  - '&7by &c%var_1%% &7for &c%var_2% &7min.'
  - '&7and gives &c&lSpeed II&7 effect.'
  - ''
  - '&7&lUses left: &a&l%uses%'
```

卷轴的Lore.

##### 变量

- **%lvl%** - 卷轴等级 (阿拉伯数字)
- **%rlvl%** - 卷轴等级(罗马数字)
- **%var_x%** - 自定义变量(详细信息查看下节)

#### 自定义变量

```yaml
Variables:
  '1': 15
  '2': 30
```

为卷轴的Actions脚本准备的可自定义变量.

```yaml
VariablesPerLvl:
  '1': 3.5
  '2': 5
```

根据卷轴的等级自动更改自定义变量的值.

```yaml
MinLevel: 1
```

卷轴的最小等级.

```yaml
MaxLevel: 4
```

卷轴的最大等级.

#### Actions脚本

```yaml
Actions:
  - '[BUFF] DAMAGE %var_1% %var_2%'
  - '[EFFECT] SMOKE 0 0 0 0 15'
  - '[COMMAND] say %p just used scroll!'
  - '[POTION] SPEED 1 60'
  - '[SOUND] ENTITY_WOLF_AMBIENT'
```

自定义Actions脚本代码.

你可以在[这里](http://dirpg.wikia.com/wiki/Actions)找到所有的可用Actions脚本代码.

```yaml
UseTime: 3
```

卷轴的读条时间, **设置为0来禁用**.

```yaml
Uses: 3

```

卷轴的可使用次数, 用完会自动消失.

```yaml
Cooldown: 15

```

使用卷轴的冷却时间.