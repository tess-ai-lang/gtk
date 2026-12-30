# Tess.Gtk

Tess 语言的 GTK 图形界面 L2 插件库（`tess_gtk`）：为 Tess 提供窗口、常用控件、布局容器、
颜色/样式与事件循环能力，目标平台 Windows x86-64 与 Linux x86-64。

- 仓库名：`gtk`
- 包名：`tess_gtk`
- 插件别名：`tess_gtk`
- 产物：`dist/tess.gtk.<version>.tlb`
- 根模块：`src/gtk/tess.gtk.tess`

## 能力清单

| 分组 | 能力 |
| --- | --- |
| 应用 | 初始化（`gtk_init_check`）、事件循环轮询（`iterate` / `poll` / `events_pending`）、退出（`quit` / `run`） |
| 窗口 | 创建（`toplevel` / `popup`）、标题读写、默认尺寸、移动、展示、关闭、销毁、显示/隐藏、可见性与可交互性 |
| 控件 | 按钮、标签、单行输入框、复选框、盒子容器、多行文本框、滚动容器、绘图区 |
| 控件属性 | 可见性、可交互性、工具提示、尺寸请求、对齐、外边距、不透明度、父容器、已分配尺寸 |
| 容器 | `add_child` / `remove_child` / `box_append` / `box_prepend` / `set_box_spacing` / `set_border_width` |
| 颜色 | 通道裁剪与归一化、文字颜色、背景颜色（`GdkRGBA`） |
| 对话框 | 消息对话框（`message_dialog`） |
| 错误 | 统一 `{kind}: {detail}` 错误消息与 `is_*` 判定（`invalid argument` / `gtk error` / `not supported` / `out of memory` / `closed`） |

## 设计边界与已知限制

- **无回调 / 无信号**：Tess 无法把函数指针传给 GTK（`extern fn` 签名只允许 `Int` / `Float64`，
  且无函数指针类型）。因此本插件不注册 `clicked` / `draw` 等信号回调，事件采用
  **`gtk_main_iteration_do` 轮询 + 控件状态查询** 的非回调路线。
  - 复选框中选状态可用 `checkbox_active` 轮询；输入框内容可用 `entry_text` 轮询。
  - 按钮点击、绘图区自定义绘制等需要回调的行为**不在本插件能力范围内**（宿主应使用自身语言的 GTK 绑定）。
- **结构体按内存布局传递**：`GdkRGBA`（32 字节，4 个 Float64）与 `GtkAllocation`（16 字节）不可按值传递，
  由封装层按 `gtk.tess` 的布局常量在原生内存中手工构造后以 `Int` 地址传入。
- **句柄为不透明 `Int`**：窗口、控件、容器均以 `Int` 表示；`0` 或失效句柄返回 `closed: ...` 错误。
  插件不做句柄存活登记（GTK 自身不提供安全探针），宿主应自行保证句柄生命周期。
- **不绑定变参函数**：如 `gtk_message_dialog_new` 的格式串参数会按 printf 语义解释，正文里的 `%`
  会被当格式符，宿主应避免在文本中使用 `%`。
- **GTK3 运行库**：Windows 需 `libgtk-3-0.dll` / `libgobject-2.0-0.dll` / `libglib-2.0-0.dll` 在
  `PATH` 或可执行文件同目录（如 MSYS2 的 `mingw64/bin`）；Linux 需 `libgtk-3.so.0` /
  `libgobject-2.0.so.0` / `libglib-2.0.so.0` 在系统搜索路径或 `LD_LIBRARY_PATH`。
  未安装时 `init()` 返回 `gtk error: gtk_init_check failed`（不会终止进程）。
- **无显示服务**：`init()` 使用 `gtk_init_check`，返回错误而不是调用会终止进程的 `gtk_init`。
- **`gtk_main` 阻塞**：`run()` 会持续迭代直到 `quit()` 被调用；宿主通常应改用
  `iterate(false)` 自行轮询，以便在事件之间处理自己的逻辑。

