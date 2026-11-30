---
name: dsh-plugin-dev
description: 在 oh-my-dsh-plugin 仓库开发、修改、验证、发布 DSH（DeepSeek Harness）Web UI 插件的端到端工作流与仓库规范：新增 packages/dsh-* 插件、写 index.js 与 client.js（slot、主题 token、locale、__ModuleLoader__）、大型数据面插件的 host/ 多模块与单测、打包与 exports/files 自检、装进 profile 验证、更新包 README 与根 README、重新生成 market/index.json、版本号与 npm 发布、打 tag、多 agent 并行开发，排查「装了但界面没出现 / 装完缺文件 / 改了没生效」。只要用户提到 DSH 插件、packages/dsh-、cordis.patch.yml、插件市场索引、dsh plugin add 或给插件发版，就使用本 skill，即使没说「插件开发」四个字。
---

# DSH 插件开发（本仓库工作流）

这个 skill 把 oh-my-dsh-plugin 仓库已经踩过的坑固化成流程：插件形态怎么选、两个半边怎么写、怎么本地验证、怎么发版并同步文档与市场索引，以及怎么用多个 agent 并行开发再把产出收成可发布状态。目标是让你不用重新读一遍 `app.asar`、不用凭记忆猜 API，也不要在打包、验收和发版这类机械步骤上翻车。

## 0. 先读事实源（按顺序，别跳过）

1. **代码即权威**：`packages/*/{package.json,index.js,client.js,host/**,test/**}` 与 `market/index.json` 是唯一裁判。`docs/plugin-guide.md` 停在 2026-11-09 仓库初始化阶段，里面 `src/` → `lib/` 的 TypeScript 构建链路、`@hankerlove` scope、`build` 后发布、`types` 字段都与现状不符（4 个插件全是纯 ESM、无构建），只能当「bundle/patch/profile 层叠的概念说明 + 官方教程索引」读。发现 guide 与代码冲突：信代码，并顺手把 guide 那一段改掉。
2. **照最新最复杂的插件抄**：`dsh-price-watch`（多模块 Host + 上百条单测 + 登录态浏览器采集 + 飞书投递 + 只读手机页，先读它 `index.js` 顶部注释）、`dsh-boot-skin`（首帧注入 + 主题 token）、`dsh-skill-mcp-manager`（Host 数据面 + 会话/工作区服务；**但它的变更路由没有来源校验、body 超限未 `req.destroy()`，这一处不要照抄**）、`dsh-todo-list`（纯浏览器插件 + localStorage）。动手前先 `read` 对应文件，照抄结构和错误处理，不要另发明一套。
3. **`docs/research/03-dsh-api-surface.md`**（如果仓库里有）：宿主扩展点实测清单（slot 名、`--dsw-*` token、事件、官方模板原文）。这个调研包默认不入库，换机器时可能没有；没有就改查运行中 DSH 的随包文档/源码或官方文档，仍然不要猜 slot 名和 token。
4. URL 类事实（npm 包页、市场索引格式、官方文档）：需要确认时再查，不要写进 skill 当常量。

**最重要的判断**：装饰性插件必须「失败也不影响 GUI」。这是 4 个插件共同的最高设计约束（见各 `index.js` / `client.js` 顶部注释）。写代码时先问：这里失败会不会让用户打不开界面？会，就必须降级。

## 1. 三十秒决策：形态与规模

| 需求 | 形态 | 文件 |
| --- | --- | --- |
| 只加界面/交互，数据存浏览器 | **Client-only**（推荐默认） | `index.js` 只有 `export function apply() {}`；全部逻辑在 `client.js` |
| 要读写本机文件、上传媒体、探测端口、调宿主服务 | **Host + Client（轻）** | 两边都写，浏览器通过 `/前缀/...` 路由和 Host 通信；`index.js` 单文件即可 |
| 要采集网络数据、驱动浏览器、对外投递、渲染图片、提供独立页面 | **Host + Client（大型数据面）** | `index.js` 只装配，业务拆到 `host/`，纯逻辑进 `test/`；照 `packages/dsh-price-watch` |
| 要给别的插件提供服务 | **Service 类** | `export default class extends Service`，本仓库目前没有先例，慎重 |
| 需要 TypeScript 类型/编译 | **本仓库不用** | 4/4 插件纯 ESM、无 `tsconfig.json`、无 `build`。不要为了「类型检查」引入 `src/` → `lib/`；真要引入是仓库级决策，先改 `docs/plugin-guide.md` 并把根 `pnpm build` 补齐 |

