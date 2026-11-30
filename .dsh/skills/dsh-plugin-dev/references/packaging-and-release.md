# 打包、文档与发布

本仓库只产出 **bundle**（一层 Cordis patch 的 npm 包）。用户通过 `dsh plugin add` 或插件市场安装，profile 自动维护依赖与 `dsh.profile.bundles`。

## package.json（逐字段）

```json
{
  "name": "@ultraslow/dsh-demo",
  "version": "0.1.0",
  "description": "English one-liner for npm search.",
  "license": "MIT",
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml",
    "locale/en.json",
    "locale/zh.json",
    "icon.svg"
  ],
  "keywords": ["dsh", "dsh-plugin", "deepseek-harness", "demo"],
  "homepage": "https://github.com/Hankerlove/oh-my-dsh-plugin/tree/main/packages/dsh-demo",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Hankerlove/oh-my-dsh-plugin.git",
    "directory": "packages/dsh-demo"
  },
  "bugs": { "url": "https://github.com/Hankerlove/oh-my-dsh-plugin/issues" },
  "publishConfig": { "access": "public" },
  "engines": { "dsh": ">=0.2.2-rc.1 <0.3.0" },
  "dsh": {
    "bundle": { "patch": "./cordis.patch.yml" },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": ["@deepseek-ai/dsh-client-ui-layout"]
    }
  }
}
```

| 字段 | 作用 | 常见错误 |
| --- | --- | --- |
| `exports["./client"]` | 浏览器半边入口 | 漏了 → client 根本不加载 |
| `exports["./locale/*.json"]` / `"./icon"` | 插件管理与市场展示 | 漏了 → 列表里没名字没图标 |
| `files` | npm 包实际内容（package.json/README/LICENSE 自动带） | 漏运行时文件 → 装完缺文件；把 `test/`、fixtures、截图带进去 → 包变大且可能把第三方数据发上 npm。有 `host/` 时写目录名 `host` 一项即可 |
| `scripts.test` | 单测入口（`node --test`） | 有 `test/` 却不写 → `check-plugin --tests` 跑不了，验收漏纯逻辑回归 |
| `dependencies` | 运行时依赖（如 `playwright-core`） | 误放 `devDependencies` → 用户装完缺模块；依赖要懒加载，缺失时只降级该能力 |
| `dsh.bundle.patch` | 声明这是 bundle，指明 patch 文件 | 漏了 → `dsh plugin add` 只装依赖不成层，插件不生效 |
| `dsh.client` | 声明浏览器半边 | `platform` 不是 `web` → client 不挂载 |
| `dsh.client.inject` | **只影响激活顺序**，不提供模块 | 误以为从这拿 React/服务 |
| `engines.dsh` | 安装/启动时的兼容性门禁 | 漏了退化为 peer 检查；范围写太宽会装上不兼容版本 |
| `publishConfig.access` | 公共 npm 发布 | 私有包发不上去 / 误发私有 |

内嵌第三方数据（字体子集、图标、色板）必须：源码注释写明来源与协议、许可证全文随 `files` 进包（如 `host/OFL-Inter.txt`）、README「许可证」节提一句。

纯 ESM 包不需要 `src/`、`lib/`、`tsconfig.json`，也不需要 `types` 字段和 `files` 里的构建产物——本仓库 4 个插件都是这样，这是**默认形态而不是例外**。`docs/plugin-guide.md` §3 里的 TS 链路是初始化阶段的通用模板，与仓库现状不符，不要照抄。

大中型插件（多模块 Host）在上面的模板上补三处，其余不变：

- `"dependencies"`：运行时依赖放这里（不是 `devDependencies`）。
- `"scripts": { "test": "node --test" }`：有 `test/` 就写。
- `files` 加目录名 `"host"`（整个目录进包）；**不要**加 `test/`。`exports` 仍只有 `.` / `./client` / locale / icon 四项，内部模块用相对 import，不要给 `host/*` 加 exports。

## cordis.patch.yml

```yaml
# 这一行会插入 profile 的 Loader 树；注释说清 id 与 client 半边的关系。
- insert:
    - id: demo
      name: '@ultraslow/dsh-demo'
```

- `name` 必须是**包名**（安装后由 Node 解析）。本地 `--patch` overlay 调试时才可以写绝对路径。
- `id` 在组合后的整棵树里唯一，并且与 `client.js` 的 `NS`、slot id 前缀保持一致，日志里才认得出。
- 想覆盖已有行时用 `- id: xxx` + `config:`：**patch 替换目标行的整个 config，不做深度合并**，必须重述该行需要的所有键。
- 一个 bundle 可以声明多个 patch 文件（`dsh.bundle.patch` 用数组），按数组顺序应用。

## README

用 `templates/README.template.md`。根 README 与包 README 的分工、逐条禁区、截图脱敏与 GIF 流程见 `references/readme-and-assets.md`，这里只列硬规则：

