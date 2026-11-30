# Host 半边（index.js）

Host 半边跑在 Node 里、由 Cordis 加载，负责 HTTP 路由、磁盘、宿主服务调用。浏览器侧只拿到 JSON 和字节，拿不到 fs、进程或配置层。

## 最小契约

```js
/** 一句话说明数据放哪、暴露哪些路由、错误策略。 */
export const name = 'demo'            // 与 patch 行的 id 对齐，便于日志定位
export const inject = ['webServer']   // 硬依赖；缺一个整行不激活

export function apply(ctx) {
  // 1) 需要抢首帧的注入：同步、第一个 await 之前完成
  // 2) 路由注册：同步完成，失败可以抛（此时插件确实无法工作）
  // 3) 其它都是 ctx.effect 管理的资源
}
```

- 函数形态是默认；只有「向别的插件提供服务」才用 `export default class extends Service`。同一文件不要混用函数与 Service。
- `export const Config` 只在该插件需要在 patch 行写 `config:` 时才有意义；现有插件都没有用到。真要用时注意：**patch 覆盖目标行时是整块替换 `config`，不是 merge**。
- 不要在模块顶层做 IO 或起定时器：加载顺序、多次实例化、禁用/启用都会让你踩到。全部放进 `apply`。代码风格跟随所改文件（`host/`、`index.js` 用 2 空格；不要全文件重排）。

## 资源与生命周期

```js
ctx.effect(() => {
  const timer = setInterval(tick, 30_000)
  return () => clearInterval(timer)       // 必须返回清理函数
}, 'demo: clock')

ctx.effect(
  () => ctx.webServer.register({ kind: 'prefix', path: '/demo/state', handler: serveState }),
  'demo: state route',
)
```

- 每一个注册都要有自己的 `ctx.effect`；标签会在 debug/日志里出现，统一写成 `<短名>: <用途>`。
- `ctx.webServer.register` 返回 disposer；把它交给 `ctx.effect`，禁用插件时路由才会消失。
- 禁用→启用（HMR 换行）时同一个 `apply` 会重新跑一遍，所以任何全局单例状态都要可重入。

## 调度与休眠唤醒

- 周期性任务用一个 `ctx.effect` 管住全部定时器（`setInterval` + 重启后的一次性 `setTimeout` 补采），cleanup 里把它们和子资源（浏览器、子进程）一起收掉。
- **休眠/唤醒必须单独处理**：笔记本合盖或空闲休眠后会周期性「维护唤醒」几秒又睡回去，正好落在这一拍里的网络/浏览器操作会超时，看起来像「站点限频」或「页面打不开」，其实是假阳性。做法：每次 tick 记 `lastTickAt`，若 `now - lastTickAt > 3 * tickMs`（判成「刚睡过」），本拍只更新 `lastTickAt` 并直接返回，**不采集、不写失败状态、不推失败卡**；下一拍系统仍醒着才真正执行。
- 还没有 `lastTickAt` 的第一次 tick 也走同一条保护路径（冷启动别抢第一拍）。
- 启动后补采用一次性 `setTimeout`（几秒后），不要等一个完整周期。
- 判定抽成纯函数（`isWakeUpGap(gapMs, { tickMs, factor })`）并补单测，`factor` 可注入方便测试。

## 可选服务：不要写成静态 inject

```js
// 可选依赖：有就用，没有就降级
if (typeof ctx.inject === 'function') {
  ctx.inject(['yaml'], (sub) => {
    // sub.yaml 可用；子 fiber 卸载时这里的注册随之回收
  })
}
const connection = typeof ctx.get === 'function' ? ctx.get('connection') : undefined
```

静态 `inject` 里的服务缺失会让整行处于 pending；对装饰性插件来说这等于「插件不工作」。凡是「没有它也能退化」的能力，一律用 `ctx.inject` / `ctx.get`。

## 路由

`ctx.webServer.register({ kind: 'prefix', path, handler })`，`handler(req, res)` 是裸 Node 请求响应，状态码/头/body 都要自己写。prefix 路由意味着 `path` 下的子路径都会进同一个 handler，用 `req.url` 自己分流。