红线：浏览器侧不做文件 IO（没有 Node fs）；Host 侧不碰 DOM。跨半边一律走 HTTP 路由 + JSON，Host 只信自己解析出来的会话/工作区，不信浏览器传来的路径。

用户没说清形态时，按「最快能验证」的方向给建议：先做 Client-only 跑通可见效果，需要持久化再升级为 Host + Client。一旦出现「网络采集 / 浏览器自动化 / 外部投递 / 图片渲染 / 独立页面」中的任意一项，就别再往单个 `index.js` 里塞，按 §2.1 拆。

## 1.5 开工前的三道闸（不通过就别写代码）

1. **需求闸**：新插件或大改版，先产出「用户视角的交互模型 + 待决策点清单」，用用户的语言 + 举例，让用户逐条拍板，再派实现任务。真实教训：采集频率模型没拍板就开工，被用户「暂停一下 A1，这个我们需要讨论」中途叫停；返工成本远高于先讨论 20 分钟。
2. **视觉闸**：视觉/图表类改动，先在 `/tmp` 里用真实数据出 2–3 个样例图给用户选，选定后再改仓库代码。真实教训：为了画折线图引入无头 Chrome，被用户否掉并重写为纯 JS 渲染。
3. **依赖闸**：新增任何运行时依赖、系统级依赖（无头浏览器、原生库）或外部平台调用前，先问一句「能不能零依赖做到」，并把后果写进包 README 的「可选依赖」。采集/投递类还要先定三件事：默认频率取保守值、是否依赖登录、失败时要不要打扰用户（推失败卡片 / 静默重试 / 跳过本轮）。

## 2. 搭骨架

优先用脚本生成，再按需改。本 skill 的脚本在 `<本 skill 目录>/scripts/`（在本仓库里就是 `.dsh/skills/dsh-plugin-dev/scripts/`），它们会从当前目录向上自动定位仓库根，所以在仓库任意子目录都能执行（示例路径按仓库根写，在子目录里执行时换成相对路径）：

```sh
node .dsh/skills/dsh-plugin-dev/scripts/scaffold-plugin.mjs \
  packages/dsh-demo \
  --name @ultraslow/dsh-demo \
  --title-zh 演示插件 --title-en "Demo plugin" \
  --desc-zh "一句话说明" --desc-en "One-line summary"
```

脚本只生成 **Client-only / 轻 Host** 骨架（纯 ESM，双半边，无构建、无 `host/`、无 `test/`、无运行时依赖）：

```text
packages/dsh-<short>/
├── package.json        # bundle 声明 + client 声明 + 打包清单
├── cordis.patch.yml    # 往 profile 的插件树里插一行
├── index.js            # Host 半边（Node/Cordis）；Client-only 时为空 apply
├── client.js           # 浏览器半边（window.__ModuleLoader__）
├── locale/zh.json      # 插件管理/设置里的展示名与描述（meta.title / meta.description）
├── locale/en.json
├── icon.svg            # 64×64 圆角方块，市场与插件列表都用它
└── README.md
```

命名规则（不要临时发挥）：

| 项 | 规则 | 例 |
| --- | --- | --- |
| 目录 | `packages/dsh-<短名>` | `packages/dsh-boot-skin` |
| npm 包名 | `@ultraslow/dsh-<短名>`（无 scope 时优先 `dsh-<短名>`；名字被占则用 scope） | `@ultraslow/dsh-todo-list` |
| patch 行 `id` | 短名，全树唯一 | `boot-skin` |
| `client.js` 的 module id | **必须等于 npm 包名** | `@ultraslow/dsh-boot-skin` |
| commit scope | 短名 | `feat(boot-skin): ...` |
| tag | `<包名>@<版本>`（带 scope、要加引号） | `@ultraslow/dsh-todo-list@0.2.0` |

`package.json` 每个字段都有用途，别删：`main`/`exports` 让 Host 与 Client 半边都能被解析（`exports["."]` 必须有；`main` 建议保留），`exports["./client"]` 是浏览器产物入口，`exports["./locale/*.json"]` 与 `exports["./icon"]` 是插件管理器的展示元数据，`files` 决定 npm 包里到底有什么，`dsh.bundle.patch` 声明这是一层 patch，`dsh.client` 声明有浏览器半边，`engines.dsh` 决定安装/启动时的兼容性检查（新包必须写，范围取当前运行时实测可用的区间）。字段模板与解释见 `references/packaging-and-release.md`。

