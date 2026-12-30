# CLAUDE.md

Guidance for AI assistants and developers working in this repository.

## Project overview

- **Tess.Gtk** — Tess 语言 GTK L2 插件库（仓库名 `gtk`，目标包名 `tess_gtk`、插件别名 `tess_gtk`、产物 `tess.gtk.<version>.tlb`），EAZY.RAG 项目 ID 25。
- 为 Tess 语言提供 GTK 图形界面（窗口、控件、绘图、事件循环）的 L2 插件封装，定位与 `Tess.Win32` / `Tess.Net` / `Tess.Http` 同类的 L2 插件库。
- 语言与工具链：Tess v0.6.23 手册（`doc/Tess开发手册-v0.6.23.md`），本机 `tessc 0.6.25.0`。代码统一 UTF-8 无 BOM，格式化以 `tessc fmt` 输出为准。
- 仅支持 Windows x86-64 与 Linux x86-64（Tess 工具链边界）；遵循 `doc/Tess项目规范.md` 的分层、命名、构建、测试与文档规范。

## Reference documentation

- `doc/Tess项目规范.md` — 本仓库必须遵循的项目结构、分层、清单、构建脚本、测试、示例、文档规范，以及 Git 与禁止提交内容清单。
- `doc/Tess开发手册-v0.6.23.md` — Tess 语言语法、类型系统、标准库、`tessc` 命令、L2 插件（`.tlb`）、`extern fn` FFI、`unsafe` 内存内建与诊断错误码。
- `.agents/skills/eazy-rag-*/SKILL.md` — EAZY.RAG 项目协作工作流（项目 ID 25「Tess.Gtk」），非业务代码，不随任务修改。
- 参考工程：`../win32`（Tess.Win32，FFI 封装与平台双后端的最佳参照）、`../http`（Tess.Http）、`../net`（Tess.Net）。

## Current state

- **实现状态**：已落地 `VERSION`、`tess.toml`、`build.ps1`、`src/gtk/`、`tests/`、`examples/` 与完整 `README.md`（v0.1.0，GTK3 方案，87 个导出）。
- 源码分层（参考 `Tess.Win32`）：
  - `src/gtk/tess.gtk.tess` — 插件根模块与扁平导出层（仅 FFI 安全类型，87 个 `pub fn`，与 `tess.toml` `[lib.exports]` 一一对应）；
  - `src/gtk/app.tess` — 封装层：GTK 初始化（`gtk_init_check`）、事件循环轮询（`iterate` / `poll` / `quit` / `run`）、`events_pending`；
  - `src/gtk/window.tess` — 封装层：窗口（标题/尺寸/移动/展示/关闭/销毁/显示隐藏/可见性/可交互性）与通用控件操作（`widget_*` / `set_*` / `parent` / `allocated_*` / 容器 `add_child` 等）；
  - `src/gtk/widget.tess` — 封装层：控件创建（按钮/标签/输入框/复选框/盒子/多行文本框/滚动容器/绘图区）与控件状态读写；
  - `src/gtk/draw.tess` — 封装层：颜色（`GdkRGBA` 原生缓冲区、文字/背景颜色）、消息对话框；
  - `src/gtk/gtk.tess` — 纯逻辑层：错误消息与判定、枚举/控件映射、`GdkRGBA`/`GtkAllocation` 布局常量、UTF-8/C 字符串与原生内存辅助，无 `extern`，可 `tessc test`；
  - `src/gtk/win.tess` / `src/gtk/posix.tess` — 平台后端（GTK3 C 库 DLL/SO 的 `extern "库名" fn` 声明），公开签名与语义完全一致。
- 测试：`tests/gtk_logic_test.tess`（7 组纯逻辑断言，已在本机 Windows 通过）、`tests/gtk_backend_test.tess`（封装层+后端，需 GTK3 运行库）、`tests/gtk_plugin_smoke.tess`（插件导出层冒烟，覆盖全部 87 个导出）。
- 后端库边界：Windows 绑定 `libgtk-3-0.dll` / `libgobject-2.0-0.dll` / `libglib-2.0-0.dll`；Linux 绑定 `libgtk-3.so.0` / `libgobject-2.0.so.0` / `libglib-2.0.so.0`。运行期 DLL/SO 需在系统加载器搜索路径中（Windows PATH / Linux `LD_LIBRARY_PATH` 或系统目录）。
- 已验证：`tessc fmt --check` 通过；`tessc check` 通过；`tessc test tests/gtk_logic_test.tess` 通过（7/7）；`build.ps1` 产出 `dist/tess.gtk.0.1.0.tlb`（win/posix 双后端均可编译）；`examples/build.ps1` 产出可执行文件。**未验证**：`gtk_backend_test` / `gtk_plugin_smoke` 的运行时路径（本机缺 GTK3 运行库，`tessc run` 在加载阶段以非零退出码失败），需在装有 GTK3 的宿主上运行。
- 示例：`examples/` 单入口 `src/main.tess` 无命令行、无控制台输出，只打开一个示例 GTK 窗口；Windows 产物由 `examples/build.ps1` 改写 PE Subsystem 为 2（GUI），双击即显示窗口、不弹控制台。
- 事件模型（重要）：Tess 无法向 GTK 传函数指针，故**不注册信号回调**，事件走 `gtk_main_iteration_do` 轮询 + 控件状态查询（`checkbox_active` / `entry_text` 可轮询）；按钮点击、绘图区回调不在能力范围内。

