# custom-v0.3.1 验收报告

基线：`v0.3.1` (`c79e815`)，分支 `custom-v0.3.1`，fork `lwm38741/oh-my-tab`。
Cargo 版本保持 `0.3.1`（与 `release_doc/0.3.1.md` 一致）。本机只提交源码与测试；本文档记录
构建/安装证据的采集位置，运行环境无法完成的部分列在最后一节。

## 1. v0.3.1..v0.3.2 全量 158 提交取舍

下表直接取自任务单附带的逐提交清单（158 行，SHA 各出现一次）。最终落地与差异：

- 完整移植：`405823f`、`5a5d2cf`、`ab4f8c9`、`e8fbc7d`。
- 部分移植：`05a8ef8`（500 条上限、配置/校验/设置字段、`trim_to_max` 收藏优先淘汰）、
  `89c2aa1`（设备枚举离开主线程/事件线程）。
- 排除：其余 152 条，未合入 0.3.2 的程序坞预览、鼠标手势、访达扩展增强、`page_view`
  重构、共享 toast、记住设置页、关最后窗口退出应用、切换器排除应用、前台缩略图预热。

# v0.3.1..v0.3.2 全量 158 提交逐条取舍清单

基准区间：`git log --format="%h %s" v0.3.1..v0.3.2`（共 158 条，每条 SHA 恰好出现一次，无省略、无重复）。