`files` 与 `exports` 漏一个运行时文件，本地怎么都正常，装到别的 profile 就缺文件——这是最容易发生、最难排查的一类问题。写完立刻跑检查脚本（现在会查 `host/**`、`test/**` 语法与 `files` 对 `host/` 的覆盖）：

```sh
node .dsh/skills/dsh-plugin-dev/scripts/check-plugin.mjs packages/dsh-demo
```

### 2.1 大型插件（多模块 Host）

一旦 Host 半边有「网络采集、浏览器自动化、投递、渲染、独立页面」中的多项，**不要再往 `index.js` 里堆**，照 `packages/dsh-price-watch` 的形态拆：

```text
packages/dsh-<short>/
├── index.js          # 只放 apply()：建 store → 装配 actions → 注册路由 → 注册心跳；
│                     # 顶部注释写清数据面 / 频率模型 / 投递模型 / 调度 / 失败策略
├── client.js         # 仍是单文件（浏览器侧没有 bundler，不能拆），用 // #region 分区
├── host/             # 运行时模块，进 npm 包（files 里写 "host" 一项即可）
│   ├── routes.js     # HTTP：createRouter({ store, logger, actions })，一个前缀路由内按 method+path 分流
│   ├── store.js      # 持久化 / 迁移 / 清理（原子写、坏文件恢复、容量统计）
│   ├── net.js        # 错误分类与重试常量
│   ├── util.js       # 日志、日期、纯函数工具
│   └── <领域模块>/    # 如 collect/（采集）、notify + card（投递）、chart（渲染）、page.js（只读页）
└── test/             # node --test，不进 npm 包
    ├── <模块>.test.js
    └── fixtures/<源>/  # 真实响应 fixture + README 写来源 / 采集日期 / 脱敏内容
```

约定：

- `index.js` 只做装配与生命周期；`actions` 是「Host 能做什么」的显式清单，注入 router，这样 router 不 import collector，测试能用假 actions。
- `host/**` 是**运行时**代码（必须进 `files`）；`test/**` 是开发期代码（**不要**进 `files`：fixture 可能有脱敏后的第三方数据，且白增包体积）。
- `client.js` 不要拆成多个文件；超过 ~800 行就用 `// #region <主题>` 分区（现有 4 个插件都这么做，price-watch 有 19 个 region）。
- `package.json` 额外要有：运行时依赖放 `dependencies`（不是 `devDependencies`，否则用户装完是空的）、`"scripts": { "test": "node --test" }`、`files` 含 `"host"`。
- 不要给 `host/*` 加 `exports`；Host 内部用相对 import 即可。

细节（路由模块化、调度与休眠唤醒、浏览器采集、外部投递与密钥、错误分类、只读页、测试与 fixture）见 `references/host-half.md`。

## 3. 写 Host 半边（需要路由/持久化时）

单文件 Host 照 `packages/dsh-boot-skin/index.js`；多模块 Host 照 `packages/dsh-price-watch/index.js` + `host/*`。两种都要在顶部注释写清数据放哪、暴露哪些路由、错误策略。结构上：`export const name`、`export const inject = ['webServer']`；`export function apply(ctx)` 里按「首帧注入 → 路由注册 → 其它资源」顺序注册，所有注册都包在 `ctx.effect(() => disposer, '标签')` 里。

必须遵守的几条：

