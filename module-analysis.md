# 实践课 2：组织建仓与源码分析 —— 子模块功能与依赖关系

> 分析对象：小组组织仓库 `wzryqidong666/pi-hunnu-2026`（fork 自 `hunnuOpenSourceSoftware2026/pi-hunnu-2026`，上游 `earendil-works/pi`）
> 分析基准：`main` 分支，HEAD `c3cc91632d0a1950fb122605b190233f2aa0006e`
> 本人重点分析模块：`agent`、`coding-agent`（其余模块为完整表格所需的通读核对）
> 依据来源：各模块 `package.json` 的 `dependencies` / `scripts.build` 字段、根 `package.json` 的 `scripts.build`，以及 `packages/agent/src/agent.ts` 等源码中的真实 import。

---

## 0. 版本与仓库信息

| 项目 | 值 |
| --- | --- |
| 小组仓库 | `https://github.com/wzryqidong666/pi-hunnu-2026` |
| 组织 Owner | `wzryqidong666`（Organization，非个人账号） |
| 父仓库 | `hunnuOpenSourceSoftware2026/pi-hunnu-2026` |
| 上游仓库 | `earendil-works/pi` |
| 当前分支 | `main` |
| HEAD 提交号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 根包名 / 版本 | `pi-monorepo` / `0.0.3` |
| 各子包版本 | 统一 `1.5.2` |
| Node 版本要求 | `>=22.19.0`（根 `package.json` 的 `engines.node`） |

**源码获取（S1 截图）**：下图显示本人 clone 后的当前目录、远端地址、分支与完整提交号。

![S1 源码获取截图](S1-git-info.png)

实际 clone 地址（文本）：`https://github.com/wzryqidong666/pi-hunnu-2026.git`

说明：本仓库实际含 **12** 个 `packages/*` 子包，比作业表格多一个 `evals`（`@earendil-works/pi-evals`，评测脚本包）。它不在作业要求的 11 个模块之列，也未出现在根 `scripts.build` 的构建链中，故只在此说明差异，不纳入下表。

---

## 1. 子模块功能与依赖关系表