| # | SHA | 提交标题 | 取舍 | 理由 / 保留范围 |
|---|---|---|---|---|
| 1 | `38917c4` | chore: update version to 0.3.2 | 排除 | 版本号升至 0.3.2（本项目保持 0.3.1 基线与 release_doc/0.3.1.md 契约）。 |
| 2 | `f0335f9` | feat(ui): unify settings feedback on the shared floating toast | 排除 | 0.3.2 新增共享悬浮 toast，用户明确除 500 条历史外其余新增功能不要。 |
| 3 | `3dae01f` | fix(dock): remove preview cards when close is accepted | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 4 | `f9f633f` | fix(settings): repair mouse smoke page selection and switch clicks | 排除 | 仅修复 0.3.2 新增程序坞/手势与 `page_view` 重构后 `src/settings/window.rs` 中鼠标设置冒烟测试的页面选择和开关点击（并加 `scripts/smoke-runners.sh` 日志）；本项目基于 v0.3.1 原设置页架构，删除 3 个页面后的测试适配将直接在 v0.3.1 测试中完成并通过 CI 验证。 |
| 5 | `4feb7d5` | feat(dock): add icon click actions and per-app preview exclusions | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 6 | `96eaaa1` | fix(settings): shorten dock and switcher descriptions | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 7 | `8c38569` | fix(dock): follow the panel material in the title tooltip | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 8 | `89bcf88` | fix(dock): fade the preview out on real departures and keep it through crossings | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 9 | `747578d` | fix(dock): stretch the list hover wash into a full-width strip | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 10 | `5bc3f83` | feat(dock): fit the list preview width to its widest title | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 11 | `6766efb` | feat(dock): add the list-mode preview switch and cut the thumbnail coupling | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 12 | `4c16340` | fix(dock): center preview thumbnails and unring the hover wash | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 13 | `ad82dee` | feat(dock): unify the preview material with the floating panels | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 14 | `4d77987` | fix(settings): keep the Dock peek row visible | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 15 | `aa37897` | feat(dock): hide the frontmost app on icon click | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 16 | `30b58a9` | chore(dock): log the Dock hover and open decisions for diagnosis | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 17 | `7830912` | fix(ui): anchor the Dock preview tooltip on the hovered card | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 18 | `8645f03` | feat(dock): wrap preview cards into rows instead of a list | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 19 | `69435ae` | fix(ui): move the switcher modifier to the second row | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 20 | `84bc076` | fix(ui): give the Dock previews switch its own settings card | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 21 | `5ab804e` | merge: hover peek into the Dock preview row/list rework | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 22 | `471909d` | feat(dock): bring a previewed window forward while its thumbnail is hovered | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 23 | `76b45d3` | fix(dock): keep the preview when crossing a neighbouring tile | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 24 | `5941ba8` | Merge origin/master into the Dock preview row/list work | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 25 | `6fc12bc` | feat(ui): turn the Dock preview into one row or a scrolling list | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 26 | `6be954e` | feat(switcher): quit an app when its last window is closed from the app | 排除 | 0.3.2 新增关闭最后窗口退出应用功能，用户明确不要。 |
| 27 | `e8fbc7d` | fix(mouse): enumerate on the lane's runloop and bound rebuild storms | 完整移植 | 用户确认修复鼠标卡顿：与 89c2aa1 配套，鼠标枚举在独立 runloop 运行并限制重建风暴（src/mouse/device.rs, src/mouse/pointer.rs）。 |
| 28 | `82d6848` | feat(ui): tighten the Dock preview corner radii | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 29 | `fe0c8fd` | fix(dock): keep the hover plate expanded when the panel reflows | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 30 | `c5da41f` | feat(dock): dismiss the preview on a press on the Dock icon | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 31 | `805f478` | fix(ui): let the Dock preview hover plate cover the whole card tile | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 32 | `48361b2` | fix(ui): raise the Dock preview hover brightness | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 33 | `71d6ed5` | feat(ui): make the Dock preview hover a brighter card, not a blue selection | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 34 | `b134ee9` | fix(ui): match the switcher's close-button emphasis in Dock previews | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 35 | `ae9c40c` | feat(ui): size each Dock preview card from its window aspect | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 36 | `6e552ad` | feat(ui): tighten the Dock preview cards around their thumbnails | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 37 | `7dd70d3` | fix(dock): cover the Dock tooltip tail behind the preview panel | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 38 | `8fddceb` | fix(settings): call the Dock "程序坞" in Chinese | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 39 | `f3db4ae` | feat(settings): give Dock previews their own settings page | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 40 | `01c8c54` | fix(dock): size a single-window preview to its own thumbnail | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 41 | `60780fd` | feat(dock): draw preview cards on the panel surface with a hover plate | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 42 | `325c4c4` | fix(dock): activate Finder windows from the Dock preview | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 43 | `67a3e27` | feat(dock): keep an auto-hidden Dock on screen while the preview is open | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 44 | `02a7b6f` | fix(dock): keep the preview while crossing from the icon to the cards | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 45 | `99b7058` | fix(dock): end the preview when the pointer leaves the hovered tile | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 46 | `8e7ac60` | feat(dock): preview an app's windows on Dock hover | 排除 | 0.3.2 新增程序坞（Dock）预览功能及其专属修复/测试，用户明确不需要。 |
| 47 | `0529be2` | feat(ui): exclude applications from the switcher overlay | 排除 | 0.3.2 新增切换器排除应用功能，用户明确不要。 |
| 48 | `05a8ef8` | feat(clipboard): raise the history limit to 500 and trim on commit (#11) | 部分移植 | 用户明确要求保留 500 条剪贴板历史；保留核心存储/配置/裁剪逻辑（src/clipboard.rs, src/clipboard/model.rs, src/clipboard/notifications.rs, src/clipboard/persist.rs, src/config.rs, src/runtime_config.rs, locales/*.toml），设置页适配到 v0.3.1 的 src/settings/page_builder.rs 与 src/settings/dispatch.rs，排除 page_view 重构文件；并按 P2 调整 trim_to_max 保护收藏条目。 |
| 49 | `ab4f8c9` | fix(ui): expand the clipboard detail with the fast entrance duration | 完整移植 | 适用修复：剪贴板详情展开动画时长修复（src/clipboard.rs, src/clipboard/picker.rs, src/logger.rs）。 |
| 50 | `2fdfa21` | feat: copy several paths and SHA-256 digests from the Finder menu | 排除 | 访达菜单模块增强/修复，本项目按图 1 彻底删除整个访达菜单模块。 |
| 51 | `354a6ed` | fix(ui): show reordered gesture actions near the top | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 52 | `f536f17` | feat(ui): reorder gesture action menu options | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 53 | `f2d4637` | feat(gestures): decouple gestures from the mouse control switch | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 54 | `6ea7d1a` | docs: replace the switcher screenshot | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 55 | `9fa15c6` | docs: correct the settings page count and the architecture tree | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 56 | `29bf561` | docs: record bilingual settings-page demo GIFs | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 57 | `123d624` | chore: bump the independent reviewer to gpt-6.2-sol | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 58 | `ae49c79` | feat: create Word, Excel and PowerPoint files from the Finder menu | 排除 | 访达菜单模块增强/修复，本项目按图 1 彻底删除整个访达菜单模块。 |
| 59 | `5edfc1c` | feat(ui): draw the enabled Finder extension status in the success color | 排除 | 访达菜单模块增强/修复，本项目按图 1 彻底删除整个访达菜单模块。 |
| 60 | `851a331` | test(settings): make the gesture page tests locale-independent | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 61 | `d826c78` | feat(settings): default focused-window thumbnail prewarm on and explain it | 排除 | 0.3.2 新增前台窗口缩略图预热功能，用户明确不要。 |
| 62 | `c5299fc` | fix(ui): name the file extension in each new-file menu item | 排除 | 访达菜单模块增强/修复，本项目按图 1 彻底删除整个访达菜单模块。 |
| 63 | `89c2aa1` | fix(mouse): take device enumeration off the main and tap threads | 部分移植 | 用户确认修复鼠标卡顿：保留将鼠标设备枚举移出主线程/事件线程的核心实现（src/mouse/device.rs, src/mouse/pointer.rs, src/mouse/ffi.rs, src/lib.rs, src/runtime_config.rs, locales/*.toml），设置页回调适配到 v0.3.1 的 src/settings.rs / dispatch.rs / window.rs，不引入手势和 page_view。 |
| 64 | `5a5d2cf` | fix(thumbnail): capture the whole window when it extends past a display | 完整移植 | 适用修复：超屏窗口完整缩略图抓取（src/thumbnail/*, src/skylight.rs, src/ffi.rs, src/window_collector.rs, src/lib.rs）。 |
| 65 | `107ea0f` | fix(ui): stop gesture-settings popups from replaying switch animations and losing the list scroll on trigger round-trips | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 66 | `304d026` | feat(gestures): offer window and tab chords, and refuse the switcher's own chord | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 67 | `4d946e1` | fix(ui): restore the editable gesture action popups | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 68 | `60092e8` | fix(ui): keep the settings switch animation through the click's own config echo | 排除 | 仅修复 page_view 重构后设置开关配置回显动画，v0.3.1 未引入 page_view 重构。 |
| 69 | `025cd60` | fix(ui): say the left button cannot be a gesture hotkey | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 70 | `4b20bd4` | fix(gestures): refuse and swallow a hotkey whose button carries a mapping | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 71 | `a0c746b` | fix(ui): mark a recorder as listening with the accent ring and size its caption | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 72 | `3027d63` | fix(settings): commit a learned gesture hotkey and caption its row | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 73 | `69d77e7` | fix(ui): center the clipboard shortcut button and measure its caption | 排除 | 主要修改 0.3.2 重构后的 `src/settings/page_view/clipboard.rs` 及 `page_view` 布局引擎以修复重构引入的快捷键按钮居中与说明测量回归；v0.3.1 的 `src/settings/page_builder.rs:2137` 使用原内联布局，不存在该 `page_view` 回归。 |
| 74 | `51dc44c` | feat(ui): give the toast a red cross for a refused action | 排除 | 0.3.2 悬浮 toast 红叉视觉新特性，依赖未引入的新 toast。 |
| 75 | `7996047` | fix(ui): report a refused shortcut in the toast bubble | 排除 | 0.3.2 悬浮 toast 拒绝快捷键提示，依赖未引入的新 toast 与重构设置页。 |
| 76 | `343386a` | fix(settings): give each page-drawn recorder its own control slot | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 77 | `7967a72` | fix(mouse): keep the keyboard recorders off the left and right button events | 排除 | 仅修改 `src/settings/mapping.rs` 以修复 0.3.2 手势快捷键捕获向共享录音 tap 新增 `leftMouseDown`/`rightMouseDown` 监听所引发的回归；经核查 `v0.3.1:src/settings/mapping.rs` 未订阅左右键事件，保留的剪贴板快捷键录制入口在基线不存在该缺陷。 |
| 78 | `5588ac2` | feat(mouse): learn a gesture hotkey per mouse | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 79 | `d80673e` | feat(mouse): pick one global trigger button for gestures | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 80 | `7fcb63c` | feat(mouse): ship eleven default gestures on a read-only gestures page | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 81 | `3e44565` | feat(ui): bring back the gesture trail and hint switches | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 82 | `f5dbb02` | fix(ui): drop the gesture page's restore row and the trail and hint switches | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 83 | `0d796ef` | fix(ui): restore mouse gesture trails with thread-safe visibility checks | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 84 | `ac360b3` | fix(overlay): keep side-button hover selection working | 排除 | 仅修复鼠标手势订阅 OtherMouseDragged 引入的侧键拖拽回归，v0.3.1 本身无此回归。 |
| 85 | `1580c24` | fix(ui): keep the gestures page where it was after editing the exclusion list | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 86 | `620790c` | feat(mouse): choose excluded applications from the system app picker | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 87 | `6bc4770` | fix(ui): label each excluded application row with its name | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 88 | `4b0d2f2` | fix(mouse): make the gesture exclusion list actually exclude | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 89 | `3f8b95b` | fix(mouse): draw the gesture hint card with AppKit controls instead of a custom drawRect | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 90 | `417f548` | feat(mouse): add mouse gestures with a trail HUD and a gesture settings page | 排除 | 0.3.2 新增鼠标手势功能及其专属修复/测试，用户明确不需要。 |
| 91 | `cbdb002` | fix(ui): draw card dividers around page-drawn settings rows | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 92 | `5656c5d` | fix(ui): center the About page URL rows in their text field | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 93 | `f17bf43` | docs: record why narrowing the settings capture is not the right fix | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 94 | `ea9092f` | perf(thumbnail): read the thumbnail switch directly instead of snapshotting the whole config | 排除 | 基线已覆盖：经核对 `v0.3.1:src/theme.rs:1248`，`thumbnails_enabled()` 本身已直接读取 `CONFIG.read().unwrap().layout.thumbnails_enabled`，且 v0.3.1 不存在该提交测试依赖的 `ThemeInput` 结构，无需重复移植。 |
| 95 | `940d69a` | refactor(settings): split page_view/mod.rs into one file per job | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 96 | `e10f104` | refactor(settings): move binding and refilling into page_view/bind.rs | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 97 | `e3356b8` | refactor(settings): move the renderer into page_view/render.rs | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 98 | `4f44f3c` | refactor(settings): move the row constructors and the update description out of page_view/mod.rs | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 99 | `cd80a4c` | refactor(settings): move the page-view smoke runners into smoke.rs | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 100 | `7c3b556` | docs: the status lines carry this version's gate, not an older one's | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 101 | `003c0c3` | refactor(settings): drop the corner-radius text field, and prove the hook wiring on a live window | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 102 | `817bee9` | docs: the pointer chain is gone, and the documents say so | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 103 | `0250a01` | refactor(settings): the dispatcher's field lookup is a table lookup, with no pointer comparisons left | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 104 | `9e7e706` | docs: the pointer chain is two arms, and the documents say so | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 105 | `cfe6b47` | refactor(settings): hook-drawn controls register their identity, so the pointer chain shrinks to two | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 106 | `d99a655` | refactor(settings): delete the pointer arms the control table already answers | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 107 | `0c29257` | docs(backlog): record which of the review's four findings are closed | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 108 | `29876f9` | refactor(settings): the update description carries the typed value, not only its text | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 109 | `7925058` | fix(settings): read the config once per capture, and keep system state out of the descriptions | 排除 | 仅修复 0.3.2 重构引入的 `PageInput::capture`（`src/settings/page_view/mod.rs`、`general.rs`）二次读锁与 `ThemeInput::from_config`（`src/theme.rs`）；v0.3.1 基线不存在 `PageInput` 与 `ThemeInput` 结构，无此缺陷。 |
| 110 | `0f5dc18` | docs: record what M2 actually said, next to master's own result | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 111 | `1b29023` | fix(settings): a slider's recorded placement is its own box, not its readout's | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 112 | `8e200e4` | test(ui): pin the About header anchor and the value row's control box | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 113 | `949308e` | fix(ui): the About page's header and value rows sit where the inline page drew them | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 114 | `d0fc758` | docs: the plan said the pointer dispatch was replaced; it was not | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 115 | `02c243c` | docs: the plan's status line states the gate result that was actually verified | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 116 | `4838190` | docs(backlog): the M1 failure was worktree placement, and the gate is green | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 117 | `99057d6` | docs: state what page_view/mod.rs actually is | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 118 | `32e3eb3` | docs: restore the developer notes the settings refactor truncated | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 119 | `f3338d8` | fix(ui): put the Clipboard page back in the inline builder's order | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 120 | `4e015ce` | fix(ui): every action button draws its own copy | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 121 | `52c9ce3` | fix(ui): a row's control draws its own copy, in the page's value column | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 122 | `9529cc6` | fix(ui): a captioned row states which text block it takes | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 123 | `e75eeee` | fix(ui): a page-drawn-only card names its translated heading | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 124 | `6f54949` | fix(ui): give the Switcher page its three cards back | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 125 | `d63322b` | fix(ui): match the inline pages' row metrics | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 126 | `b300770` | test(settings): move the canvas-row counterexample to the four-row Mouse page | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 127 | `4da152e` | fix(ui): draw the smooth-scrolling sliders as four rows | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 128 | `6d8959b` | fix(ui): centre a described row's label in its band | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 129 | `bb50b1c` | docs(review-backlog): record the layout smoke's half-pixel ink boundary | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 130 | `f2e3c39` | fix(overlay): take the theme snapshot per card layout in the ring smoke | 排除 | 仅调整 overlay ring smoke 测试中的主题快照，不涉及运行时行为。 |
| 131 | `fee1489` | fix(settings): give the canvas the band the page reserves above its cards | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 132 | `15f24e6` | fix(settings): measure a caption at the width it is drawn at | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 133 | `65d3b98` | docs(review-backlog): correct what the page migration says about search | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 134 | `1c55dcd` | fix(settings): forget the update-flow pointers when About's build is refused | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 135 | `2c03cf1` | test(settings): drive the About update flow's geometry | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 136 | `6b816f5` | docs(review-backlog): record the page migration's open boundaries | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 137 | `e36a0e4` | fix(settings): the independent code review's findings, rounds 1-15 | 排除 | 仅修复 0.3.2 `src/settings/page_view/*`（`about.rs`/`clipboard.rs`/`finder_menu.rs`/`mod.rs`/`mouse.rs`）及 `page_view` M2 冒烟校验器（`page_canvas.rs`）在重构期间的审查问题；v0.3.1 基线未引入 `page_view`，无适用独立修复。 |
| 138 | `879e228` | docs(review-backlog): record the nested-worktree r2 selftest artifact | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 139 | `a1c093f` | test(settings): the Mouse page's described rows and its measured device row | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 140 | `bb1ce4a` | docs(settings): record the completed page migration | 排除 | 0.3.2 过程文档、review-backlog 或开发工具配置更新，不涉及运行时功能。 |
| 141 | `62f1801` | refactor(settings): every settings page is now a description | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 142 | `e6e1986` | refactor(settings): a page-drawn row may measure its own height | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 143 | `7a6beee` | refactor(settings): six settings pages described; key bindings migrated | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 144 | `07e8254` | refactor(settings): before_page hook and link rows | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 145 | `e4dbef0` | refactor(settings): clipboard page migrated; finder menu hooks surface | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 146 | `36056e8` | refactor(settings): value rows with an action, page status input, search index mapping | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 147 | `222db76` | refactor(settings): let a page draw rows the description does not cover | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 148 | `3211d2a` | refactor(settings): stubs for the four remaining page descriptions | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 149 | `86c43c1` | refactor(settings): one module per page description | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 150 | `939ae9e` | Merge branch 'master' into ui-data-decoupling | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 151 | `41f8aed` | refactor(settings): describe pages before building them | 排除 | 0.3.2 设置页 page_view 数据/视图解耦重构及其配套修复与测试，本项目保持 v0.3.1 原设置页架构。 |
| 152 | `e8ded57` | fix(ui): restyle the settings dropdown's shadow and close transition | 排除 | 0.3.2 设置下拉阴影/关闭动画样式改动，非必要修复。 |
| 153 | `a6a8ecd` | fix(ui): draw the missing divider in the Finder menu's menu-items card | 排除 | 访达菜单模块增强/修复，本项目按图 1 彻底删除整个访达菜单模块。 |
| 154 | `3041857` | feat(ui): reopen Settings on the page the user last chose | 排除 | 0.3.2 新增设置记住上次页面功能，用户明确不要。 |
| 155 | `76dfcdc` | feat(ui): slide the message bubble in and out without moving a window | 排除 | 0.3.2 消息气泡滑入滑出新动画（原服务于访达菜单消息气泡）。 |
| 156 | `040b108` | feat(ui): rebuild the Finder menu's message bubble | 排除 | 访达菜单模块增强/修复，本项目按图 1 彻底删除整个访达菜单模块。 |
| 157 | `b185536` | feat: add Copy SHA-256 to the Finder context menu | 排除 | 访达菜单模块增强/修复，本项目按图 1 彻底删除整个访达菜单模块。 |
| 158 | `405823f` | fix: keep app extensions out of the switcher | 完整移植 | 适用修复：切换器过滤 .appex 应用扩展（src/app_identity.rs, src/window_collector/collect.rs）。 |

汇总：共 158 条 — 完整移植 4 条（`405823f`、`5a5d2cf`、`ab4f8c9`、`e8fbc7d`），部分移植 2 条（`05a8ef8`、`89c2aa1`），排除 152 条（合计 158 条）。

## 2. 三个模块的删除

`src/key_bindings/`、`src/keystroke_display/`、`src/finder_menu/`、`finder-ext/`、
`crates/finder-protocol/`、`src/settings/finder_menu_smoke.rs`、`src/settings/bindings.rs`
均已删除。`Cargo.toml` 的 workspace 只保留根包，`finder-protocol` 依赖已移除；
`scripts/bundle.sh` 不再编译/拷贝/签名 `.appex`，产物 `Contents/PlugIns` 为空。

设置侧边栏由 8 页缩减为 5 页（通用 / 应用切换浮窗 / 鼠标控制 / 剪贴板历史 / 关于）。
`config.toml` 的 serde 反序列化未启用 `deny_unknown_fields`，旧文件中的
`[key_bindings]`、`[keystroke_display]`、`[finder_menu]` 被忽略并按字段回退加载。

## 3. 剪贴板历史弹窗

- `PICKER_W = 470pt`；`PICKER_MAX_HEIGHT = 580pt`、`PICKER_MIN_HEIGHT = 280pt`、
  行高/动态高度规则保持不变。
- 顶部整行删除：搜索框、暂停、`...`、面板图钉、关闭按钮全部移除；`header_strip_h()`
  只剩 `TOP_PAD_Y = 10pt`。
- `src/clipboard/pin.rs` 删除，菜单栏固定项与窗口固定属性一并移除；菜单栏
  “暂停/恢复剪贴板记录” 和设置页暂停开关保留，旧 `paused = true` 可恢复。
- 底栏 `38pt` 单行：左侧搜索图标 + 五角星收藏页按钮 + 计数；右侧 `← 收藏`、`→ 详情`、
  `⌫ 删除`、`↵ 输入选中条目`。搜索展开后占满左侧，星标保留在最右。
- 行内按钮改为 `★/☆`（复用 `entry.pinned`），收藏只翻转标记、不改变顺序；收藏页只显示
  `pinned == true` 的条目，取消最后一条后可见列表为空、`→/⌫/↵` 均为空操作。
- 旧加密历史载入后按 `copied_at` 降序稳定排序（`Some` 在 `None` 前，相同时间保持原序）。
- Esc 分层（详情 → 搜索 → 收藏页 → 关闭）抽成纯函数 `escape_level` 并由单测覆盖。
- 500 条裁剪：先过期（收藏永不因 TTL 过期），再从尾部优先删除非收藏，仍超限时从最旧收藏
  淘汰；图片缓存文件随被删条目清理。

## 4. 测试与构建

- `cargo test --workspace`：1209 passed / 0 failed / 26 ignored（本地 macOS 15.7.7 arm64）。
- 新增单测：`escape_layers_detail_then_search_then_favorites_then_hide`、
  `favorites_page_filters_the_same_timeline_and_keeps_order`、
  `trim_evicts_unfavorited_first_and_honors_the_hard_cap`、
  `loading_a_pinned_history_restores_the_timeline`、`the_picker_is_470_wide_with_no_top_bar`。
- 本机构建：见 `docs/artifacts/`；CI 工作流 `.github/workflows/build-macos.yml` 在
  `macos-15` 上运行 `cargo test --workspace` 和 `./scripts/bundle.sh`，上传
  `dist/Oh-My-Tab.zip` 为 Artifact。

## 5. GitHub Actions 与安装证据

- Fork: `https://github.com/lwm38741/oh-my-tab`，分支 `custom-v0.3.1`。
- 构建提交: `fc29e75` (`feat: trim 0.3.2 ports and rework the clipboard picker`)。
- Actions: `build-macos` run 47314513731，`macos-15` / arm64，`cargo test --workspace` 与
  `./scripts/bundle.sh` 均通过（3m25s）。链接：
  `https://github.com/lwm38741/oh-my-tab/actions/runs/47314513731`。
- 原始 ZIP 留存: `docs/artifacts/Oh-My-Tab-ci.zip`
  - `shasum -a 256` = `44d8f2e06d72650596438afab3a823f2ef2979368f52f87a14563795274655c8`
  - 解压后 `Contents/MacOS/oh-my-tab` = `d247fe35b1544f156118f3a6f141b46b8fd6b5787134057f4e511b46763959dd`
  - `file`: Mach-O 64-bit executable arm64；`lipo -info`: arm64；
    `Contents/PlugIns` 不存在（无 `.appex`）。
- `/Applications` 检查: `/Applications/Oh-My-Tab.app` 已存在（0.3.1，二进制
  `0e1bda58…00589`），`/Applications/Oh My Tab.app` 不存在。替换副本已备份到
  `/tmp/omt-app-backup-20261204-182653/Oh-My-Tab.app`（回滚：将该副本 `ditto` 回
  `/Applications/Oh-My-Tab.app`）。
- 安装未完成: 当前会话为 workspace-write 沙箱，写入 `/Applications` 被系统策略拒绝
  (`Operation not permitted`)，现有安装保持原 0.3.1 未变。因此本机二进制与 CI ZIP 内
  二进制的 SHA-256 尚不一致，启动/鼠标/剪贴板实测无法在本会话完成。

## 6. 未决项

1. 在可写 `/Applications` 的会话中安装 `docs/artifacts/Oh-My-Tab-ci.zip`，核对安装后二进制
   SHA-256 与 `d247fe35…` 一致，并完成首次启动。
2. 采集 `docs/screenshots/picker-default.png`、`picker-search.png`、`picker-favorites.png`、
   `settings-sidebar.png`；生图/改图由用户完成。
3. 本机鼠标卡顿专项（独立 runloop 枚举、重建限流、指针/侧键响应）与剪贴板实测。
4. 访达扩展的开发辅助脚本 `scripts/lib/finder-*` 仍在（不参与打包）；若要仓库零残留，
   连同 `scripts/dev-restart.sh` 的 Finder 分支一并删除。