## 与参考工程的关系

结构参照 `../win32`（`Tess.Win32`）的 FFI 包装与平台双后端模式：

- 纯逻辑层（`gtk.tess`）不声明 `extern`，可 `tessc test` 直接单测；
- 平台后端（`win.tess` / `posix.tess`）只依赖纯逻辑层，公开签名完全一致；
- 封装层按职责拆分（`app.tess` / `window.tess` / `widget.tess` / `draw.tess`）；
- 根导出层 `tess.gtk.tess` 只用 FFI 安全类型，与 `tess.toml` `[lib.exports]` 一一对应。

## 目录结构

```text
gtk/
├── VERSION                     # 0.1.0（与 tess.toml [package].version 一致）
├── tess.toml                   # L2 插件清单（[lib.exports] 与根模块 pub fn 一一对应）
├── build.ps1                   # 打包脚本，产出 dist/tess.gtk.<version>.tlb
├── README.md
├── CLAUDE.md
├── LICENSE
├── .gitignore
├── doc/                        # 开发手册与项目规范（既有，不修改）
├── src/gtk/
│   ├── tess.gtk.tess           # 插件根模块与扁平导出层
│   ├── gtk.tess                # 纯逻辑层（常量、错误消息、C 字符串/缓冲区辅助）
│   ├── app.tess                # 封装层：初始化与事件循环
│   ├── window.tess             # 封装层：窗口、控件句柄与通用控件操作
│   ├── widget.tess             # 封装层：控件创建与控件状态
│   ├── draw.tess               # 封装层：颜色、GdkRGBA 缓冲区、消息对话框
│   ├── win.tess                # Windows 后端（GTK3 DLL）
│   └── posix.tess              # POSIX 后端（GTK3 SO，签名一致）
├── tests/
│   ├── gtk_logic_test.tess     # 纯逻辑层单元测试（tessc test）
│   ├── gtk_backend_test.tess   # 封装层 + 后端实测（tessc test）
│   └── gtk_plugin_smoke.tess   # 插件导出层冒烟（tessc run）
├── examples/                   # 独立示例工程
├── dist/  output/  libs/       # 构建产物与依赖 .tlb（不纳入 Git）
└── .agents/                    # EAZY.RAG 协作技能（不修改）
```

## 构建

```powershell
# Windows 后端（win-x64），产出 dist/tess.gtk.0.1.0.tlb
powershell -File build.ps1

# POSIX 后端（posix-x64），在临时目录用 posix.tess 覆盖 win.tess 后编译
powershell -File build.ps1 -Platform posix
```

参数：`-SourceDir`（默认 `src/gtk`）、`-OutputDir`（默认 `dist`）、`-Platform`（`win|posix`，默认宿主平台）。
POSIX 构建在系统临时目录暂存源码并替换后端与平台字面量，`finally` 中清理，不写入仓库。

## 宿主接入

宿主清单声明插件：

```toml
[package]
name = "my_app"
version = "0.1.0"

[build]
plugin-mode = "static"

[plugins.tess_gtk]
tlb = "libs/tess.gtk.0.1.0.tlb"
```

示例源码：

```tess
import plugin::tess_gtk;

fn main() -> Result<Unit, Error> {
    let window_type = "toplevel";
    let win = tess_gtk::create_window(&window_type)?;
    let title = "Tess.Gtk 窗口";
    tess_gtk::set_title(win, &title)?;
    tess_gtk::set_default_size(win, 560, 400)?;

    let label_text = "你好，Tess.Gtk";
    let label = tess_gtk::create_label(&label_text)?;
    tess_gtk::add_child(win, label)?;
    tess_gtk::show_window(win)?;

    // 非回调路线：轮询事件循环并自行判断退出条件。
    var alive = true;
    while (alive) {
        let running = tess_gtk::iterate(false)?;
        if (!running) {
            alive = false;
        }
    }
    return ok(());
}
```

## 测试与示例