表中"直接依赖"只统计 `package.json → dependencies` 中声明的**内部包**（`@earendil-works/*`）。`peerDependencies`、`devDependencies`（如 ajv、vitest、react 等）不计入内部依赖，图例中另行标注。

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
| --- | --- | --- | --- | --- |
| `telemetry` | 与厂商无关的遥测（telemetry/tracing/observability）契约与类型化 schema 工具，定义事件与消息结构 | `tsc -p tsconfig.build.json`，把 `src/` 编译为 `dist/`（`.`、`./render`、`./testing` 三个入口） | 无 | `packages/telemetry/package.json`（`description`、`exports`、`scripts.build`，无 `dependencies`） |
| `schema` | 不用 `eval` 的 JSON Schema 校验：支持 draft 2020-12 / 7，编译成普通闭包 | `tsc -p tsconfig.build.json` → `dist/`（`.`、`./formats` 入口） | 无 | `packages/schema/package.json`（`description`、`scripts.build`；ajv/zod 等均在 `devDependencies`） |
| `chord` | 跨进程的对象运行时：契约、文档、store、links、可热重载插件、HTTP、worker、web 与终端客户端 | `tsc -p tsconfig.build.json` → `dist/`，导出 `./http`、`./workers`、`./plugins`、`./app`、`./web`、`./tui`、`./sqlite` 等大量子路径 | `schema`、`telemetry` | `packages/chord/package.json` → `dependencies: { "@earendil-works/pi-schema", "@earendil-works/pi-telemetry" }` |
| `tui` | 终端用户界面库，带差分重绘（differential rendering）的文本应用组件、文本编辑器 | `tsc -p tsconfig.build.json` → `dist/`；另有 `build:native:darwin/linux/win32` 构建剪贴板等原生 `.node` 模块 | 无（仅外部 `get-east-asian-width`、`marked`、`marked-cjk-friendly`） | `packages/tui/package.json`（`description`、`scripts`、`dependencies`） |
| `codemode` | 沙箱化 JS 执行环境，唯一能力是调用注入的工具（QuickJS/WASM，含 Cloudflare、worker 变体） | `tsc -p tsconfig.build.json` → `dist/`（`.`、`./worker`、`./portable`、`./cloudflare` 入口） | 无（仅外部 `quickjs-wasi`） | `packages/codemode/package.json`（`description`、`scripts.build`、`dependencies`） |
| `mcp` | 独立的 Model Context Protocol 客户端，供 Pi 及其他应用连接 MCP 服务器 | `tsc -p tsconfig.build.json` → `dist/`（`.`、`./oauth`、`./testing` 入口） | 无（仅外部 `cross-spawn`） | `packages/mcp/package.json`（`description`、`scripts.build`、`dependencies`） |
| `ai` | 统一 LLM API：自动模型发现、provider 配置，封装 OpenAI/Anthropic/Gemini/Bedrock 等 SDK | `build` = `generate-models`（联网生成模型目录数据）+ `build:offline`；后者做 `check:model-data` → `tsc` → 拷贝 `providers/data` 到 `dist/` | `schema`、`telemetry` | `packages/ai/package.json` → `dependencies` 含 `@earendil-works/pi-schema`、`@earendil-works/pi-telemetry`；`scripts.build` |
| `durable` | Pi 的持久化运行时：会话、任务、文档的持久化存储与调度，含 codemode 工具搜索、图片处理 | `tsc -p tsconfig.build.json` → `dist/`（`.`、`./storage/*`、`./tools`、`./images`、`./codemode` 等入口） | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `packages/durable/package.json` → `dependencies` 中 5 个 `@earendil-works/*` 内部包 |
| `env` | Pi Durable 的远程执行环境：经 SSH 部署的小型守护进程及其 `ExecutionEnv` 客户端 | `tsc -p tsconfig.build.json` → `dist/`；另有 `build:daemon` 用 `cargo build` 编译 Rust 守护进程（不在常规 build 链中） | `chord`、`durable` | `packages/env/package.json` → `dependencies: { "@earendil-works/chord", "@earendil-works/pi-durable" }` |
| `agent` | 通用 Agent：传输抽象、状态管理、附件支持；实现 agent loop、工具调用编排、steering/follow-up 队列 | `tsc -p tsconfig.build.json` → `dist/`（`.`、`agent.ts`、`agent-loop.ts`、`proxy.ts` 等导出） | `ai`、`schema` | `packages/agent/package.json`（包名 `@earendil-works/pi-agent-core`）→ `dependencies` 含 `@earendil-works/pi-ai`、`@earendil-works/pi-schema`；`packages/agent/src/agent.ts` 顶部 `import { ... } from "@earendil-works/pi-ai"` |
| `coding-agent` | 面向用户的编码 Agent CLI：read/bash/edit/write 工具、会话管理、扩展系统、交互/打印/RPC 三种模式 | `build:unbundled`（`tsc` + 赋予可执行权限 + `copy-assets` 拷贝主题 JSON、图片、导出 HTML 模板）→ `build-coding-agent-bundle.mjs` 用 esbuild 打包 → `dist/cli.js`、`dist/bundle/cli.js` | `agent`（`@earendil-works/pi-agent-core`）、`ai`、`codemode`、`mcp`、`tui` | `packages/coding-agent/package.json` → `dependencies` 与 `bin.pi = dist/bundle/cli.js`；`scripts.build` |

---

## 2. 模块层级与依赖关系图

箭头统一为 **使用方 → 被依赖方**（A → B 表示"A 依赖 B，B 必须先构建"）。实线为 `dependencies` 中的直接依赖；虚线框内为无内部依赖的基础模块。

```mermaid
flowchart BT
    subgraph L4["L4 应用层"]
        CA["coding-agent<br/>编码 Agent CLI"]
    end
    subgraph L3["L3 编排/运行时层"]
        AG["agent<br/>Agent 循环与状态"]
        DU["durable<br/>持久化运行时"]
        EN["env<br/>远程执行环境"]
    end
    subgraph L2["L2 能力/通道层"]
        CH["chord<br/>跨进程对象运行时"]
        AI["ai<br/>统一 LLM API"]
    end
    subgraph L1["L1 基础支撑层（无内部依赖）"]
        TE["telemetry<br/>遥测契约"]
        SC["schema<br/>Schema 校验"]
        TU["tui<br/>终端 UI"]
        CM["codemode<br/>沙箱 JS"]
        MC["mcp<br/>MCP 客户端"]
    end

    CA --> AG
    CA --> AI
    CA --> CM
    CA --> MC
    CA --> TU

    AG --> AI
    AG --> SC

    EN --> CH
    EN --> DU
    DU --> CH
    DU --> AI
    DU --> CM
    DU --> SC
    DU --> TE

    CH --> SC
    CH --> TE
    AI --> SC
    AI --> TE

    style TE fill:#e8f4ff,stroke:#3b82f6
    style SC fill:#e8f4ff,stroke:#3b82f6
    style TU fill:#e8f4ff,stroke:#3b82f6
    style CM fill:#e8f4ff,stroke:#3b82f6
    style MC fill:#e8f4ff,stroke:#3b82f6
```