- **`inject` 只放硬依赖**；可能不存在的服务（`agents`、`tools`、`connection`、`yaml`）用 `ctx.inject([...], (sub) => {})` 或 `ctx.get('name')`，缺失时降级而不是让整行不激活。
- **路由**用 `ctx.webServer.register({ kind: 'prefix', path, handler })`，`handler(req, res)` 自己写状态码、头、body。注册要同步发生在 `apply` 里。路由注册失败有两种可接受处理，选一个并在注释里写清理由：**catch + `logger.error` + return**（装饰性插件优先保证 GUI 能开，只牺牲自己的功能；price-watch 的默认）或**向上抛**（加载期报一次清楚错误，代价是这一行不激活）。**handler 内部的错误永远不要抛**，只能是 `{ ok: false, error }` 或 4xx/5xx。
- **插件路由不在 web token 后面**。任何变更请求先过 `ctx.get('connection')?.requestRejection(req)`，没有该服务时退化为 `sec-fetch-site`（必须是 `same-origin`/`none`）+ `Origin`/`Host` 同源校验；body 有硬上限，超限立即 `req.destroy()`，不能只拒绝 Promise。
- **数据只写 `$DSH_HOME/<短名>/`**（`process.env.DSH_HOME || ~/.dsh`），绝不写项目目录。配置用「临时文件 + rename」原子写，每次请求重新读；文件损坏就移到 `.bak` 并用默认值继续，不要把整个插件拖挂。HOME 只读时加载仍要成功。
- **外部投递与密钥**：密钥原文绝不出 Host（接口只回 `appSecretSet: boolean`）；「部分更新」里空字符串表示不修改，不是清空；不要 trim 凭据；投递做内容指纹去重、只尝试一次、不重试，失败退回纯文本卡而不是挡住数据。
- **失败分类**：把「这次失败该怎么办」做成函数而不是散落的 `if`——网络类静默按较短间隔补采、会话类丢弃后重建、业务/风控类记录原因跳过本轮；分类逻辑放纯函数并补单测。
- 首帧场景才用 `ctx.on('webserver/index-inject', (table) => table.push({ kind: 'style', text }, { kind: 'script', placement: 'head', text }))`：必须同步、在第一个 `await` 之前注册，并带超时兜底脚本，避免客户端模块没跑到时界面永远不出现。

可直接抄的片段、安全围栏三种做法、休眠唤醒与浏览器自动化约定见 `references/host-half.md`。

## 4. 写 Client 半边

`client.js` 是**单文件**（浏览器侧没有构建步骤，不能 `import` 兄弟文件），固定形状：

```js
window.__ModuleLoader__.load({
  id: '@ultraslow/dsh-demo',
  factory(require) {
    const React = require('react');
    const h = React.createElement;
    return {
      name: 'demo',
      inject: ['slots', 'locale'],   // 只放「一定有提供者」的服务！
      apply(ctx) { /* 用 ctx.effect 注册一切 */ },
    };
  },
});
```

规则（每条都对应一次真实故障）：

- React 从 `require('react')` 取宿主的共享实例，**不要**打包/CDN/UMD 第二份 React。
- 超过 ~800 行就用 `// #region <主题>` 分区（constants / locale bridge / HTTP / dictionaries / styles / atoms / charts / 各视图 / page），region 名用「领域」而不是「组件名」。
- **静态 `inject` 只放「Web UI 里一定有提供者」的服务**：`slots`、`locale`、`theme`、`sessions`、`workspaces` 已实测安全（todo-list 静态注入 `theme`、skill-mcp-manager 注入 `sessions`/`workspaces`）。其中 `slots`/`locale` 由 Web 应用基线提供（boot-skin、todo-list 并未在 `dsh.client.inject` 里列 locale 提供者包也能用）；**其余服务**才用「提供它的 client bundle 是否出现在 `package.json` 的 `dsh.client.inject` 里」核对——`theme` ← `@deepseek-ai/dsh-client-ui-theme`，`sessions` ← `@deepseek-ai/dsh-api-session-controller`，`workspaces` ← `@deepseek-ai/dsh-api-workspace-controller`。没有把握的一律用 `ctx.inject([...], ready => …)` / `ctx.get()` 动态接。静态依赖缺一个，这个 entry 就停在 `pending`，而 web boot 把「非 active 的 client entry」当致命错误——**整个界面打不开**。
- `apply` 整体 `try/catch`，装饰性插件失败只 `console.error` 后静默退出，绝不向外抛。
- 每项注册（`<style>` 节点、定时器、事件、token 覆盖、audio）都用 `ctx.effect(() => cleanup, '标签')`；`ctx.slots.inject(owner, () => ctx.slots.register(...))` 用 folding 写法，父 slot 折叠时自动卸载。
- 文案走 `ctx.locale.register(NS, { zh, en })` + `ctx.locale.bind(NS)`；需要在渲染逻辑里判断当前语言（不只是取文案）时用 `ctx.locale.getSnapshot()`，并在 `ctx.locale.subscribe(...)` 里同步语言标记 + 触发重渲染。`bind` 可以在 `register` 之前调用。`locale/*.json` 里的 `meta` 是给插件管理器的，不是运行时字典。
- **颜色只用 `--dsw-*` token**：能只靠 `--dsw-alias-*` 解决就不写暗色分支（price-watch 的做法，暗色自动跟随）；确实要按明暗给不同值时才用 `body[data-ds-dark-theme]` 选择器或 `ctx.on('theme/change')`；不要用 `prefers-color-scheme`（DSH 主题可与系统不同）。常用 token 族还有 `--dsw-radius-*`、`--dsw-focus-ring-*`、`--dsw-elevation-*`。硬编码浅色会导致暗色下不可读（真实回归：`fix(todo-list): 修复深色主题下计数角标与实心控件不可读`）。
- **UI 文案默认不加**：操作说明、免责声明、格式规则、数据口径行、实现流程、首次引导一律不写进界面，需要说的写进包 README 的「边界」。写任何一句界面文字前先问「删掉它，用户会不会做错事」。本仓库为此删过 18 处文案（见 `references/ux-copy-and-layout.md`）。
- 数据存浏览器时 key 带版本 `dsh.<插件>.v<N>` 并写迁移；卸载/升级不能让旧数据把新界面打崩。
- 布局选择见下表；`shell.overlay` 在 frame 的 stacking context 里，全屏片头/壁纸这类要真正压住所有东西的层才需要直接挂 `body` 并自己收尾（照 `dsh-boot-skin/client.js` 的理由注释写进代码）。