- 标题 `# 中文名 · @ultraslow/dsh-<短名>`，开头一段说清「给谁、解决什么」。
- 元信息表只写 npm 包名 / 适用 DSH 范围 / 协议，**不要写死版本号**——每次发版都要改，纯 diff 噪声。目前 `boot-skin`、`price-watch`、`todo-list` 三个包还留着「版本」行（历史遗留）；新写不要加，改到这些包时顺手删。
- 「安装方式」三段：从插件市场安装、从 npm 安装、从源码安装；后面跟卸载命令和「卸载后什么会留下」。
- 「数据与隐私」写清 `$DSH_HOME/<短名>/` 或 localStorage 的 key、是否联网、卸载是否删除；密钥/登录态存哪也要写。
- 复杂插件加「边界（不做什么）」「故障排查」「开发与验证」；开发与验证段落要保持可执行（`node --check`、`node --test`、`--dump-config`、临时 profile 的做法）。
- 不写：验证版本、用法类比、已知限制章节、实现说明、「设计文档不随仓库发布」这类元话语、包内截图。
- 截图只放仓库根 `assets/`，用 `https://raw.githubusercontent.com/Hankerlove/oh-my-dsh-plugin/refs/heads/main/assets/<文件>` 引用；截图必须用示例/虚拟数据脱敏。

根 `README.md` 同步：插件表加一行（插件 / 一句话 / npm 包名，可嵌 `assets/` 图），「插件使用」补该插件的「入口」+ 3–6 个功能点（名词短语，一行一个），标题超链接到包 README。新插件发版前确认根 README 已加它（真实事故：price-watch 发完根 README 里没有它）。

## 插件市场索引 market/index.json

DSH 的「市场」就是一份 **format 1 JSON 索引**，放在任意 https 静态主机上。本仓库的索引固定地址（两种写法目前都实测 200，新增入口用带 `refs/heads` 的那种）：

```text
https://raw.githubusercontent.com/Hankerlove/oh-my-dsh-plugin/refs/heads/main/market/index.json
# 历史写法（仓库根 README 与部分包 README 还在用）：
https://raw.githubusercontent.com/Hankerlove/oh-my-dsh-plugin/main/market/index.json
```

**不要手写这个文件。** 用本 skill 的生成脚本（随仓库跟踪，跨机器可用，不依赖任何本机路径）：

```sh
# 在仓库任意子目录执行都可以；脚本会向上定位仓库根
node .dsh/skills/dsh-plugin-dev/scripts/market-index.mjs

# 需要覆盖默认值（默认从 git remote/branch 推导，展示字段沿用旧索引）
node .dsh/skills/dsh-plugin-dev/scripts/market-index.mjs --author "Your Name" --slug owner/repo --branch main
```

数据来源：

| 字段 | 来源 |
| --- | --- |
| `name` / `version` / `engines.dsh` | 各包 `package.json` |
| `title` / `description` | 各包 `locale/{zh,en}.json` 的 `meta`（新插件先把这里写好） |
| `keywords` | 包 `package.json` 的 `keywords`（去掉 `dsh`/`dsh-plugin`/`deepseek-harness`） |
| `versions` / `publishTimestamp` | 公共 npm registry（只收已发布、非 deprecated、非 `0.0.0-*` 的版本） |
| `icon` / `homepage` / `repository` / `author` | 由 `git remote` 与目录推导；已有索引里的值优先保留 |

脚本只在 npm 上存在该版本时才写入，所以**先 publish，再生成索引**。能解析到官方 `@deepseek-ai/dsh-plugin-market-index` 时会先校验格式（解析不到只警告，不影响写出）。生成后跑一次 `check-plugin.mjs --repo` 确认版本一致。

索引结构（生成器已覆盖，这里用于排查）：

| 层级 | 字段 |
| --- | --- |
| 索引 | `format: 1`、`title`（必须有 `en`）、`description`、`plugins` |
| 插件 | `name`（npm 包名，索引内唯一）、`title`/`description`（`en`/`zh`）、`icon`（绝对 https raw URL）、`author`、`homepage`、`repository{url,directory}`、`metadata.keywords`、`versions` |
| 版本 | `version`（精确 SemVer）、`publishTimestamp`（npm 发布时间，Unix 秒）、`source{type:"npm"}`、`engines.dsh`（可选） |

- 版本按新→旧排序。
- `publishTimestamp` 一定来自 npm，不要手填。
- 索引地址必须直出 200、无重定向（DSH 不跟随重定向）。带 `refs/heads/` 的形式更稳（历史上不带它的资产链接出现过旧 404 缓存），但仓库已有的 `main/...` URL 不要为了格式统一去改。
- 生成后必须 `grep 'feat/' market/index.json`（应为空）并抽查 `icon` / `homepage` 是 `main` 上的绝对 URL——脚本在当前分支执行时可能把开发分支名写进去，且 `--branch main` 对**已存在条目**未必生效（脚本保留旧展示字段）。

## 发布流程

顺序固定，**文档先冻结再发布**（npm 同版本不可覆盖，发布后再改 README 只能 bump 新版本）：

