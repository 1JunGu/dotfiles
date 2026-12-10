# Dotfiles (Managed by chezmoi)

跨平台个人终端与科研环境配置仓库，使用 [chezmoi](https://www.chezmoi.io/) 统一管理 **macOS / Windows / WSL2（`client`）** 与 **离线老旧 Linux x86-64 HPC（`server`）**。

> [!TIP]
> 本仓库通过 `.chezmoiroot` 将 `home/` 设为根目录；第三方插件（Tmux / Zsh）与离线 `musl`/静态二进制全部通过 `.chezmoiexternals/` 按需拉取，不直接提交进 Git，保持仓库轻量易维护。

---

## 1. 多平台生效拓扑图

初始化时 [`.chezmoi.toml.tmpl`](home/.chezmoi.toml.tmpl) 会根据操作系统与内核自动判定（或交互询问）机器角色 `system`（`client` / `server`），再结合 `.chezmoiignore.tmpl` 与模板变量分发不同配置：

```mermaid
flowchart TD
    Repo["chezmoi 仓库 (home/)"] --> Role{"判定机器角色 (.chezmoi.toml.tmpl)"}

    Role -->|"macOS (darwin)"| Mac["macOS Client (system=client)"]
    Role -->|"Linux / WSL2"| LinuxClient["Linux / WSL2 Client (system=client)"]
    Role -->|"Windows"| Win["Windows Client (system=client)"]
    Role -->|"Linux HPC (手动选 server)"| HPC["Offline HPC Server (system=server)"]

    %% Common configs
    Mac --> Common["通用层: zsh / tmux.conf / self_bin/yank"]
    LinuxClient --> Common
    HPC --> Common

    %% Client-only
    Mac --> ClientOnly["Client 专属: SSH 密钥与配置 (Bitwarden) / Atuin sync+daemon+ai / Starship docker"]
    LinuxClient --> ClientOnly
    Win --> ClientOnly

    %% OS-specific
    Mac --> MacOnly["macOS 专属: WezTerm / Homebrew 装包与系统默认脚本"]
    Win --> WinOnly["Windows 专属: WezTerm"]

    %% Externals & Offline staging
    Mac --> Externals["chezmoiexternals (仅非 Windows 的 client)"]
    LinuxClient --> Externals
    Externals --> LocalPlugins["本机插件: ~/.config/tmux/plugins & ~/.local/share/zsh/plugins"]
    Externals --> OfflineStage["~/.local/offline/ (镜像 $HOME 结构: musl CLI + man + completions + 插件)"]

    %% Sync to offline HPC
    OfflineStage -.->|"rsync / tar 同步到离线超算"| HPC

    %% HPC-only
    HPC --> ServerOnly["Server 专属: .bash_profile (清 module + exec zsh) / .config/ncl / Atuin 离线模式 / Starship 禁用 docker"]
```

---

## 2. 平台配置生效矩阵

| 配置 / 模块 | macOS (`client`) | Linux / WSL2 (`client`) | Windows (`client`) | 离线 HPC (`server`) | 控制方式 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Zsh (`dot_zshrc`, `dot_zshenv`, `dot_config/zsh/`) | ✅ | ✅ | — | ✅ | 全平台通用 |
| Tmux (`dot_config/tmux/tmux.conf`) | ✅ | ✅ | — | ✅ | 全平台通用 |
| `self_bin/yank` (OSC 52 剪贴板) | ✅ | ✅ | — | ✅ | 全平台通用 |
| Atuin (`private_config.toml.tmpl`) | ✅ sync/daemon/ai 开 | ✅ sync/daemon/ai 开 | ✅ | ✅ 离线模式（全关） | 模板 `eq .system "client"` |
| Starship (`starship.toml.tmpl`) | ✅ 含 docker | ✅ 含 docker | ✅ | ✅ 禁用 docker | 模板 `eq .system "server"` |
| SSH 配置与密钥 (`private_dot_ssh/`) | ✅ (Bitwarden) | ✅ (Bitwarden) | ✅ (Bitwarden) | 仅全局与 DKRZ 配置 | 模板 `eq .system "client"` |
| WezTerm (`dot_config/wezterm/`) | ✅ | ❌ 忽略 | ✅ | ❌ 忽略 | `.chezmoiignore.tmpl` |
| macOS 脚本 (`.chezmoiscripts/darwin/`) | ✅ | ❌ 忽略 | ❌ 忽略 | ❌ 忽略 | `.chezmoiignore.tmpl` |
| NCL 绘图资源 (`dot_config/ncl/`) | ❌ 忽略 | ❌ 忽略 | ❌ 忽略 | ✅ | `.chezmoiignore.tmpl` |
| `.bash_profile` (清 module + 切 zsh) | ❌ 忽略 | ❌ 忽略 | ❌ 忽略 | ✅ | `.chezmoiignore.tmpl` |
| 离线 musl 工具与插件 (`.chezmoiexternals/`) | ✅ 拉取到本机 & offline | ✅ 拉取到本机 & offline | ❌ 跳过 | ❌ 跳过（由 client 同步） | 模板 `client && !windows` |

---

## 3. 仓库文件架构

```text
.
├── .chezmoiroot                            # 指定源目录为 home/
└── home/
    ├── .chezmoi.toml.tmpl                  # 初始化配置：收集 user/email，判定 system (client/server)
    ├── .chezmoiignore.tmpl                 # 按 OS 与 system 角色过滤不需要部署的文件
    ├── .chezmoiexternals/                  # 外部二进制与插件声明（仅非 Windows 的 client 拉取）
    │   ├── offline_cli_tools.toml          # 10 个 Linux x86-64 musl/静态 CLI + man + zsh 补全（不含 zsh，HPC 建议源码自编译）
    │   ├── tmux_plugins.toml               # tmux-power / resurrect / continuum / tmux-thumbs
    │   └── zsh_plugins.toml                # zsh-autosuggestions / zsh-syntax-highlighting
    ├── .chezmoiscripts/
    │   └── darwin/                         # macOS 专属：Homebrew 装包与 macOS defaults 配置
    ├── dot_bash_profile                    # [仅 server] 清理默认 module，export SHELL 并 exec zsh -l
    ├── dot_zshenv                          # unsetopt GLOBAL_RCS，避免系统全局配置干扰
    ├── dot_zshrc                           # Zsh 主入口：插件加载、compinit、fzf/atuin/zoxide/starship、~/.zshrc.local
    ├── dot_config/
    │   ├── atuin/private_config.toml.tmpl  # Atuin 配置（client 开 sync/daemon/ai；server 全关）
    │   ├── ncl/                            # [仅 server] NCL 自定义色标、地图库与脚本
    │   ├── starship.toml.tmpl              # Starship 提示符（含超时控制；server 禁 docker）
    │   ├── tmux/tmux.conf                  # Tmux 主配置（prefix=`/C-a、vi 键位、真彩色、allow-passthrough）
    │   ├── wezterm/                        # [仅 macOS/Windows] WezTerm 终端配置
    │   └── zsh/
    │       ├── executable_exports.zsh      # PATH/MANPATH (typeset -U)、EDITOR=nvim、历史与 shell 选项
    │       ├── executable_aliases.zsh      # lsd / bat / nvim / lazygit / pw (yank) 别名
    │       └── executable_functions.zsh    # cls / tm / trim / ya (yazi) 等自定义函数
    ├── dot_local/self_bin/executable_yank  # 跨 SSH / Tmux 的 OSC 52 剪贴板脚本
    └── private_dot_ssh/                    # SSH config 与 ed25519 密钥模板（通过 Bitwarden CLI 渲染）
```

---

## 4. 核心机制速查与官方文档

### 4.1 `.chezmoiignore.tmpl` 的用法与原则

- 官方文档：[`.chezmoiignore` 参考](https://www.chezmoi.io/reference/special-files/chezmoiignore/) ｜ [模板语法指南](https://www.chezmoi.io/user-guide/templating/)
- **核心原则**：**需要“某平台完全不要管某个文件”时，一定要写在 `.chezmoiignore.tmpl` 里**，而不要在文件里用 `if` 渲染成空文件。
  - 原因：如果一个 `.tmpl` 文件在某平台渲染结果为空，chezmoi 默认会把目标机器上**已有的同名文件删除**；写在 `.chezmoiignore.tmpl` 里则表示“完全忽略”，不会触碰本机原有文件。
- **写法注意**：`.chezmoiignore.tmpl` 中填写的是**目标路径**（即 `$HOME` 下的真实路径，如 `.bash_profile`、`.config/ncl`），而不是源文件名（不是 `dot_bash_profile`）。
- **常用自检命令**：
  ```bash
  chezmoi ignored                                                # 查看当前机器被忽略的所有文件
  chezmoi managed                                                # 查看当前机器受 chezmoi 管理的所有文件
  chezmoi execute-template --override-data '{"system":"server"}' < home/.chezmoiignore.tmpl
  ```

### 4.2 `.chezmoiexternals/` 的用法与缓存机制

- 官方文档：[`.chezmoiexternal.<format>` 参考](https://www.chezmoi.io/reference/special-files/chezmoiexternal-format/) ｜ [源文件命名属性](https://www.chezmoi.io/reference/source-state-attributes/) ｜ [`.chezmoiroot`](https://www.chezmoi.io/reference/special-files/chezmoiroot/)
- **不留冗余文件**：
  - `type = "archive-file"`：流式提取单个文件，`README.md`、`LICENSE` 等不会被解压出来。
  - `type = "archive"` + `include = [...]`：只解压运行时必需的脚本，自动丢弃 `docs/`、`test-data/`、`tests/`。
  - 原始压缩包仅缓存在本机 `~/.cache/chezmoi/external/`，不进入 Git 仓库，也不进入 `~/.local/offline/`。
- **更新周期**：所有外部依赖统一设置了 `refreshPeriod = "4320h"`（约半年自动检查一次）；需要主动拉取最新版时执行：
  ```bash
  chezmoi apply -R
  # 若触发 GitHub 匿名 API 限流（60次/小时），可附带 Token：
  GITHUB_TOKEN=<your_token> chezmoi apply -R
  ```

---

## 5. 日常维护与离线 HPC 部署流程

### 5.1 Client 端拉取并同步到离线 HPC

`~/.local/offline/` 的内部目录结构与 `$HOME` 完全镜像（包含 `.local/bin/`、`.local/share/man/man1/`、`.local/share/zsh/site-functions/`、`.local/share/zsh/plugins/`、`.config/tmux/plugins/`）：

```bash
# 1. 在有网的 client 端（WSL2 / Linux / macOS）更新离线包
chezmoi apply -R

# 2. 一键同步到离线 HPC（能直连 SSH 时）
rsync -avz ~/.local/offline/ <hpc>:~/

# 或打包后手动传输再解压到家目录
tar -czf offline-tools.tar.gz -C ~/.local/offline .
# 在 HPC 上执行：
tar -xzf offline-tools.tar.gz -C ~
```

> [!NOTE]
> `zsh` 本身不在 `~/.local/offline/` 中，建议直接在 HPC 本机源码编译到 `~/.local`（链接系统 ncurses/terminfo，避免静态版 terminfo 兼容问题）。**不要加 `--disable-dynamic`**，因为 Starship 与 `.zshrc` 依赖 `zmodload` 动态模块（`zsh/datetime`、`zsh/mathfunc`、`zsh/complist`）：
> ```bash
> ./configure --prefix=$HOME/.local && make -j && make install
> ```

### 5.2 离线 HPC 的 chezmoi 配置同步

若本地可通过 SSH 连接离线 HPC，推荐在本地 chezmoi 仓库添加 HPC 为 Git remote，避免反复打包仓库：

#### 首次部署到全新 HPC（远端尚无仓库）

```bash
# 1. 在新 HPC 上初始化空 Git 仓库（使用 cd 兼容 Git < 1.8.5）
mkdir -p ~/.local/share/chezmoi && cd ~/.local/share/chezmoi && git init

# 2. 在本地添加 remote 并推送到中转分支 incoming
cd ~/.local/share/chezmoi
git remote add hpc ssh://<hpc>/~/.local/share/chezmoi
git push hpc main:incoming -f

# 3. 在新 HPC 上检出 main 并初始化 chezmoi（System 选 server）
cd ~/.local/share/chezmoi
git checkout -b main incoming
~/.local/bin/chezmoi init --apply
```

> 若无法直连 SSH 推送，可在本地打包 `git bundle create chezmoi.bundle --all` 传至 HPC，再执行 `git clone chezmoi.bundle ~/.local/share/chezmoi && ~/.local/bin/chezmoi init --apply`。

#### 日常更新同步

> [!IMPORTANT]
> HPC 上的 `~/.local/share/chezmoi` 是**非裸仓库（带工作区）**，Git 默认会拒绝向其当前检出的 `main` 分支直接 `git push`（报错 `refusing to update checked out branch`）。根据 HPC 上 Git 版本的不同，按以下方式同步：

- **通用方式（推荐，兼容 CentOS 7 / Git 1.8 等老旧超算）**：推送到中转分支 `incoming`，再在 HPC 上快进合并：
  ```bash
  # 1. 本地推送到远端 incoming 分支（不触碰远端当前检出的 main）
  git push hpc main:incoming -f

  # 2. 在 HPC 上合并并应用
  cd ~/.local/share/chezmoi && git merge --ff-only incoming && chezmoi apply
  ```
- **若 HPC 的 Git ≥ 2.3**：也可在 HPC 上一次性开启 `updateInstead`，之后即可直接 `git push hpc main` 自动更新工作区：
  ```bash
  # 在 HPC 上执行一次（注意：Git < 2.3 不支持 updateInstead，会报 bad config value）
  cd ~/.local/share/chezmoi && git config receive.denyCurrentBranch updateInstead
  # 之后本地直接推送：
  git push hpc main
  ```

需要把在 HPC 上做的提交拉回本地时，在本地执行 `git fetch hpc`。单机特有的路径或别名统一放到 `~/.zshrc.local`（不纳入 Git 管理）。

---

## 6. 常见问题排查（Troubleshooting）

### 6.1 预览模板在不同平台（如 `server`）的渲染结果
不用登录 HPC 就能在本地直接验证配置是否正确：
```bash
chezmoi execute-template --override-data '{"system":"server"}' < home/dot_config/atuin/private_config.toml.tmpl
chezmoi execute-template --override-data '{"system":"server"}' < home/dot_config/starship.toml.tmpl
chezmoi diff
```

### 6.2 Tmux 颜色失真 / 无法显示图片 / 按键异常
1. **检查内外层 `$TERM`**：外层通常为 `xterm-256color` 或 `wezterm`，tmux 内部应为 `screen-256color`（老旧 HPC 兼容性最稳）。
2. **检查 terminfo 是否存在**：
   ```bash
   infocmp "$TERM" >/dev/null && echo "terminfo OK"
   ```
3. **检查 tmux 是否开启 24-bit 真彩色透传**（需 tmux ≥ 3.2）：
   ```bash
   tmux info | grep -E 'Tc|RGB'   # 应看到 RGB: (flag) true
   ```
4. **测试 24-bit 渐变条**（平滑渐变正常，出现阶梯色块说明被降级成 256 色）：
   ```bash
   awk 'BEGIN{for(c=0;c<77;c++){r=255-(c*255/76);g=(c*510/76);b=(c*255/76);if(g>255)g=510-g;printf "\033[48;2;%d;%d;%dm ",r,g,b}printf "\033[0m\n"}'
   ```

### 6.3 Zsh 补全不生效或新增工具没有 Tab 补全
1. 确认补全文件位于 `~/.local/share/zsh/site-functions/_<cmd>`。
2. 删除缓存并重建：
   ```bash
   rm -f ~/.zcompdump* && exec zsh
   ```

### 6.4 离线 HPC 上 `atuin` 卡顿或报错
检查渲染后的 `~/.config/atuin/config.toml`，确认在 `server` 端已满足：
- `auto_sync = false`、`update_check = false`
- `[daemon] enabled = false`、`[ai] enabled = false`
- 同时确认 `tmux -V` ≥ `3.2`（`[tmux] enabled = true` 弹窗需要 tmux ≥ 3.2）。
