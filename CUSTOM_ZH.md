# Satty 本地定制中文版说明文档

本文档记录基于 **Satty v0.23.0**（MPL-2.0，上游仓库：https://github.com/Satty-org/Satty）在 **Fedora 45 + GNOME 51（Wayland）** 环境下所做的本地汉化、交互定制与系统集成配置，方便后续维护、二次修改或随上游版本升级。

---

## 一、源码定制改动清单

所有修改均位于 `~/code/satty-zh/src/`：

### 1. 简体中文界面汉化
* `src/ui/toolbars.rs`：新增 `zh_tool_name()` 与 `zh_command_name()`，将全部 20 个工具名称、顶部/底部工具栏悬浮提示（Tooltip）、颜色选择框标题、尺寸/宽高比标签及「小/中/大」尺寸按钮全部汉化为简体中文；保留原有英文命令解析，完全兼容 `config.toml` 配置。
* `src/ui/tool_group_button.rs`：汉化折叠工具组子菜单工具名称与展开提示（“长按、点击右下角三角或右键查看更多工具”）。
* `src/style.rs`：汉化 `StyleField::name()`（颜色、大小、填充、圆角端点、圆角半径、不透明度）。
* `src/sketch_board.rs`：汉化「图片另存为」对话框与保存/复制完成提示文案。
* `src/ui/common_dialogs.rs` & `src/ui/log_dialog.rs`：汉化错误弹窗标题、日志窗口标题与刷新提示。

### 2. 启动零遮挡 + 进入截图模式视觉提示
* `src/femtovg_area/imp.rs`：全屏启动后尚未框选且处于裁剪模式时，叠加一层 22% 淡暗半透明蒙版，明确提示画面已定格进入截图模式。
* `src/sketch_board.rs`：新增 `apply_default_cursor_for_tool()`，进入裁剪或任意绘图工具时默认显示**十字准星（`crosshair`）**光标，避免工具栏隐藏时分不清是否已进入截图状态。

### 3. 选区松手自动切「选择 / 移动」+ 工具栏上下叠放智能贴边
* `src/femtovg_area/mod.rs` & `src/femtovg_area/imp.rs`：新增 `image_to_abs_canvas_coordinates()`，将选区图像坐标精确反算回画布逻辑坐标。
* `src/sketch_board.rs`：
  * 拖动新选区时发射 `CropDragging(true)` 暂时隐藏工具栏，避免遮挡边缘；
  * 选区提交（松手）后自动切换当前工具为 **「选择 / 移动」（`Tools::Pointer`）**（光标恢复指针，防止误点空白处重画裁剪框），并发射 `CropAnchorUpdated(Some(rect), true)`；
  * 调整/移动/微调选区或撤销、清空、删除选区时同步刷新选区位置。
* `src/app.rs` & `src/assets/default.css`：
  * 通过 GTK4 原生 `overlay.connect_get_child_position` 实现选区边缘智能防出屏定位；
  * 选区松手后，**主工具栏在上、样式栏紧贴在下方**，整体同时贴边弹出（优先选区正下方右对齐；底边空间不足时整组自动翻到选区正上方；几乎全屏时贴选区内侧底部；左右自动钳制防止出屏）；
  * 全屏悬浮工具栏改为四角圆角（8px）并增加阴影。

### 4. 选区内任意位置抓拖（且不干扰标注）
* `src/tools/crop.rs`：`Crop::hit_test()` 启用内部命中（`filled = true`），在「选择 / 移动」模式下鼠标移至选区内任意空白位置即可直接按住左键拖动整个选区，8 个边角控制点仍可拉伸调整大小。
* `src/femtovg_area/imp.rs`：`hit_test()` 将非裁剪标注对象排在裁剪选区之前，保证选区内的箭头、文字、矩形等标注始终优先被选中。
* `src/sketch_board.rs`：在非「选择 / 移动」工具（如文字、序号、箭头、马赛克等）下自动忽略裁剪选区的内部命中，确保在选区内点击/绘制标注流畅无冲突。

### 5. 修复选区拖动闪屏
* `src/tools/crop.rs`：将选区外遮罩统一为平滑的 55% 半透明暗色，消除静止（90%）与拖动（50%）之间剧烈跳变导致的闪屏。
* `src/tools/pointer.rs`：补齐 `DragState::Moving` 拖动更新帧中的 `preview.set_editing(true)`。
* `src/femtovg_area/imp.rs`：修正裁剪预览渲染分支，确保任何时候裁剪遮罩只绘制唯一一层。

---

## 二、本机配套脚本与系统集成

### 1. 可执行文件与脚本路径
* 定制编译产物：`~/.local/bin/satty`
* 截图入口脚本：`~/.local/bin/satty-screenshot.sh`
  * 使用 `gnome-screenshot -f "$raw"`（配合已安装的 GNOME 扩展 `allow-gnome-screenshot@siddh.me`）静默无弹窗截取 1:1 物理原生分辨率全屏底图；
  * 以 `--fullscreen --default-hide-toolbars --initial-tool crop --early-exit copy --actions-on-enter save-to-clipboard --actions-on-escape exit` 启动 Satty；
  * 默认保存目录：`~/Pictures/Screenshots/satty-%Y%m%d-%H%M%S.png`。
