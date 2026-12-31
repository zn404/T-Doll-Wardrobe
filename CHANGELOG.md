# T-Doll Wardrobe v0.12.2 更新说明

## 更新内容

- 新增角色扩展包接口 API v1：
  - `TDollWardrobe_ApiVersion`：返回当前接口版本，当前为 `1`
  - `TDollWardrobe_RegisterPack_v1`：供扩展包注册角色与精灵句柄
- 扩展包可使用自己的 `id` 与角色列表注册，角色会追加到衣橱列表末尾。
- 扩展包注册格式支持：
  - `id`：扩展包唯一标识
  - `skins`：角色数组，每项包含 `prefix`、`name_zh`、`name_en`
  - `idle` / `run` / `dead`：扩展包自己创建精灵的数值句柄
- 新增扩展包精灵解析：
  - `_pack_prefixes` / `_pack_triplets` 保存扩展包前缀与句柄
  - `_skin_sprite()` 统一解析核心内置精灵与扩展包精灵
  - 衣橱、外观切换、护甲覆盖、联机同步与死亡结算等路径均改用该解析函数
- 衣橱改为动态列表与动态分页：
  - 45 位基础角色移入 `_wardrobe_base`
  - 新增 `_wardrobe_packs`、`_wardrobe_all`、`_wardrobe_pages`
  - `_rebuild_wardrobe()` 将基础角色与扩展包角色合并
  - 每页仍为 12 项、3 列 × 4 行，页数自动计算
  - 页码显示、上一页 / 下一页限制与翻页逻辑改为动态页数
- 扩展包注册校验：
  - 缺少 `id` 或 `id` 重复时拒绝注册
  - 角色前缀重复时跳过该角色
  - `idle` / `run` / `dead` 任一缺失或句柄为 `-1` 时跳过该角色
  - `name_en` 为空时回退到 `name_zh`；两者都为空时回退到 `prefix`
  - 一个包内没有有效角色时返回失败