```js
function sendJson(res, status, body) {
  const text = JSON.stringify(body)
  res.writeHead(status, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' })
  res.end(text)
}

function serveState(req, res) {
  try {
    sendJson(res, 200, { ok: true, state: readState() })
  } catch (error) {
    warn(error)
    sendJson(res, 500, { ok: false, error: 'demo: internal error' })
  }
}
```

要点：

- 先 `ensureStore()`（`mkdir -p` + 默认配置），但**用 try/catch 包住**：HOME 只读不能让插件加载失败，之后每次写入在各自 handler 里失败即可。
- 每个 handler 自己兜底。装饰性插件的 handler 永不抛异常——抛出去会变成宿主日志里的未处理错误，严重时影响请求管线。
- 路由注册失败有两种可接受处理，选一个并在注释里写清理由：**catch + `logger.error` + return**（装饰性插件优先保证 GUI 能打开，只牺牲自己的功能；price-watch 默认）或**向上抛**（加载期报一次清楚错误，代价是这一行不激活；boot-skin 与脚手架默认）。handler 内部的错误永远不要抛，只能是 `{ ok: false, error }` 或 4xx/5xx。
- 读请求不要缓存磁盘内容：配置以文件为唯一真相，每次请求重新读，第二个窗口/另一个进程才能一致。
- 变更请求（POST/PUT/DELETE）必须先过安全围栏，见下。
- 大响应（媒体）才需要 Range/ETag/304；用 `createReadStream` + `pipeline`，不要 `readFile` 整个 80MB 视频进内存。

### 路由模块化

路由超过 3 个、或 handler 要访问多个领域模块时，不要在 `index.js` 里堆 `if (url === ...)`：

```js
// host/routes.js
export function createRouter({ store, logger, actions }) {
  return function handler(req, res) {
    /* 按 method + path 分流 */
  }
}

// index.js
const handler = createRouter({ store, logger, actions })
ctx.effect(
  () => ctx.webServer.register({ kind: 'prefix', path: '/demo', handler }),
  'demo: routes',
)
```

- `actions` 是「Host 能做什么」的显式清单，由 `index.js` 装配后注入 router；router 不 import collector，测试能用假 actions。
- 分流规则、状态码映射、404/405 兜底、body 上限都留在 router 内；`index.js` 只管装配与生命周期。
- 一个 bundle 只注册**一个**前缀路由（`/price-watch`），不要为每个接口注册一次。

## 安全围栏（插件路由不在 web token 后面）

```js
function isForeignRequest(ctx, req) {
  try {
    const connection = typeof ctx.get === 'function' ? ctx.get('connection') : undefined
    const reject = connection?.requestRejection
    if (typeof reject === 'function') return Boolean(reject.call(connection, req))
  } catch {
    /* 围栏自身失败：退到下面的 Origin 校验 */
  }
  const origin = req.headers.origin
  if (!origin) return false
  try {
    return new URL(origin).host !== req.headers.host
  } catch {
    return true
  }
}

if (isForeignRequest(ctx, req)) return sendJson(res, 403, { ok: false, error: 'forbidden' })
```

配套硬约束：

- **body 上限**：读 body 时累计字节数，超限立即 `req.destroy()` 并返回 413；不要先把超限内容缓冲下来再判断。
- **上传白名单**：`mime → 扩展名` 一张表同时当白名单；每槽位单独体积上限；落盘文件名用内容哈希，不用用户文件名（用户文件名只作为展示字段，且要限长、去控制字符）。
- **探测/子进程**：命令用绝对路径或明确 PATH，`env` 显式传入，超时必须有。
- 全局配置类写入（比如改 profile 的 `cordis.patch.yml`）属于危险操作：先读、校验 YAML 是序列、再做原子写，失败回滚；不要把用户的其它行改坏。

### 三种来源校验做法（按优先级）

1. `ctx.get('connection')?.requestRejection(req)`，拿不到服务再退 `Origin`/`Host` 同源（`dsh-boot-skin/index.js`，**新代码首选**）。
2. 没有 `connection` 服务时用 `sec-fetch-site`（必须是 `same-origin` / `none`）+ `Origin`/`Host` 同源（`dsh-price-watch/host/routes.js`）。
3. 两者都不做是**事故**：`dsh-skill-mcp-manager` 的 `/skill-mcp` 变更路由目前没有来源校验，`readBody` 超限只 reject Promise、没有 `req.destroy()`——**不要照抄这一段**。body 上限必须是「累计字节超限 → `req.destroy()` → 回 413 并 return」，否则请求还在继续收字节。

