# 踩坑目录（全部来自本仓库真实提交/调试）

按「症状 → 原因 → 做法」组织。验收前过一遍，能省掉大部分返工。

## 加载与生效

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| `dsh plugin add` 成功但界面没变化 | 包没有 `dsh.bundle.patch`，只装成普通依赖；或 profile 的 `dsh.profile.bundles` 没加入 | 检查 `package.json` 的 `dsh.bundle`；看 profile 的 `package.json` 是否有包名；重启 DSH |
| 启动日志里插件被跳过 | `engines.dsh` 与运行中的 DSH 不兼容；或 bundle 解析不到 | 调到匹配的 DSH 版本范围，或升级包 |
| 改了 `client.js` 但表现没变 | 浏览器缓存了旧的 client bundle | 禁用→启用插件后**刷新页面**；只热换宿主行不够 |
| 改了 `index.js` 但没生效 | 宿主侧代码需要重新加载 | 重启 DSH，或 disable→enable 触发 HMR |
| 整个 Web UI 打不开，日志说 `web boot: N entry did not activate` | client `inject` 里有服务没人提供，entry 停在 pending | 静态 `inject` 只留 `slots`/`locale`；其余用 `ctx.inject`/`ctx.get` |
| 插件装完缺文件 / 报 `Cannot find module` | `files` 或 `exports` 漏了运行时文件 | 跑 `scripts/check-plugin.mjs`，把 `index.js`/`client.js`/patch/locale/icon 全列上 |
| 直接改 profile 文件后状态错乱 | 有人手写了 profile 的 `package.json` / patch，或手动跑了 pnpm | 只用 `plugin_manager` 的 install/remove 或 `dsh plugin --profile <p> add/remove` |

## 视觉与布局

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 暗色主题下文字/角标看不清 | 硬编码浅色，没有用 token | 全量改用 `--dsw-*`，暗色用 `body[data-ds-dark-theme]`，亮暗各验一次 |
| `z-index` 设了很大还是不覆盖 | 祖先 `transform`/`filter`/`contain` 形成 stacking context | 真正全屏的层挂 `document.body`，并在代码注释里写清理由 |
| 浮层挡住整个界面点击 | `shell.overlay` 容器 `pointer-events:none` | 子元素显式 `pointer-events:auto`，遮罩自己处理 Esc/点击关闭 |
| 窗口拖不动（第一次能拖、之后不行） | 盖住了顶部约 48px 的 `-webkit-app-region` 拖动区；或隐藏根节点用了 `visibility:hidden` | 不盖拖动区；隐藏根用 `opacity:0` |
| 启动先闪一下裸界面再出现片头 | client slot 挂载晚于首帧 | 用 Host 的 `webserver/index-inject` 提前注入 style/script 盖板，并带 10s 超时兜底 |
| 片头把界面永久卡住 | 客户端模块没跑到，盖板没人释放 | 注入脚本里必须有超时释放；Host 读配置失败时不要注入 |

## 数据与生命周期

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 项目目录被插件数据污染 | 把配置写到了 cwd/工作区 | 一律写 `$DSH_HOME/<短名>/` |
| 配置文件写一半断电变坏，插件从此加载失败 | 直接 `writeFile` | 临时文件 + rename；坏文件移 `.bak` 后用默认值继续 |
| 第二个窗口看不到另一个窗口的修改 | 用了内存缓存当真相 | 每次请求重新读文件 |
| 插件禁用后样式/定时器还在 | 注册没有对应 disposer | 所有注册进 `ctx.effect`，禁用后逐项验证 |
| 卸载后拖拽/焦点/键盘行为异常 | 全局事件监听没解绑 | 监听器成对注册/解绑，`ctx.effect` 返回 cleanup |
| 升级后旧 localStorage 数据把界面打崩 | 数据结构变了没有迁移 | key 带版本 + 显式迁移；读失败回默认值 |

