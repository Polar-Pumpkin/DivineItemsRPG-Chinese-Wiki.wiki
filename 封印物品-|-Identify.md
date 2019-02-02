有时候你会从怪物身上捡到一个**封印之物**. 你不解封的话并不知道它的属性.

你需要一个**解封之书**来解除封印之物的封印.

**封印之物的属性取决于物品的品质, 品质的准确数值范围在对应配置文件中配置.**

**你可以依据你自己的需要创建无数个封印之物/解封之书! **

## 目录

- [Items.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%B0%81%E5%8D%B0%E7%89%A9%E5%93%81-%7C-Identify#itemsyml)
- [Tomes.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%B0%81%E5%8D%B0%E7%89%A9%E5%93%81-%7C-Identify#tomesyml)

### Items.yml

```yaml
UnidentifiedItems:
  common:
    Tier: common
    Tome: common
    Display: '&d&k封印之物'
    Lore:
    - '&8&m------------------------'
    - '&f> &7种类: &f封印之物'
    - '&f> &7品质: &f普通'
    - '&8&m------------------------'
    - '&7找到一本 &f&l普通解封之书&7 来'
    - '&7解开它的封印!'
```

**"common"** 是你的封印之物ID, 你可以改成任何东西.

**"Tier"** 是封印之物在品质模块配置文件中对应的品质ID.

**"Tome"** 是在tomes.yml中定义的解封之书ID.

**Display** 是封印之物的显示名.

**Lore** 是封印之物的Lore.

### Tomes.yml

```yaml
IdentifyTomes:
  common:
    Material: 'ENCHANTED_BOOK:0'
    Display: '&f&l解封之书 [Common]'
    Lore:
    - '&8&m------------------------'
    - '&f> &7品质: &f普通'
    - '&8&m------------------------'
    - '&7这本解封之书只能解开'
    - '&7普通品质物品的封印.'
    - ''
    - '&7&l[拖到 &f&l物品 &7&l来开始解封]'
```

**"common"** 是你的解封之书ID, 你可以改成任何东西.

**Material** 是解封之书的材质.

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)找到所有可用的物品英文ID.

**Display** 是解封之书的显示名.

**Lore** 是解封之书的Lore.