## 持久化

- 目录：`$DSH_HOME/<短名>/`，`$DSH_HOME = process.env.DSH_HOME || join(homedir(), '.dsh')`。**不要写项目目录**（用户的项目目录会被 git 跟踪、会被同步、会被别的工具扫描）。
- 原子写：写 `config.json.tmp` → `renameSync`。读之前不锁文件；出现解析错误就把坏文件复制成 `.bak`，落回默认值继续，绝不让一次坏文件让插件永久失败。
- 读时保留 `revision`（如 `sha1(配置 + 媒体元数据)`）给前端做 cache-busting 和「配置是否变化」判断。
- 需要跨窗口一致时，每次请求重新读，不用内存缓存当真相。
- 卸载插件不删用户数据，但 README 的「数据与隐私」要写清位置和清理方式。

## 外部投递与密钥

需要把结果推到外部（飞书等）时：

- **密钥永不回传**：所有返回配置的接口把 secret 抹成 `appSecretSet: true/false`；前端只显示「已设置 / 未设置」和一个「重新设置」输入框。
- **空值语义**：部分更新的 POST 里，secret 传空字符串表示**不修改**，不是清空。这条必须被单测覆盖，否则用户改个采集频率就把凭据弄丢了。
- **不要清洗凭据**：不 trim、不做大小写/空白归一，免得把有效 secret 改坏。
- **投递幂等**：对卡片**实际展示的字段**做指纹（如 sha1），与上次相同就只存数据、不推送；推送只尝试一次，不重试、不退避；结果落盘（`state.delivery` + 追加日志），面板能显示最近一次结果与失败原因。
- **投递失败不能挡住数据**：渲染/上传失败退回纯文本卡；缺配置报 `skipped: 'no-config'`（不写状态、不刷日志）；网络/权限错误给人话化原因。
- 需要图片/附件时，自定义机器人 webhook 通常发不了图，得用企业自建应用（tenant token → 上传图片拿 `img_key` → 发卡片）；token 缓存到过期前，失效只刷新一次并重放当前请求，不做循环重试。
- 凭据落盘位置写进 README「数据与隐私」，并说明卸载不删除。

## 错误分类

把「这次失败该怎么办」做成**分类函数**，不要散落在各处的 `if`：

- **网络类**（DNS 失败、连接重置、超时、刚休眠）→ 静默，按较短固定间隔补采（如 15 分钟；具体值按平台风控取保守值），不推失败通知。
- **会话类**（登录过期、浏览器 context 失效）→ 丢弃会话等待重建，同样不打扰用户。
- **业务/风控类**（限频页、业务错误码）→ 记录原因，跳过本轮（可以顺延一个周期）。
- 分类函数放 `host/net.js` 之类的小模块，返回带 `code` 的错误类型，并补纯单测。
- 失败原因要能显示给人看，但原始异常只进日志；不要把 `page.goto: Timeout` 原文直接透传到界面或投递卡片。

## 浏览器自动化采集（可选）

需要读「登录后才知道」的页面时，用 `playwright-core` 驱动**用户本机已有的 Chrome**（不要下载 Chromium、不要打包浏览器）：体积小，而且登录态要复用用户真实的 profile。

- **依赖懒加载**：模块级 `let playwright = null` + 失败重试时间窗，用 `createRequire` 从包目录解析；模块缺失只让「该能力不可用」，把 `loadError` 暴露到面板，**不能影响插件加载**。
- **放 `dependencies`**（不是 `devDependencies`），否则用户装完是空的。
- **目录与登录**：profile 目录放 `$DSH_HOME/<短名>/browser/`；只有「登录」这一个交互流程开可见窗口，采集一律 headless 后台跑；UA 要覆盖掉 `HeadlessChrome` 字样（否则站点会拒绝）。
- **降级粒度**：一行数据失败只丢那一行（保留静态字段、价格置 `null`），不要 abort 整轮；确实无法解析时退回上一版行为并在结果里标 `partial`。
- **可测性**：解析、排序、UA、URL 组装全部抽成纯函数导出，单测只测这些；**测试里不要启动浏览器**。
- 不要跟验证码对抗，也不要提交订单；README「数据与隐私」写明确。
- 用户机器休眠后浏览器会话经常失效：把它归到「会话类」错误，下次采集重建 context，不要每次唤醒都推失败卡。