常用 slot（除 `settings.general.item` 外均已在本仓库实测使用；更多官方 slot 见 `docs/research/03-dsh-api-surface.md`）：

| slot | 用途 | 例子 |
| --- | --- | --- |
| `shell.overlay` | 整窗浮层：悬浮卡片、提醒、全屏装饰 | `dsh-todo-list` |
| `conversation.composer.dock` | 输入框下方的 dock | `dsh-boot-skin` 的会话探测 |
| `conversation.session.header.actions` | 普通会话头部工具条 | `dsh-skill-mcp-manager` 的齿轮 |
| `conversation.hero.options` | 新建会话（blank/hero）输入框上方 | `dsh-skill-mcp-manager` 的 `◎` 入口 |
| `sidebar.panellist` | 侧栏全局面板图标（点开对应 keyed 面板） | `dsh-price-watch` 的价格标签 |
| `main` | keyed 整页面板（`{ name: 'main', key: '<id>' }`），最复杂插件的落地形态 | `dsh-price-watch` 的整页监控面板 |
| `settings.plugins.tab` | 设置 → 插件 里的独立页签 | `dsh-boot-skin` 设置页 |
| `settings.general.item` | 设置 → 通用 里的一行（来自官方插件研究，本仓库未用） | 主题、快捷键类插件 |

`ctx.slots.register` 的 options 形态取决于 slot：list 类（`shell.overlay` / `sidebar.panellist` / `conversation.hero.options`）要 `name` + `id` + `order`（可见项加 `label`）；keyed 类（`main`）要 `name` + `key`，**不要**塞 `id`/`order`。需要按会话取上下文时用 `inject: (sessionId) => ({...})` 往组件 props 里喂数据，而不是在组件里自己猜。

做整页面板/新入口前，先读 `references/ux-copy-and-layout.md` §3：照抄宿主同类页面（插件页 / 自动化任务页）的标题、留白、主按钮样式与术语，不要自己发明配色和按钮层级。

## 5. 文档与素材（和代码同等重要）

三层文档，别混：

1. **根 `README.md`**（给还没装的人）：简介 / 插件列表（插件 · 一句话 · npm 包名，可嵌 `assets/` 图）/ 安装方式（市场 · npm · 源码 + 卸载）/ 插件使用（每个插件一条「入口」+ 3–6 个功能点，一行一个名词短语，标题即超链接指向包 README）/ 许可证。**不写**版本变更、路线图、开发说明、环境要求、数据与隐私、已知限制、发布状态列。
2. **包 `README.md`**（给已经装了的人）：能做什么 / 安装方式 / 使用 / 边界（不做什么）/ 数据与隐私 / 故障排查 / 开发与验证 / 许可证。**不写**版本号、验证版本、用法类比、已知限制、实现说明、「设计文档不随仓库发布」这类元话语、截图。
3. **`market/index.json`**：不要手改，用本 skill 的生成脚本重算（见 §7）。新插件只要 `locale/*.json` 的 `meta` 写好了就会自动进索引。

几条硬规则：