- 新增扩展包接口文档与示例：
  - `PACK_API.md`
  - `NEW_WINDOW_HANDOFF_ENDFIELD_PACK.md`
  - `examples\TDollPackDemo\`
- 发布包更新为 `v0.12.2`，并额外提供联机测试包：
  - `release\T-Doll_Wardrobe_v0.12.2.zip`
  - `release\T-Doll_Wardrobe_v0.12.2_coop_test.zip`
  - `coop_test\COOP_TEST_INSTRUCTIONS.txt`

## 从 v0.11.77 升级

- 原有 45 位 T-Doll 外观、随枪切换、固定外观、衣橱、死亡结算覆盖页、中英文界面、联机队友同步及其他 Mod 护甲开关保持不变。
- 原有 `gfl_*` 前缀与 `tdoll_skin` 存档值继续有效，不需要重新选择角色。
- 扩展包属于可选功能；不使用扩展包时，行为与旧版一致。
- 扩展包需要声明依赖：
  - `requires="bufang.tdollskin>=0.12.0"`
  - 当前发布包版本为 `v0.12.2`；若扩展包按当前版本测试，建议使用 `>=0.12.2`

## 扩展包行为与边界

- 扩展包只提供角色数据与精灵，不注册外观事件，也不调用 `PlayerSetSpriteSwap` / `PlayerClearSpriteSwaps`。
- 外观控制权仍由人形衣柜核心持有。
- 扩展包精灵属于扩展包自己的 mod，不占核心的 256 个 sprite 配额。
- 联机使用时，所有玩家需要相同版本的核心与扩展包。
- 扩展包卸载后，旧存档中指向其前缀的 `tdoll_skin` 可能无法正常显示，需要重新在衣橱选择角色。
- 当前扩展包接口只扩展衣橱可选角色；随枪映射仍由核心内置武器表控制。

## 文件清单

- `PACK_API.md`：扩展包接口 v1 说明
- `NEW_WINDOW_HANDOFF_ENDFIELD_PACK.md`：扩展包开发与接入说明
- `examples\TDollPackDemo\meta.ini`
- `examples\TDollPackDemo\init.script`
- `release\T-Doll Wardrobe\init.script`：v0.12.2 实现
- `release\T-Doll Wardrobe\meta.ini`
- `coop_test\COOP_TEST_INSTRUCTIONS.txt`
- `mod_description_zh.txt` / `mod_description_en.txt`
- `release\workshop\description_zh.txt` / `description_en.txt`

## 测试建议

- 单独启用核心 v0.12.2，确认原有 45 位角色与衣橱 4 页正常。
- 同时启用一个扩展包，确认扩展包角色出现在衣橱末尾并可翻页。
- 固定选择扩展包角色后切换武器，确认外观不会被随枪模式改掉。
- 联机测试时确认双方核心与扩展包版本一致。
- 卸载扩展包后确认不会影响核心角色列表。

---

# T-Doll Wardrobe v0.12.2 Update Notes

## What's Changed

- Added Character Pack API v1:
  - `TDollWardrobe_ApiVersion`: returns the current API version (`1`)
  - `TDollWardrobe_RegisterPack_v1`: lets character packs register skins and sprite handles
- Character packs can register a unique `id` and a `skins` list; pack skins are appended to the end of the Closet list.
- Pack registration supports:
  - `id`: unique pack identifier
  - `skins`: array of `{ prefix, name_zh, name_en, idle, run, dead }`
  - `idle` / `run` / `dead`: numeric sprite handles created by the pack itself
- Added pack sprite resolution:
  - `_pack_prefixes` / `_pack_triplets` store pack prefixes and handles
  - `_skin_sprite()` resolves both built-in and pack-provided sprites
  - Closet, appearance switching, armor override, co-op sync and death flow now use this resolver
- The Closet now uses a dynamic list and dynamic pagination:
  - The 45 base entries moved into `_wardrobe_base`
  - Added `_wardrobe_packs`, `_wardrobe_all`, `_wardrobe_pages`
  - `_rebuild_wardrobe()` merges base and pack entries
  - Still 12 entries per page, 3 columns × 4 rows; page count is calculated automatically
  - Page indicator, previous/next bounds and page switching now use the dynamic page count
- Pack registration validation:
  - Rejects missing or duplicate pack `id`
  - Skips duplicate skin prefixes
  - Skips a skin if any of `idle` / `run` / `dead` is missing or `-1`
  - Falls back from empty `name_en` to `name_zh`, and from both to `prefix`
  - Returns failure if the pack contains no valid skins
- Added pack API docs and demo:
  - `PACK_API.md`
  - `NEW_WINDOW_HANDOFF_ENDFIELD_PACK.md`
  - `examples\TDollPackDemo\`
- Released as `v0.12.2`, with an additional co-op test package:
  - `release\T-Doll_Wardrobe_v0.12.2.zip`
  - `release\T-Doll_Wardrobe_v0.12.2_coop_test.zip`
  - `coop_test\COOP_TEST_INSTRUCTIONS.txt`

## Upgrading from v0.11.77

- Existing 45 T-Doll skins, gun-linked/fixed modes, Closet, death overlay, Chinese/English UI, co-op teammate sync and the `Other Mod Armor` switch are unchanged.
- Existing `gfl_*` prefixes and saved `tdoll_skin` values remain valid; players do not need to reselect their skin.
- Character packs are optional. Without any pack, behavior is the same as before.
- Packs should declare:
  - `requires="bufang.tdollskin>=0.12.0"`
  - The current release is `v0.12.2`; use `>=0.12.2` when testing against this release

## Pack Behavior and Limits

- Packs only provide character data and sprites. They must not register appearance events or call `PlayerSetSpriteSwap` / `PlayerClearSpriteSwaps`.
- Appearance control remains owned by the core T-Doll Wardrobe mod.
- Pack sprites belong to the pack mod and do not consume the core's 256-sprite quota.
- For co-op, all players must use the same versions of the core and the pack.
- If a pack is uninstalled, an old save whose `tdoll_skin` points to a pack prefix may not display correctly; reselect a skin in the Closet.
- Pack API v1 only extends selectable Closet characters. Weapon-linked mapping remains controlled by the core's built-in weapon table.

## Files

- `PACK_API.md`: Character Pack API v1 documentation
- `NEW_WINDOW_HANDOFF_ENDFIELD_PACK.md`: pack development and integration guide
- `examples\TDollPackDemo\meta.ini`
- `examples\TDollPackDemo\init.script`
- `release\T-Doll Wardrobe\init.script`: v0.12.2 implementation
- `release\T-Doll Wardrobe\meta.ini`
- `coop_test\COOP_TEST_INSTRUCTIONS.txt`
- `mod_description_zh.txt` / `mod_description_en.txt`
- `release\workshop\description_zh.txt` / `description_en.txt`

## Testing Checklist

- Enable core v0.12.2 alone and verify the original 45 skins and 4 Closet pages still work.
- Enable a pack and verify its skins appear at the end of the Closet and paginate correctly.
- Pick a pack skin in fixed mode, switch weapons, and verify the appearance does not revert to gun-linked mode.
- For co-op, verify all players use matching core and pack versions.
- Uninstall the pack and confirm the core Closet list still works.
