# 实践课 5：Pi Agent 工具调用与会话恢复

> 姓名拼音：huangwenzuo  
> 项目：`D:\pi-course\pi-hunnu-2026`（小组 fork：`https://github.com/wzryqidong666/pi-hunnu-2026`，分析基准 HEAD `c3cc91632d0a1950fb122605b190233f2aa0006e`）  
> 本地启动命令：`node .\packages\coding-agent\dist\cli.js`  
> 说明：本报告按实践 05 作业原文结构整理，包含 A 单轮工具调用的代码级时序图、B 恢复旧会话与新建会话的对照图，以及本人实测记录。

---

## 一、实验材料：handoff.txt

在项目根目录创建 `handoff.txt`，内容如下：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile hwz-731
```

其中 `hwz-731` 是本组本次使用的随机标识。提问时没有把命令写进提示词，只让 Pi 通过 `read` 工具从文件中读取。

---

## 二、A 阶段：单轮交互与工具调用

### 2.1 输入与实测记录

启动本地编译产物：

```powershell
node .\packages\coding-agent\dist\cli.js
```

新会话输入：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

实测记录（按实际观察填写）：

| 项目 | 记录 |
| --- | --- |
| 是否调用工具 | 是。Pi 调用了 `read` 工具读取当前目录的 `handoff.txt`，终端显示 `read handoff.txt`。 |
| `[P4]` 日志顺序 | `[P4] Agent 即将请求模型`（第一次，截图中 read 工具调用前，需上翻确认）→ `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型`（第二次）。截图可见尾部顺序为后两条。 |
| 最终回复的待办 | 补充 README 的启动说明 |
| 最终回复的启动命令 | `npm run demo -- --profile hwz-731`，与 `handoff.txt` 一致。 |
| 进入模型调用的轮数 | 2 轮：第一次决定调用 `read`，第二次携带工具结果生成最终回答。 |

截图：

![S1 handoff 读取实测](S1-handoff读取.png)

> 截图可见完整的提问文本、`read handoff.txt` 工具调用、两行文件内容，以及尾部的 `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型`。

### 2.2 图 1：单轮工具调用的代码级时序图

图中箭头上的函数/语句均来自本仓库源码；同一层内的跨文件调用用自消息和注释标出。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant UI as 交互与会话层<br/>interactive-mode.ts / agent-session.ts
    participant AG as Agent 执行层<br/>agent.ts / agent-loop.ts
    participant AI as 模型请求层<br/>stream-fn.ts / 远端模型
    participant RT as read 工具<br/>core/tools/read.ts

    U->>UI: 输入“请用 read 工具读取 handoff.txt，原样告诉我待办和启动命令”
    Note over UI: defaultEditor.onSubmit: interactive-mode.ts:3325<br/>pendingUserInputs.push: 3519
    UI->>UI: getUserInput: 4430<br/>主循环 session.prompt: 1296
    UI->>UI: AgentSession.prompt: agent-session.ts:2175<br/>agent.prompt: 1982
    UI->>AG: Agent.prompt: agent.ts:196<br/>runAgentLoop: agent.ts:233
    AG->>AI: [P4] Agent 即将请求模型<br/>streamFunction: agent-loop.ts:413
    AI-->>AG: 模型响应含 read 工具调用意图
    AG->>RT: read.execute: read.ts:245
    Note over RT: resolveReadPathAsync / access: 267-270<br/>流式 selectLinesFromStream 或缓冲区 readFile: 300-308
    RT-->>AG: handoff.txt 两行文本
    AG->>AG: currentContext.messages.push(result)<br/>[P4] 工具结果已加入上下文: agent-loop.ts:285
    AG->>AI: 再次 streamFunction<br/>上下文新增工具结果
    AI-->>AG: 自然语言回答：待办与启动命令
    AG-->>UI: message_end 事件
    Note over UI: handleEvent: interactive-mode.ts:3531<br/>message_update: 3649 / message_end: 3685
    UI-->>U: streamingComponent.updateContent + ui.requestRender<br/>3698 / 3724
```

### 2.3 源码核对说明