- **不写死版本号**：`chore: skill-mcp-manager 0.1.2（README 去掉版本号…）` 就是在修这个。目前 `boot-skin`、`price-watch`、`todo-list` 三个包的元信息表还留着「版本」行（历史遗留）；新写不要再加，改到这些包时顺手删掉。
- **截图/GIF 只放仓库根 `assets/`**，用 `https://raw.githubusercontent.com/Hankerlove/oh-my-dsh-plugin/refs/heads/main/assets/<图>` 引用；包内不放 `docs/` 截图。截图必须用示例/虚拟数据，不暴露真实工作区、真实 Skill/MCP 配置、真实账号信息。
- 新插件发版前确认根 README 已加该插件（真实事故：price-watch 0.15.0 发完根 README 里没有它）。
- 索引源与 icon 的 URL 只要**直出 200、无重定向**即可（DSH 不跟随重定向）。新增资产用 `refs/heads/main/...`（历史上不带它的资产链接出现过旧 404 缓存）；仓库已有的 `main/...` URL 不要为了「格式统一」去改，避免无意义 diff。

根 README 的精确写法、包 README 禁区清单、截图脱敏与 GIF 流程见 `references/readme-and-assets.md`。

## 6. 验证：两层门禁（谁跑哪一关）

### 6.1 机器门禁（自测/teammate 跑，全绿才交）

1. **语法**：`check-plugin` 已覆盖全部运行时与测试 JS；想单独快速查可以 `find . -name '*.js' -not -path './node_modules/*' -exec node --check {} \;`（在包目录执行）。
2. **单测**：`cd packages/dsh-<short> && node --test`（或 `pnpm --filter @ultraslow/dsh-<short> test`）。新写 Host 模块时同步补 `test/<模块>.test.js`；测试只跑纯函数与 fixture，**不要联网、不要起浏览器**。
3. **打包自检**：`node .dsh/skills/dsh-plugin-dev/scripts/check-plugin.mjs [packages/dsh-<short>]`，加 `--tests` 会对有 `test/` 的包用 `node --test` 跑一遍（要求 `package.json` 写了 `scripts.test`，否则只 WARN 跳过；仓库约定 `scripts.test` 就是 `node --test`）。它只做确定性检查：`index.js`/`client.js`/`host/**`/`test/**` 语法、`exports`/`files` 对运行时文件的覆盖（含 `host/`）、patch 行与包名、locale 成对与 meta、client module id、README 必备章节（多数是 WARN）。加 `--repo` 再校验根 README 的插件表链接与 market 索引版本一致。

### 6.2 Lead 集成门禁（必须亲自跑，队友做不到）

4. **安装进 profile**：优先用 DSH 的 `plugin_manager` 工具（`install_bundle` + 包目录绝对路径）；命令行等价物是 `dsh plugin --profile <profile> add ./packages/dsh-<short>`。**不要手写 profile 的 package.json / cordis.patch.yml，也不要在 profile 目录里跑 pnpm**——那正是 `dsh plugin` 在维护的东西。装完确认 profile 的 `package.json` 里出现 `link:` 依赖，且 `dsh.profile.bundles` 含本包名。
5. **重启并观察加载**：Host 改动需要重启 DSH；只改 `client.js` 时禁用→启用插件并**刷新页面**（`Cmd+R` / `Ctrl+R`；浏览器缓存的 client bundle 只有刷新才换）。启动日志里不应出现 `did not activate` 或该插件名相关报错。
6. **状态转换矩阵**（每个入口走一遍；静态首屏正常不算验过）：

   | 步骤 | 看什么 |
   | --- | --- |
   | 首次安装 → 重启 DSH | 插件行激活、无 `did not activate`、首帧不闪 |
   | 只改 client.js → 禁用→启用 → 刷新页面 | 新 bundle 生效 |
   | 新建会话（blank / hero） | 入口是否出现 |
   | 已有会话 / 切换会话 | 入口与数据跟着切 |
   | 改设置（上传素材 / 改参数） | 立即生效 + 重启后保留 |
   | 写→读（创建一条记录） | 列表页立刻出现，数量达标 |
   | 手动触发一次任务 | 结果与投递都符合预期，边界与 README 一致 |
   | 禁用插件 → 卸载 | UI / 样式 / token 覆盖 / 定时器 / 监听全部消失，无残留行 |
   | 重新启用 | 数据迁移正常，旧数据不把新界面打崩 |

7. **真实数据端到端**：采集/投递/浏览器类插件必须用真实接口和真实登录态跑通一次最小闭环；休眠、断网、登录过期各演一次（或明确写进 README 的「边界」）。**队友跑不了这一关**（要共用登录态浏览器、会触发风控），别拿队友的「已完成」当验收。
8. **视觉与交互**：亮色/暗色各一遍，逐控件看文字/边框/角标/hover，不只看有没有报错；表单和交互收尾清单见 `references/ux-copy-and-layout.md`；图表必须标轴名 + 单位 + 唯一口径。
9. **失败策略**：无服务/无权限/无网络时降级不崩；错误文案人话化（不要直接把 `page.goto: Timeout` / `Protocol error` 抛给用户），原始异常进日志。
10. **发布前再跑一次** `check-plugin --repo`，确保文档、索引、版本三处一致。