## 只读独立页（手机/外部入口）

需要「用手机看」或「从外部消息点进来」时，加一个**只读独立页**：

- Host 侧直接 `sendHtml()` 一段纯 HTML（inline CSS/JS、无 CDN、无构建），只读同一套 JSON API，不写任何状态。
- 入口 URL 用 `ctx.webServer.getOrigin()` 拼（不要写死 `127.0.0.1`），允许用户配置的 base URL 覆盖；把它放进通知卡片/消息按钮里。
- 页面要自适应窄屏，并声明 `color-scheme: light dark`。

## 测试与 fixture

本仓库只在 price-watch 落了完整单测，新写大中型插件照做：

- 用 Node 内置 `node --test`，不引测试框架；`package.json` 写 `"scripts": { "test": "node --test" }`。
- 只测纯函数与 fixture 驱动的解析/存储/卡片渲染；**不联网、不启动浏览器**（浏览器逻辑先抽纯函数）。
- 真实响应脱敏后放 `test/fixtures/<源>/`，并**必须**写一个 `README.md`：来源 URL/接口、采集日期、删掉了哪些字段、口径说明。`test/` 不进 npm `files`。
- 需要磁盘的测试用 `mkdtemp(join(tmpdir(), '<plugin>-'))`，结束即删；**不要**写真实 `$DSH_HOME`。
- 存储清理能力（如 `GET /api/storage` + `POST /api/storage/cleanup`）只删自己制造的残留（`*.removed` 这类），逐个删、可重入，并在 README 写明删什么。

## 首帧注入（只有全屏装饰才需要）

`ctx.on('webserver/index-inject', (table) => …)` 在宿主渲染 HTML 时被同步调用一次：

```js
ctx.effect(
  () => ctx.on('webserver/index-inject', (table) => {
    try {
      if (!Array.isArray(table)) return
      if (!shouldCover()) return
      table.push({ kind: 'style', text: COVER_STYLE })              // 内联 style
      table.push({ kind: 'script', placement: 'head', text: GUARD }) // head 里的脚本
    } catch {
      /* 配置读失败绝不能影响页面渲染 */
    }
  }),
  'demo: first-paint cover',
)
```

三条血泪规则（来自 `dsh-boot-skin`）：

1. **必须同步注册**：宿主在启动时只收集一次行表，`apply` 里第一个 `await` 之前就要把 handler 注册上。
2. **必须带超时兜底**：客户端模块可能根本没跑到（插件刚被移除、模块报错），脚本里要有 `setTimeout(release, 10000)`，否则界面永远被盖住。
3. **隐藏根节点用 `opacity: 0`，不要 `visibility: hidden`**：后者会让窗口拖动区（`-webkit-app-region`）的重算失效，出现「第一次能拖、之后拖不动」。

## 与 Client 半边的分工

Host 只信自己解析出来的上下文：会话 id 由浏览器传，但工作区路径必须由 Host 自己从会话服务解析，不接受浏览器传来的任意路径。浏览器传「想做什么」，Host 决定「允许做什么」，并把结果以 JSON 返回。

## Host 半边自检

- [ ] `node --check index.js` 通过；有 `host/**`、`test/**` 时逐文件通过（`check-plugin` 已覆盖）
- [ ] 每个注册都有 `ctx.effect` + 清理函数；定时器 cleanup 里连子资源（浏览器、子进程）一起收
- [ ] 多路由已拆到 `host/routes.js`，`index.js` 只做装配
- [ ] 变更路由有围栏、有 body 上限（超限 `req.destroy()`）、有 MIME/体积校验
- [ ] 所有 handler 都有 try/catch，错误变成响应
- [ ] 数据目录在 `$DSH_HOME`，原子写，坏文件可恢复
- [ ] 可选服务用 `ctx.inject`/`ctx.get`，缺失时降级
- [ ] 密钥不回传、空值不覆盖、日志不打印凭据
- [ ] 失败已分类（网络 / 会话 / 业务），网络与会话类不打扰用户
- [ ] 有单测：纯函数 + fixture，不联网、不启浏览器
- [ ] 禁用插件后路由 404、无残留定时器/子进程/浏览器
