# Tess.Gtk 示例项目

基于 Tess.Gtk L2 插件（`plugin::tess_gtk`）的独立示例项目，拥有独立的 `tess.toml` 清单与单入口
源码 `src/main.tess`。

**示例不带命令行入口**：源码不做参数解析、不输出控制台文本；Windows 构建产物为 GUI 子系统
（PE Subsystem = 2），双击即可看到 GTK 窗口，不弹出控制台窗口。窗口关闭即进程退出。

示例窗口内容：标签、输入框（占位提示）、复选框、按钮、多行文本框、绘图区，并演示文字色与
背景色设置。

> 事件模型：Tess 无法把函数指针传给 GTK，所以窗口打开后由宿主自行轮询 `iterate(false)`
> 并读取控件状态（复选框中选、输入框文本可轮询）。按钮点击 / 自定义绘制不属于本插件能力范围。

## 项目结构

```text
examples/
  tess.toml           独立项目清单（[package]/[build]/[plugins.tess_gtk]）
  build.ps1           构建脚本：校验清单引用的 .tlb 后编译为独立可执行文件
  src/main.tess       单入口示例宿主（只打开示例窗口，无命令行分支）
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
使双击启动时只显示窗口、不弹出控制台窗口（源码本身也不输出控制台文本，因此无「双击看不到输出」的困扰）。

## 运行

```powershell
examples/dist/tess_gtk_examples.exe    # 双击等价：直接显示示例 GTK 窗口，关闭窗口后退出
```

需要 GTK3 运行库在系统加载器搜索路径中（Windows 把其目录加入 `PATH` 或与 exe 同目录；Linux 用
`LD_LIBRARY_PATH` 或系统目录）。缺少运行库时进程会立即失败退出、窗口不显示。

也可以在 `examples/` 目录下用 `tessc run src/main.tess` 直接运行（需已准备好 `libs/*.tlb`）。

## 检查与格式化

```bash
tessc fmt examples/src
tessc fmt --check examples/src
tessc check --diagnostics=json examples/src
```
