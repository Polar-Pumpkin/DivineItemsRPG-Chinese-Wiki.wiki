## 关于分解系统

分解系统是的你可以通过分解非凡RPG物品来获取一些材料或者其他东西.

## 目录

- [Setting.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%88%86%E8%A7%A3%E7%B3%BB%E7%BB%9F-%7C-Resolve#settingyml)
- [示例 module.yml](https://github.com/Polar-Pumpkin/DivineItemsRPG-Chinese-Wiki/wiki/%E5%88%86%E8%A7%A3%E7%B3%BB%E7%BB%9F-%7C-Resolve#示例-moduleyml)
***


### Setting.yml

```yaml
Title: '&2&lResolving'
```

分解系统的GUI标题.

```yaml
ResolveButton
```

当准备好分解物品的时候的按钮.

```yaml
Unresolvable
```

当物品无法分解的时候的按钮 (找不到对应的配置文件).

```yaml
Nothing
```

当分解槽里面啥也没有的时候的按钮.

### 示例 module.yml

```yaml
Objects:
  Flawed_Emerald:
    Out:
      Items:
        emerald:
          Material: EMERALD
          Data: 0
          Amount: 1
          Meta:
            Enabled: false
            Name: '&eGold Ingot'
            Lore:
            - 'Test ingot'
            Flags:
            - HIDE_ENCHANTS
            Enchants:
              DAMAGE_ALL: 5
            Unbreakable: false
        sulphur:
          Material: SULPHUR
          Data: 0
          Amount: 1
          Meta:
            Enabled: false
            Name: '&eSulphur'
            Lore: []
            Flags:
            - HIDE_ENCHANTS
            Enchants:
              DAMAGE_ALL: 5
            Unbreakable: false
      Commands:
        money:
          Display:
            Material: GOLD_NUGGET
            Data: 0
            Amount: 1
            Name: '&e50$'
            Lore: []
            Enchanted: false
          Commands:
          - eco give %p 50
```

**"Flawed_Emerald"** 填写需要分解的非凡RPG物品的ID. (取决于对应模块的配置文件, 在这个示例里面涉及的模块是宝石系统)

**"Items"** 填写分解物品后玩家会得到的物品. 只需要根据示例的格式来添加新的物品即可.

**"Commands"** 填写当玩家完成分解后运行的命令. 使用变量 **%p** 代表玩家的名字.

***由于GUI大小的限制, 你不可以添加超过9个物品(物品+命令的总数).***