## Host 安全与边界

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 变更接口被任意网页调用 | 插件路由不在 web token 后面，且没做来源校验 | 先 `connection.requestRejection`，退化 Origin/Host 同源校验 |
| 超大 body 把进程内存打满 | 没有读 body 上限 | 累计字节超限立即 `req.destroy()` + 413 |
| 上传了未知类型文件，静态服务后变成风险 | MIME 没白名单 | `mime → 扩展名` 白名单 + 每槽体积上限 + 哈希文件名 |
| 浏览器传个 `/etc/passwd` 就能读 | 接受浏览器传来的路径 | 浏览器只传会话 id，路径由 Host 从会话服务解析 |
| 只读 HOME 导致插件直接加载失败 | `ensureStore()` 没有兜底 | mkdir/写默认配置 try/catch，后续写操作各自报错 |

## 文档与发版

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 每次发版都产生一堆 README diff | 包 README 写死了版本号 | 不在 README 写版本；只写 npm 包名/适用范围/协议 |
| 插件页截图 404 / 包体积变大 | 截图放在包内 `docs/`，或用了会变的路径 | 截图统一放 `assets/`，用 `refs/heads/<分支>` 的 raw 绝对链接 |
| 市场里看不到新版本 | 只发 npm，没重新生成索引；或插件还没 publish 就生成索引 | 先 `npm publish`，再跑 `scripts/market-index.mjs`，最后 `check-plugin.mjs --repo` |
| 索引源添加失败 | URL 有重定向、带用户名/密码或 `#` 片段 | 用 raw.githubusercontent 直出地址 |
| tag 推不上去 / 写错 | 带 scope 的 tag 没加引号被 shell 解释 | `git tag '@ultraslow/dsh-x@0.1.0'` |
| 公共包发到了公司镜像 | 本机 registry 指向 bnpm | 显式 `--registry https://registry.npmjs.org`，发完 `npm view` 验证 |
| 误提交 `.dsh/`、`docs/research/`、`.npmrc`、mp4/中间帧 | 没看 `git status` | 提交前 `git status --short` 逐项过；`.gitignore` 只挡了 `docs/design`、`docs/research`、`lib`，`.npmrc` 与 assets 下的中间产物要人工排除 |

## 界面内容（用户视角）

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 面板上印着操作说明/免责声明/格式规则/口径行 | 把 README 内容写进了 UI | 删掉，改写进包 README「边界」；见 `ux-copy-and-layout.md` §1 |
| 界面出现 `/Applications/...`、`/Users/...` 绝对路径 | 直接把源码/本机路径显示出来 | 显示包名或相对路径；完整路径不进 UI/文档/skill |
| 新建会话时入口不出现 | 只注册了会话头部 slot | 同时接 blank/hero slot，见 SKILL.md §4 slot 表 |
| 同一数字在两处不一致（工具数 0 vs 有工具） | 两处各查一次 | 单一数据源；做不到就先不显示 |
| 动态表单第一行删不掉 | 删按钮只绑了 index>0 | 首行也要能删/清空 |
| 表单行内元素上下错位 | label/输入/按钮未基线对齐 | 统一行高 + `align-items:center`，逐行比对 |
| 用户看到 `page.goto: Timeout`、`Protocol error` 原文 | 异常直接透传到界面/投递 | 翻译成一句话 + 保留 detail 到日志 |
| 图表没有轴名/单位 | 只画了曲线 | 横纵轴都要标题+单位，口径唯一 |
| 为排查在界面加「诊断区/按钮」 | 让用户当调试器 | 用 /tmp 脚本、Host 日志、临时构建；诊断面板不进发布版 |
| 第一次操作正常、第二次失效 | 状态未复位 / 事件只绑一次 | 显式验「第 2 次及以后」 |