「装了但界面没出现」的排查顺序：profile 里有没有 link 依赖 → `dsh.profile.bundles` 有没有包名 → 重启日志有没有跳过该 bundle（`engines.dsh` 不满足会被跳过）→ 页面是否刷新过 → DevTools Console 是否有 client entry 报错。完整清单见 `references/pitfalls.md`。

## 7. 发布

顺序固定，**文档先冻结再发布**：

```sh
# 0) 文档与版本冻结：根 README / 包 README / 索引源该改的一次改完
#    发布后再改 README 只能 bump 一个新版本重发（npm 同版本不可覆盖）

# 1) 认证与打包自检（认证问题交用户，不要连试三轮）
npm whoami
npm config get registry        # 必须指向 https://registry.npmjs.org
npm publish --dry-run --access public

# 2) 发布（每个插件独立语义化版本，互不联动）
npm publish --access public    # 或在仓库根：pnpm --filter @ultraslow/dsh-<short> publish --access public

# 3) 等 registry 传播：轮询 npm view（3–5 分钟）
npm view @ultraslow/dsh-<short> version

# 4) 重新生成市场索引并 grep 分支名
node .dsh/skills/dsh-plugin-dev/scripts/market-index.mjs
grep -n 'feat/' market/index.json

# 5) 打 tag 并推送（带 scope 要引号）
git tag '@ultraslow/dsh-<short>@0.1.0' && git push origin main --tags
```

发布相关的硬规则：

- **npm 同版本不可覆盖**：`publish` 成功后再改 README/文档，只能 bump patch 重发（真实事故：0.15.0 发布后 20 分钟内连改三版 README，被迫补发 0.15.1）。所以文档、README、索引相关改动必须在 publish 前完成。
- **发布后 404 先等，不要 bump**：刚发布时 packument / tarball 可能 404 数分钟（CDN 传播），先等 3–5 分钟轮询 `npm view`；不要为了绕过缓存多打一个版本号。
- **认证类错误（`ENEEDAUTH` / `EOTP` / 2FA）立刻停下来交用户**，不要重试三轮。
- **索引生成后必须核对**：`grep 'feat/' market/index.json` 应为空；`--branch main` 对已存在条目未必生效（脚本会保留旧展示字段），必要时手工修正并复查 `icon`/`homepage` 绝对 URL。
- **不要碰 npm 的 `0.0.0-stage` 占位版本**（新包 staging 产物，本来就该留着）；granular token 不能 `unpublish`，只能 `deprecate`。
- **发布完成 = 四对齐 + 云端可读**：`npm view` 版本 = `package.json` = tag 指向 = `market/index.json` 的 `versions[0]`，且 **`origin/main` 上的 raw URL 实测 200**。只看本地 git 不算发完。
- PR 里不要带 `docs/design` 讨论产物、`/tmp` 脚本、调试文件。合并前 `git fetch --prune` 并比对 `git rev-parse main origin/main`；不要在过期 main 上 merge。合并后把开发分支重置/重建到 main。

发版清单、market 索引字段、npm/registry 细节见 `references/packaging-and-release.md`。

## 8. 提交与仓库卫生

Conventional Commits，scope 用插件短名；一条提交只做一件事（代码 / 测试 / 文档 / 版本号可以分开，也可以在小改动时合并，但不要顺手改无关文件）。示例：

```text
feat(boot-skin): 新增开屏视频与壁纸插件
fix(todo-list): 修复深色主题下计数角标不可读
chore: skill-mcp-manager 0.1.2（索引补 0.1.2）
docs: 根 README 增加插件市场安装说明
```

提交前 30 秒（每次都要做）：

