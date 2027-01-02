# DSH WorkBuddy Connect Plus（优化版）

> **这不是原作者的仓库，是第三方改造版。**
> 上游：[corrinehu/dsh-workbuddy-connect](https://github.com/corrinehu/dsh-workbuddy-connect)（原作者 **Corrine Hu**，MIT）
> 上游最后发版 **0.7.9**（2026-10-19）后停止更新；截至本文撰写，上游 GitHub 仓库已不可访问，npm 上的 0.7.9 仍可安装。
> 本仓库只保留**为适配更新版 DSH 和修复实际使用问题**所需的改动。
>
> **npm 包名：[`dsh-workbuddy-connect-plus`](https://www.npmjs.com/package/dsh-workbuddy-connect-plus)**（带 `-plus` 是为了避开上游占名）。
> ⚠️ 自 **1.1.0** 起，插件以安装包名 `dsh-workbuddy-connect-plus` 注册宿主补丁与前端模块（DSH 0.4 按包名索引）；写死在代码里的内部 HTTP 路由 `/plugins/dsh-workbuddy-connect/*` 与用户设置键**保持不变**。详见下方「命名说明」。

## ⚠️ 先看这里：该拉哪个版本

本仓库按时间递进迭代过下面这些版本，**当前推荐 `1.2.0`（已在本机桌面端 DSH 0.4.0-rc.2 安装验证，并已发布到 npm / GitHub Release）**：

| 版本 | 改了什么 | 有 CN 提示词修复？ | 建议 |
|---|---|---|---|
| `0.7.9-local.1` | 只放宽版本门禁（`engines.dsh` + 6 个 peer 统一为 `>=0.2.1-rc.2 <0.4.0-0`），代码一行未改 | ❌ 没有 | 仅作历史对照，**不要用** |
| `0.7.9-local.2` | 在 local.1 基础上修 **DSH 0.3 图片请求接口不兼容**（`withLegacyImageBudget`） | ❌ 没有 | 中间态，**不要用** |
| `0.7.9-local.3` | local.2 + **内嵌国内版 system 提示词补丁**（`sanitizeCnSystemMessages`，直连 CN 网关时避免 400 / code 11128） | ✅ **有** | 历史版本 |
| `1.0.0` | local.3 + **11128 处理全面升级**（前缀匹配 / 大小写不敏感 / 18 条规则 / 中性开头自愈 / 覆盖 assistant 历史） | ✅ **强化** | 历史版本（门禁最高放行到 DSH 0.3.x） |
| `1.1.0` | 1.0.0 + **DSH 0.4 兼容**：门禁上限放宽到 `<0.5.0-0>`；补齐图片请求预算字段（`requestImageBudgetCount` / `maxRequestImages` / `imageOffloadCountQuantum` / `maxImageBytes`），修复带图请求预算算出 `NaN` 的问题；**包身份对齐到安装包名**（`cordis.patch.yml` 的 `name`、前端模块注册 id、`BUNDLE_NAME`、设置卡片 key），修复 0.4 下宿主/前端加载失败 | ✅ **同 1.0.0** | 上一版 |
| **`1.2.0`** | 1.1.0 + **修复长会话/大上下文下 WorkBuddy 请求被上下文中间层误判为「无主」而拒绝**：本地回环中转（shim）用 `AsyncLocalStorage.snapshot()` 把发起请求的 DSH 会话上下文带过回环，上游 `fetch` 重新归属到发起会话；旧 DSH 无 `prepareHeaders` 时自动退回原路径 | ✅ **同 1.0.0** | ✅ **用这个（当前 `latest`）** |

**一句话：用 `1.2.0`。** 它已经构建为 `build/1.2.0/dsh-workbuddy-connect-plus-1.2.0.tgz`，通过本地 14 项冒烟测试、7 项上下文桥接测试与桌面端安装验证，并已发布到 npm（`latest`）与 [GitHub Release `v1.2.0`](https://github.com/Mynaniao/dsh-workbuddy-connect-plus/releases/tag/v1.2.0)。下面几行是历史版本的来龙去脉，留着是为了让你看清楚每一步为什么改。

```text
版本号 = 上游版本 + 迭代号
0.7.9            ← 上游最后发版
0.7.9-local.3    ← 本仓库完整版
```

## 为什么需要这个分支

1. **上游钉死 DSH 版本**：`engines.dsh` 和 6 个 `@deepseek-ai/dsh-*` peer 都写死 `0.2.1-rc.2`，DSH 一升级（现在到 `0.4.0-rc.1`）就会被门禁判为不兼容，只能靠 `compatibility.json` 豁免，很脆。本仓库从 local.1 起放宽为 `>=0.2.1-rc.2 <0.4.0-0`，**1.1.0 进一步放宽到 `>=0.2.1-rc.2 <0.5.0-0`**，覆盖 0.2.1-rc.2 ~ 0.4.x。
2. **DSH 0.3 改了图片请求接口**：`dsh-attachment-local` 的 `validateTarget` 从 0.2.x 的 `{width,height,maxBytes}` 改成 0.3.x 的 `{width,height,maxImageBytes,imageTargetBytes}`，且要求 `imageTargetBytes <= maxImageBytes`。上游的 `withLegacyImageBudget` 只处理到 0.1.x，0.3 下每次带图请求直接抛
   `AttachmentError: Image request maxImageBytes must be a positive integer.`（`INVALID_ATTACHMENT_REF`）。
3. **国内版（CN 网关）会被提示词审查拦截**：WorkBuddy 国内版网关按句型特征检查 system 消息，命中就回 `400 / code 11128 /「请求被拦截，请重新发送」`。补丁做的是**同义改写**（不删句、不丢语义）。
4. **DSH 0.4 的图像预算字段要补齐**：0.4.0-rc.1 的 `dsh-llm-pi-ai` 用 `resolveImageRequestBudget` 读取 profile 的 `maxRequestImageBytes` / `requestImageBudgetCount` / `maxImageBytes` / `requestImagePixelBudget`。1.0.0 的 `REQUEST_IMAGE_BUDGETS` 缺 `requestImageBudgetCount`、`maxImageBytes` 等字段，单图目标字节会算成 `NaN`（0.3 也缺这些字段，只是没有在这里暴露）。**1.1.0 按 0.4 内置默认值补齐**，带图请求恢复正常。

## 安装

### 方式一：npm 装（推荐）

[![npm](https://img.shields.io/npm/v/dsh-workbuddy-connect-plus?label=npm&color=cb3837)](https://www.npmjs.com/package/dsh-workbuddy-connect-plus)

```powershell
dsh plugin --profile <你的profile> add dsh-workbuddy-connect-plus
```

`<你的profile>` 一般是 `web`（网页版）或 `desktop`（桌面版）。

**桌面版（Electron）不能用 CLI**，会被硬拒：
`error: profile "desktop" is managed exclusively by the Electron application`。
桌面端请在 **设置 → 插件 → 搜索 `dsh-workbuddy-connect-plus` → 安装**。

### 方式二：npm 页面直接下载 tarball

不想用命令行就手动下：

1. 打开 [npm 页面](https://www.npmjs.com/package/dsh-workbuddy-connect-plus)
2. 点右侧 **「Download tarball」**（直链：`https://registry.npmjs.org/dsh-workbuddy-connect-plus/-/dsh-workbuddy-connect-plus-1.2.0.tgz`；也可直接装本仓库的 `build/1.2.0/dsh-workbuddy-connect-plus-1.2.0.tgz`）
3. 装本地包：

```powershell
dsh plugin --profile <你的profile> add "file:D:/下载/dsh-workbuddy-connect-plus-1.2.0.tgz"
```

桌面版则走 **设置 → 插件 → 从本地安装**，选那个 tgz。

### 方式三：从 GitHub 源码装（需要 git）

```powershell
# 指定 tag（稳定）
dsh plugin --profile <你的profile> add "github:Mynaniao/dsh-workbuddy-connect-plus#v1.2.0"

# 或 clone 下来自己改
git clone https://github.com/Mynaniao/dsh-workbuddy-connect-plus.git
cd dsh-workbuddy-connect-plus
dsh plugin --profile <你的profile> add "link:$PWD"
```

### 版本一览

| 渠道 | 版本 | 说明 |
|---|---|---|
| **npm** | `1.2.0`（`latest`） | 推荐。补丁已内嵌，装完即用；兼容 DSH 0.4 |
| **GitHub Release** | [v1.2.0](https://github.com/Mynaniao/dsh-workbuddy-connect-plus/releases/tag/v1.2.0) | 与 npm 同一份代码 |
| 旧版 | `1.1.0` / `1.0.0` / `0.7.9-local.3` | 仅历史对照 |

> **关于 npm 版本列表里的 `0.0.0-stage`**：那是 npm 索引期间留下的占位版本，删不掉（bypass-2FA 令牌无权删除），**不影响安装** —— `latest` 现在指向 `1.2.0`，`1.1.0` / `1.0.0` 等旧版本仍可在版本列表中查到。

装完**必须完全退出 DSH 再重开**（host 端代码只在启动时加载）。

## 命名说明（重要）

| 层面 | 值 | 为什么 |
|---|---|---|
| **npm 包名** | `dsh-workbuddy-connect-plus` | `dsh-workbuddy-connect` 属于原作者，抢不到也不能抢 |
| **profile 里的目录名** | 等于 npm 包名（`-plus`） | `dsh.profile.bundles` 按**包名**解析：`resolveBundleDir()` 用 `require.resolve.paths(packageName)` 找目录 |
| **宿主补丁模块名**（`cordis.patch.yml` → `name`） | `dsh-workbuddy-connect-plus` | DSH 0.4 按这个字段 import 宿主入口。写旧包名会报 `Cannot find package 'dsh-workbuddy-connect'` |
| **客户端模块注册 id**（`__ModuleLoader__.load({id})`）、`BUNDLE_NAME`、设置卡片 key | `dsh-workbuddy-connect-plus` | DSH 0.4 以**安装包名**为 key 索引前端模块；页面加载后若注册 id 对不上，会被判为未认领 |
| **插件内部服务名**（`lib/index.js` 导出） | `llm-workbuddy` | 与 HTTP 路由无关 |
| **内部 HTTP 路由前缀** | `/plugins/dsh-workbuddy-connect/...` | 写死在 `lib/index.js` / `lib/client.js` 里的旧字符串常量，**不改**，否则界面调不通后端 |
| **用户设置存储键 / locale 命名空间** | 旧值（如 `settings.workbuddy`） | **不改**，保住升级前的设置与偏好 |

一句话：**凡 DSH 用来查找/认领插件的地方，包名统一为 `dsh-workbuddy-connect-plus`；写死的 HTTP 路由与用户存档键保留旧值。** 1.0.x 及更早版本把补丁 `name` 写成旧包名，只在「装的就是同名旧包」时能用；从旧版升级请先 `remove` 旧包再装 1.2.0。

## 前置条件

| 项 | 要求 |
|---|---|
| DSH 内核 | `0.2.1-rc.2` ~ `0.4.x`（`1.2.0` 已在桌面端 `0.4.0-rc.2` 安装并激活：14 项冒烟 + 7 项上下文桥接测试通过；真实 WorkBuddy 账号对话需消耗积分，未在自动测试中执行） |
| Node | `^22.19.0 || >=24.0.0`（桌面端自带 24.22.3） |
| WorkBuddy | 本机已安装并登录（国内版或 WorkBuddy AI，两版可共存） |

## 验证补丁是否生效

装好后搜一下三个标记，有就是生效了（npm 安装的话包名与目录名都是 `dsh-workbuddy-connect-plus`；只有诊断输出与心跳格式字段里的标识仍是 `dsh-workbuddy-connect`，那是刻意保留的兼容字段）：

```powershell
# CN 提示词补丁（1.0.0 起为强化版）
# 先定位实际目录（npm 装的是 -plus，link/file 装的可能是旧名）
$pkg = (Get-ChildItem "$env:USERPROFILE\.dsh\profiles\<你的profile>\node_modules" -Filter "dsh-workbuddy-connect*" -Directory)[0].FullName
$pkg

Select-String -Path "$pkg\lib\host-heartbeat-*.js" -Pattern "sanitizeCnSystemMessages"

# 11128 强化版标记（前缀匹配 + 中性开头自愈）
Select-String -Path "$pkg\lib\host-heartbeat-*.js" -Pattern "CN_BLOCKED_RULES_V6"

# 图片尺寸补丁（local.2 起）
Select-String -Path "$pkg\lib\index.js" -Pattern "imageTargetBytes"

# 0.4 图片请求预算字段（1.1.0 起，应当全部搜得到）
Select-String -Path "$pkg\lib\index.js" -Pattern "requestImageBudgetCount"

# 回环上下文桥接修复（1.2.0 起）
Select-String -Path "$pkg\lib\index.js" -Pattern "attachRequestContext"
```

五条都搜得到，才是包含 0.4 适配与长会话修复的完整版。

**1.0.0 的 11128 处理做了哪些强化**（对比 local.3）：

| 维度 | local.3 | 1.0.0 |
|---|---|---|
| 扫描角色 | 只扫 `system` / `developer` | 增加 `assistant`（历史消息里的残留同样会触发） |
| 匹配方式 | 整句精确匹配 | **大小写不敏感**的全局替换 |
| 规则条数 | 4 条 | **18 条**（@ 路径段落逐句拆） |
| 兜底 | 无 | **中性开头自愈**：命中被拦前缀就在最前面补一行 `You are a helpful assistant.` |

**安全边界**：只改 `system` / `developer` / `assistant` 的 `content`，
**绝不碰 `tool` 消息与 `tool_calls`** —— 工具返回结果和调用参数必须保持原样。

### 1.2.0 改了什么（长会话 / 大上下文归属修复）

- **现象**：在长会话里用 WorkBuddy 模型（`workbuddy/...` 或 `workbuddy-ai/...`），请求在体量变大后失败。国内版报 `400`，上游错误体是上下文压缩中间层（billion-context）的 `422 bili_gate_oversize_refusal_unattributed_bytes`（请求体超过 8 MiB 且未被归属到任何受管会话）；国际版表现为 `stream idle timeout after 300000ms`。
- **根因**：WorkBuddy 插件的模型适配器（`PiAiAdapter`）发请求时，要先经过插件自己的本地回环 `127.0.0.1` 中转（shim，`POST /v1/chat/completions`），再由它 `fetch` 真正的 WorkBuddy 网关。DSH 的请求归属信息存在 `AsyncLocalStorage` 里（DSH 的 initiator 与中间层的 dispatch scope），而回环 HTTP 处理器在 socket 事件里运行、拿不到发起会话的异步上下文，于是上游 `fetch` 被中间层当成「无主的裸请求」——大请求被直接拒绝，国际版则因未经压缩代理直连而超时。小会话的请求体没到阈值，所以看起来「有时正常」。
- **修法**（`lib/index.js`）：
  - `createWorkBuddyAdapter` 把 `prepareHeaders` 传给 `WorkBuddyPiAiAdapter`（DSH 0.4 `PiAiAdapter` 自带选项）；该回调在发起请求的异步上下文里执行，调用 `shim.attachRequestContext(headers)` 生成 24 字节随机一次性令牌、用 `AsyncLocalStorage.snapshot()` 保存当时的异步上下文，并把令牌放进仅在本机回环使用的请求头 `x-workbuddy-local-context`。
  - shim 的 HTTP 处理器用 `takeRequestContext(req)` 一次性取出并删除令牌对应的快照，在快照上下文里执行 `handle(req, res)`；后续 `client.chatStream` 的上游 `fetch` 自然继承了发起会话的异步上下文，中间层重新能归属到原会话。
  - 令牌 2 分钟过期、最多 128 条、用完即删（重放/伪造令牌只按普通请求处理，不影响功能）；不记录任何账号凭据或对话内容。
  - **兼容**：旧版 DSH 的 `PiAiAdapter` 不认 `prepareHeaders` 时直接忽略，回退到原来的行为；`attachRequestContext` 不存在时适配器也不注入该选项。
- **本地验证**：
  - `tools/test-context-bridge.mjs` **7/7 通过**：驱动真实插件模块 + 真实 DSH 0.4 `PiAiAdapter` + pi-ai 1.3.0，用桩上游客户端确认 `initiator` 与中间层 `dispatch scope` 两个 `AsyncLocalStorage` 都穿过回环恢复；一次性令牌重放/伪造会退回无上下文；三个并发会话各自看到自己的上下文；无 `prepareHeaders` 的旧路径仍正常。**离线桩验证，未在自动测试中调用真实 WorkBuddy 账号。**
  - `tools/smoke-040-pi-ai.mjs` **14/14 通过**（文本流、带图流、真实 0.4 适配器、真实插件模块导入、包身份与诊断版本 `1.2.0`）。

### 1.1.0 改了什么（DSH 0.4 兼容）

- **版本门禁**：`engines.dsh` 与 6 个 `@deepseek-ai/dsh-*` peer 的上限从 `<0.4.0-0` 放宽到 `<0.5.0-0`（下限与 cordis / schemastery 等依赖不变）。
- **包身份对齐**（在 0.4 上安装后才暴露）：`cordis.patch.yml` 的 `name` 从旧包名改为 `dsh-workbuddy-connect-plus`（0.4 按它 import 宿主入口，旧值报 `Cannot find package 'dsh-workbuddy-connect'`）；客户端 `__ModuleLoader__.load({id})`、`BUNDLE_NAME` 与设置卡片 key 同步改为安装包名（0.4 按包名索引前端模块）。写死的 HTTP 路由 `/plugins/dsh-workbuddy-connect/*`、用户设置键、内部服务名 `llm-workbuddy` 均未动。
- **诊断版本号**：`WORKBUDDY_CONNECT_VERSION` 从上游的 `0.7.9` 改为本包版本 `1.1.0`（心跳文件、`status` 输出、更新检查不再误报旧版）。
- **补齐图片请求预算字段**：`REQUEST_IMAGE_BUDGETS` 在 `maxRequestImageBytes` / `requestImagePixelBudget` / `requestImageMaxBytes` 之外，新增 `requestImageBudgetCount: 20`、`maxRequestImages: 50`、`imageOffloadCountQuantum: 10`、`maxImageBytes: 1048576`，与 DSH 0.4.0-rc.1 `dsh-llm-pi-ai` 的内置默认值一致。
  - 原因：0.4 的 `resolveImageRequestBudget` 用 `maxRequestImageBytes / requestImageBudgetCount / 4` 取整再乘 3 来算单图目标字节；1.0.0 的 profile 里没有 `requestImageBudgetCount`，会算出 `NaN`。
  - 实测（0.4.0-rc.1，4000×3000 图）：`imageRequestTarget` 返回 `{"width":2000,"height":1500,"maxImageBytes":786432,"imageTargetBytes":786432}`，四个值都是有限数字。
- **未改**：不升 `@earendil-works/pi-ai`（插件仍依赖 `1.3.0`，由宿主适配器经 1.11.0 的 `ModelsImpl` 驱动）；CN 提示词补丁、11128 规则、路由与界面全部未动。

**本地验证**（`tools/smoke-040-pi-ai.mjs`，14 项全过）：用解包出来的真实 0.4.0-rc.1 `PiAiAdapter` 构造插件同款 adapter，向本机假 OpenAI-completions 端点发请求。文本流返回 `Hello from 0.4 smoke`；带图请求返回 `IMAGE_OK`，上游收到 `text + text + image_url`，且 `image_url.url` 为 `data:image/png;base64,...`；真实 `repo/lib/index.js` 在 0.4 宿主包下 `import` 成功并导出 `apply` / `inject` 等。另有一项「包身份契约」静态检查：补丁 `name`、客户端模块 id、`BUNDLE_NAME`、设置卡片 key、`dsh.profileName`、心跳/状态版本号全部等于包名与版本。

**桌面端安装实测**（DSH 0.4.0-rc.1，desktop profile）：`plugin_manager` 报告 `application: "applied"`、无告警；心跳文件 `.dsh/.workbuddy-host-heartbeat.json` 由运行中的宿主写入并持续有效；插件自带 `status` 对国内版 `workbuddy` 与国际版 `workbuddy-ai` 均返回 `signed-in`、`hostBundle: "running"`，并刷新了实时模型目录。**尚未覆盖**真实 WorkBuddy 账号的一轮对话/带图对话（会消耗积分，未擅自动用）。

## 许可与来源

- 上游代码：**MIT**，`Copyright (c) 2026 Corrine Hu`，见 [LICENSE](./LICENSE)。
- 本仓库的改动同样以 MIT 释出。**原版权声明保留**，本仓库不声称对上游代码拥有版权。
- 本仓库**不代表上游立场**，也不保证上游未来的行为；上游若重新发版并被官方修好，建议回退到官方版本。
- 详细改动记录见 [LOCAL-FORK.md](./LOCAL-FORK.md)。

---

以下为**上游原文 README**（未作改动，仅供对照）。本仓库的 `package.json` 中 `repository` / `homepage` / `bugs` 仍指向上游，因为代码主体是上游的。

# DSH WorkBuddy Connect

[English](./README.en.md) | 中文

将已登录的 WorkBuddy / WorkBuddy AI 桌面应用中可用的模型接入 DeepSeek Harness；两版分别显示各自的模型分组，并沿用各自的账号登录与积分。

## 安装

**前置**：本机已安装并登录 WorkBuddy（国内版）或 WorkBuddy AI 桌面 App。插件直接复用 App 的登录状态，账号切换自动跟随，两版互不影响。

**推荐：把安装交给本机已有的 Agent**——任何具备终端与文件操作能力的助手（DSH Agent、Codex、Claude Code、Cursor 等）都可以，把下面这段话原样发给它：

```text
请帮我安装并验证 DSH（DeepSeek Harness）插件 dsh-workbuddy-connect（项目地址：https://github.com/corrinehu/dsh-workbuddy-connect）：
先阅读项目 README，确认我实际使用的界面（Web / Desktop / TUI）与 DSH 内核版本，桌面版以 App 内置核心为准，不要用独立 CLI 的版本代替；
再按版本对应关系从 npm 正式包安装（0.2.1-rc.2→0.7.9、0.2.1-rc.1→0.7.7、0.2.0-rc.2→0.7.6、rc.1→0.7.0、0.1.5–0.1.7→0.6.5），优先走本机受支持的非插件市场渠道；部分 Desktop 发行版（尤其官方 Electron 版）的 profile 由 App 管理，各发行版规则未必相同，先确认我所用的发行版，再探查其合规的安装方式，但不得绕过其校验；
任何本地文件或配置改动，先征得我同意并做好备份；
装完后验证模型选择器里出现 WorkBuddy 分组，并陪我完成一次简短对话；
若 Desktop 安装仍因 generation 校验失败（如 @types/retry 误报），请如实报告、参照上游 dataelement/dsh-desktop#688，并建议我改用独立的 Web / TUI，不要修改依赖包或绕过校验。
```

内核与插件版本速查（完整对应表见文末「版本兼容与历史版本」）：

| DSH 内核 | 推荐插件版 |
|---|---|
| 0.2.1-rc.2 | 0.7.9（npm latest） |
| 0.2.1-rc.1 | 0.7.7 |
| 0.2.0-rc.2 | 0.7.6 |
| 0.2.0-rc.1 | 0.7.0 |
| 0.1.5 – 0.1.7 | 0.6.5 |

<details>
<summary>手动安装（命令行，仅 Web / TUI）</summary>

```sh
# Web（按实际内核固定版本，示例为 0.2.1-rc.2 → 0.7.9；也可用 github:corrinehu/dsh-workbuddy-connect 从源码安装）
dsh plugin --profile web add dsh-workbuddy-connect@0.7.9
dsh web

# TUI（示例为 0.1.x 内核；该 profile 需用 pnpm 11 安装，如 npx pnpm@11）
dsh plugin --profile dsh-tui add dsh-workbuddy-connect@0.6.5
dsh --profile dsh-tui
```

</details>

> **TUI 版本搭配**：终端壳 `@deepseek-harness-tui/dsh-tui` 需 0.10.0-beta.5 及以上，更早版本装本插件会启动失败（`events is not iterable`）；推理档位的手动检测仅 Web / Desktop 提供，TUI 没有。

> **Desktop**：部分 Desktop 发行版（尤其官方 Electron 版）的 `desktop` profile 由 App 管理，官方版会直接拒绝独立 CLI 的 `--profile desktop`；其他发行版规则未必相同，请先检查你所用的发行版，不要盲用独立 CLI 的 `--profile desktop`。可以让 Agent 探查是否有合规的非市场安装路径，但不保证可行；切勿盲改 App 管理的目录或绕过其校验。

**验证**：重启对应界面后，模型选择器出现「WorkBuddy / WorkBuddy AI」分组（只装一版就只验对应一组），并从分组里选一个模型完成一次简短对话、能正常回复，才算安装成功。

## 功能

- **开箱即用**：安装并启用插件后即可在 DSH 中直接使用，无需额外配置。

![WorkBuddy 模型出现在 DSH 模型选择器中](assets/1.png)

- **国内版与国际版并存**：国内版显示为「WorkBuddy」分组，国际版（WorkBuddy AI）显示为「WorkBuddy AI」分组，两版的模型、账号和积分互不混用。各自只跟随对应 App 的登录状态：只装国际版就只出现 WorkBuddy AI，两版都装则两组并存，退出一版则对应分组消失。设置里两张卡片分别展示各自账号与余额。

![WorkBuddy AI 模型出现在 DSH 模型选择器中](assets/5.png)

- **图片输入**：大部分模型支持在对话里直接粘贴或拖入图片（GLM-5.3-Flash、DeepSeek-V4 系列等）；少数纯文字模型（如 GLM-5.1、GLM-5.2）会明确提示不支持。

- **推理档位**：WorkBuddy 明确声明的档位会直接显示，例如 GLM-5.3 和 GLM-5.3-Flash 可选 low / high / max。未声明档位的模型可在 Web 和 Desktop 的模型选择器中手动检测（发送少量请求，可能消耗积分）；未检测或没有可用档位的模型使用 WorkBuddy 默认档位。

- **余额速览**：选中 WorkBuddy / WorkBuddy AI 模型时，输入框底部在模型选择器旁显示当前账号的剩余积分（如 `WB.3,401（积分）`、国际版 `WB AI.3,401（积分）`）。积分不自动轮询（每次读取都是真实计费查询），挂载时读取一次后可点积分文字前方的 ↻ 手动刷新。切换会话时组件可能短暂隐藏，模型选择就绪后自动恢复；即使模型没有推理档位检测入口或余额读取失败，刷新按钮仍保留。

- **信息查看与检测**：设置 → 插件 → 对应卡片可查看账号、令牌有效期、剩余积分和模型优惠，也可手动刷新模型列表并查看当前列表来自上游还是内置兜底，或对可检测模型手动检测推理档位。DSH 0.1.5 的入口在「设置 → 插件」，0.1.6+ 移到主界面左侧栏「插件」面板（workbuddy-connect → 查看）；「设置 → 模型」页两代都不显示 WorkBuddy 条目，属有意设计。

- **模型显隐**：两张卡片的「上下文窗口」标签里可勾选要在模型选择器中显示的模型。隐藏配置按登录账号分别保存：切换账号自动切换各自配置，切回后恢复；新账号和新上架模型默认显示。隐藏只影响选择器中的可选性，正在使用该模型的已有会话不受影响。

![上下文窗口列表里的模型显隐（DSH 0.1.6+ 插件配置页）](assets/6.png)

同一份界面在 DSH 0.1.5 的设置卡片中原样生效：

![DSH 0.1.5 设置卡片中的模型显隐](assets/7.png)

- **企业账号积分**：国内版企业账号（`enterpriseId` 非空）走企业计费接口读取周期额度，卡片显示「企业额度」与周期重置时间。

- **费率比例**：每个模型名后直接显示积分倍率（如 `GLM-5.2 · x0.79`、`Hy3 · x0.00`），`/model` 弹窗与输入框的模型下拉都能看到；倍率仅用于显示，不影响实际请求。

- **徽章展示**：促销徽章（限时免费、夜间折扣）直接跟在模型名后（如 `Hy4 preview · x0.00 · 限时免费`），设置卡片会汇总当前有优惠的模型，数据以 WorkBuddy 服务端为准、每次启动 DSH 时同步。国际版促销来自服务端 `modelPromotions`（含生效时段），过期后徽章自动撤销；由于服务端把折后价直接写进模型的倍率字段，原价无法还原，此时该模型倍率显示为「价格未知 — 刷新后更新」，而不是继续显示折扣价或「免费」。

![设置卡片显示插件](assets/2.png)

卡片展开后分「状态 / 上下文 / 明细」三个标签：状态页展示账号、令牌有效期、合计积分、模型列表来源与推理档位检测；上下文页列出各模型上下文窗口，国际版可在这里关闭「使用上游声明的最大上下文窗口」（默认开启，DSH 按上游最大窗口安排上下文压缩；关闭后改用上游默认窗口，偏好持久化）；明细页合并展示同名积分包的余量与模型优惠。国内版与国际版各有一张自己的卡片。

![设置卡片显示账号与剩余积分](assets/3.png)

## 推理档位为什么这样设计

WorkBuddy 中模型的推理档位信息目前分散在上游接口与客户端自身的私有 UI 逻辑中，且模型目录变化很快。若插件根据经验为所有未声明模型补齐统一档位，就需要持续追赶这些未公开、没有稳定契约的产品逻辑。

![设置档位](assets/4.png)


实测还发现，有些模型虽然接受 `reasoning_effort` 参数，却可能忽略未知值并回退到默认行为；一次请求返回成功，并不能证明某个档位真实可用。

因此，对于没有声明档位的模型，Web 和 Desktop 采用用户主动授权触发、动态获取档位的方式：先确认上游会校验该参数，再逐项确认哪些规范档位被接受。检测会发送少量请求，可能消耗积分；结果只表示当前上游接受该档位，不承诺它一定改变推理效果、速度或积分消耗。

## 命令行

`dsh plugin --profile <web|dsh-tui> exec dsh-workbuddy-connect status`：登录状态与剩余积分（`--json` 输出机器可读格式；另有 `doctor` 诊断、`logout` 清理凭据）。`desktop` profile 一般由桌面 App 管理，CLI（含 `exec`）对其不可用（见安装章节的 Desktop 说明）。

默认操作国内版；加 `--provider workbuddy-ai` 操作国际版：

```sh
dsh plugin --profile web exec dsh-workbuddy-connect status --provider workbuddy-ai
dsh plugin --profile web exec dsh-workbuddy-connect doctor --provider workbuddy-ai
```

`logout` 只删除该版插件自留的凭据副本，不动桌面 App 自己的登录，也不承诺一定让模型分组消失（App 的凭据文件仍在时依然生效）。

## 已知限制

- 在 macOS 的 DSH Web / Desktop / TUI 下验证通过（0.3.2 起要求 `0.1.5-rc.1`+、Node 22+；TUI 需终端界面插件 `0.10.0-beta.5` 及以上，见安装章节说明）。Windows 会依次探测 Local 与 Roaming AppData；WSL 会优先从挂载的 Windows 用户目录读取登录凭据。若 Windows 与 Linux 用户名不同且 Windows 环境变量未传入 WSL，请通过 `WORKBUDDY_AUTH_FILE`（国际版为 `WORKBUDDY_AI_AUTH_FILE`）指定实际位置。
- **加密桌面凭据的解密程序定位**：解密程序在 macOS 与 Windows 上会自动探测；Windows 上国内版先查默认路径 `%LOCALAPPDATA%\Programs\WorkBuddy\WorkBuddy.exe`，再查卸载注册表记录，国际版没有已验证的默认路径、仅查注册表。自动探测失败时，可用 `WORKBUDDY_ELECTRON_BIN`（国内版）或 `WORKBUDDY_AI_ELECTRON_BIN`（国际版）显式指定可执行文件，设置后需完全退出并重启 DSH 才生效。Linux 无法自动发现，需显式指定。WSL 下调用 Windows 侧解密程序时，插件会自动把子进程 `WSLENV` 中的 `ELECTRON_RUN_AS_NODE` 条目规范化为单一安全旗标（含 `/w` 转发、不做路径转换，其余条目原样保留），无需手动设置。此改动已通过离线回归测试，尚未完成 WSL2 / Windows 真机验证。
- **国际版的模型目录来自 App 界面接口**：服务端按 User-Agent 分流下发，属私有实现，上游改动可能使其失效。届时插件按「本账号上次成功目录 → 内置目录」降级，并在卡片上标明来源（实时 / 已保存 / 内置）、更新时间与失败原因，但不能保证长期兼容。国内版目录走官方 CLI 同款接口，不受此影响。
- **国际版仍未覆盖的环境**：Windows / WSL / Linux 下国际版 App 的版本读取尚未找到可靠来源，会退回最近保存的版本或内置值。macOS 上已通过真实 shim 验证 GPT 系完整回复、工具调用与续轮。
- **无凭据时的行为变化**：某版 App 从未登录、也没留下插件自留副本时，该版模型分组不再显示。此前国内版会显示一份内置兜底列表，但那些模型选了必然报错。
- **企业账号积分目前仅覆盖国内版**：国际版企业账号的计费接口尚未验证，仍按个人版接口读取；待有实测结论后再扩展。企业账号分支在本机无法自测（开发机为个人账号），依据官方 App 的接口契约实现，欢迎企业账号用户反馈实测结果。
- **设置入口随 DSH 版本而异**：旧版设置服务使用 `installSection`，新版使用 SettingsForms。0.7.9 在 DSH 0.2.1-rc.2 上恢复国际版「使用上游声明的最大上下文窗口」开关，默认开启；关闭后使用上游默认窗口，设置在重启后保留。只有本插件的可写设置入口就绪后才显示开关，等待期间仍使用默认的最大窗口。
- 依赖 WorkBuddy 客户端接口（非官方开放 API），WorkBuddy 更新后插件可能需要随之调整。

## 版本兼容与历史版本

插件版本必须与 DSH 内核匹配，不匹配的组合会导致 DSH 启动失败；桌面版按其内置核心选择插件版本。npm 上的最新版不一定适合你，以实际内核的匹配关系为准：

| DSH 内核 | 推荐插件版 | 注意事项 |
|---|---|---|
| `0.2.1-rc.2` | `0.7.9` | 仅适配这一内核；`0.2.0-rc.2` 与 `0.2.1-rc.2` 不同，请核对 App 内置版本。 |
| `0.2.1-rc.1` | `0.7.7` | 内核升级到 `@earendil-works/pi-ai` 1.3.0，插件同步自带 1.3.0，历史遗留的 0.87.1 overrides 必须移除（见下方 pi-ai 说明）。 |
| `0.2.0-rc.2` | `0.7.6` | 上一代内核线；修复企业账号模型目录缺项与国际版对话被渠道校验拦截，勿停留在有注册表回归的 0.7.2。 |
| `0.2.0-rc.1` | `0.7.0` | 0.7.1 起不再支持 rc.1，请停留本版。 |
| `0.1.5` – `0.1.7` | `0.6.5` | 旧内核最终版；0.7.0 起仅面向 0.2.0。 |
| `0.1.2-rc.1` | `0.3.1` | 更早旧线，仅历史维护。 |
| `0.1.1-rc.2` | `0.2.6` | 更早旧线，仅历史维护。 |

历次更新（完整记录见 [releases](https://github.com/corrinehu/dsh-workbuddy-connect/releases)）：

- **0.7.9**：恢复 DSH 0.2.1-rc.2 上国际版最大上下文窗口开关，修复延迟初始化及设置持久化（PR [#172](https://github.com/corrinehu/dsh-workbuddy-connect/pull/172)，by @1Dreamer666）；避免本地服务绑定到 fetch 禁用端口导致国际版 502（PR [#164](https://github.com/corrinehu/dsh-workbuddy-connect/pull/164)，by @Xiong-Ziyi）；同名积分包合并展示，减少重复条目。
- **0.7.8**：适配 DSH 0.2.1-rc.2；将官方原子写入工具打包到插件，避免依赖宿主暴露该模块；更新国内模型目录快照，区分 Hy3 / Hy3-X；优化推理检测结果展示，调整积分刷新按钮位置并修正悬停提示。感谢 @chenpiyanghappy 的 PR [#156](https://github.com/corrinehu/dsh-workbuddy-connect/pull/156)。
- **0.7.7**：适配 DSH 0.2.1-rc.1 内核：peer 收窄到 0.2.1-rc.1，插件自带的 `@earendil-works/pi-ai` 随内核升级到 1.3.0（profile 级历史遗留的 0.87.1 overrides 必须移除，否则插件无法加载）；修复国际版与国内版推理档位检测停留「检测未完成」——上游把档位拒绝码改拼为 `invalid_parameter_value`（[#143](https://github.com/corrinehu/dsh-workbuddy-connect/issues/143) / [#148](https://github.com/corrinehu/dsh-workbuddy-connect/issues/148)，PR [#145](https://github.com/corrinehu/dsh-workbuddy-connect/pull/145)）；修复中文 Windows 控制台下注册表缺键诊断因 GBK 编码被误判（zh-CN 实机验证）。
- **0.7.6**：修复企业账号模型目录缺少 `glm-5.3-flashx`（[#123](https://github.com/corrinehu/dsh-workbuddy-connect/issues/123)），修复国际版对话请求被上游渠道校验拦截（[#139](https://github.com/corrinehu/dsh-workbuddy-connect/issues/139) / [#142](https://github.com/corrinehu/dsh-workbuddy-connect/issues/142)）。
- **0.7.5**：修复切换会话后输入框余额与刷新按钮消失（[#125](https://github.com/corrinehu/dsh-workbuddy-connect/issues/125) / [#132](https://github.com/corrinehu/dsh-workbuddy-connect/issues/132)），修复 WSL 调用 Windows 凭据解密程序的环境转发（[#133](https://github.com/corrinehu/dsh-workbuddy-connect/issues/133)），README 收录社区项目（[#130](https://github.com/corrinehu/dsh-workbuddy-connect/issues/130)）。
- **0.7.4**：Windows 诊断与稳定性改进：注册表子进程输出超限准确分类、跨平台测试假设修正（[#62](https://github.com/corrinehu/dsh-workbuddy-connect/issues/62)），安装说明重排。
- **0.7.3**：修复 Windows 非默认安装路径下注册表自动发现失败（[#105](https://github.com/corrinehu/dsh-workbuddy-connect/issues/105)）。
- **0.7.2**：pi-ai 改为插件自带依赖，并修复推理字段请求被拒（[#92](https://github.com/corrinehu/dsh-workbuddy-connect/issues/92)）；该版存在 Windows 注册表回归，请使用 0.7.4 或更新的正式版本。
- **0.7.1**：收窄 pi-ai 依赖范围。
- **0.7.0**：适配 DSH 0.2.0 的设置服务改造，不再支持 0.1.x。
- **0.6.5**：0.1.x 线最终版本。

固定版本安装示例：`dsh plugin --profile web add dsh-workbuddy-connect@0.7.9`。

**pi-ai 版本按内核线区分，不能混**：0.2.1-rc.1 / rc.2 内核线（分别对应插件 0.7.7 / 0.7.8–0.7.9）已升级到 `@earendil-works/pi-ai` 1.3.0（由插件自带），profile 级历史遗留的 `overrides: {'@earendil-works/pi-ai': '0.87.1'}` **必须移除**，否则插件会因加载到旧一代 pi-ai 而启动失败；0.2.0-rc.2 内核线（插件 0.7.6）仍要求 `^0.87.1`，在这条线上**不要**把 profile 级的 pi-ai 升到 1.x，第三方插件管理器的「可更新」提示不校验 peer 约束、不能照做（[#86](https://github.com/corrinehu/dsh-workbuddy-connect/issues/86)）。

## 免责声明

- 本项目**仅供个人学习和研究使用**，仅驱动使用者自己的 WorkBuddy 账号在本机调用，请勿用于商业用途或超出个人合理使用的场景。
- 使用者需遵守 WorkBuddy 的服务条款；因使用本项目产生的任何后果（包括但不限于账号被限制、额度被清空、服务中断），由使用者自行承担。
- 本项目作者不对任何因使用或滥用本项目产生的直接或间接损失负责。
- 本项目与腾讯、WorkBuddy、DeepSeek 均无关联，未获其授权或认可；文中出现的名称仅用于描述兼容关系，其商标权利归各自所有。

## 相关项目 / 社区生态

- **[dsh-buddy-checkin](https://github.com/corrinehu/dsh-buddy-checkin)**：本项目作者维护的 WorkBuddy 国内版每日签到插件。
- **[dsh-workbuddy-switcher](https://github.com/ddGuo/dsh-workbuddy-switcher)**：社区维护的 WorkBuddy 账号管理与切换插件。
- **[hana-workbuddy-connect](https://github.com/miaoyongxu/hana-workbuddy-connect)**：社区维护的非官方适配项目，复用 `dsh-workbuddy-connect` 的部分实现，为 HanaAgent 接入 WorkBuddy / WorkBuddy AI 模型。

适用版本与安装要求请参阅各项目说明。除 `dsh-buddy-checkin` 外，以上项目均由第三方独立维护；收录不代表官方背书，也不构成本插件内部接口的稳定性或兼容性承诺。

## 致谢

- [Sliverkiss/workbuddy2api](https://github.com/Sliverkiss/workbuddy2api)（MIT）— WorkBuddy 上游协议的参照实现。
- [franksong2702/dsh-codex-connect](https://github.com/franksong2702/dsh-codex-connect)（Apache-2.0）— DSH 插件结构与 provider 注册的参照。
- [dingminhua/dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy)（MIT）— **国内版 11128 处理**的实测结论参照：网关按 content 开头做前缀匹配、大小写不敏感、补一行中性开头即可放行。本仓库未复制其源代码，仅依据其公开的实测结论重写了 `sanitizeCnSystemMessages`。

## 许可证

[MIT](./LICENSE)