**可编辑图源**：与本报告同目录下的 `dependency-graph.mmd`（Mermaid 源文件，可直接粘贴到 mermaid.live 或支持 Mermaid 的 Markdown 编辑器修改、渲染）。

### 层级划分依据

分层按"依赖的传递闭包深度"划分，等价于把依赖图做拓扑分层：

- **L1 基础支撑层**：`package.json` 中没有任何内部 `@earendil-works/*` 依赖的模块——`telemetry`、`schema`、`tui`、`codemode`、`mcp`。它们被上层直接引用，自身不引用任何兄弟模块。
- **L2 能力/通道层**：只依赖 L1 的模块——`chord`（→schema、telemetry）、`ai`（→schema、telemetry）。两者职责不同：chord 管"跨进程对象与消息通道"，ai 管"模型 API 与 provider 适配"，但都建立在 schema 校验与 telemetry 契约之上。
- **L3 编排/运行时层**：依赖 L2（及 L1）的模块——`agent`（→ai、schema）负责 Agent 循环；`durable`（→chord、ai、codemode、schema、telemetry）负责持久化运行时；`env`（→chord、durable）依赖持久化和通道实现远程执行。
- **L4 应用层**：`coding-agent`，直接依赖 agent、ai、codemode、mcp、tui，是唯一面向终端用户的 CLI 入口（bin 指向 `dist/bundle/cli.js`）。

该分层与根 `scripts.build` 的先后顺序一致，但**不是**同一概念：构建顺序是执行安排，分层是依赖关系的结构性质（详见问题 2）。

---

## 3. 三个问题的回答

### 问题 1：根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？

**根目录**：读取根 `package.json` 的 `scripts.build`。它本身不做编译，而是一条 shell 链：

```
cd packages/telemetry && npm run build && cd ../schema && npm run build && cd ../chord && npm run build
&& cd ../tui && npm run build && cd ../codemode && npm run build && cd ../mcp && npm run build
&& cd ../ai && npm run build && cd ../durable && npm run build && cd ../env && npm run build
&& cd ../agent && npm run build && cd ../coding-agent && npm run build
```

即依次 `cd` 进 11 个子包并执行各自的 `npm run build`，`&&` 表示前一个成功后才继续下一个。仓库用 npm workspaces（`workspaces: ["packages/*", "apps/*", ...]`）管理多包，依赖从根目录统一安装，构建也必须从根目录按此顺序驱动，不能给每个子包单独生成 lock 文件。

**子模块**：读取各自 `package.json` 的 `scripts.build`。绝大多数是 `tsc -p tsconfig.build.json`，即读取该包的 `tsconfig.build.json`，把 `src/` 的 TypeScript 编译到 `dist/`，产出 `.js` 与 `.d.ts`（供 `exports.import` / `exports.types` 使用）。三处例外：

- `ai`：`build` 先跑 `generate-models`（`catalog/generate.ts --strict`，首次需联网生成模型目录数据），再跑 `build:offline`（校验数据 → `tsc` → 把 `src/providers/data` 拷进 `dist/providers`）。
- `coding-agent`：`build:unbundled`（`tsc` → 赋予 `dist/cli.js` 可执行 → `copy-assets` 拷贝主题 JSON、图片、HTML 导出模板）之后，再执行 `scripts/build-coding-agent-bundle.mjs` 用 esbuild 打成 `dist/bundle/cli.js`。
- `tui`、`env`：除常规 `tsc` 外，另提供原生构建脚本（`build:native:*` 用 shell/node 脚本编剪贴板等 `.node`；`env` 的 `build:daemon` 用 `cargo` 编 Rust 守护进程），但这两项不在常规 `npm run build` 链内。

**结论**：`npm run build` 具体做什么完全由项目配置决定。`npm` 本身只解析并执行 `package.json` 里 `scripts.build` 指定的命令；根脚本读根配置，子包脚本读子包配置和各自的 `tsconfig.build.json`，最后生成各包 `dist/` 下的编译产物与 CLI bundle。

### 问题 2：构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

**关系**：根 `scripts.build` 的顺序是依赖关系的一个**拓扑排序**——凡是存在直接依赖的模块，被依赖方一定排在依赖方之前。例如：

