# 实践课 4：Pi Agent 的模型调用与运行流程

> 项目：`<本地源码目录 D:\pi-course\pi-hunnu-2026>`（小组 fork：`https://github.com/wzryqidong666/pi-hunnu-2026`）
> 实验代号：`P4-HWZ-20261218`（已写入项目根目录 `practice4.txt`）
> 说明：本报告按实践课 4 作业原文结构整理，含源码改动、编译记录、两次会话的实测日志与截图（S1–S6）。

---

## 一、源码修改（任务一）

在 `packages/agent/src/agent-loop.ts` 加两行日志。本仓库行号与教师演示版一致，插入位置如下（行号为改动后）：

**改动 1 —— 模型调用前（原 412 行，现 413 行）**

```diff
+ console.error("[P4] Agent 即将请求模型"); // 新增
  const response = await streamFunction(config.model, llmContext, {
      ...config,
      apiKey: resolvedApiKey,
      identity: mergeClientIdentity(DEFAULT_AGENT_IDENTITY, config.identity),
      signal,
  });
```

每次执行到这里，Agent 都准备把当前上下文交给模型调用函数。

**截图 S1**（编辑器中 agent-loop.ts 第 413 行 `[P4] Agent 即将请求模型`，下方可见 `await streamFunction(...)`）：

![S1 模型调用日志](S1-模型调用日志.png)

**改动 2 —— 工具结果加入上下文后（原 284 行，现 285 行）**

```diff
  for (const result of toolResults) {
      currentContext.messages.push(result);
+     console.error("[P4] 工具结果已加入上下文"); // 新增
      newMessages.push(result);
  }
```

该日志写在 `for` 循环内，每写入一条工具结果打印一次。

**截图 S2**（for 循环中 `currentContext.messages.push(result)` 及紧随其后的 `[P4] 工具结果已加入上下文`）：

![S2 工具结果日志](S2-工具结果日志.png)

---

## 二、重新编译与启动（任务二）

**重新编译**：在项目根目录（含根 `package.json`）执行。

```powershell
npm run build
```