## Important constraints

- 分层单向无环：纯逻辑层（无 `extern`，可 `tessc test`） ← 句柄/控制块层 ← 封装层 ← 插件根导出层；平台后端只依赖纯逻辑层。
- `extern fn` / `extern "库名" fn` 只能声明在顶层、只能在 `unsafe { ... }` 内调用；参数仅 `Int` / `Float64`，返回仅 `Int` / `Float64` / `Unit`，**不支持变参、`String`、指针、结构体、回调、泛型**。
- GTK FFI 关键约束：
  - C 字符串（`const char*` / `char*`）需在 `unsafe` 块用内存内建（`ptr_from_int`/`ptr_add`/`load_*`/`store_*`/`memcpy`/`memset`）分配并写入 UTF-8 + NUL 结尾，再把指针作为 `Int` 传入；调用返回的 C 字符串用 `memcpy` 拷回为 Tess `String`。
  - 指针/句柄（`GtkWidget*`、`GtkApplication*` 等）一律以 `Int` 表示并在导出层包装为不透明句柄（如 `Int` 句柄 + 类型/有效性校验）。
  - **变参函数（如 `gtk_label_new_with_mnemonic` 之外的 printf 类）禁止声明**；GTK 的宏（`g_signal_connect`、`gtk_box_pack_start` 等）需改用其对应的非宏 C 函数（`g_signal_connect_data`、`gtk_box_pack_start` 本身是函数）并按签名可行者才声明。
  - **回调/信号函数指针不可传 Tess 函数**；事件处理采用非回调路线（如 `gtk_main_iteration_do` 轮询 + 控件状态查询），或仅接受由原生库地址解析得到的既有 C 回调（经 `GetProcAddress` / 类似方式得到的 `Int`）。
  - 结构体（`GtkWidget` 布局、`GdkRGBA`、`GtkAllocation` 等）不可按值传递：需按布局常量在 `unsafe` 中手工构造缓冲区，布局常量放纯逻辑层并单测。
  - 第三方库名不能为空、`.`/`..`、路径分隔符或冒号；同一符号不能绑定到多个不同库名。
- 插件导出层（根模块 `pub fn`）只允许 FFI 安全类型：`&String`、`&[UInt8]`、`String`、`[UInt8]`、`Int`、`Bool`、`Unit`、`Result<String|Int|Unit|Bool, Error>`；`Result<[UInt8], Error>` 与结构体/枚举不可导出；`&String`/`&[UInt8]` 先复制为本地值再下传；参数名不得与函数名相同。
- 根模块 `pub fn` 集合必须与 `tess.toml` 的 `[lib.exports]` 一一对应；插件根导出层冒烟测试（`tessc run`）必须覆盖全部导出。
- Tess 语法/类型坑点：语句必须以 `;` 结尾；条件必须加括号；函数必须有显式 `return`；空块 `{ }` 非法；`where` 是保留字；无 `format!`（用 `format(...)`）；无隐式类型转换；`&T` 只能借用局部变量；无函数指针/闭包；跨模块 `pub const` 直接参与二元比较可能触发 MIR `E4008`，先绑定带类型局部变量；避免两个编译期常量做二元运算。
- 平台后端双实现：`win.tess` 为默认后端，POSIX 构建时在系统临时目录用 `posix.tess` 覆盖 `win.tess` 并替换平台字面量；仓库不维护重复副本，暂存目录不得写入仓库。
- `tessc check` 在 `tess.toml` 引用尚未生成的 `.tlb` 时会报 `E9007`，先构建或使用暂存清单校验；`tessc build`/`run` 只接受单个文件，`check`/`test`/`fmt`/`doc` 接受文件或目录。
- 不得修改 `doc/` 下既有文档；新增规范或约束变更时同步更新 `doc/Tess项目规范.md`、`README.md`、`CLAUDE.md` 保持三处一致。
- Git：除非用户明确要求，不自行创建分支、不自动提交/推送；`.orbit/mcp.json` / `.mcp.json`（含 EAZY.RAG 鉴权令牌）与 `.claude/settings.*.json` 绝不提交；构建产物（`dist/`、`output/`、`examples/libs/*.tlb`、`*.exe`）不入库。