- `telemetry`、`schema` 无内部依赖，排最前；
- `chord`、`ai` 依赖它们，排在其后；
- `durable` 依赖 `chord`/`ai`/`codemode`，排在这三者之后；
- `env` 依赖 `chord`/`durable`，排在二者之后；
- `coding-agent` 依赖 `agent`/`ai`/`codemode`/`mcp`/`tui`，排在最后。

这样每段 `&&` 执行到某包时，它 import 的内部包都已编译出 `dist/`，TypeScript 才能解析到类型与产物。若顺序颠倒，编译会因找不到依赖的类型声明而失败。

**相邻 ≠ 互相依赖**。构建顺序只保证"依赖方在被依赖方之后"，满足这一约束的排列有很多，中间可以插入无关模块。典型反例（均取自根 `scripts.build` 的相邻位置）：

- `chord → tui`：chord 不依赖 tui，tui 也不依赖 chord；
- `tui → codemode`、`codemode → mcp`：三者都是无内部依赖的基础库，彼此独立；
- `mcp → ai`：ai 并不依赖 mcp；
- `env → agent`：env 与 agent 之间无直接依赖。

所以"相邻构建"只是执行安排上的先后，不能据此推断两模块有依赖关系；判断依赖必须看 `package.json → dependencies` 和源码 import。反过来，"有依赖"则必然要求被依赖方在前——这是硬约束。

### 问题 3：选一条涉及至少三个模块的依赖路径，说明如何分工

选取 **coding-agent → agent → ai → schema**（并可延伸到 telemetry）这条贯穿四层的主链，对应一次用户输入被处理为模型请求的全过程。

| 模块 | 分工 | 协作方式（源码依据） |
| --- | --- | --- |
| `coding-agent` | **应用/交互层**：提供终端 UI、斜杠命令、扩展系统，以及 read/bash/edit/write 等编码工具；负责会话管理与三种运行模式 | `createAgentSession` / `InteractiveMode` 从 `src/index.ts` 导出；把用户输入交给 `Agent.prompt()` |
| `agent`（pi-agent-core） | **编排层**：维护消息状态，运行 agent loop，在工具结果与下一轮模型请求之间循环，管理 steering/follow-up 队列 | `packages/agent/src/agent.ts`：`prompt()` → `runAgentLoop(...)`；`import { createInitialSystemMessage, toToolDeclaration } from "@earendil-works/pi-ai"`，即把工具声明转成模型可识别的格式 |
| `ai`（pi-ai） | **模型接入层**：统一不同厂商的 LLM API，做 provider 发现、模型目录解析、鉴权与流式响应 | 提供 `Model`、`SimpleStreamOptions`、`StreamFn` 等类型供 agent 使用；内部调用 openai/anthropic/genai/bedrock SDK |
| `schema`（pi-schema） | **基础校验层**：把 JSON Schema 编译成闭包，为工具参数、配置结构提供校验 | agent 依赖它做结构校验；chord、durable、ai 也共用同一套校验能力 |
| `telemetry`（补充） | **可观测层**：定义事件/消息的类型契约 | ai、chord、durable 均依赖它统一遥测数据结构 |

**一次请求的协作链**：用户在 coding-agent 的交互界面输入 → coding-agent 通过 `Agent.prompt()` 把消息交给 agent → agent 用 `createInitialSystemMessage` + `toToolDeclaration`（来自 ai）组装上下文，调用注入的 `streamFunction` 向模型发请求 → ai 按选定 provider 把请求转成对应厂商 API 的流式调用，返回消息事件 → agent 在 `processEvents` 中更新状态、执行工具、把工具结果写入上下文并进入下一轮 → coding-agent 的 UI 订阅这些事件，把回复渲染给用户。

这条链清晰体现了分层：`coding-agent` 只关心"用户怎么交互"，`agent` 只关心"循环怎么转"，`ai` 只关心"模型怎么调"，`schema`/`telemetry` 提供横切的校验与契约。换 provider 只需改 ai，换交互方式只需改 coding-agent，符合依赖倒置与单一职责。

---

## 4. 附注：与作业模板的差异

- 作业表格列出 11 个模块，本仓库实际有 12 个 `packages/*` 子包，多出的 `evals`（`@earendil-works/pi-evals`）用于评测脚本，未参与根构建链，故未纳入分析表。
- 各包 `peerDependencies` 中的 `esbuild`、`react`、`ws`（chord）均标记为 `optional`，属于可选/开发期依赖，未计入"直接依赖"列；若需展开可在图例中另加虚线。
- 本报告的依赖判断以 `package.json` 的 `dependencies` 为主、源码 import 为辅；`devDependencies` 仅用于测试/构建，不代表运行时依赖。