1. **输入入口**：`interactive-mode.ts:3325` 的 `defaultEditor.onSubmit` 接收文本，普通消息进入 `pendingUserInputs`（3519）；主循环 `getUserInput()`（4430）取出输入后调用 `session.prompt(userInput)`（1296）。
2. **会话与 Agent 边界**：`agent-session.ts:2175` 的 `AgentSession.prompt()` 经过预处理后，在 `1982` 行调用 `this.agent.prompt(messages)`；`agent.ts:196` 的 `Agent.prompt()` 把输入规范化后交给 `runAgentLoop`（233）。
3. **模型请求边界**：`agent-loop.ts:413` 在 `streamFunction(config.model, llmContext, ...)` 前打印 `[P4] Agent 即将请求模型`；这一层负责把当前上下文交给模型适配器，再经适配器请求远端模型。
4. **read 工具与文件边界**：`read.ts:245` 的 `execute()` 先 `resolveReadPathAsync` 并 `access` 检查权限（267–270）。对普通文本文件，若 `ops.createReadStream` 存在且范围可流式处理，则走 `selectLinesFromStream`（302），否则走 `selectLinesFromBuffer(await ops.readFile(...))`（308）。因此源码中**默认本地 read 是流式优先，必要时回退到缓冲区整文件读取**，不是无条件一次性读入内存。
5. **工具结果写回上下文**：`agent-loop.ts:285` 在 `currentContext.messages.push(result)` 后打印 `[P4] 工具结果已加入上下文`，随后再次请求模型。
6. **显示回复**：`interactive-mode.ts:3649` 的 `message_update` 分支把流式内容写入 `streamingComponent`；`message_end`（3685）把最终内容定稿，并在 `3698`、`3724` 更新界面和请求渲染。用户最终看到回复的位置就是这里。

---

## 三、B 阶段：恢复旧会话与新建会话

### 3.1 两次输入与实测记录

A 阶段结束后先退出 Pi：

```text
/quit
```

#### 分支 1：恢复旧会话

启动命令：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

确认终端能看到 A 阶段聊天记录后，输入：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

| 项目 | 记录 |
| --- | --- |
| 是否看到 A 阶段历史 | 是。启动后终端能看到 A 阶段 `read handoff.txt` 的工具调用和“待办 / 启动命令”的回复。模型也自述 “I have the handoff: 待办：补充 README 的启动说明，启动命令：npm run demo -- --profile hwz-731.” |
| 最终回复是否含完整命令 | 是。回复中给出 `npm run demo -- --profile hwz-731`（含 `--profile hwz-731`），并解释只用会话已有信息起草。 |
| 是否调用工具 | 否。按提问要求未调用任何工具。 |
| `[P4]` 日志顺序 | 截图可见一条 `[P4] Agent 即将请求模型`（尾部）；本轮无工具调用，因此没有 `[P4] 工具结果已加入上下文`。 |

截图：

![S2 恢复旧会话历史](S2-恢复旧会话历史.png)

![S3 恢复后续写 README](S3-恢复后续写README.png)

#### 分支 2：新建会话

在同一会话中输入 `/new`，再输入完全相同的提问。

| 项目 | 记录 |
| --- | --- |
| 是否提示 New session started | 是。输入 `/new` 后进入全新会话。模型自述 “this is a new session — I don't have context from a previous session”。 |
| 最终回复是否含完整命令 | 否。原句：“这次会话里没有交接单或启动命令的内容。会话是从你的这条消息开始的，之前没有待办记录、交接单文件内容或任何启动命令信息传入。因此我无法起草包含‘完整’的 README 说明。” |
| 是否调用工具 | 否。按提问要求未调用任何工具。 |
| `[P4]` 日志顺序 | 截图可见一条 `[P4] Agent 即将请求模型`（尾部）；无工具结果日志。 |

截图：

![S4 new 新会话回答](S4-new新会话回答.png)

### 3.2 图 2：恢复旧会话和新建会话的对照图