## Commands

以下命令按 `doc/Tess项目规范.md` 约定执行（`<name>` = `gtk`）：

```bash
tessc fmt src/gtk tests examples/src
tessc check --diagnostics=json src/gtk tests examples/src
tessc test --format=json tests/gtk_logic_test.tess   # 纯逻辑层，无 GTK 依赖
tessc test --format=json tests/gtk_backend_test.tess # 需 GTK3 运行库与显示服务
powershell -File build.ps1                       # 构建 dist/tess.gtk.<version>.tlb
powershell -File build.ps1 -Platform posix       # 校验 POSIX 后端可编译（在 Linux 宿主实测）
tessc run tests/gtk_plugin_smoke.tess            # 插件冒烟（需 GTK3）→ gtk plugin smoke: ok
powershell -File build.ps1 -OutputDir examples/libs && powershell -File examples/build.ps1
examples/dist/tess_gtk_examples.exe              # 示例端到端（需 GTK3）：双击等价，直接显示 GTK 窗口（无控制台、无命令行）
tessc fmt --check src/gtk tests examples/src
```

- 退出码：`0` 成功；`1` 编译错误 / 测试失败；`2` 参数、IO 或工具链错误。
- 诊断按稳定错误码（`E1xxx`–`E9xxx`、`R1xxx`）修复，不靠猜测。
- **GTK3 运行库是运行时依赖**：`gtk_backend_test` 与 `gtk_plugin_smoke` 链接 GTK3 的 DLL/SO，
  缺少时在加载阶段以非零退出码失败（无法降级）；把 GTK3 目录加入 Windows `PATH`
  （如 MSYS2 `mingw64/bin`）或 Linux `LD_LIBRARY_PATH` 后重跑。`gtk_logic_test` 不依赖 GTK3。
- `tessc check` 在 `tess.toml` 引用未生成的 `.tlb` 时报 `E9007`：先 `build.ps1`，或用
  ── 暂存清单（去掉 `[plugins.*]`）配合 `--manifest` 校验。

## Layout and conventions

目标目录布局（遵循 `doc/Tess项目规范.md` §1.1）：

```text
<repo>/
├── VERSION                 # 0.1.0（与 tess.toml [package].version 一致）
├── tess.toml               # L2 插件清单（[lib.exports] 与根模块 pub fn 一一对应）
├── build.ps1               # 打包脚本，产出 dist/tess.gtk.<version>.tlb（UTF-8 无 BOM）
├── README.md               # 项目说明、构建、宿主接入、完整导出 API 表
├── CLAUDE.md
├── LICENSE
├── .gitignore
├── doc/                    # 开发手册与项目规范（既有，不修改）
├── src/gtk/
│   ├── tess.gtk.tess       # 插件根模块与扁平导出层
│   ├── gtk.tess            # 纯逻辑层（常量、错误消息、C 字符串/缓冲区辅助）
│   ├── *.tess              # 封装层（按职责拆分：app / window / widget / draw ...）
│   ├── win.tess            # Windows 后端（GTK3 DLL）
│   └── posix.tess          # POSIX 后端（GTK3 SO，签名一致）
├── tests/                  # gtk_logic_test / gtk_backend_test / gtk_plugin_smoke
├── examples/               # 独立示例工程（tess.toml/build.ps1/README.md/src/main.tess/libs/dist）
├── dist/  output/  libs/   # 构建产物与依赖 .tlb（按 .gitignore 处理）
└── .agents/                # EAZY.RAG 协作技能（不改）
```

命名与元数据约定：

| 项目 | 约定 | 示例 |
| --- | --- | --- |
| 包名 `[package].name` | `tess_<name>` | `tess_gtk` |
| 插件别名 `[plugins.<alias>]` | `tess_<name>` | `tess_gtk` |
| 产物文件名 | `tess.<name>.<version>.tlb` | `tess.gtk.0.1.0.tlb` |
| 导出符号 | `tess_<name>_<fn>` | `tess_gtk_<fn>` |
| 根模块元数据 | `package_name()` / `package_version()` / `package_platform()` | `tess.gtk` / `0.1.0` / `win-x64` |
| 错误消息 | `{kind}: {detail}` 前缀，与 `is_<kind>` 判定一致 | — |
| 测试辅助函数 | `expect_*` / `expect_err_*` | — |
