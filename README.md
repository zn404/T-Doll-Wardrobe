# T-Doll Wardrobe / 零区人形衣柜

A free cosmetic character-sprite mod for **ZERO Sievert**. It replaces the player's 16×16 character sprite with chibi T-Doll-style appearances, and supports character packs through a small extension API.

《ZERO Sievert》免费外观替换 mod。将玩家 16×16 小人替换为《少女前线》风格的 Q 版战术人形外观，并支持通过扩展包 API 添加自定义角色。

- Current release / 当前版本：**v0.12.2**
- Game / 游戏：ZERO Sievert
- Mod ID / Mod ID：`bufang.tdollskin`
- Steam Workshop：`3863383975`
- GitHub：https://github.com/zn404/T-Doll-Wardrobe

## Features / 功能

- 45 built-in T-Doll-style outfits / 45 位内置 T-Doll 外观
- Gun-linked and fixed appearance modes / 随枪切换与固定外观两种模式
- In-game Closet with pagination / 游戏内衣橱与自动分页
- Chinese / English UI / 中英文界面
- Death-screen overlay / 死亡结算覆盖页
- Co-op teammate skin sync / 联机队友外观同步
- `Other Mod Armor` switch / 其他 Mod 护甲显示开关
- Character Pack API v1 / 角色扩展包接口 v1

## Install / 安装

1. Close ZERO Sievert.
2. Copy the folder `mod/T-Doll Wardrobe` into:
   `ZERO Sievert\Mods\`
   Final path should be:
   `ZERO Sievert\Mods\T-Doll Wardrobe\meta.ini`
3. Start the game and enable **T-Doll Wardrobe** in the Mods menu.
4. For co-op, every player must use the same core and pack versions.

1. 关闭游戏。
2. 将 `mod/T-Doll Wardrobe` 文件夹放入：
   `ZERO Sievert\Mods\`
   最终路径应为：
   `ZERO Sievert\Mods\T-Doll Wardrobe\meta.ini`
3. 启动游戏，在 Mods 菜单中启用 **T-Doll Wardrobe**。
4. 联机时所有玩家需要使用相同版本的核心与扩展包。

## Repository Structure / 仓库结构

```text
docs/                 API docs, pack guide, co-op test notes
examples/             Example character pack
mod/T-Doll Wardrobe/  Core mod runtime files
workshop/             Steam Workshop descriptions and cover
CHANGELOG.md          Latest update notes
LICENSE               MIT license for source code
ASSET_NOTICE.md       Artwork and third-party IP notice
PUBLISHING.md         Publishing checklist
```

## Character Pack API v1

Character packs add selectable outfits to the Closet without taking over appearance control.

See:

- [`docs/PACK_API.md`](docs/PACK_API.md)
- [`docs/CHARACTER_PACK_GUIDE.md`](docs/CHARACTER_PACK_GUIDE.md)
- [`examples/TDollPackDemo/`](examples/TDollPackDemo/)

Minimal registration pattern:

```text
EventAssignFunction("enter_hub", func() {
    let _reg = ScriptGet("TDollWardrobe_RegisterPack_v1")
    if ( _reg != undefined ) {
        _reg({
            id: "my.character.pack",
            skins: [
                {
                    prefix: "gflx_alpha",
                    name_zh: "角色A",
                    name_en: "Character A",
                    idle: SpriteFromKey("gflx_alpha_idle"),
                    run: SpriteFromKey("gflx_alpha_run"),
                    dead: SpriteFromKey("gflx_alpha_dead")
                }
            ]
        })
    }
})
```

Packs must create their own sprites with `SpriteCreateFromPixels` and pass the numeric `SpriteFromKey` handles to the core. Packs do not register appearance events and do not call `PlayerSetSpriteSwap`.

## Update Notes / 更新说明

See [`CHANGELOG.md`](CHANGELOG.md).

## License / 授权

- Source code and scripts: **MIT License** (see [`LICENSE`](LICENSE)).
- Artwork, character designs and related franchise IP: see [`ASSET_NOTICE.md`](ASSET_NOTICE.md). They remain the property of their respective rights holders; this is a non-commercial fan project.

## Credits / 声明

This is a free, non-commercial fan-made project and is not affiliated with ZERO Sievert or Girls' Frontline / Arknights rights holders. AI tools were used for artwork, pixel conversion, scripting and mod logic assistance; final content was curated and integrated by the author.
