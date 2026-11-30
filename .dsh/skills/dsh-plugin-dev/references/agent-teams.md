# 多 agent 并行开发（Agent Teams 实操）

本仓库多次用 Agent Teams 并行做插件：Client 半边与 Host 半边同时开工、调研与实现并行、文档与代码分开。收益很大，但返工也集中在这里——历史上出现过「Lead 提前提交队友正在写的文件」「把客户端任务的 id 派给 Host 负责人」「改 README 越界被回滚」。这篇把协作协议固定下来。

核心判断：**队友的产出是「半成品 + 验证证据」，不是「可发布状态」；把半成品收成可发布状态是 Lead 的工作。**

## 1. 什么时候值得开 team

- 判据：**≥2 个互不重叠的写域**（典型：`client.js` 与 `host/**`），或「只读调研」与「实现」可以并行。
- 反例：单文件改造不要拆给两个人。真实事故：Lead 在队友仍编辑 `client.js` 时提交了一个较早快照，只能追加一次提交（+2/−12）把队友成果补回去。
- 调研也可以开 team，但必须写「只读，不要修改任何文件，产物放 `/tmp`」。

## 2. 任务单四段式

只写功能的任务单不算任务单。每份任务单必须有：**✅ 写入白名单 / ❌ 禁区 / 禁止动作 / 验收与回报**。

```text
你是 <角色名>，负责 task-<id>。

仓库 `<仓库根>`（本机路径不要写进任务单），分支 feat/<name>（不要 commit、不要切分支）。
第一步：team_task_get({task_id:"task-<id>"}) 读完整描述 →
        team_task_update({task_id:"task-<id>", expected_revision:<get 返回的 revision>, action:"claim"})。

## ✅ 写入白名单
packages/dsh-<short>/client.js、packages/dsh-<short>/locale/{zh,en}.json

## ❌ 禁区
packages/dsh-<short>/host/**、index.js、docs/、根 README、package.json

## 禁止动作
不要 commit；不要重启 DSH；不要 curl 运行中的 GUI；不要请求真实外部接口（会触发风控）。

## 任务
<要做什么 + 规格文件路径（放 /tmp）>

## 验收与回报
跑 `node --check`；能跑的单测跑掉；回报四件套：
改了什么（文件 +/−）/ 没改什么（逐条确认禁区）/ 怎么验（/tmp 脚本路径 + 输出摘要）/ 遗留与需 Lead 决策点。
完成后 team_task_update(... action:"complete")，再 send_message 给 lead。
```

写任务单的细节：

- 规格/契约文档放 `/tmp`，不要新建仓库内临时脚本；跨半边并行时，**契约字段表是唯一事实源**，先定字段再各自开工。
- 发现必须改域外文件时，**停下来在回报里说明**，不要擅自改。
- 给 teammate 的每条消息都要自包含：带上 task id、写域、分支、禁令，不要假设它记得上一轮。

## 3. 任务板纪律

- 派活前先 `team_task_get` 核对 **subject / writeScopes / owner** 三列，再发消息。真实事故：Lead 把客户端任务（task-7）派给 Host 负责人，实际该领的是 task-8；队友只能靠读描述自救。
- `claim` 前必须 `get` 拿最新 revision，完成后立刻 `complete`；revision 会变，不要凭记忆填 `expected_revision`。
- 一个任务只给一个写者；同一文件要两拨人时，先拆任务或串行。
- 用户喊停时：把 in-progress 任务删掉或改范围，不要留悬空任务。

## 4. 写域划分

- 按**文件/目录**切，不按「功能」切。常见切法：`client.js`（Client）/ `index.js` + `host/**`（Host）/ 文档与 README / 只读调研。
- Lead 自己也在写代码时，把自己的写域显式记下来；**提交前先问一句「谁的写域里还有未提交改动」**，再 `git diff <file>` 确认落盘的是最新版本。
- 测试、`node --check`、`check-plugin` 可以交给队友；**安装 profile、重启 DSH、让用户刷新、真实数据端到端、npm 发布、commit/tag/合并**只能 Lead 做。
- 真实端到端要共用登录态浏览器、会触发外部平台风控，所以队友默认禁止执行；需要时由 Lead 自己跑或明确授权。

## 5. 交接消息模板

```text
改了什么：packages/dsh-<short>/client.js（+204/−289）、locale/{zh,en}.json（meta.description）
没改什么：host/**、index.js、docs/、package.json 未动
怎么验：/tmp/<task>-verify/verify.mjs（可复跑）；node --check 通过；stub 场景 3 条全过
遗留：<需要 Lead 拍板的 1–2 点>
```

**没有「怎么验」的交接不算交接**。队友汇报里出现「已完成」但没有可复跑证据时，Lead 要追问或自己重跑，不能直接采信。

## 6. Lead 侧的集成顺序

1. 等所有相关任务 `completed`（不是「消息说完了」）。
2. 跑聚合门禁：`node --check`（含 `host/**`、`test/**`）→ `node --test` → `check-plugin [dir]`（需要时 `--repo`）。
3. 读 `git diff --stat` 与关键文件 diff，确认没有越界改动、没有把队友旧快照提交。
4. 装 profile → 重启 DSH → 让用户刷新页面 → 真实数据端到端 → 状态转换矩阵 + 亮暗/中英/空态/错误态。
5. 全部通过后才 commit / 发布。发布顺序见 `packaging-and-release.md`。

## 7. 用户喊暂停 / 需求变了

1. `interrupt_agent` 停掉相关 teammate。
2. `git status --short` + `git diff --stat` 证明工作区状态（「工作区没有留下任何改动」要能被验证）。
3. 把 in-progress 任务删掉或改范围，另开新任务。
4. 给用户决策清单：用用户语言、带例子、逐条可拍板；拍板后再派实现。

## 8. 反面案例（都真实发生过）

- **提前提交队友写域**：队友仍在改 `client.js`，Lead 提交了旧快照 → 追加提交才补全。教训：提交前问写域 + 看 diff。
- **task id 派错**：客户端任务派给 Host 负责人 → 多花两轮消息，差点跨写域改错文件。教训：派活前 `get` 核对三列。
- **越界改 README**：用户只要改根 README 与 `assets/`，Lead 顺手改了包 README → 被「等一下等一下」打断并回滚两次。教训：只改被点名的文件，改前确认目标。
- **把队友自述当验收**：队友写「已完成，未做真实端到端（会启动共享浏览器），留给 lead 联调」→ Lead 必须自己跑，不能跳过。
- **两个 agent 同时跑真实采集**：会共用浏览器 profile、触发风控；真实链路只能串行，且由 Lead 控制。