构建依次编译 11 个子包。AI 包的 `generate-models` 首次需联网抓取模型目录数据；本次模型数据已在前面的构建中生成并通过校验，构建顺利完成。结尾输出 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`，`$LASTEXITCODE = 0`。

重新编译后，`packages/agent/dist/agent-loop.js` 已含两处 `[P4]` 日志（tsc 编译成功）。`node_modules/@earendil-works/pi-agent-core` 是指向 `packages/agent` 的 workspace 链接，因此 `dist/cli.js` 运行时加载的正是这份含日志的 agent 产物，日志会正常打印。

> 备选：若本机网络导致 `generate-models` 的联网抓取超时，可改用离线构建 `npm run build:offline` 复用已生成的模型目录数据，同样能完成编译。

**截图 S3**（构建结尾 `Built ...\dist\bundle (84 files, 9.4 MiB)` 与 `$LASTEXITCODE` = 0）：

![S3 重新编译](S3-重新编译.png)

**启动编译产物**：

```powershell
node .\packages\coding-agent\dist\cli.js
```

该命令直接运行编译产物（区别于实践课 3 的 `.\\pi-test.bat` 运行源码）。启动后两行 `[P4]` 日志写到终端，可能与 Pi 交互界面混在一起。

**截图 S4**（`node .\packages\coding-agent\dist\cli.js` 启动后成功打开的 Pi 交互界面）：

![S4 Pi 启动界面](S4-Pi启动界面.png)

---

## 三、对比两次运行（任务三）

同一模型，两个新会话。`practice4.txt` 内容为一行实验代号：`P4-HWZ-20261218`。

### 会话 A：直接问答

**输入指令**：请直接用一句话解释什么是 Git 分支。

- 是否调用工具：**否**——纯问答，模型直接给出回答，没有发出工具调用。
- `[P4]` 日志（按出现顺序）：`[P4] Agent 即将请求模型` → `[P4] Agent 即将请求模型`（两次；第一次请求得到回答，第二次请求判断是否结束本轮）。
- 最终回复：**Git 分支是同一代码库中一条可独立提交和演进的开发线，让你在不影响主线的前提下并行开发新功能或修复，之后再合并回主线。**
- 进入模型调用的轮数：**2 轮**；全程无"工具结果已加入上下文"日志。

**截图 S5**（会话 A 输入、模型回复、末尾 `[P4] Agent 即将请求模型`）：

![S5 会话A直接问答](S5-会话A直接问答.png)

### 会话 B：读取文件

**输入指令**：请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。

- 是否调用工具：**是**——模型发出 `read` 工具调用读取 `practice4.txt`，Pi 显示了 `read practice4.txt` 的执行记录。
- Pi 是否读到实验代号：**是**，`P4-HWZ-20261218`。
- `[P4]` 日志（按出现顺序）：`[P4] Agent 即将请求模型`（第一次，模型决定调用 read）→ `[P4] 工具结果已加入上下文`（read 结果写入上下文）→ `[P4] Agent 即将请求模型`（第二次，带着文件内容再请求模型）。
- 最终回复：**文件中的实验代号是：P4-HWZ-20261218**。
- 进入模型调用的轮数：**2 轮**（中间夹一次工具执行）。

**截图 S6**（`read practice4.txt` 工具记录、返回的代号 `P4-HWZ-20261218`、底部两类 `[P4]` 日志）：

![S6 会话B读取文件](S6-会话B读取文件.png)

---

## 四、运行流程分析

### 两类日志的含义

- `[P4] Agent 即将请求模型`：Agent 运行到 `streamFunction(...)` 调用点，准备把**当前上下文**交给模型。记录的是"一轮模型调用开始"。
- `[P4] 工具结果已加入上下文`：在 `for (const result of toolResults)` 循环里，一条工具执行结果被 `push` 进 `currentContext.messages`。记录的是"一条工具结果写入上下文"。

两者相邻出现（"工具结果已加入上下文"后紧跟"Agent 即将请求模型"），说明工具结果写完后，循环进入下一轮，Agent 带着更新后的上下文再次请求模型。

### 两次会话对比

| 项目 | 会话 A（直接问答） | 会话 B（读取文件） |
| --- | --- | --- |
| 输入 | 一句话解释 Git 分支 | 用 read 读 practice4.txt 并说代号 |
| 是否调用工具 | 否，模型直接回答 | 是，调用 `read` 读取 practice4.txt |
| `[P4]` 日志顺序 | 即将请求模型 → 即将请求模型 | 即将请求模型 → 工具结果已加入上下文 → 即将请求模型 |
| 模型调用轮数 | 2 轮 | 2 轮（中间夹一次工具执行） |
| 最终回复 | Git 分支是同一代码库中一条可独立提交和演进的开发线…… | 文件中的实验代号是：P4-HWZ-20261218 |

**谁实际读了文件？** 是 Pi（Agent）通过模型发出的 `read` 工具调用读取的，不是本地程序或我手动读的。流程是：用户给出指令 → 第一次请求模型，模型判断需要读文件并返回工具调用意图 → Agent 执行 `read` 工具读到 practice4.txt → 工具结果进入上下文 → 第二次请求模型，模型据此回答出代号。

**下一轮模型请求多带了什么？** 多带了上一轮 `read` 工具的执行结果，即 practice4.txt 的内容（实验代号 `P4-HWZ-20261218`）。这条结果作为一条消息 `push` 进 `currentContext.messages`，这正是 `[P4] 工具结果已加入上下文` 打印的时机；紧接着的 `[P4] Agent 即将请求模型` 里，模型已经能在上下文中看到文件内容，从而回答出代号。对比会话 A 没有工具结果写回上下文，因此没有第二类日志。

### 调用链路简图

```mermaid
flowchart LR
    U[用户指令] --> CA[coding-agent<br/>交互入口]
    CA --> AG[agent<br/>agent-loop 循环]
    AG -->|"[P4] 即将请求模型"| AI[ai<br/>streamFunction]
    AI -->|HTTP| M[远程模型服务]
    M -->|回复/工具调用意图| AI --> AG
    AG -->|执行 read 工具| FS[(practice4.txt)]
    FS -->|"工具结果 → push 进上下文"| AG
    AG -->|"[P4] 工具结果已加入上下文<br/>→ 再次请求模型"| AI
    AG -->|最终回答| CA --> U
```

文字版链路：`用户 → coding-agent（交互入口） → agent（agent-loop 循环） → ai（streamFunction） → 远程模型服务`；工具执行结果（如 read 的返回）由 agent 写回上下文，触发下一轮模型请求。

---

## 五、提交清单

- 个人仓库提交 `practice-04.md` + 截图 S1–S6。
- 课程仓库 Issue：标题 `实践课4：Pi Agent模型调用与运行流程 [huangwenzuo]`，正文附：

```
个人报告链接：https://github.com/asddffg11/pi-assignment-2/blob/main/practice-04.md
小组代码仓库链接：https://github.com/wzryqidong666/pi-hunnu-2026
```

> 提交前注意：截图中隐去任何授权信息。
