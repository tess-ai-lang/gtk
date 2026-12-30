# Tess.Gtk 示例项目

基于 Tess.Gtk L2 插件（`plugin::tess_gtk`）的独立示例项目，拥有独立的 `tess.toml` 清单与单入口
源码 `src/main.tess`（单入口 + 子命令切换案例）。

| 子命令 | 说明 |
| --- | --- |
| `info` | 打印包名/版本/平台、宿主平台标签与 GTK 是否可用 |
| `demo` | 自动自检：初始化 GTK → 创建窗口与各类控件 → 读写属性 → 颜色设置 → 一轮事件循环 → 关闭窗口；成功打印 `gtk: ok` |
| `window [title]` | 打开一个标准窗口（标签、输入框、复选框、按钮），由宿主循环轮询事件直到窗口关闭 |
| `messagebox` | 弹出模态消息对话框，人工确认后返回响应码 |

> 事件模型：Tess 无法把函数指针传给 GTK，所以窗口打开后由宿主自行轮询 `iterate(false)` 并读取
> 控件状态（复选框中选、输入框文本可轮询）。按钮点击 / 自定义绘制不属于本插件能力范围。

## 项目结构

```text
examples/
  tess.toml           独立项目清单（[package]/[build]/[plugins.tess_gtk]）
  build.ps1           构建脚本：校验清单引用的 .tlb 后编译为独立可执行文件
  src/main.tess       单入口示例宿主（子命令：info / demo / window / messagebox）
  README.md           本说明
  libs/               插件 .tlb（由仓库根 build.ps1 -OutputDir examples/libs 生成，不纳入 Git）
  dist/               构建产物目录（不纳入 Git）
```

## 准备 `.tlb`

`tess.toml` 中 `[plugins.tess_gtk]` 引用 `libs/tess.gtk.0.1.0.tlb`（tessc 要求 `tlb` 路径相对清单目录
且不得含 `..`）。在仓库根目录执行打包脚本，把产物直接输出到 `examples/libs/`：

```powershell
# Windows 宿主（win-x64 后端）
powershell -File build.ps1 -OutputDir examples/libs
```

> 产物需与宿主平台一致（Linux 宿主请用 `-Platform posix`）。

## 构建可执行文件

`build.ps1` 读取本目录 `tess.toml`（`[package].name` 作为产物名、`[plugins.tess_gtk].tlb` 作为插件库），
校验 `.tlb` 与 `src/main.tess` 存在后以 static 插件模式调用 `tessc build` 产出独立可执行文件：

```powershell
# 默认输出到 examples/dist/tess_gtk_examples.exe（非 Windows 宿主无 .exe 后缀）
powershell -File examples/build.ps1

# 自定义输出目录（相对 examples/ 或绝对路径）
powershell -File examples/build.ps1 -OutputDir dist
```

失败即报错：`tessc` 缺失、清单/源码/`.tlb` 缺失、构建非零退出或未产出可执行文件均直接退出。

Windows 上构建成功后，脚本会把 PE32+ 可选头的 Subsystem 字段改写为 `2`（`IMAGE_SUBSYSTEM_WINDOWS_GUI`），
使双击（无参数）启动时只显示窗口、不弹出控制台窗口；`info` / `demo` 等子命令仍可在终端或
`tessc run` 下使用（GUI 子系统下双击无控制台，控制台输出不可见属预期）。

> PowerShell 注意：GUI 子系统程序在 PowerShell 5.1 / 7 下不会同步等待，直接
> `& examples/dist/tess_gtk_examples.exe demo` 会立即返回。需要脚本化校验时请用
> `cmd /c`、Git Bash，或 `Start-Process -Wait -PassThru -RedirectStandardOutput <file>`；
> `tessc run src/main.tess -- demo` 不受影响。

## 运行

```powershell
examples/dist/tess_gtk_examples.exe            # 无参数：打开窗口（同 window）
examples/dist/tess_gtk_examples.exe info
examples/dist/tess_gtk_examples.exe demo       # 自检，末尾打印 gtk: ok
examples/dist/tess_gtk_examples.exe window "我的窗口"
examples/dist/tess_gtk_examples.exe messagebox
```

或通过 `tessc run`（在 examples 目录下）：

```bash
tessc run src/main.tess -- info
tessc run src/main.tess -- demo
tessc run src/main.tess -- window
tessc run src/main.tess -- messagebox
```

## 预期输出

`demo` 子命令在成功时打印：

```text
event loop: running
gtk: ok
```

`info` 子命令在 GTK 可用时打印：

```text
tess.gtk 0.1.0 (win-x64) host=windows
gtk: available
```

GTK3 运行库缺失时 `info` 输出 `gtk: unavailable (gtk error: gtk_init_check failed)`，
`demo` / `window` / `messagebox` 会因 `init()` 返回错误而以非零退出码结束。

## 检查与格式化

```bash
tessc fmt src/main.tess
tessc check --diagnostics=json src/main.tess
tessc fmt --check src/main.tess
```
