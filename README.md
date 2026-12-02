# PortConsole

**macOS 本地 TCP 端口控制台** — 自动发现并纳管本机所有处于 `LISTEN` 状态的 TCP 端口，在一个轻量网页中完成启停、重启、实时日志查看与项目目录直达。

[![Release](https://img.shields.io/github/v/release/Forest0622/PortConsole?style=flat-square&color=0969da)](https://github.com/Forest0622/PortConsole/releases)
![Platform](https://img.shields.io/badge/platform-macOS%2011%2B-555555?style=flat-square)
![Runtime](https://img.shields.io/badge/runtime-Node.js%2018%2B-339933?style=flat-square)
![Dependencies](https://img.shields.io/badge/dependencies-0-2ea44f?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[核心特性](#核心特性) · [安装与快速开始](#安装与快速开始) · [端口清单机制](#端口清单机制) · [服务配置](#服务配置) · [运行与操作](#运行与操作) · [限制与安全](#限制与安全) · [常见问题](#常见问题)

---

![PortConsole 界面预览](docs/preview-github.png)

## 核心特性

- **零配置自动纳管**：基于 `lsof` 实时扫描本机监听端口并自动建档，无需手动登记即可管理。
- **六项高频操作**：每条端口均提供 **启动 / 停止 / 重启 / 打开 / 日志 / 访达** 一键操作，并支持批量启停与关键词过滤。
- **完整 Shell 环境**：启动命令通过 `/bin/zsh -lc` 执行，自动继承 `nvm`、Homebrew 等本地 `PATH` 配置。
- **精准进程生命周期管理**：每 4 秒按端口 `LISTEN` 状态刷新 PID 与运行时长；停止操作仅作用于占用目标端口的进程（自身拉起按独立进程组处理，其余单进程 `SIGTERM`，超时 6 秒升级 `SIGKILL`）。
- **实时分服务日志**：按服务独立落盘 `logs/<id>.log`，底部控制台每 1.5 秒增量刷新，支持 `?log=<id>` 直达。
- **极致轻量与安全**：零第三方依赖，仅使用 Node.js 内置模块；严格绑定 `127.0.0.1` 不对外暴露；关闭控制台不影响已启动的服务。

## 安装与快速开始

### 方式一：下载 macOS 应用（推荐）

1. 前往 [Releases](https://github.com/Forest0622/PortConsole/releases) 下载 `PortConsole-macOS-<版本>.zip`。
2. 解压后将 `PortConsole.app` 拖入「应用程序」。
3. 确保本机已安装 **Node.js 18+**（可通过 `brew install node` 或 [nodejs.org](https://nodejs.org/) 安装，应用直接调用系统 `node`）。
4. 双击启动应用：自动拉起本地服务并打开默认浏览器；重复双击仅聚焦已有页面，不会创建多余实例。

> [!NOTE]
> **首次打开提示**：应用未做 Apple 公证，首次打开请使用「右键 → 打开」。若系统提示「已损坏」，可在终端执行以下命令移除隔离属性：
> ```bash
> xattr -dr com.apple.quarantine /Applications/PortConsole.app
> ```

应用运行数据保存在 `~/Library/Application Support/PortConsole/`（包含 `services.json`、`logs/`、`console.log`），卸载 `.app` 不会删除数据。

### 方式二：从源码运行

```bash
git clone https://github.com/Forest0622/PortConsole.git
cd PortConsole
node server.mjs
```

或直接双击仓库根目录的 `启动.command`，随后在浏览器访问 <http://127.0.0.1:4318>。

### 自行打包 `.app` / `.zip`

```bash
./build-app.sh
```

构建产物位于 `dist/PortConsole.app` 与 `dist/PortConsole-macOS-<版本>.zip`。版本号读取自根目录 `VERSION`，应用图标源为 `assets/icon-1024.png`。

## 端口清单机制

控制台启动后，`lsof` 扫描到的每个监听端口都会写入 `services.json`，自动条目 ID 格式为 `auto-<端口>`：

| 行为 | 规则 |
| --- | --- |
| **新增** | 新出现的监听端口自动建档，启动命令、工作目录与访问地址直接提取自进程信息 |
| **跟随** | 同一端口更换进程（命令或目录变化）时，`auto` 条目自动同步更新 |
| **换端口复用** | 同一程序绑定至新端口时（命令中仅端口号变化亦视为同一程序，覆盖 `rapportd`、`llama-server` 等动态重绑进程），旧条目平滑迁移到新端口，不产生失效残留 |
| **保留** | 端口停止监听后条目保留并标记「已停止」，可直接再次启动 |
| **清理** | `auto` 条目连续 7 天未监听自动删除；同命令换端口后的旧条目立即清理；总上限 80 条，超出按最久未出现优先淘汰 |
| **保护手工配置** | 不含 `auto` 字段的条目不会被自动扫描逻辑覆盖或删除 |

> [!TIP]
> - 正在监听的端口无法从界面直接移除（删除后下一轮扫描会重新纳管），如需隐藏请停止对应进程或使用搜索过滤。
> - 如需固定某条记录的名称、启动命令或 ID，只需在 `services.json` 中删除该条目的 `"auto": true`（以及 `addedAt` / `lastSeen`），即可转为手工条目。

## 服务配置

`services.json` 中的每个 `services` 元素对应一条端口记录，保存后网页将在 **4 秒内** 自动同步，无需重启后端：

```json
{
  "services": [
    {
      "id": "api",
      "name": "后端 API",
      "port": 8000,
      "cwd": "~/code/backend",
      "command": "npm run dev",
      "url": "http://localhost:8000",
      "note": "依赖本地 Postgres",
      "env": { "NODE_ENV": "development" },
      "startTimeout": 25000
    }
  ]
}
```

<details>
<summary><strong>展开查看完整字段说明</strong></summary>

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 唯一标识，限英文、数字、短横线；同时作为日志文件名 `logs/<id>.log` |
| `name` | 是 | 界面显示名称 |
| `port` | 是 | 服务监听端口，状态判定的唯一依据 |
| `command` | 是 | 启动命令，经 `/bin/zsh -lc` 执行 |
| `cwd` | 否 | 工作目录，支持 `~` 与相对路径；自动条目无法获取目录时为 `null`，启动时回退至控制台目录 |
| `url` | 否 | 「打开」按钮目标地址，默认 `http://localhost:<port>` |
| `note` | 否 | 端口行备注信息 |
| `env` | 否 | 启动时追加的环境变量对象 |
| `startTimeout` | 否 | 启动后等待端口就绪的超时毫秒数，默认 `25000` |
| `auto` | 否 | `true` 表示扫描自动纳入并接受自动更新与清理；缺省为手工条目 |

</details>

## 运行与操作

### 端口操作与目录解析

| 按钮 | 作用 | 置灰条件 |
| --- | --- | --- |
| **启动** | 在 `cwd` 下执行 `command` 并轮询等待端口就绪 | 已在运行 |
| **停止** | 结束占用该端口的进程 | 未运行 |
| **重启** | 先停后启 | 未运行 |
| **打开** | 使用默认浏览器打开 `url` | 未运行 |
| **日志** | 打开底部日志控制台查看 `logs/<id>.log`（每 1.5 秒刷新） | 无 |
| **访达** | 在访达（Finder）中打开项目目录 | 无法确定目录 |

- **访达目录解析顺序**：配置中的 `cwd` → 进程真实 `cwd` → 沿命令行路径向上查找项目根标识（`.git`、`package.json`、`Cargo.toml`、`platformio.ini`、`CMakeLists.txt`、`*.xcodeproj` 等）。系统进程（如 `ControlCenter`、`rapportd`、`ollama`）通常无法解析，按钮将置灰并提示「项目目录未知」。
- **视图过滤**：默认展示全部端口，勾选「隐藏 1024 以下」可收起系统端口；顶部搜索框支持按名称、端口、命令、目录实时过滤。

### 批量操作与运行机制

- **全部启动**：仅处理未运行条目，跳过已在监听项；无可启动项时直接提示。
- **全部停止**：仅处理运行中条目，执行前弹出确认框并明确提示可能包含系统进程。
- **错误隔离**：批量操作中单项失败不影响其余任务，结束后汇总成功数与失败原因。
- **状态与信号处理**：每 4 秒通过 `lsof` 检测 `LISTEN` 状态并展示 PID 与运行时长；启动前先校验端口占用，启动后轮询至端口就绪（上限 `startTimeout`）；停止时自身拉起的进程（独立进程组，`pgid == pid`）发送整组 `SIGTERM`，其余单进程 `SIGTERM`，6 秒未退出自动升级为 `SIGKILL`。
- **独立运行**：关闭控制台仅退出 Node 进程，所有已启动的服务保持运行。

### 快捷键

| 按键 | 作用 |
| --- | --- |
| `/` | 聚焦顶部搜索框 |
| `Esc` | 关闭日志控制台 / 清空搜索或退出搜索框 |

## 限制与安全

> [!WARNING]
> **安全边界**：后端不设鉴权，默认严格绑定 `127.0.0.1`。请勿将其修改为 `0.0.0.0` 或暴露至公网。后端接口仅接受 `services.json` 中已存在的 `id`，不执行任意外部命令。

- **平台限制**：依赖 macOS 原生 `lsof`、`ps` 与 `/bin/zsh`，当前仅在 macOS 上验证。
- **非容器场景**：仅面向本机进程管理，Docker 容器服务请使用 `docker compose`。
- **权限限制**：部分系统级进程可能因权限不足无法停止，界面会返回明确错误提示。
- **状态判定**：严格以端口是否 `LISTEN` 为准；若进程启动成功但未监听目标端口，会被判定为「已停止」，请查看日志排查。
- **并发编辑**：自动扫描会周期回写 `services.json`，手工编辑时 `auto` 条目可能在 4 秒内被覆盖（手工条目不受影响）。

## 目录结构

```text
PortConsole/
├── server.mjs              # 后端：状态探测、进程启停、自动纳管、日志接口
├── public/index.html       # 前端：单文件页面（内联 CSS / JS）
├── packaging/launcher.sh   # .app 启动器脚本
├── build-app.sh            # 构建 .app 与发布 .zip
├── VERSION                 # 版本号唯一来源
├── assets/icon-1024.png    # 应用图标源图
├── services.json           # 服务清单（运行后自动生成，已 gitignore）
├── 启动.command             # 源码双击启动入口
├── logs/                   # 分服务运行日志
└── docs/                   # 界面预览截图
```

## 常见问题

<details>
<summary><strong>点击展开常见问题排查</strong></summary>

**1. 如何修改控制台自身监听端口？**

```bash
PORT=4319 node server.mjs
```

**2. 服务启动后立即退出怎么办？**

查看对应服务的 `logs/<id>.log`。常见原因包括命令拼写错误、依赖未安装或 `cwd` 路径不正确。自动条目取不到工作目录时会回退到控制台目录，建议为关键命令配置绝对路径或转为手工条目。

**3. 端口已被其他进程占用，如何强制接管？**

先在对应端口行点击「停止」结束占用进程，再点击「启动」。若占用者为受保护的系统进程，可能因权限不足停止失败，界面会给出具体提示。

**4. 如何隐藏不想看到的监听端口？**

停止对应进程，或使用顶部搜索框与「隐藏 1024 以下」选项过滤。直接删除 `services.json` 中的条目无效，下一轮扫描会重新写入。

</details>

## License

本项目基于 [MIT License](LICENSE) 开源。