- `git status --short` 逐项确认；只 `git add <具体路径>`，不用 `git add -A`。
- 必须排除：`docs/design/` 下的设计文档与讨论产物、`docs/research/`、`/tmp` 脚本、调试 patch、本机 profile 的 link 依赖、`assets/` 里的 mp4 与中间帧、`.npmrc`。
- 设计/契约/讨论文档只留本机（`.gitignore` 已含 `/docs/design/`、`docs/research/`），README 与代码注释都不要链接它们（写「本地笔记，未入库」）。
- 改 README/文档走最小 diff：只增不重排，不顺手改没被点名的文件；先确认是根 README 还是包 README（真实事故：两次被「等一下，不要修改原来的整体框架 / 不需要改 packages 里的 readme」打断并回滚）。
- 合并后把开发分支重置/重建到 main，不在已合并的旧分支上继续开发。
- 收尾三件事：工作区干净、分支都在远端、`origin/main` 内容最新（版本号与索引看云端 raw，而不只看本地 git）。

## 9. 用 Agent Teams 并行开发（Lead 视角）

值得开 team 的判据：**≥2 个互不重叠的写域**（如 `client.js` vs `host/**`），或调研与实现可并行。单文件改造不要拆给两个人。

- **任务单四段式**：✅ 写入白名单 / ❌ 禁区 / 禁止动作（不 commit、不切分支、不重启 DSH、不 curl 真实接口）/ 回报要素。只写功能、不写禁区的任务单不算任务单。
- **任务板纪律**：派活前 `team_task_get` 核对 subject / writeScopes / owner 三列；`claim` 前先拿最新 revision；完成立刻 `complete`。revision 会变，不要凭记忆填。
- **一个文件同一时刻只有一个写者**：Lead 提交前先问「谁的写域还有未提交改动」，再 `git diff <file>` 确认落盘的是最新版本。真实事故：Lead 提交了队友正在编辑的 `client.js` 旧快照，只能追加一次提交把队友成果补回去。
- **交接四件套**：改了什么（文件 +/−）/ 没改什么（逐条确认禁区）/ 怎么验（`/tmp` 脚本路径 + 输出摘要）/ 遗留与需 Lead 决策点。没有「怎么验」的交接不算交接。
- **用户喊「暂停 / 等一下 / 我们先讨论」**：先 `interrupt_agent`，再 `git status` + `git diff --stat` 证明工作区状态，然后改/删 in-progress 任务，最后给决策清单（用用户语言 + 举例）。
- **只能 Lead 亲自做**：真实端到端、安装/重启/让用户刷新、`npm publish`、`git commit/push/tag/合并/历史操作`、最终视觉验收。队友的产出是「半成品 + 验证证据」，不是「可发布状态」。
- 队友之间对「静态 inject 该放什么」这类规范有分歧时，以代码与已发版插件为准（本 skill §4 已给出判据），不要按记忆投票。

任务单模板、写域划分、交接模板、暂停/返工协议与反面案例见 `references/agent-teams.md`。

## 参考文件

本 skill 位于仓库的 `.dsh/skills/dsh-plugin-dev/`（该目录随仓库跟踪，其它 `.dsh/` 内容不入库）。下面的脚本路径都按这个位置写；skill 装到别处时替换成实际路径——脚本本身会自动定位仓库根，不依赖任何本机绝对路径。

| 文件 | 什么时候读 |
| --- | --- |
| `references/host-half.md` | 写 `index.js`、加路由、做持久化/上传/安全围栏、多模块 Host、调度与休眠、浏览器采集、外部投递与密钥、错误分类、只读页、测试与 fixture |
| `references/client-half.md` | 写 `client.js`、选 slot、接主题/国际化/样式、处理布局陷阱、大文件分区 |
| `references/ux-copy-and-layout.md` | 写任何界面文案/布局/表单/图表之前；用户说「删掉这个提示」时 |
| `references/readme-and-assets.md` | 写根 README / 包 README、放截图或 GIF、做插件市场入口时 |
| `references/packaging-and-release.md` | 改 `package.json`、写文档、发 npm、更新市场索引、发布前检查 |
| `references/agent-teams.md` | 要把任务拆给多个 agent、或把队友产出合进主干时 |
| `references/pitfalls.md` | 验收前、排查问题时、以及想改既有实现之前 |
| `templates/README.template.md` | 写包 README |
| `scripts/scaffold-plugin.mjs` | 新建插件包（仅小/轻 Host 骨架） |
| `scripts/check-plugin.mjs` | 每次改完 `package.json`/文件结构/代码后自检（`--repo` 查文档与索引，`--tests` 跑单测） |
| `scripts/market-index.mjs` | 发版后重新生成 `market/index.json` |

如果做完发现某条流程和仓库现状不一致，**先信代码**（`packages/` 与 `market/index.json`），再回来更新这个 skill 和 `docs/plugin-guide.md`——两者都应该是活的，冲突时以代码为唯一裁判。