```mermaid
flowchart LR
    S((A 阶段结束<br/>Pi 已读到并回答启动命令))

    S -->|-c 恢复旧会话| C1[退出 Pi 后执行<br/>node ./packages/coding-agent/dist/cli.js -c]
    C1 --> C2[args.ts 解析 --continue / -c<br/>main.ts:479-480]
    C2 --> C3[SessionManager.continueRecent<br/>session-manager.ts:1811]
    C3 --> C4[打开当前目录最近会话文件<br/>恢复 A 阶段历史消息]
    C4 --> C5[用户输入“接着上次的待办，起草 README 启动说明……”]
    C5 --> C6[请求模型：恢复的历史消息 + 本次提问]
    C6 --> C7{回答含完整命令<br/>且没有重新读文件?}
    C7 -->|是| C8[有证据支持使用了恢复的会话历史]
    C7 -->|否或又读文件| C9[照实记录，证据不足或行为不符合预期]

    S -->|/new 新建会话| N1[交互层 /new<br/>interactive-mode.ts:3429]
    N1 --> N2[handleClearCommand → runtimeHost.newSession<br/>7117-7120]
    N2 --> N3[SessionManager.create 空会话<br/>agent-session-runtime.ts:236-243]
    N3 --> N4[聊天历史为空]
    N4 --> N5[输入完全相同的提问]
    N5 --> N6[请求模型：只有本次提问]
    N6 --> N7{回答含完整命令?}
    N7 -->|否| N8[新会话没有 A 阶段读到的启动命令]
    N7 -->|是| N9[照实记录，可能来自其他上下文]
```

### 3.3 源码核对说明

1. `-c` / `--continue` 在 `cli/args.ts` 中被解析为 `result.continue = true`；`main.ts:479-480` 遇到该标志时调用 `SessionManager.continueRecent(cwd, sessionDir)`。
2. `SessionManager.continueRecent`（`session-manager.ts:1811`）先通过 `findMostRecentSession` 找到当前目录最近的会话文件，再用 `new SessionManager(cwd, dir, mostRecent, true)` 打开它。这里第三个参数就是已有会话文件，第四个参数表示从已有文件恢复。
3. `/new` 在 `interactive-mode.ts:3429` 被识别，调用 `handleClearCommand()`；后者在 `7117-7120` 调用 `runtimeHost.newSession()`。
4. `agent-session-runtime.ts:236-243` 中，`newSession()` 使用 `SessionManager.create(this.cwd, sessionDir)` 创建新会话；若没有传入 `parentSession`，新会话不继承旧消息，因此聊天历史为空。
5. 所以两条分支的根本差别是：恢复旧会话时，模型请求带上“恢复出的历史消息 + 本次提问”；新建会话时，模型请求只带“本次提问”。如果实测中恢复分支能说出完整命令且没有重新读文件，就支持“它使用了已恢复的会话历史”的判断。

---

## 四、结论

1. **A 阶段确实发生了工具调用。** Pi 通过 `read handoff.txt` 读取了交接单，日志先出现 `[P4] Agent 即将请求模型`（决定是否调用工具），工具执行后出现 `[P4] 工具结果已加入上下文`，再出现一次 `[P4] Agent 即将请求模型`（携带工具结果生成最终回答）。这两条 `[P4]` 日志正好对应 agent loop 的“模型请求 → 工具执行 → 结果写回上下文 → 再次请求模型”边界，与 `agent-loop.ts:413`、`:285` 的源码位置一致。
2. **B 阶段两次回答的差异支持会话恢复确实生效。** 在完全相同的提问下：
   - `-c` 恢复的旧会话能看到 A 阶段历史，写出了交接单里的完整启动命令 `npm run demo -- --profile hwz-731`；
   - `/new` 新建的会话没有历史，明确回答 “这次会话里没有交接单或启动命令的内容”，写不出完整命令。
   两者都没有调用工具，排除了“从文件重新读取”的可能，因此命令来源只能是恢复的会话历史。这说明 `-c` 会把历史消息带回模型上下文，而 `/new` 会清空上下文。
3. **不符合预期的点：** 无。两次分支都按上述路径工作，截图 S2–S4 与源码分析（`SessionManager.continueRecent`、`newSession` 创建空会话）一致。

---

## 五、提交清单

个人作业仓库提交本文件 `practive-05.md`、图源 `diagram1-sequence.mmd`、`diagram2-session-restore.mmd`、可视图 `diagrams.html`，以及截图 S1–S4。

课程作业仓库 Issue：

- 标题：`实践课5：Pi Agent工具调用与会话恢复 [huangwenzuo]`
- 正文：个人作业链接。