* 剪贴板复制助手：`~/.local/bin/satty-copy-helper.sh`
  * 通过 `--copy-command` 接收 Satty 输出的无损 PNG；
  * 使用 `systemd-run --user --scope --quiet -- wl-copy --type image/png` 写入 Wayland 原生剪贴板，由 GNOME Shell 原生剪贴板扩展 **Copyous** 自动记录到历史卡片中。

### 2. GNOME 自定义快捷键
| 名称 | 快捷键 | 执行命令 / 来源 |
| --- | --- | --- |
| Satty 选区截图 | `F1` | `/home/kelvin/.local/bin/satty-screenshot.sh`（GNOME 自定义快捷键） |
| Copyous 剪贴板历史 | `Alt + V` | GNOME 扩展 `copyous@boerdereinar.dev` 内置快捷键 |

### 3. 关联环境配置记录
* **剪贴板管理**：使用原生 GNOME 51 扩展 **Copyous 2.1.2**（`copyous@boerdereinar.dev`），直接通过 Mutter 内部 API 监听文本与图片，替代在 GNOME Wayland 下易超时空转的 CopyQ。
  * **本地定制补丁（GNOME 51 兼容 + 多选合并粘贴）**：
    * 修复了 `lib/ui/items/textItem.js` 第 35 行 `connectObject` 漏传 `this` 导致纯文本卡片不渲染的 Bug。
    * 定制新增**多选合并粘贴**（改自 `clipboardDialog.js`、`clipboardItem.js`、`clipboardItemHeader.js`、`clipboardScrollView.js`、`clipboardScrollContainer.js` 及新增 `stylesheet.css`）：
      * **`Ctrl + 左键`**（或键盘焦点下 `Ctrl + Space`）：按点击顺序逐条多选/取消（高亮边框 + `1/2/3` 顺序角标）。
      * **已有选中时 `Shift + 左键`**：范围连选区间（未多选时仍保持原“仅复制”功能）。
      * **`Enter`** 或顶部 **「合并粘贴 (N)」** 按钮：按点击顺序以**换行符 `\n`** 拼接并一次性粘贴（`Shift + Enter` 或 **「合并复制」** 仅合并复制不粘贴）。
      * **`Esc`**：有选中时优先清空多选，再按 `Esc` 关闭弹窗；普通单条左键点击行为保持不变。
    * **补全简体中文翻译（414 / 414，100% 覆盖）**：
      * 补全原版缺失的 27 条界面与偏好设置中文翻译（数据库后端、指示器显示方式、配色方案、打开剪贴板行为、快捷键交换、版本号面板等）并编译安装至 `locale/zh_CN/LC_MESSAGES/copyous@boerdereinar.dev.mo`。
      * 修复 `entryTracker.js`、`clipboardDialog.js`、`qrCodeDialog.js` 漏导入扩展域 `gettext as _` 的问题。
    * 原文件与补丁归档位置：`~/code/copyous-patch-backup/`（含 `orig/`、`patched/`、`zh_CN.po` 与 `copyous-2.1.2-multiselect.patch`）。
* **Remmina 远程桌面（RDP）**：在连接配置的「高级」页勾选**禁用剪贴板同步**（`disableclipboard=1`），避免 RDP 回环把 `image/png` 覆盖成 `image/bmp`；跨机纯文本共享继续由 **GSConnect** 负责。

---

## 三、常用操作速查

* **`F1`**：进入全屏静默截图模式（淡暗蒙版 + 十字准星），拖拽框选后松手自动切到「选择 / 移动」并贴边弹出工具栏
* **选区内左键拖动**：直接移动整个选区；拖动 8 个边角点调整大小
* **`Enter` / `Ctrl + C`**：复制截图到剪贴板及 Copyous 并自动退出
* **`Ctrl + S` / `Ctrl + Shift + S`**：快速保存 / 另存为文件
* **`Esc`**：取消并退出（不清空原有剪贴板）
* **`Ctrl + T`**：手动显示/隐藏工具栏
* **`Ctrl + Z` / `Ctrl + Y`**：撤销 / 重做
* **`Ctrl + 滚轮`** / **中键拖拽**：缩放 / 平移画布（`Ctrl + 1` 适应窗口）
* **常用工具快捷键**：`v` 选择/移动、`c` 重新裁剪、`z` 箭头、`r` 矩形、`e` 椭圆、`t` 文字、`m` 序号标记、`u` 模糊、`x` 融合马赛克

---

## 四、本地编译与更新方式

### 系统依赖（Fedora 45）
```bash
sudo dnf install gtk4-devel libadwaita-devel libepoxy-devel fontconfig-devel gnome-screenshot
```

### 编译并安装更新
修改 `~/code/satty-zh/src/` 后执行：
```bash
cd ~/code/satty-zh
cargo build --release && install -m 0755 target/release/satty ~/.local/bin/satty
```
*(增量编译通常仅需 4～5 秒即可生效。)*
