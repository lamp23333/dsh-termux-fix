![简体中文](https://lamp23333.github.io/badge/zh-hans_on.svg)
[![繁體中文](https://lamp23333.github.io/badge/zh-hant_off.svg)](./README.zh-hant.md)
[![English](https://lamp23333.github.io/badge/en_off.svg)](./README.md)
[![日本語](https://lamp23333.github.io/badge/ja_off.svg)](./README.ja.md)

<!-- https://img.shields.io/badge/简体中文-555555?style=for-the-badge -->
<!-- https://img.shields.io/badge/繁體中文-AAAAAA?style=for-the-badge -->
<!-- https://img.shields.io/badge/English-AAAAAA?style=for-the-badge -->
<!-- https://img.shields.io/badge/日本語-AAAAAA?style=for-the-badge -->

# dsh-termux-fix

[![license](./badge/license.svg)](./LICENSE)
[![dsh](./badge/dsh.svg)](https://www.deepseek.com/harness)
[![website](./badge/website.svg)](https://lamp23333.github.io/dshtermux)
[![android](./badge/android.svg)](https://developer.android.google.cn/about)

<!-- https://img.shields.io/badge/License-MIT-A31F34?style=flat-square -->
<!-- https://img.shields.io/badge/Made_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white -->
<!-- https://img.shields.io/badge/Official_Website-555555?style=flat-square -->
<!-- https://img.shields.io/badge/Powered_by-Android-3DDC84?style=flat-square&logo=android&logoColor=white -->

**一键补丁脚本**，让 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 在 Android Termux 环境正常运行。

> [!NOTE]
> 注意：本项目开发的仅为可在 Termux 上运行的脚本文件，不是 DeepSeek Harness 插件。

`如果你喜欢这个项目，记得点个 Star 喵！`

## 为什么需要它

在 Android 设备上使用 Termux 部署 DeepSeek Harness 会遇到一系列问题。

## 快速开始

### 前置条件

- Android 手机 + [Termux](https://termux.dev/)。
- 设备可用空间建议预留 1.5 GB 以上（`node-pty` 与 `flock` 要现场编译；空间不足只警告，不会中止）。
- Node.js 版本需满足 DeepSeek Harness 的要求：v0.3.0 及以上版本要求 Node.js v24.22.3 及以上的 v24 版本，或 v26.13.1 及以上版本（不支持 v25.x）；脚本会在打补丁前读取它声明的 `engines.node` 并校验。
- CUA、Office / PDF 转换、PowerShell（第 17~20、23 项）需要额外组件：属可选范围，`patch` / `install` / `all` 询问时答 y 或 `patch 2` 会自动一并安装，详见「备注」。
- 可能需要使用 `termux-change-repo` 更换国内源。
- 首次安装需联网（npm registry），可能需要使用 `npm config set registry https://registry.npmmirror.com` 更换 npm 国内源，可以使用 `npm config get registry` 验证是否更改成功。

### 1. 下载并导入补丁

首先确保已在 Termux 中安装了 curl 和 unzip。

```bash
pkg install -y curl unzip
```

**方式一**：直接下载

```bash
curl -O https://raw.githubusercontent.com/lamp23333/dsh-termux-fix/main/apply-dsh-patches.sh
```

**方式二**：手动下载导入 Termux

1. 通过下载仓库zip文件或 `apply-dsh-patches.sh` 到手机存储来获取补丁文件。
2. 在 Termux 中授权访问存储。
```bash
termux-setup-storage
```
（运行后会出现权限授权弹窗，点「允许」）

3. 导入补丁文件到 Home 目录（也就是 `~` ，即 `/data/data/com.termux/files/home` ）。

- 复制单文件导入：
```bash
cp /storage/emulated/0/[补丁所在文件夹]/apply-dsh-patches.sh ~/
```

或者

- 解压仓库zip包导入：
```bash
cd ~
unzip /storage/emulated/0/[仓库zip包所在文件夹]/dsh-termux-fix-main.zip

# 解压后文件在 ~/dsh-termux-fix-main/apply-dsh-patches.sh

# 移动到 Termux Home 目录
cp ~/dsh-termux-fix-main/apply-dsh-patches.sh ~/
```

### 2. 安装 DeepSeek Harness

> 首次安装时，可使用一步到位的懒人指令：
>
> ```bash
> bash ~/apply-dsh-patches.sh all
> ```

> 也可以分段进行。
>
> 先安装环境依赖、前置补丁和 DeepSeek Harness：
> ```bash
> bash ~/apply-dsh-patches.sh install
> ```
> 接着看一眼当前状态：
> ```bash
> bash ~/apply-dsh-patches.sh status
> ```
> 确认为“阶段 2/3”。
>
> 最后补齐后续补丁：
> ```bash
> bash ~/apply-dsh-patches.sh patch
> ```

### 3. 启动 DeepSeek Harness

```bash
cd ~/workspace   # 建议在专门目录启动
dsh web
```

### 4. 更新 DeepSeek Harness

更新方式与安装同理，但不要忘了再次安装补丁固化哦～

### 备注

补丁中使用 pkg install 安装的包：
```
运行期：node nodejs bash proot sed grep tar gzip diffutils findutils coreutils
编译期：clang make python pkg-config（缺 `ld` 时另会补装 binutils）
```

以下组件属于可选范围：`patch` / `install` / `all` 问「是否同时安装可选依赖？」时答 y 就会自动装（也可单独 `patch 2`）；不装也不影响运行。

- Android CUA（第 17、18 项）：`android-tools`（adb），设备需在手机上点一次「允许 USB 调试」；输入非 ASCII 文本还要 ADBKeyboard 输入法（`com.android.adbkeyboard/.AdbIME`，脚本运行时从上游 senzhk/ADBKeyBoard 下载并经 adb 安装、只启用不设默认）。
- 工作区搜索（第 19 项）：`ripgrep`，提供 `$PREFIX/bin/rg`。
- Office / PDF（第 20 项）：`poppler`、Python Office 包（pypdf / python-docx / openpyxl / python-pptx），以及 `libreoffice-kit-wasm@0.2.4`（解包约 146M，放 dsh 的 node_modules）。
- PowerShell（第 23 项）：`dotnet-runtime-8.0` + PowerShell 7.4.22（NuGet）+ 自编 `libpsl-native.so` + `$PREFIX/bin/pwsh`；装完默认不启用 —— PowerShell 是官方 Windows 专属默认，其它平台（含 Android）一律默认 bash，要切换需自行对调 dsh 里 32 处 `process.platform` 门控。

## 备份与还原

> [!IMPORTANT]
> 本节讲述的是**全量数据备份**；打补丁产生的快照备份另存于 `~/dsh-patch-backups/` 文件夹中，用 `restore` 命令回滚。

> 以下为简易备份流程，详细备份用法请见 `help` 或 `backup --list`

### 1. 备份

```bash
bash ~/apply-dsh-patches.sh backup --all
```

产物在 `~/dsh-backups/[YYYYmmdd-HHMMSS]/` 文件夹中，包含如下文件：
```
sessions.tar.gz    # 会话与附件
settings.tar.gz    # 设置与身份（含 .credentials.yaml）
patches.tar.gz     # 补丁产物
workspace.tar.gz   # 工作区
plugins.tar.gz     # 插件依赖与插件状态
MANIFEST.txt       # 时间、版本、数据根、范围、还原方式
```

### 2. 还原

- 单文件还原：
```bash
tar -xzf ~/dsh-backups/[YYYYmmdd-HHMMSS]/<name>.tar.gz -C ~
```

- 全部还原：
```bash
for f in ~/dsh-backups/[YYYYmmdd-HHMMSS]/*.tar.gz; do tar -xzf "$f" -C ~; done
```

尖括号中为自填内容。

> [!WARNING]
> `settings.tar.gz` 含登录凭据等隐私信息，不要传播给他人！

## 卸载

> 以下为简易卸载流程，详细卸载用法请见 `help` 或 `uninstall --list`

### 1. 卸载前确认删除范围，不执行

```bash
bash ~/apply-dsh-patches.sh uninstall
```

### 2. 执行卸载

按范围列表中的编号选择卸载范围。

- 可单选编号：
```bash
bash ~/apply-dsh-patches.sh uninstall 2
```

- 也可以多选编号：
```bash
bash ~/apply-dsh-patches.sh uninstall 1 3
```

- 或者抹除 DSH 及补丁的全部数据：
```bash
bash ~/apply-dsh-patches.sh uninstall --all
```

> [!WARNING]
> 数据无价，卸载请谨慎操作！

### 备注

卸载程序不会动：`node` / `npm` / `pnpm` 等 pkg 依赖、npm 缓存（`~/.npm/_cacache`、`~/.local/share/pnpm/store`）、`~/.agents`、`~/node_modules`、`~/workspace`、`~/package.json`，以及备份与缓存目录（`~/dsh-backups`、`~/dsh-patch-backups`、`~/sharp-wasm`、`~/dsh-install-logs`）。有删除需求请自行删除。

## 命令

不带参数 = 打印使用说明（`help`）。

| 命令 | 作用 |
| --- | --- |
| `status` | 显示环境状态 |
| `doctor` | 显示环境状态详细报告 |
| `patch` | 安装补丁（可带 1/2；不带参数会问是否装可选依赖） |
| `install` | 仅安装 DeepSeek Harness |
| `all` | 安装 DeepSeek Harness 与补丁 |
| `channels` | 查询 DeepSeek Harness 最新版本 |
| `backup` | 备份数据 |
| `restore` | 回滚到某个补丁快照 |
| `uninstall` | 卸载 DeepSeek Harness 与补丁 |
| `help` | 显示使用说明 |

## 补丁明细

| # | 文件 / 修改 | 解决的原始问题 |
|---|-------------|---------------|
| 1 | `~/.gyp/include.gypi` | node-pty 编译报 `android_ndk_path` 未定义，DeepSeek Harness 装不上 |
| 2 | `~/.npmrc` | npm 默认源下载慢/失败（切 npmmirror） |
| 3 | `~/.bashrc` | `dsh` 命令找不到（PATH 补 `~/bin`） |
| 4 | `~/dsh-link-fix.js` | f2fs 文件系统禁硬链接，会话保存报 `EACCES` |
| 5 | `~/bin/dsh` | HMR 插件崩溃（需 `--expose-internals`）+ 权限模式（`DSH_PERMISSION_MODE`，默认 `danger-full-access`） |
| 6 | `~/bin/bwrap-proot` | 沙箱后端缺失（bwrap 不可用，转 proot） |
| 7 | `~/.dsh/profiles/web/cordis.patch.yml`（数据根，遵循 `$DSH_HOME`） | 沙箱 runnerCommand 注入 |
| 8 | `dsh-subprocess-local`（动态定位） | 终端检查崩溃（平台检测拒绝 Android） |
| 9 | `dsh-terminal-bash`（动态定位） | PTY 启动失败（shellPath 默认 `/bin/bash`） |
| 10 | `node_modules/@img/sharp-wasm32` | sharp 无 android-arm64 原生二进制，启动报加载失败（attachment-local） |
| 11 | `auth-token`（动态定位） | `dsh web` 自动打开浏览器后停在 authentication required |
| 12 | `node-addon-require-builtin`（JS 兜底）+ `dsh-experimental-inspector`（兼容修补） | 官方无 android-arm64 原生产物，DeepSeek Harness 启动报 `No usable native binding found`；启用开发者工具报 `Cannot find module 'internal/modules/esm/loader'` 或 `globalThis.fetch is an accessor and cannot be observed safely` |
| 13 | `@deepseek-ai/node-addon-system`（本地编译） | `flock` 无 android-arm64 预编译产物，Agent 每轮运行报 `flock is not supported on android-arm64` |
| 14 | `dsh-attachment-local`（动态定位） | 附件目录 fsync 越权，一贴图就报 `prompt rejected (session/agent-busy)` |
| 15 | `dsh-attachment-local`（动态定位） | Android 的 f2fs 不允许硬链接，保存附件时 `link()` 报 `EACCES`，一贴图就报 `Unable to persist attachment.` |
| 16 | `dsh-client-connection`（动态定位） | Android 上 `dsh web` 自动打开浏览器时，Chrome 给顶层导航带 `Sec-Fetch-Site: cross-site`，登录后被 403 `forbidden` 挡住 |
| 17 | `dsh-web-app/cua.patch.yml` | CUA 的组合被平台表达式锁在 macOS / Windows，Android 上没有任何入口；改成 Android 也启用并挂上 cua-android |
| 18 | `@deepseek-ai/dsh-cua-android`（自建 Provider） | 官方 CUA 在 Android 上没有 Provider，读不了屏也点不了（通过 `installCua` 接口接入，ADB 驱动） |
| 19 | `@vscode/ripgrep`（动态定位） | `@vscode/ripgrep` 找不到 `android-arm64` 平台包，`glob` / `grep` 与工作区搜索不可用（改用 Termux 的 `rg`，需 `pkg install ripgrep`） |
| 20 | `dsh-office-kit`（配置） | Android 没有原生 LibreOffice 引擎；不改字体目录时转 PDF / 预览会报 `No usable fonts`（改用 WASM 引擎 + `/system/fonts`） |
| 21 | `dsh-experimental-voice-input-bundle`（配置） | Android 没有 sherpa-onnx 平台包，本地 SenseVoice 加载即报错；Android 上禁用本地 Provider，保留在线 ASR |
| 22 | `~/.dsh/profiles/web/cordis.patch.yml`（配置） | `ui-sidebar-browser` 是 Desktop 专属（web 默认禁用）；官方说明 web 可 opt-in，改为启用 |
| 23 | `pwsh`（检查，不改文件） | PowerShell 是 Windows 默认 shell（`platform !== 'win32'` 门控）；可选范围会装 pwsh，但默认仍 bash（与 bash 共用 ctx.shell，只能二选一） |

- 第 1、2 项是安装 DeepSeek Harness 前补丁。`install` 的环境准备阶段就会写 `~/.gyp/include.gypi` 与 `~/.npmrc`，否则 `node-pty` 编不过、npm 也拉不动包。
- 第 3~23 项是安装 DeepSeek Harness 后补丁。其中第 3、8、9、11、12、13、14、15、16、17、19、20、21、22 项是对已有文件的修改补丁。
- 改动前的原件集中备份到 `~/dsh-patch-backups/[YYYYmmdd-HHMMSS]/`（`lib/` 对应 DeepSeek Harness 包内、`home/` 对应 Home 目录、`abs/` 对应其它绝对路径），同一份快照内同一文件只留最早一份，快照里附 `MANIFEST.txt`（时间、DeepSeek Harness 版本、来源路径、大小、sha256）。

## 脚本特性

- **幂等**：可重复运行，已打补丁自动跳过，不会重复改。
- **自动备份**：打补丁前把原件集中备份到 `~/dsh-patch-backups/[YYYYmmdd-HHMMSS]/`，同一份快照内同一文件只留最早一份；`restore [YYYYmmdd-HHMMSS]` 整份回滚，加 `--only=[文本]` 只回滚相对路径包含该文本的文件（例：`--only=index.js`），回滚前还会先把当前文件另存一份（可再回滚）。没改动任何文件时不会留下空快照。
- **抗拆包**：包级补丁按「代码特征字符串」定位目标文件，不写死 `lib/index.js`。DeepSeek Harness 会把代码拆进 `lib/runner-launch-<hash>.js` 这类哈希命名文件（hash 每次发版都变），写死路径必然失效。
- **包缺失不误报**：对应包未安装时输出 `[SKIP]`，不计入失败项。
- **自检**：跑完输出 `[OK]/[FAIL]` 清单，所有项全部通过才算成功（依赖缺失的项显示 `[SKIP]` 且不计入）；sed 类修改会再 grep 复核，不符预期直接报 `[FAIL]`。
- **安装过程不碰敏感信息**：安装与打补丁都不会更改 API Key、会话历史和凭据文件。而备份与卸载是例外：使用备份命令 `backup 2` 会把 `.credentials.yaml` 打进 `settings.tar.gz`，使用卸载命令 `uninstall 5` 会删掉 `.credentials.yaml`，使用卸载命令 `uninstall 7` 会删掉 `sessions` / `attachments` / `storages`。
- **本地编译原生扩展**：`flock` 在 Termux 现场用 `clang` 编译（只需随 `nodejs` 包提供的 `node_api.h`），不依赖 node-gyp，也不需要联网下载预编译产物。
- **路径自适应**：`PREFIX` / `HOME` 先校验再采用（非空、绝对路径、形如 `.../com.termux/files/usr`、`$PREFIX/bin/bash` 真实可执行），任一不满足就回退官方默认路径；生成的 wrapper 与 `cordis.patch.yml` 也按实际路径注入。
- **非 Termux 可诊断**：不在 Termux 里跑时，`help` / `status` / `doctor` / `channels` 照常可用，写文件类命令会直接报错退出。
- **范围显式、无默认**：`backup` / `uninstall` 的每个范围彼此平等，不带参数只列范围；`--yes` 也不能跳过数据销毁确认（删会话数据必须手输 `PURGE`）。
- **跟随官方数据根**：`status`、补丁 7、`backup`、`uninstall` 统一按 `${DSH_HOME:-~/.dsh}` 解析，不硬编码 `~/.dsh`。
- **可选依赖单独成范围**：第 17~20、23 项的配套组件（adb / ADBKeyboard / ripgrep / poppler / Python Office 包 / WASM 引擎 / pwsh）归在「可选」里，`patch` / `install` / `all` 只问一句（默认不装），要装用 `patch 2`；不装也能正常用必选功能。

## 原理简述

DSH 底层为 Linux 桌面设计，在 Android 上主要有七类水土不服：

1. **文件系统**：Android 的 f2fs 拒绝 `link()`（返回 `EACCES`），而保存附件的主路径正是「临时文件 --link--> 正式文件」。脚本分两层处理：preload 劫持 `fs.link` / `fs.promises.link` 给 CJS 调用点兜底（失败时退化为 `copyFile` 复制，源文件保留）；对 `dsh-attachment-local` 则直接把两处 `link()` 换成 `linkOrCopy()`，硬链接失败时用 `copyFile` 复制（补丁 15）——ESM 的 `import { link }` 拿的是内置模块原函数，preload 改不到它。
2. **沙箱**：官方 bwrap/Landlock 后端依赖 Linux 内核能力，Android 内核不提供，脚本用 proot 做路径级替代（`runnerCommand` 注入）。
3. **路径**：`/bin/bash`、`/tmp` 等 Linux 标准路径在 Termux 不存在，脚本统一改到 `$PREFIX` 真实路径；多用户或非默认安装位置下 `$PREFIX` 并不等于 `/data/data/com.termux/files/usr`，所以脚本先校验 `PREFIX` / `HOME` 再采用，校验不过才回退默认值。
4. **原生依赖**：sharp 在 android-arm64 没有官方预编译二进制，脚本改用同版本 WASM 版替代。
5. **浏览器认证**：`dsh web` 自动打开浏览器时，浏览器会把这次跳转视为来自外部应用的导航。
    - 在 v0.2.x 中，登录 cookie 带有 `SameSite=Strict`，这种外部应用发起的导航不会携带该 cookie，导致 `dsh web` 自动打开浏览器后无法完成认证；脚本把它改为 `Lax`，让浏览器在顶层导航时也带上 cookie。
    - v0.3.0 及以上版本把这段 cookie 逻辑从 `dsh-client-connection` 搬到了 `dsh-host-authentication-token`，所以脚本会同时检查这两个位置并修改。另外，v0.3.0 及以上版本还会校验请求来源：Android 通过外部 intent（例如 `am start`）打开浏览器时，Chrome 会把顶层导航标记为 `Sec-Fetch-Site: cross-site`，而且经过 303 重定向后仍然保持 `cross-site`，DeepSeek Harness 会因此返回 403 `forbidden`。脚本只放行使用 `GET` 方法的顶层导航（同时满足 `Sec-Fetch-Mode: navigate` 与 `Sec-Fetch-Dest: document`），其余跨站 fetch、WebSocket、RPC 以及非 `GET` 的导航仍然会被拦截，放行后的请求也还会继续经过 `Origin` 同源校验。
6. **原生扩展**：DeepSeek Harness 部分能力依赖 Node 原生 addon，官方只发布桌面平台预编译产物。脚本按「能否本地编译」分两条路：
    - **可编译的**（如 `node-addon-system` 的 `flock`，包内自带 `src/flock.c`）：用 `clang` 现场编译成 `system.node`，放入自建的 android-arm64 平台包并放开平台守卫——保留真原生语义，内核级文件锁可用。
    - **不可编译的**（如 `node-addon-require-builtin`，源码未公开）：用 `--expose-internals` + 纯 JS 实现替代（拿到的是同一批 Node 内部模块实例）。

7. **平台门控**：DeepSeek Harness 有不少能力按 `process.platform` 或 profile 名门控。CUA（`ui-cua` 的 `platform !== 'darwin' && !== 'win32'`）、本地 SenseVoice（运行时白名单只有 darwin / linux / win）、PowerShell（`platform !== 'win32'`）在 Android 上直接没有入口；`ui-sidebar-browser`、遥测与 `workspace-dependencies` 则按 `profileContext?.name !== 'desktop'` 只在 Electron 桌面壳启用。脚本按官方留的口子处理：能放开的平台门（CUA、侧栏浏览器）放开后**走官方契约**接入 —— 第 18 项用官方 `installCua()` 接口写一个 Android Provider（ADB 驱动），而不是另造一套手机操控插件；没有平台包可用的（SenseVoice）显式禁用，受控降级到在线 ASR；官方默认那样就那样的（PowerShell）只做可执行检查。

## 部分问题排查

- `pkg install` 报 `Unable to locate package`：`pkg update` 或 `termux-change-repo` 换源后重跑
- 卡在 `npm install`：看 `~/dsh-install-logs/install-*.log`；国内建议 `registry=https://registry.npmmirror.com`
- `status` 一直是阶段 2：看 `[3]` 里哪几项 MISS，单独重跑 `patch` 并读 `[FAIL]` 说明
- 终端面板坏了：`node-pty` 没编译成功；先 `pkg install clang make python`，再执行 `bash ~/apply-dsh-patches.sh all`（或 `install` 后再跑 `patch`）
- 贴图报 `prompt rejected (session/agent-busy)`：第 14 项没生效，检查 `dsh-attachment-local/lib/index.js` 里是否有 `dsh-android-sync-guard`
- 贴图报 `Unable to persist attachment.`：第 15 项没生效，检查同一文件里是否有 `dsh-android-link-guard`
- 报「找不到 Termux 运行环境」：你在非 Termux 里跑了写文件类命令；`status` / `help` 仍然可用
- npm 12 下 `node-pty` 重建报 `EALLOWSCRIPTS`：使用 1.6.2 及以上脚本；它会通过 `package.json` 的 `allowScripts` 重建，不再传 `npm_config_allow_scripts`
- 浏览器显示 `forbidden`（403）：第 16 项没生效；也可先把带 `?token=` 的链接手动粘贴到地址栏打开
- CUA 报 `ANDROID_DEVICE_UNAVAILABLE`：没有已授权的设备：在手机上点一次「允许 USB 调试」；或用 `adb connect 127.0.0.1:5555` 后再点一次
- CUA 输入中文报 `ANDROID_IME_UNAVAILABLE`：装 ADBKeyboard 输入法（`com.android.adbkeyboard/.AdbIME`）：`patch 2` 会从上游下载安装；只输 ASCII 时不需要
- 工作区搜索 / `glob` 报找不到 `rg`：第 19 项没生效，或没装 ripgrep（`pkg install ripgrep`）
- 文档转 PDF / 预览报 `No usable fonts`：第 20 项没生效，检查 `dsh-web-app/cordis.patch.yml` 里 office-kit 是否带 `fontDirectories: ['/system/fonts']`，并确认装了 WASM 引擎与 poppler
- 启用「开发者工具」（experimental-inspector）报 `Cannot find module 'internal/modules/esm/loader'` 或 `globalThis.fetch is an accessor and cannot be observed safely`：第 12 项没生效，重跑 `patch 1`（第 12 项已包含该插件的 worker 与 fetch 兼容修补）

## 关于本项目

- 为了兼容 Android 系统，沙箱后端用 proot 是**路径级隔离**，不是真正的内核隔离，安全性低于官方 bwrap/Landlock；proot 会忽略 `--ro-bind`，`workspace-write` 不会强制拦截 workspace 外写入，请勿把它当作强制访问边界。
- 适合在**自己的设备上跑可信任务**，不要用它执行来历不明的代码。
- 目前开发者仅在自己的设备上验证了可行性，如发现问题，可以向专业人士和人工智能求助，问题发现或解决后欢迎各位在 issue 中提出。
- 本人不是专业的开发者，有意要维护此补丁的，请通过 xingyunMC@outlook.com 和我联系。
- 本项目与 DeepSeek 官方无关，且不用于任何商业活动。
- 除简体中文以外的 README 文件均使用了 AI 翻译，可能会出现表述不准确、含义不标准等问题，欢迎在 issue 中指出。

## License

[MIT](./LICENSE)

## 备注
此 README 文件由 DeepSeek 撰写。
