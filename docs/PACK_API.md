# T-Doll Wardrobe 扩展包接口（API v1）

人形衣柜 v0.12.0 起支持角色扩展包。扩展包只提供角色数据与精灵，不注册外观事件，也不调用 `PlayerSetSpriteSwap`；外观控制仍由人形衣柜核心负责。

## 前置与版本

扩展包的 `meta.ini` 建议：

```ini
[mod]
name=My Character Pack
description=Character pack for T-Doll Wardrobe.
version=v0.1.0
author=You
tags=cosmetic
id=my.character.pack
coop=required
requires=bufang.tdollskin>=0.12.0
```

- `requires` 使用人形衣柜的 `id`：`bufang.tdollskin`
- 联机使用时所有玩家都需要相同版本的核心与扩展包

## 精灵约定

每个角色只提供三套精灵，键名必须使用唯一前缀：

```text
<prefix>_idle
<prefix>_run
<prefix>_dead
```

- 前缀不能与人形衣柜内置的 `gfl_*` 或其他扩展包重复
- 三套精灵必须全部存在，否则注册时会被跳过
- 扩展包的 sprite key 属于扩展包自己，人形衣柜核心的 `SpriteFromKey` 无法直接读取；因此扩展包自己创建精灵后，必须把 `SpriteFromKey` 返回的**数值句柄**一起传给核心：

```text
-- 在扩展包自己的脚本中创建
SpriteCreateFromPixels("gflx_demo_idle", 16, 16, [frame0, frame1], 8, 8)
SpriteCreateFromPixels("gflx_demo_run",  16, 16, [run0, run1, run2], 8, 8)
SpriteCreateFromPixels("gflx_demo_dead", 16, 16, [dead0], 8, 8)
```

注册时传入：

```text
{ prefix: "gflx_demo", name_zh: "测试角色", name_en: "Demo Character",
  idle: SpriteFromKey("gflx_demo_idle"),
  run: SpriteFromKey("gflx_demo_run"),
  dead: SpriteFromKey("gflx_demo_dead") }
```

核心会保存这些句柄并在 `PlayerSetSpriteSwap` 中使用；精灵数量计入扩展包自己的 mod 限制，不占人形衣柜核心的 256 个 sprite 配额。

## 注册接口

在扩展包中调用：

```text
let _reg = ScriptGet("TDollWardrobe_RegisterPack_v1")
if ( _reg != undefined ) {
    let _ok = _reg({
        id: "my.character.pack",
        skins: [
            { prefix: "gflx_alpha", name_zh: "角色A", name_en: "Character A" },
            { prefix: "gflx_beta",  name_zh: "角色B", name_en: "Character B" }
        ]
    })
}
```

建议在 `enter_hub` 等依赖已加载的事件里调用，避免扩展包比核心更早执行时 `ScriptGet` 失败；也可以先尝试 `init`，失败后再在 `enter_hub` 重试。

## 行为

- 注册成功后角色会追加到衣橱列表末尾，每页 12 项、3 列 × 4 行，分页会自动增加。
- 支持中文/英文显示名；`name_en` 缺省时回退为 `name_zh`。
- 选中的角色仍用 `tdoll_skin` 保存前缀，可被固定外观、联机同步与死亡结算页复用。
- 人形衣柜 v1 扩展接口只扩展衣橱可选角色；随枪映射目前仍由核心内置武器表控制。

## 接口版本检查

```text
let _ver = ScriptGet("TDollWardrobe_ApiVersion")
if ( _ver != undefined ) {
    let _v = _ver()
    -- 当前 API 版本为 1
}
```

## 注意

- 扩展包不要自己监听 `equipment_changed`、`enter_hub` 等事件来修改玩家外观，否则会重新引入外观控制权冲突。
- 扩展包不要调用 `PlayerSetSpriteSwap` / `PlayerClearSpriteSwaps`。
- 扩展包不要在 `draw_gui` 读取 FileData 或执行外观设置。
- 扩展包卸载后，旧存档中指向其前缀的 `tdoll_skin` 会因精灵不存在而无法正常显示；建议重新在衣橱选择角色。