## 协作与写域（多 agent）

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 队友的改动在提交里「少了」 | Lead 提前提交了队友正在写的文件旧快照 | 提交前问「谁还有未提交改动」+ `git diff <file>`；一文件一写者 |
| 队友改错文件 / 跨写域 | 任务单只写功能、没写禁区 | 任务单四段式：写域/禁区/禁止动作/回报；见 `agent-teams.md` |
| task id 派错 | 没核对 subject/writeScopes/owner | 派活前 `team_task_get` 三列对齐 |
| 用户喊停后工作区有半成品 | 只中断了 agent，没清任务/验工作区 | interrupt → `git status` 证明 → 改/删任务 → 给议程 |
| PR 里混进设计文档/讨论记录 | 调研产物落在仓库 | 写 `/tmp` 或 `.gitignore`；提交前 `git status` 逐项过 |
| 顺手改了没被要求的 README | 想「一并优化」 | 只改被点名的文件；要改先问（真实被打断两次） |

## 采集与外部数据（运行时）

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 休眠唤醒后采集报错/推失败卡 | 唤醒窗口里网络与浏览器还没就绪 | 心跳大空档只记时间不采集，下一拍再采；网络/会话类失败静默补采 |
| 匿名态拿不到真实价格 | 数据源要求登录态 | 复用已登录持久 profile；未登录时显示「需登录」而不是空列表 |
| 采集结果条数不达标（TOP10 只有首屏） | 列表没滚动加载 | 采集逻辑显式滚动/翻页，并断言数量 |
| 浏览器会话失效（`Target.createTarget` 等） | 休眠后 Chrome 被挂起/回收 | 归类为可恢复错误，丢弃 context 重建；不推失败卡 |
| 外部平台限频/风控页 | 触发太快 | 请求间隔做礼貌 pacing（不是额度）；风控页跳过本轮并顺延；默认频率取保守值 |
| 密钥被改频率时清空 | 空字符串被当成「清空」 | 部分更新里空值 = 不修改；单测覆盖 |
| 密钥出现在日志/接口响应 | 直接打印/返回配置 | 只回 `appSecretSet`；日志脱敏；错误信息不带凭据 |
| 投递失败但数据也丢了 | 渲染/上传失败 abort 整轮 | 退回纯文本卡；数据先落盘，投递只是附加动作 |

## 发布与云端

| 症状 | 原因 | 做法 |
| --- | --- | --- |
| 发布后改 README 要再发一版 | npm 同版本不可覆盖 | 文档先冻结再 publish；后补只能 bump patch（真实：0.15.0→0.15.1） |
| `npm view` 读不到新版本，以为失败 | CDN 传播延迟 | 等 3–5 分钟轮询；不要 bump 版本绕过（同现象出现过两次） |
| 市场索引 icon/homepage 指向 `feat/xxx` | 生成时按当前分支写，且 `--branch` 对已有条目无效 | 生成后 `grep 'feat/'` + 手改并复查 URL |
| 在过期本地 main 上 merge 出假合并提交 | 没先 fetch | `git fetch --prune` + 比对 `rev-parse main origin/main`，过期就 reset |
| 删 npm 的 `0.0.0-stage` 被 403 | 那是 npm 内部 staging 产物，不是垃圾 | 不要删；granular token 只能 deprecate，不能 unpublish |
| 清理没做完就结束 | 只看本地 git | 收尾三件套：工作区干净 / 分支在远端 / 云端 raw 内容最新 |

## 设计层面的提醒

- **装饰性插件的失败优先级**：宁可「什么都没加」，也不要让 GUI 挂掉。所有 `apply`、所有 handler、所有 fetch 都要有失败路径。
- **不要把宿主私有实现当契约**：类名、内部事件、未公开服务都会随版本变。优先 slot、token、公开服务；确实需要读宿主源码时（如 `dsh-skill-mcp-manager` 读 rank 表），必须有内置回退值，并在设置页显示「读到了什么」。
- **不要为单个会话硬编码**：会话/工作区数据用 slot props 或 `ctx.sessions`/`ctx.workspaces` 快照，切换会话后要能跟着变。
- **别让「一次性验证」污染真实 profile**：要么用专门的 dev profile，要么验收后删掉；真实 profile 里的 link 依赖只用于本地开发，不要把个人的 link 路径带进提交。
