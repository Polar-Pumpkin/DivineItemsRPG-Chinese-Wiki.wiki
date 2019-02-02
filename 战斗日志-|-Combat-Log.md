在聊天栏, Action Bar和实体的头上会以出现全息字的方式来显示战斗日志. 还可以在躲避攻击, 造成暴击的时候播放提示音.

## 设置

### 提示信息

```yaml
Chat: true
```

是否在聊天栏中显示战斗日志.

```yaml
ActionBar: true
```

是否在Action Bar中显示战斗日志.

```yaml
Default: true
```

常规战斗时显示信息.

```yaml
Critical: true
```

造成暴击时显示信息.

```yaml
Dodge: true
```

躲避攻击时显示信息.

```yaml
Block: true
```

格挡攻击时显示信息.

### 提示音

你可以在[**这里**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)找到所有可用的声音.

#### 常规

```yaml
Enabled: true
```

启用/禁用常规战斗信息提示音.

```yaml
Value: ENTITY_IRONGOLEM_ATTACK
```

声音名字.

### 指示器

通过全息字来显示伤害.

**需要前置:** HolographicDisplays

```yaml
Enabled: true
```

启用/禁用全息字伤害指示器.