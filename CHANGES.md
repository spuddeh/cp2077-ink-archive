# What each game version changed

Counts compare one build of the archive with the build before it, resource by resource. Each
build is a tag: `v2.31.0`, `v2.5.0`, `v2.51.0`.

## Game 2.51

4,076 resources and 1,106,495 chunks, up from 1,106,128. None new, none removed, 23 changed.

- **The mod.io browser** (`modio_browser_menu.inkwidget` and its animations) gains 342 chunks.
- **Main and pause menus:** `singleplayer_menu`, `pause_menu`, `load_game_menu`, `save_game_menu`,
  `pitch_sign_in_popup` and `telemetry_takeout_notification`.
- **`hdr_settings.inkwidget`** is rebuilt, 516 chunks to 462.
- **`scandetails.inkwidget`** is rebuilt, 3,401 chunks to 3,399.
- **`itemtooltip.inkwidget`:** the authored placeholder text changes ("Level Requirement:", "Smart
  Link cyberware required to enable smart-targeting.", "Crafting Spec"). The game replaces it at
  runtime.
- **The five `creditslong_ep1_*` credits files** add names to four sections.
- **Two-chunk changes** in `general_fluff`, `crouch_indicator` (its texture part is now
  `hud_patch_2_4_1`), `playerhealthbar`, `quest_tracker`, `hud_kurt` and
  `tempo_singleplayermenu_todelete`, and one appearance list in `female_cco_ep1.inkcharcustomization`.

## Game 2.5 (Edgerunners 2 Update)

4,076 resources and 1,106,128 chunks, up from 3,915 and 1,081,184. 161 resources are new, 209
changed, none removed.

| Kind | 2.31 | 2.5 |
| --- | --- | --- |
| `inkwidget` | 1,670 | 1,701 |
| `inkanim` | 720 | 734 |
| `inkatlas` | 1,253 | 1,355 |
| `inkstyle` | 203 | 208 |
| `credits` | 4 | 13 |

**New**, almost all under `base\gameplay\gui\fullscreen`:

- the glamdoc screens: `glamdoc_ui.inkwidget`, its animations, a style and seven atlases
- about 75 atlases named for a character or a piece of cyberware and a title
  (`adamsmasher_enderoflegends`, `judyalvarez_braindancemaestro`, `mantisblades`, `sandevistan`)
- seven minor arcana tarot atlases (`atlas_tarot_minor*`), for the new cards
- mod.io in the main menu: login, terms, report, muted mods, filter drawer, gallery preview
- the Emporium features popup
- nine credits files, per platform and for base game and Phantom Liberty
- atlases for dual-wield, Nintendo touch input, four brands' `clothing_sets_2_4`,
  `vcc_icons_quadra_turbo_02`, Reaper, the city tour hologram and the main menu backgrounds

**Changed:** 116 widgets, 50 atlases (item and codex icon atlases among them), 15 HUD
compositions, 9 animation libraries, 5 style sheets, the 4 character creator option sets, the 3
character creator presets, and the settings and menu resources.

**Two files gained a path.** `840968453105948297.inkanim` is
`engagement_screen_animations.inkanim` and `10823073814826382310.inkwidget` is
`chevillon\centurion_ui.inkwidget`, so the 2.5 build lists them under those names and not as
hash-only files.

**A line diff of `raw/` shows far more than this.** 1,762 records differ line for line, because
the 2.5 build was made with WolvenKit 10: `packageData.Type` carries WolvenKit's assembly
version, and WolvenKit 10 writes a null `style` handle where WolvenKit 8 left it out. The counts
above leave both out, along with buffer `Flags`.
