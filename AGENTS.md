# AGENTS.md

ZTools 插件（uTools 兼容）：读取 OpenIDEA 的 `recent.json`，聚合最近项目，支持模糊搜索与一键打开。纯 preload + CommonJS，无构建/打包/测试/lint 配置；列表 UI 由宿主渲染，仓库内没有 HTML/CSS/DOM 代码。

上游参考实现：https://github.com/l0ng-ai/openidea
（`crates/ide-workspace/src/recent.rs`、`crates/ide-cli/src/{args,install}.rs`、`src-tauri/src/cli.rs`）

## 命令

- `npm install`：唯一环境准备（仅类型提示，运行时无第三方依赖）。
- 验证：ZTools 开发模式导入本目录实测；`window.ztools.isDev()` 时进入插件自动打开 devTools。

## 结构

- `preload.js`：入口，`window.exports`（列表模式）
- `service/features.js`：enter/search/select，列表组装、搜索、时间格式化
- `service/init_service.js`：读取并归一 `recent.json`（去重、排序、缺失判定）
- `utils/launcher.js`：定位 OpenIDEA（macOS .app / Windows exe + wrapper + PATH）并调用 CLI
- `utils/project_path.js`：远程路径判定、缺失判定、从 `.git/HEAD` 读取实时分支

## 关键词匹配规则（ZTools 源码确认）

- 指令名与输入都会经过 `normalizeSearchText`：`toLowerCase()` + 全角 ASCII 转半角 + 空白归一，因此**关键词不区分大小写**（`openidea` / `OPENIDEA` / `ＯＩ` 都能命中）。
- 文本指令按"完整触发词"校验：输入以指令名开头，且紧随其后的字符不能是字母或数字（中文除外），所以 `oo` 能触发，`oox` 不会误触发。
- 当前关键词：`OpenIDEA`、`OI`、`OID`、`oo`。

## 平台关键事实

- 配置目录名就是 bundle id `ai.l0ng.openidea`（Tauri 的 `app_config_dir` 规则）；用 `ztools.getPath("appData")` 拼路径，macOS 与 Windows 通用。
- `recent.json` 最多保留 30 条**未分组**项目，分组项目不受该上限约束（仍然在 `recent.json` 内）。`recent-groups.json` 只提供归属关系，插件用它加 `[组名]` 标签、参与搜索，不改变排序、不新增项目。
- 分组归一与官方 `normalize` 一致：组名去空白、空名/重名丢弃、每个路径只归属第一个组；组内路径不在 `recent.json` 的忽略；`expanded`（IDE 折叠状态）不生效，避免项目从插件里消失。
- `missing` 口径与官方 `is_missing` 一致：只有「绝对路径 + 本地 + 目录不存在」才算缺失；`ssh://`、`wsl://`、`devcontainer://` 等远程路径与 `\\\\wsl$\\` / `\\\\wsl.localhost\\` 共享目录永不算缺失，相对路径也不算。
- `branch` 字段是上次打开时持久化的，可能过期；官方展示前会用 `with_live_branches` 从 `.git/HEAD` 刷新，本插件同样实时读取：`refs/heads/*` 取分支名，detached HEAD 取 7 位短提交，worktree 走 `.git` 文件里的 `gitdir:`。
- macOS 启动走 `OpenIDEA.app/Contents/Resources/bin/openidea <path>`（脚本内部 `exec MacOS/openidea --cli`），复用已运行实例；CLI 缺失时退回 `open -a`。
- Windows 主程序是 `openidea.exe`（`mainBinaryName`）；「安装 openidea 命令」会写 `%LOCALAPPDATA%\\OpenIDEA\\bin\\openidea.cmd` 包装脚本，内容形如 `"<exe>" --cli %*`。插件优先解析 wrapper 里的 exe 直接执行，解析失败才用 `cmd.exe /d /s /c` 跑 wrapper。
- `--cli` 必须是第一个参数（CLI 用它识别命令行模式）。
- CLI 的 `target()` 要求路径 `exists()`，缺失目录与远程路径会在插件侧提前拦截并提示，不交给 CLI 报英文错误。
- 启动不经 shell（`execFile` 参数数组）：路径含空格无需转义，`~` 也不会展开。

## 约定

- 注释与 UI 文案用中文，注释解释"为什么"。
- 仅 `preload.js` 保留生命周期日志；其余模块不打调试日志。
- 运行时无第三方依赖，`package.json` 只保留 devDependencies。