```sh
# 0) 文档与版本冻结：根 README / 包 README / 索引源该改的一次改完
#    确认工作区干净
git status --short

# 1) 版本号（每个插件独立语义化版本，互不联动）
#    breaking → major；新功能 → minor；修复 → patch。0.x 也照此语义递增。

# 2) 认证与打包自检（认证问题交用户，不要连试三轮）
npm whoami
npm config get registry          # 必须是 https://registry.npmjs.org
npm publish --dry-run --access public

# 3) 发布到公共 npm
npm publish --access public      # 在包目录
# 或：pnpm --filter @ultraslow/dsh-demo publish --access public

# 4) 等传播并确认真的上去了（轮询 3–5 分钟）
npm view @ultraslow/dsh-demo version

# 5) 重新生成市场索引，检查分支名和 URL
node .dsh/skills/dsh-plugin-dev/scripts/market-index.mjs
grep -n 'feat/' market/index.json

# 6) 打 tag 并推送（带 scope 的 tag 要加引号）
git tag '@ultraslow/dsh-demo@0.1.0'
git push origin main --tags
```

注意：

- **发布后 tarball 404 先等**：刚发布时 packument / tarball 可能 404 数分钟（CDN 传播），等 3–5 分钟轮询 `npm view`，**不要**为了绕过缓存立刻 bump 一个版本（真实事故：差点误发 0.15.1，几分钟后自愈）。
- 本机 npm 可能配置了公司镜像（`npm_config_registry=https://bnpm.byted.org`）。**公共包要发到 `https://registry.npmjs.org`**，不要被镜像配置带偏；必要时显式 `--registry`。
- `.npmrc` 里的 token 永远不进仓库；发布前确认 `git status` 没有配置文件。
- 认证类错误（`ENEEDAUTH` / `EOTP` / 2FA）立刻停下来交用户；如果用精细令牌，一次问清是否要 Bypass 2FA，不要逐步试。
- 不要碰 npm 的 `0.0.0-stage` 占位版本（新包 staging 产物，本来就该留着）；granular token 不能 `unpublish`，只能 `deprecate`。
- git 安装（`dsh plugin add git+...`）不会自动构建，pnpm ≥10 默认拒绝执行依赖构建脚本；因此首选 npm 或 `pnpm pack` 的 tarball。
- **发布完成 = 四对齐 + 云端可读**：`npm view` 版本 = `package.json` = tag 指向 = `market/index.json` 的 `versions[0]`，且 `origin/main` 上的 raw URL 实测 200。只看本地 git 不算发完。

## PR、合并与主分支

- PR 里不要带 `docs/design` 讨论产物、`docs/research`、`/tmp` 脚本、调试文件、mp4/中间帧。`.gitignore` 目前只挡 `docs/design`、`docs/research`、`lib`、`*.tgz`；`.npmrc`、`assets/` 下的 mp4/中间帧仍需提交前人工排除。
- 合并前 `git fetch --prune`，显式比对 `git rev-parse main origin/main`；不要在过期的本地 main 上 merge（会造出假合并提交，只能 `reset --hard origin/main` 重做）。
- 破坏性操作（force-push、重写历史、直推 main、删 tag、`npm unpublish`）先问用户；执行后立刻说明影响与回退路径。
- 合并后把开发分支重置/重建到 main，不要继续在已合并的旧分支上开发。
- 收尾逐项确认：工作区干净 / 分支都在远端 / `origin/main` 内容最新（版本号与索引看云端 raw，而不只看本地 git）。

## 提交规范

Conventional Commits，scope 用插件短名：

```text
feat(demo): 新增演示插件
fix(demo): 修复暗色主题下按钮不可读
docs(demo): 补充数据位置与故障排查
chore: demo 0.1.1（市场索引补 0.1.1）
```

一条提交只做一件事；版本号、代码、文档、索引可以分多次提交，提交信息里写清为什么，不要只写「update」。

## 发布前检查清单

- [ ] `node --check` 全部 JS（index / client / host/** / test/**）通过
- [ ] `node --test`（或 `check-plugin --tests`）全绿
- [ ] `check-plugin.mjs --repo` 通过（exports/files/patch/locale/README/根 README/市场索引）
- [ ] 真实 profile 安装 + 重启 + 刷新，状态转换矩阵与亮暗/中英验收通过
- [ ] 采集/投递类插件跑过真实数据端到端；失败路径（断网/休眠/登录失效）行为已确认
- [ ] 文档已冻结：根 README、包 README、截图/GIF、索引源一次改完
- [ ] `package.json` 版本已递增；README 没有写死版本
- [ ] `npm whoami` 有输出、registry 指向公网、`publish --dry-run` 通过
- [ ] `npm publish` 成功且 `npm view` 能看到（404 时等 3–5 分钟再判断）
- [ ] tag 已推（`git tag --list` 确认），PR 不含 `docs/design` / `/tmp` 脚本
- [ ] market/index.json 重新生成并提交，`versions[0]` 是新版本，`grep 'feat/'` 为空
- [ ] 四对齐：npm = package.json = tag = index，且 `origin/main` raw URL 200
- [ ] 没有把 `.dsh/`、`docs/design/`、`docs/research/`、`.npmrc`、调试 patch 文件提交进去