```bash
tessc fmt src/gtk tests examples/src                 # 规范化
tessc check --diagnostics=json src/gtk tests examples/src
tessc test --format=json tests/gtk_logic_test.tess
tessc test --format=json tests/gtk_backend_test.tess # 需 GTK3 运行库与显示服务
powershell -File build.ps1
powershell -File build.ps1 -Platform posix          # 校验 POSIX 后端可编译
tessc run tests/gtk_plugin_smoke.tess               # 需 GTK3 运行库；预期 `gtk plugin smoke: ok`
powershell -File build.ps1 -OutputDir examples/libs && powershell -File examples/build.ps1
examples/dist/tess_gtk_examples.exe                 # 双击等价：直接显示示例 GTK 窗口（无控制台、无命令行）
tessc fmt --check src/gtk tests examples/src
```

> 说明：`gtk_backend_test` 与 `gtk_plugin_smoke` 链接 GTK3 运行库，宿主缺少 GTK3 时无法运行
> （`tessc run` 会以非零退出码失败）；`gtk_logic_test` 不依赖 GTK3，可在任何宿主运行。
> 退出码约定：`0` 成功；`1` 编译错误 / 测试失败；`2` 参数、IO 或工具链错误。

## 完整导出 API 表

`[lib.exports]` 与根模块 `pub fn` 一一对应，导出符号为 `tess_gtk_<fn>`。

### 元数据

| 函数 | 说明 |
| --- | --- |
| `package_name() -> String` | 包名 `tess.gtk` |
| `package_version() -> String` | 包版本 `0.1.0` |
| `package_platform() -> String` | 目标平台 `win-x64` / `posix-x64` |
| `current_platform() -> String` | 宿主平台标签 `windows` / `linux` |
| `is_platform_supported() -> Bool` | 当前平台是否支持 GTK 窗体能力 |
| `default_window_type() -> String` | 默认窗口类型 `toplevel` |
| `default_width() -> Int` | 默认窗口宽度 480 |
| `default_height() -> Int` | 默认窗口高度 320 |

### 错误判定

| 函数 | 说明 |
| --- | --- |
| `is_error_kind(message: &String, kind: &String) -> Bool` | 消息是否带 `{kind}: ` 前缀 |
| `is_invalid_argument(message: &String) -> Bool` | 参数非法 |
| `is_gtk_error(message: &String) -> Bool` | GTK 调用失败 |
| `is_not_supported(message: &String) -> Bool` | 平台不支持 |
| `is_out_of_memory(message: &String) -> Bool` | 原生内存分配失败 |
| `is_closed(message: &String) -> Bool` | 句柄失效 |

### 工具

| 函数 | 说明 |
| --- | --- |
| `clamp_channel(value: Int) -> Int` | 通道值裁剪到 0..255 |
| `channel_unit(value: Int) -> Float64` | 通道值归一化为 0.0..1.0 |
| `utf8_length(text: &String) -> Int` | UTF-8 字节长度（不含 NUL） |
| `control_kind_code(kind: &String) -> Int` | 控件种类名转代码（未知返回 0） |
| `control_ctor_name(code: Int) -> String` | 控件代码对应的 GTK 构造名 |

### 初始化与事件循环

| 函数 | 说明 |
| --- | --- |
| `init() -> Result<Unit, Error>` | 初始化 GTK（`gtk_init_check`），无显示服务返回 `gtk error` |
| `events_pending() -> Bool` | 是否有待处理事件 |
| `iterate(blocking: Bool) -> Result<Bool, Error>` | 单步迭代，返回事件循环是否仍在运行 |
| `poll() -> Result<Bool, Error>` | 立即轮询一次（等价 `iterate(false)`） |
| `quit() -> Result<Unit, Error>` | 请求退出主循环 |
| `run() -> Result<Unit, Error>` | 阻塞主循环直到 `quit()` |

### 窗口

