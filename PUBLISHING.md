# Publishing Checklist / 发布清单

## GitHub

1. Create a new public repository, for example `T-Doll-Wardrobe`.
2. Upload the contents of this folder (not the parent folder itself).
3. Check that the default branch contains:
   - `README.md`
   - `LICENSE`
   - `ASSET_NOTICE.md`
   - `mod/T-Doll Wardrobe/`
   - `docs/`
   - `examples/TDollPackDemo/`
4. Create a tag/release for `v0.12.2` and attach the release zips from your local `T-Doll-Wardrobe-Release-Zips/` folder:
   - `T-Doll_Wardrobe_v0.12.2.zip`
   - `T-Doll_Wardrobe_v0.12.2_coop_test.zip`
5. Add the repository URL to the README or repository sidebar.

## Steam Workshop

1. Upload the runtime mod folder `mod/T-Doll Wardrobe/` as the Workshop item content.
2. Use `workshop/description_zh.txt` and `workshop/description_en.txt` for the page text.
3. Paste `CHANGELOG.md` into the update-notes field.
4. Add the GitHub repository link to the description, for example:

   ```text
   源码 / Source code / API docs:
   https://github.com/zn404/T-Doll-Wardrobe
   ```

5. After publishing, verify that Steam did not filter the external link. Also pin a discussion comment with the same GitHub link as a fallback.
6. Do not require GitHub for normal installation: the Workshop item should remain directly subscribable and playable.

## Versioning

- Update `version=` in `mod/T-Doll Wardrobe/meta.ini` and `mod/T-Doll Wardrobe/init.script` header when releasing.
- Update `CHANGELOG.md` and `docs/update_notes_<version>.md`.
- Keep the release zip name and Workshop version in sync.
