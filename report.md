# 实践课 3：Pi Agent 源码安装与编译 —— 实验报告

> 姓名拼音：huangwenzuo
> 仓库：小组组织 fork `https://github.com/wzryqidong666/pi-hunnu-2026`
> 分析基准：`main` 分支，HEAD `c3cc91632d0a1950fb122605b190233f2aa0006e`

---

## 任务一 实验准备：检查和安装开发工具

### 1.1 本机环境版本（实际执行 `node --version` / `npm --version` / `git --version`）

| 工具 | 本机实际版本 | 项目要求 / 课程建议 | 是否满足 |
| --- | --- | --- | --- |
| Node.js | v24.18.0 | 根项目 `engines.node >= 22.19.0`；课程建议 24 LTS | 满足，且正是课程建议的 24 LTS |
| npm | 11.16.0 | 随 Node.js 附带，未指定固定版本 | 满足 |
| Git for Windows | 2.56.0.windows.2 | 能执行 `git --version` | 满足 |

![截图 S1：PowerShell 中三条版本命令及输出](S1-版本信息.png)

**我的理解**：第一次实践课 `pi` 能运行，不代表当前终端能找到 Node/npm/Git 这三个开发工具，所以要先分别查版本。根项目只强制 `node >= 22.19.0`，本机 v24.18.0 属于课程建议的 24 LTS，既满足门槛也与推荐环境一致。本次查版本时 `npm --version` 曾被 PowerShell 执行策略拦截（`npm.ps1` 报 `UnauthorizedAccess`），通过为当前用户设置 `RemoteSigned` 执行策略后恢复正常——这属于 Windows 终端配置问题，与 Node/npm 本身无关。

### 1.2 Node.js 版本处理方式

本机 Node.js 为 v24.18.0，属于课程建议的 24 LTS，满足根项目 `>=22.19.0`，直接用其附带的 npm 安装，无需额外切换版本。

---

## 任务二 下载课程仓库源码（上次实践已完成，此处引用）

本次沿用实践课 2 已 clone 到本机的源码，仓库地址和版本信息与上次一致。

![截图 S2：clone 后当前目录、远端地址、分支、提交号（复用实践 2 的 S1）](S2-clone信息.png)

- 实际 clone 地址：`https://github.com/wzryqidong666/pi-hunnu-2026.git`
- 当前分支：`main`
- HEAD 提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- origin 指向小组组织仓库 `wzryqidong666`，非教师组织、非个人账号。

**我的理解**：S2 必须来自本地命令输出，`Get-Location` 证明目录、`git remote -v` 证明来源、`git branch --show-current` 证明分支、`git rev-parse HEAD` 锁定版本。只打开 GitHub 网页无法证明源码已下载到本地。

---

## 任务三 阅读配置，确认安装与编译的依据

### 3.1 配置文件观察

用编辑器打开仓库根目录，观察到：

| 文件 | 观察到的内容 |
| --- | --- |
| `README.md` | Development 一节给出 `npm install --ignore-scripts`、`npm run build` 等开发命令 |
| `package.json` | `engines.node = ">=22.19.0"`；`workspaces` 含 `packages/*`、`apps/*` 等；`scripts.build` 是一串 `cd` + `npm run build`；`devDependencies` 含 typescript、esbuild、biome 等 |
| `package-lock.json` | 锁定依赖的精确版本与依赖关系 |
| `packages/` | 同一仓库下的多个子包（telemetry、schema、chord、tui、codemode、mcp、ai、durable、env、agent、coding-agent 等） |
| `packages/coding-agent/package.json` | CLI 包，`bin.pi` 指向 `dist/bundle/cli.js`，构建走 esbuild 打包 |

（`package.json` 的 `engines.node` 与 `scripts.build` 原文见下方 3.2 问题回答中的引用。）

### 3.2 问题回答

**问题：Node.js 版本要求在哪里？**
在仓库根目录 `package.json` 的 `engines` 字段，声明 `"node": ">=22.19.0"`。这是根项目的最低要求，来自配置文件而非截图推测。各子包可能有各自更高要求，安装日志中的 `EBADENGINE` 会提示具体包的 required 版本。

**问题：`npm run build` 实际从哪里读取命令？**
从根目录 `package.json` 的 `scripts.build` 字段读取。它本身是一串 shell 命令：依次 `cd` 进每个子包再执行该子包的 `npm run build`，用 `&&` 串联，前一步成功才继续下一步。根 `package.json` 中该字段原文为：

```
cd packages/telemetry && npm run build && cd ../schema && npm run build && cd ../chord && npm run build && cd ../tui && npm run build && cd ../codemode && npm run build && cd ../mcp && npm run build && cd ../ai && npm run build && cd ../durable && npm run build && cd ../env && npm run build && cd ../agent && npm run build && cd ../coding-agent && npm run build
```