| 函数 | 说明 |
| --- | --- |
| `create_window(window_type: &String) -> Result<Int, Error>` | 创建窗口（`toplevel` / `popup`） |
| `set_title(window: Int, title: &String) -> Result<Unit, Error>` | 设置标题 |
| `get_title(window: Int) -> Result<String, Error>` | 读取标题 |
| `set_default_size(window: Int, width: Int, height: Int) -> Result<Unit, Error>` | 设置默认尺寸（宽高为正） |
| `move_window(window: Int, x: Int, y: Int) -> Result<Unit, Error>` | 移动窗口 |
| `window_size(window: Int) -> Result<String, Error>` | 读取当前尺寸，返回 `"WxH"` 文本 |
| `present(window: Int) -> Result<Unit, Error>` | 展示窗口 |
| `close_window(window: Int) -> Result<Unit, Error>` | 请求关闭窗口 |
| `destroy_window(window: Int) -> Result<Unit, Error>` | 销毁窗口 |
| `show_window(window: Int) -> Result<Unit, Error>` | 显示窗口及全部子控件 |
| `hide_window(window: Int) -> Result<Unit, Error>` | 隐藏窗口 |
| `is_visible(window: Int) -> Bool` | 窗口是否可见 |
| `is_sensitive(window: Int) -> Bool` | 窗口是否可交互 |

### 通用控件操作

| 函数 | 说明 |
| --- | --- |
| `widget_show(widget: Int) -> Result<Unit, Error>` | 显示控件 |
| `widget_show_all(widget: Int) -> Result<Unit, Error>` | 显示控件及全部子控件 |
| `widget_hide(widget: Int) -> Result<Unit, Error>` | 隐藏控件 |
| `widget_visible(widget: Int) -> Bool` | 控件是否可见 |
| `set_visible(widget: Int, visible: Bool) -> Result<Unit, Error>` | 设置可见性 |
| `set_sensitive(widget: Int, sensitive: Bool) -> Result<Unit, Error>` | 设置可交互性 |
| `sensitive(widget: Int) -> Bool` | 控件是否可交互 |
| `set_tooltip(widget: Int, text: &String) -> Result<Unit, Error>` | 设置工具提示 |
| `parent(widget: Int) -> Int` | 父容器句柄（无父容器返回 0） |
| `set_size_request(widget: Int, width: Int, height: Int) -> Result<Unit, Error>` | 设置请求尺寸（-1 表示不限制） |
| `set_halign(widget: Int, align: &String) -> Result<Unit, Error>` | 水平对齐（`fill` / `start` / `end` / `center`） |
| `set_valign(widget: Int, align: &String) -> Result<Unit, Error>` | 垂直对齐（同上） |
| `allocated_width(widget: Int) -> Int` | 已分配宽度（像素） |
| `allocated_height(widget: Int) -> Int` | 已分配高度（像素） |
| `set_margin(widget: Int, margin: Int) -> Result<Unit, Error>` | 设置外边距（四边同值） |
| `opacity(widget: Int) -> Float64` | 不透明度（0.0..1.0） |
| `set_opacity(widget: Int, value: Float64) -> Result<Unit, Error>` | 设置不透明度（0.0..1.0） |
| `set_border_width(container: Int, border: Int) -> Result<Unit, Error>` | 设置容器内边距 |
| `add_child(container: Int, child: Int) -> Result<Unit, Error>` | 添加子控件 |
| `remove_child(container: Int, child: Int) -> Result<Unit, Error>` | 移除子控件 |

### 控件

