# Character Pack Guide / 角色扩展包开发指南

This guide explains how to build a character pack for T-Doll Wardrobe v0.12.2+. For the full interface reference, see `PACK_API.md`.

本指南说明如何为人形衣柜 v0.12.2+ 制作角色扩展包；完整接口参考见 `PACK_API.md`。

## 1. Pack structure / 扩展包结构

```text
My Character Pack/
  meta.ini
  icon.png
  init.script
  scripts/
    mypack_character.script
```

Example `meta.ini`:

```ini
[mod]
name="My Character Pack"
description="Character pack for T-Doll Wardrobe."
version="v0.1.0"
author="You"
tags="cosmetic"
id="my.character.pack"
coop="required"
requires="bufang.tdollskin>=0.12.2"
```

## 2. Create sprites / 创建精灵

A pack creates its own three sprite sets. Each character needs:

- `<prefix>_idle`: 2 frames
- `<prefix>_run`: 3 frames
- `<prefix>_dead`: 1 frame

All sprites are 16×16 pixels with transparent background.

```text
SpriteCreateFromPixels("gflx_demo_idle", 16, 16, [frame0, frame1], 8, 8)
SpriteCreateFromPixels("gflx_demo_run",  16, 16, [run0, run1, run2], 8, 8)
SpriteCreateFromPixels("gflx_demo_dead", 16, 16, [dead0], 8, 8)
```

## 3. Register pack / 注册扩展包

Register in `enter_hub` so the core mod is already loaded:

```text
EventAssignFunction("enter_hub", func() {
    let _reg = ScriptGet("TDollWardrobe_RegisterPack_v1")
    if ( _reg != undefined ) {
        _reg({
            id: "my.character.pack",
            skins: [
                {
                    prefix: "gflx_demo",
                    name_zh: "角色名",
                    name_en: "Character Name",
                    idle: SpriteFromKey("gflx_demo_idle"),
                    run: SpriteFromKey("gflx_demo_run"),
                    dead: SpriteFromKey("gflx_demo_dead")
                }
            ]
        })
    }
})
```

## 4. Rules / 注意事项

- Do not call `PlayerSetSpriteSwap` or `PlayerClearSpriteSwaps`.
- Do not register appearance events such as `equipment_changed`.
- Do not read `FileData` or set appearance inside `draw_gui`.
- Prefixes must be unique and must not collide with built-in `gfl_*` prefixes.
- All three sprite handles must exist and must not be `-1`, otherwise that character is skipped.
- A pack can be registered only once; duplicate pack ids are rejected.
- Pack skins are appended to the Closet and pages are recalculated automatically.
- For co-op, all players must use the same core and pack versions.
- If a pack is uninstalled, an old save pointing to its `tdoll_skin` prefix may not render correctly; reselect a skin in the Closet.

## 5. Testing / 测试

1. Enable core v0.12.2 and your pack together.
2. Enter the hub and open the Closet.
3. Verify your characters appear at the end of the list and pagination works.
4. Select one in fixed mode and switch weapons; appearance should not change.
5. If you use co-op, test with the same pack files on both sides.

See `examples/TDollPackDemo/` for a complete minimal example.