因此根脚本只是"调度器"，真正的编译工作由各子包自己的 `package.json → scripts.build`（多数是 `tsc -p tsconfig.build.json`，ai 另含模型目录生成，coding-agent 另含 esbuild 打包）决定。`npm` 只负责执行配置里写的命令，并非对所有项目做同一套编译。

---

## 任务四 安装项目依赖

在仓库根目录执行：

```powershell
npm install --ignore-scripts
```

![截图 S4：安装结束的输出](S4-依赖安装.png)

**命令作用（我的理解）**：
- 按 `package.json` 与 `package-lock.json` 解析、下载依赖，锁文件一致时用锁定版本；
- 在本地生成 `node_modules`，并关联 workspaces 中的本地包；
- 安装编译/打包所需的库和工具；
- `--ignore-scripts` 跳过安装阶段自动触发的生命周期脚本（如 postinstall、prepare），不影响后面主动执行 `npm run build`；
- 没有 `-g`，装的是本项目依赖，不会把本地修改的 Pi 变成全局 `pi` 命令。

**安装输出分析**（在 node v24.18.0 / npm 11.16.0 下重跑）：结尾为 `removed 2 packages, and changed 4 packages in 3s`，无 error、无漏洞计数输出。出现一条警告 `npm warn Unknown project config "min-release-age-exclude"`：这是项目 `.npmrc` 中给高版本 npm 预留的配置项，当前 npm 11 不识别，属无害提示，不影响依赖安装。与在 v22 终端首次安装时不同，本次**没有 `EBADENGINE` 警告**，因为 v24.18.0 已满足 `@p3/app` 的 `>=24.4.0` 要求。未执行 `npm audit fix --force`（它会强制升级大版本，可能破坏锁定版本）。

---

## 任务五 本地编译与构建产物验证

### 5.1 首次构建

```powershell
npm run build
```

首次构建会联网获取模型目录数据（模型目录/能力等配置数据，**不是大模型权重**）。构建日志依次进入各子包，开始 AI 包的模型目录生成。本机因网络无法访问境外模型数据源，`npm run build` 在 AI 包的 `generate-models` 步骤超时失败（`fetch failed / ConnectTimeoutError`）；改用 `npm run build:offline` 复用已生成的模型数据完成全部编译，退出码 0，构建末尾输出：