| 函数 | 说明 |
| --- | --- |
| `create_control(kind: &String, text: &String) -> Result<Int, Error>` | 按种类创建控件（`button` / `label` / `entry` / `checkbox` / `box` / `textview`） |
| `create_button(label: &String) -> Result<Int, Error>` | 创建按钮 |
| `set_button_label(button: Int, label: &String) -> Result<Unit, Error>` | 设置按钮文字 |
| `button_label(button: Int) -> Result<String, Error>` | 读取按钮文字 |
| `create_label(text: &String) -> Result<Int, Error>` | 创建标签 |
| `set_label_text(label: Int, text: &String) -> Result<Unit, Error>` | 设置标签文字 |
| `label_text(label: Int) -> Result<String, Error>` | 读取标签文字 |
| `set_label_xalign(label: Int, align: Float64) -> Result<Unit, Error>` | 设置标签水平对齐 |
| `create_entry() -> Result<Int, Error>` | 创建单行输入框 |
| `set_entry_text(entry: Int, text: &String) -> Result<Unit, Error>` | 设置输入框文本 |
| `entry_text(entry: Int) -> Result<String, Error>` | 读取输入框文本 |
| `set_entry_placeholder(entry: Int, text: &String) -> Result<Unit, Error>` | 设置占位提示文字 |
| `set_entry_width_chars(entry: Int, chars: Int) -> Result<Unit, Error>` | 设置字符宽度 |
| `create_checkbox(label: &String) -> Result<Int, Error>` | 创建复选框 |
| `checkbox_active(checkbox: Int) -> Bool` | 复选框选中状态 |
| `set_checkbox_active(checkbox: Int, active: Bool) -> Result<Unit, Error>` | 设置选中状态 |
| `create_box(direction: &String, spacing: Int) -> Result<Int, Error>` | 创建盒子容器（`horizontal` / `vertical`） |
| `box_append(box: Int, child: Int, expand: Bool, fill: Bool, padding: Int) -> Result<Unit, Error>` | 打包到盒子末尾 |
| `box_prepend(box: Int, child: Int, expand: Bool, fill: Bool, padding: Int) -> Result<Unit, Error>` | 打包到盒子前端 |
| `set_box_spacing(box: Int, spacing: Int) -> Result<Unit, Error>` | 设置盒子间距 |
| `create_text_view() -> Result<Int, Error>` | 创建多行文本框 |
| `set_text_view_text(view: Int, text: &String) -> Result<Unit, Error>` | 设置文本框内容 |
| `text_view_text(view: Int) -> Result<String, Error>` | 读取文本框内容 |
| `create_scrolled_window(width: Int, height: Int) -> Result<Int, Error>` | 创建滚动容器（0 表示自动） |
| `set_scroll_policy(scrolled: Int, horizontal: &String, vertical: &String) -> Result<Unit, Error>` | 设置滚动策略（`always` / `automatic` / `never` / `external`） |
| `create_drawing_area() -> Result<Int, Error>` | 创建绘图区 |

### 颜色与对话框

| 函数 | 说明 |
| --- | --- |
| `set_text_color(widget: Int, red: Int, green: Int, blue: Int, alpha: Int) -> Result<Unit, Error>` | 设置文字颜色（各通道 0..255） |
| `set_background_color(widget: Int, red: Int, green: Int, blue: Int, alpha: Int) -> Result<Unit, Error>` | 设置背景颜色（各通道 0..255） |
| `message_dialog(parent: Int, text: &String, msg_kind: Int, buttons: Int) -> Result<Int, Error>` | 弹出消息对话框，返回响应码 |

## 平台与语义说明

- **双后端**：`win.tess`（GTK3 DLL 名）与 `posix.tess`（GTK3 SO 名）公开签名与语义完全一致；
  `build.ps1 -Platform posix` 在临时目录用 `posix.tess` 覆盖 `win.tess` 并替换平台字面量，
  仓库不维护重复后端副本。
- **错误消息**：统一 `{kind}: {detail}` 前缀，与 `is_<kind>` 判定一致。
  例：`gtk error: gtk_window_new failed (code 7)`、`closed: window is not a valid GTK handle`、
  `not supported: init requires GTK3 runtime libraries`、`invalid argument: width and height must be positive`。
- **时间/尺寸约定**：`width` / `height` 为正整数像素；`set_size_request` 的 `-1` 表示不限制；
  颜色与不透明度为 `0.0..1.0` 的 `Float64`；颜色通道为 `0..255` 的 `Int`（越界自动裁剪）。

## 许可证

见 `LICENSE`。
