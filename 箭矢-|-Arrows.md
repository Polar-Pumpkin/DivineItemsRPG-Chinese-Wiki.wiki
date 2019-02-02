这个模块使你可以创建在飞行时/击中时运行自定义Actions 脚本代码的自定义箭矢.

**你可以依据你自己的需要创建无数个隔绝宝石! **

## Settings

```yaml
Name: '&c烈焰箭'
```

箭矢的名字.

```yaml
Lore:
- '&c⚔ 真实伤害: &f+3.5'
- ''
- '&7这种箭矢让你在击中时点燃敌人'
- '&c5 秒钟&7.'
```

箭矢的Lore.

```yaml
Type: NORMAL
```

这个选项没有任何效果.

## Attributes

```yaml
<属性>
```

属性的名字.

你可以在[**这里**](http://dirpg.wikia.com/wiki/Attributes)找到所有可用的属性.

```yaml
Action: PLUS
```

属性值动作类型.

**可用类型:**

- **PLUS** - 加.
- **MINUS** - 减.

**注解:** 如果箭矢的属性是 *真实伤害 +10* 那么箭矢的伤害会 +10.

```yaml
Value: 3.5
```

属性值.

## OnFlyActions

```yaml
- '[EFFECT] FLAME 0 0 0 0 1 @Self'
```

你可以在这里添加当箭矢飞行时执行的动作代码.

你可以在[**这里**](http://dirpg.wikia.com/wiki/Actions)找到所有可用的动作代码.

## OnHitActions

```yaml
- '[IGNITE] 100 @Target'
```

你可以在这里添加当箭矢击中某些东西的时候执行的动作代码.

你可以在[**这里**](http://dirpg.wikia.com/wiki/Actions)找到所有可用的动作代码.