```
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

> 构建过程还遇到源码包缺失导致的两次报错，详见文末「遇到的困难」及所附截图。因构建输出较长且分多次尝试，此处以文字记录最终成功命令与结尾输出，S5-b 截图证明产物可用。

### 5.2 检查并运行构建产物

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

![截图 S5-b：入口文件存在（True）、通过本地路径运行得到的版本号](S5b-构建产物.png)

- `Test-Path` 结果：`True`（`packages/coding-agent/dist/bundle/cli.js` 存在）
- 运行版本号：`1.5.2`（`node .\packages\coding-agent\dist\bundle\cli.js --version` 与 `.\pi-test.bat --version` 均输出 1.5.2）
- 构建命令：因网络无法访问模型数据源，最终用 `npm run build:offline` 复用已生成的模型数据完成编译，退出码 0。

**我的理解**：`dist/` 存构建产物，以后改程序要改 `src/` 再重新构建，直接改 `dist/` 会被下次构建覆盖。仅某个子包成功不代表根构建全部成功，必须看到完整构建结束且退出码 0；也只有版本号不能证明已完成本次构建，所以要同时给出入口文件存在与构建退出码。后续模型数据有效时可用 `npm run build:offline` 复用数据重新编译。

---

## 任务六 启动本地源码版本并完成一次会话

### 6.1 验证源码入口

```powershell
.\pi-test.bat --version
```

`pi-test.bat` 名字含 test，但它是运行本地源码的入口，不是跑测试套件：`.bat` 以 `-ExecutionPolicy Bypass` 调 `.ps1`，后者由 Node.js 加 `--import` 源码解析器后运行 `packages/coding-agent/src/cli.ts`。实测 `.\pi-test.bat --version` 输出 `1.5.2`，与 `node .\packages\coding-agent\dist\bundle\cli.js --version` 一致。

首次启动弹出 `Trust this project folder?` 确认，选第一项 `Trust`（只信任当前项目目录）进入：

![首次启动的信任目录确认](S6-信任目录提示.png)

### 6.2 启动交互界面并发一次问题

```powershell
.\pi-test.bat
```

发送的问题：`请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。`

模型回复（实测原文）：`源码是人类可读、可修改的原始程序文本（如 .ts、.js 源文件），而编译产物是由工具从源码转换生成的、机器可直接执行或加载的输出文件（如 dist/ 里的代码），二者内容形式不同，产物不应手工编辑。`

会话状态：本地源码程序启动成功，模型调用成功并返回上述回复（截图状态栏显示当前模型 `deepseek-v4-pro`、分支 `main`，本次 `total 7,257` tokens / `out 131`）。

![截图 S6：Pi 界面、自己的提示词与实际模型回复](S6-本地会话.png)

### 6.3 问题回答

**本次如何确保运行的是本地源码？**
用 `.\pi-test.bat` 而不是直接输 `pi`。直接输 `pi` 可能启动第一次实践课安装的全局版本，无法证明运行的是刚下载的源码；`.\pi-test.bat` 明确加载本仓库 `src/cli.ts`，因此证明运行的是本地源码。本地源码版与全局 Pi 共用 `~/.pi/agent` 配置目录，复用配置（无需重新 /login）只说明配置被共享，不代表运行的是全局版本。

**源码入口与 `dist/bundle/cli.js` 入口分别适合什么场景？**
- `.\pi-test.bat`（源码入口）：直接运行 `src/cli.ts`，适合开发调试——改完源码无需重新构建即可验证，能确认运行的就是最新源码。
- `dist/bundle/cli.js`（构建产物入口）：运行 esbuild 打包后的产物，适合验证构建结果是否正确、以及模拟发布后的运行方式；改源码后必须重新 build 才会更新。

---

## 遇到的困难与解决过程（重点）

本次共遇到 5 个真实问题，按发生顺序列出（含原因与解决过程）：

1. **源码 clone 反复中断**：本机网络在传输末尾多次 reset（`curl 56 / early EOF`），切换 SSL 后端、HTTP/1.1、浅克隆后改为按需拉取，最终用浏览器下载 ZIP 补齐工作区文件。（S1、S2 截图即为补齐后本地命令输出）
2. **`npm` 在 PowerShell 中被执行策略拦截**：执行 `npm --version` 报 `无法加载文件 npm.ps1，因为在此系统上禁止运行脚本`（`SecurityError / UnauthorizedAccess`）。原因是 Windows PowerShell 默认执行策略为 `Restricted`，禁止运行本地 `.ps1` 脚本；`npm` 指向 `npm.ps1` 故被拦截，而 `git`/`node` 是 `.exe` 不受影响。解决：执行 `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`，输入 `Y` 确认，重开终端后恢复正常。

   ![困难：npm.ps1 被执行策略拦截的报错](困难-npm脚本拦截.png)

3. **Node.js 版本与 EBADENGINE 警告**：在 node v22 的工具终端里首次安装时，日志出现 `@p3/app@0.0.1` 要求 `node >=24.4.0`、当前 `v22.23.4` 的 `EBADENGINE` 警告；因最终运行环境为 v24.18.0（满足 ≥24.4.0），该警告不影响构建。在 PowerShell（v24.18.0 / npm 11.16.0）重跑 `npm install --ignore-scripts`，输出 `removed 2 packages, and changed 4 packages in 3s`，**未再出现 EBADENGINE**，证实警告只由 v22 环境引起。
4. **源码 ZIP 解压后漏复制，引发两个连锁报错**：clone 失败后改用浏览器下载 ZIP、再用 `robocopy` 补源码，但漏掉三个目录，导致 build 两次失败：

   - 现象一：`npm run build` 报 `'npm' 不是内部或外部命令`，根脚本 `cd packages/telemetry && npm run build && ...` 反复打印。原因是 `packages/telemetry/` 是空目录，npm 逐级向上找到根 `package.json` 再次执行根 build，形成递归。

     ![困难：build 递归导致 npm 找不到](困难-构建递归报错.png)

   - 现象二：补齐 telemetry 后又在 AI 包报 `Cannot find module '..../scripts/package-files.mjs'`，因为整个根 `scripts/` 目录没复制过来。

     ![困难：package-files.mjs 模块缺失](困难-模块缺失报错.png)

   - 解决：对照 ZIP 解压目录逐个补齐 `packages/telemetry`（20 文件）、`packages/tui`（127 文件）、根 `scripts/`（68 文件），并核对所有顶层条目与 11 个子包文件数一致后重新 build。
5. **模型目录首次构建需联网**：AI 包 `generate-models` 会联网抓取 models.dev / OpenRouter / Vercel 等 5 个数据源生成模型目录数据（约 1701 个模型，非大模型权重）。本机网络对境外连接超时（`fetch failed / ConnectTimeoutError 104.18.x.x:443`）。解决：在能联网时把模型数据生成完整（`src/providers/data/` 44 个 provider 文件 + manifest，`check:model-data` 校验通过），再用 `npm run build:offline` 复用本地数据完成编译，退出码 0。这也印证了 `build` 与 `build:offline` 的区别：前者每次联网刷新模型目录，后者复用已生成数据、离线可重复构建。

---

## 提交说明

报告与截图上传到个人作业仓库 `asddffg11/pi-assignment-2`，在课程作业仓库提交 Issue：`实践课3：Pi Agent源码安装与编译 [huangwenzuo]`，正文填本报告链接。
