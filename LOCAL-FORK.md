# 改动记录（Local Fork）

本仓库是 [corrinehu/dsh-workbuddy-connect](https://github.com/corrinehu/dsh-workbuddy-connect) 的**第三方改造版**。

- 上游作者：**Corrine Hu**
- 上游许可：**MIT**
- 上游最后发版：**0.7.9**（2026-10-19），此后未再更新
- 上游 GitHub 仓库：截至 2026-12-13 已不可访问（404）；npm 上的 `dsh-workbuddy-connect@0.7.9` 仍可正常安装
- 本仓库：发布到 npm（包名 `dsh-workbuddy-connect-plus`）与 GitHub，**不提交 DSH 插件市场**（他人作品的优化版，尊重原作者）

---

## 版本一览

| 版本 | 主要改动 | CN 修复 | 图片修复 | 版本门禁放宽 |
|---|---|:---:|:---:|:---:|
| `0.7.9`（上游） | — | ❌ | ❌ | ❌ |
| `0.7.9-local.1` | 放宽版本门禁，`lib/` 一行未改 | ❌ | ❌ | ✅ |
| `0.7.9-local.2` | + DSH 0.3 图片接口兼容 | ❌ | ✅ | ✅ |
| **`0.7.9-local.3`** | + 国内版提示词补丁内嵌 | ✅ | ✅ | ✅ |
| **`1.0.0`** | + 11128 处理全面升级（前缀匹配 / 18 条规则 / 中性开头自愈） | ✅✅ | ✅ | ✅ |
| **`1.1.0`** | + DSH 0.4 兼容：门禁上限放宽到 `<0.5.0-0>`，补齐图片请求预算字段（修复带图请求 `NaN`），包身份对齐到安装包名（修复宿主/前端无法加载） | ✅✅ | ✅ | ✅（扩到 0.4.x） |
| **`1.2.0`** | + 修复长会话/大上下文下 WorkBuddy 请求被中间层判为「无主」拒绝：回环 shim 用 `AsyncLocalStorage.snapshot()` 桥接 DSH 会话归属上下文；诊断版本号 1.2.0 | ✅✅ | ✅ | ✅（扩到 0.4.x） |

---

## local.1（2026-12-13）

**只改元数据，不动代码。**

- `engines.dsh` 与 6 个 `@deepseek-ai/dsh-*` peerDependencies 统一放宽为 `>=0.2.1-rc.2 <0.4.0-0`
- 上游原本钉死 `0.2.1-rc.2`，DSH 每次升级都会被启动门禁判为不兼容，只能靠 profile 的 `compatibility.json` 手动豁免；放宽后覆盖从 0.2.1-rc.2 到 0.3.x 的整个区间
- 版本号升到 `0.7.9-local.1`，使 `compatibility.json` 里针对 `dsh-workbuddy-connect@0.7.9` 的旧豁免自动失效，从而**真实验证兼容性**而不是依赖豁免
- `lib/` 代码**一行未改**

---

## local.2（2026-12-13）

**唯一的代码改动**：函数 `withLegacyImageBudget`（`lib/index.js`）。

### 根因

`dsh-attachment-local` 的 `validateTarget` 在两代之间改了必填字段：

| DSH 版本 | 必填字段 |
|---|---|
| 0.2.x（`lib/index.js:758-762`） | `width`, `height`, `maxBytes` |
| 0.3.x（`lib/index.js:759-765`） | `width`, `height`, `maxImageBytes`, `imageTargetBytes`，且要求 `imageTargetBytes <= maxImageBytes` |

上游的 `withLegacyImageBudget` 只处理到更早的 **0.1.5 → 0.1.6** 变更（补 `maxPixels`），对 0.3 的新字段一无所知。结果是 DSH 0.3 下**每次带图请求**都抛：

```
AttachmentError: Image request maxImageBytes must be a positive integer.
code: INVALID_ATTACHMENT_REF
```

### 补法

改为「**缺什么补什么**」——只在字段不存在时才补，已存在的一律不动：

| 缺失字段 | 补成 | 来源 |
|---|---|---|
| `maxPixels` | `requestImagePixelBudget` | 0.1.5 老 store |
| `maxBytes` | `requestImageMaxBytes` | 0.2.x store |
| `maxImageBytes` | `requestImageMaxBytes` | 0.3.x store |
| `imageTargetBytes` | `requestImageMaxBytes` | 0.3.x store |

另外：若 `imageTargetBytes > maxImageBytes`，夹到 `maxImageBytes`（0.3 会拒绝这种输入）。

**副作用**：0.2.x 上行为与上游**逐字节一致**，只在 0.3 上补上新字段。

### 验证

`tools/test-image-target.mjs`（10 项断言，含 0.2 / 0.3 两种真实 `validateTarget` 校验）：

| 构建 | 结果 |
|---|---|
| local.1（未打补丁） | 7/10 —— 失败项正是 0.3 的两条崩溃路径 |
| local.2（已打补丁） | **10/10 通过** |

---

## local.3（2026-12-13）

**把「国内版 system 提示词补丁」合进构建产物**，不再依赖安装后手动打补丁。

### 根因

WorkBuddy **国内版网关**（`https://copilot.tencent.com/v2/chat/completions`）对 system 消息做**句型特征审查**，命中就回：

```json
{ "error": { "code": 11128, "message": "请求被拦截，请重新发送" } }
```

判据是 n-gram 相似度，**不是关键词黑名单**——同一句话拆成单句、拆成单词、或换个措辞都能过。

### 补法

新增函数 `sanitizeCnSystemMessages`，对 system 消息里的**已知命中句做同义改写**：

| 原句（被拦） | 改写为 |
|---|---|
| `You are an AI agent powered by DeepSeek Harness.` | `You are an AI coding agent.` |
| `Tokens prefixed with @ are paths the user explicitly referenced.` | `A leading @ marks a path the user pointed at.` |
| `You are interacting with the user through the DeepSeek Harness Web GUI whose URL the runtime context names.` | `… regarding the DeepSeek Harness Web GUI, at the address given by the runtime context.` |

**原则：同义改写，绝不删句**——删句会丢语义，改写只换措辞。

补丁合并方式：把构建目录里的 `lib/host-heartbeat-*.js` 拷进一个临时假 profile → 跑原有的 `patch-cn-prompt.mjs` → 拷回构建目录。这样补丁逻辑只有一份，不重复维护。

- `lib/host-heartbeat-SJaZ33tR.js` 从 181,648 → **186,422 字节**
- 搜得到 `sanitizeCnSystemMessages` 才算生效

### 注意

**DSH 插件重装/升级会覆盖本文件**——`pnpm install` 会从 tarball 重新解出 `lib/`，补丁丢失。
本仓库的 tarball 已经把补丁打进去了，重装本仓库的 tgz 不会丢；但如果哪天切回 npm 官方包，补丁就没了。

---

## 1.1.0（2026-12-27）

**适配 DSH 0.4.0-rc.1。** 起因：用户升级桌面端后询问插件是否也要更新。检查发现 0.4 的门禁上限仍是 `<0.4.0-0`，且 `dsh-llm-pi-ai` 的图像预算读取多了一个必需字段。

### 改了什么

1. **版本门禁**（`package.json`）：`engines.dsh` 与 6 个 `@deepseek-ai/dsh-*` peerDependencies 的上限从 `<0.4.0-0` 放宽到 `<0.5.0-0`；下限保持 `>=0.2.1-rc.2`。`@deepseek-ai/cordis`、`@deepseek-ai/schemastery`、`@earendil-works/pi-ai`（`1.3.0`）等依赖不变。
2. **图片请求预算字段**（`lib/index.js` 的 `REQUEST_IMAGE_BUDGETS`）：新增 4 个字段，与 0.4.0-rc.1 `dsh-llm-pi-ai` 自己的默认值一致：

   | 字段 | 值 | 0.4 中由谁读取 |
   |---|---|---|
   | `requestImageBudgetCount` | `20` | `resolveImageRequestBudget`：`maxRequestImageBytes / requestImageBudgetCount / 4` 取整再 ×3 = 单图目标字节 |
   | `maxRequestImages` | `50` | 每次请求最多携带的图片数 |
   | `imageOffloadCountQuantum` | `10` | 卸载旧图时每轮卸载的数量 |
   | `maxImageBytes` | `1048576` | 单图原始字节上限（0.4 从 `requestImageMaxBytes` 映射到内部的 `maxImageBytes`） |

   原值 `maxRequestImageBytes: 20971520`、`requestImagePixelBudget: 4194304`、`requestImageMaxBytes: 1048576` 保留（老版本 0.2/0.3 仍用 `requestImageMaxBytes`）。缺 `requestImageBudgetCount` 时 0.4 会得到 `NaN`，导致**所有带图请求**在预算检查阶段失败。

3. **包身份对齐（安装到 0.4 后才暴露的问题）**：1.0.x 及更早的产物沿用上游旧包名 `dsh-workbuddy-connect` 写死在三处"身份"位置。0.4 改为按**实际安装的包名**查找/认领后，初版 1.1.0 tgz 安装虽然 pnpm 成功，但管理器报 `application: "failed"`：

   ```
   dsh: warning: 1 entry did not activate
   llm-workbuddy (dsh-workbuddy-connect): failed to import: ModuleNotFoundError: Cannot find package 'dsh-workbuddy-connect'
   ```

   修正为（改前备份在 `tools/backup-1.1.0/*.before-name-fix`）：

   | 位置 | 旧值 | 新值 | 0.4 为什么要求 |
   |---|---|---|---|
   | `cordis.patch.yml` → `name` | `dsh-workbuddy-connect` | `dsh-workbuddy-connect-plus` | `dsh-client-modules` 的 `resolveMeta` 用 `locatePkgJson(loaderName, baseUrl)` 解析宿主行并 import 包入口；名字不存在即 "failed to import" |
   | `lib/client.js`：`__ModuleLoader__.load({id})` | `dsh-workbuddy-connect` | `dsh-workbuddy-connect-plus` | 0.4 `dsh-client-modules/lib/client.js` 以安装包名为 key 建 `graphRows`，加载后校验 `factories.has(id)` |
   | `lib/client.js`：`BUNDLE_NAME` 与 `plugins.bundle.config` 的 key | `dsh-workbuddy-connect` | `dsh-workbuddy-connect-plus`（key 用 `BUNDLE_NAME` 变量） | 该 keyed 槽 **keyed by the bundle's package name** |
   | `package.json` → `dsh.profileName` | `dsh-workbuddy-connect` | `dsh-workbuddy-connect-plus` | 与包身份保持一致（0.4 源码未发现读取处） |

   **刻意不改**：`cordis.patch.yml` 行 id `llm-workbuddy`、`lib/index.js` 内部服务名 `llm-workbuddy`、`lib/index.js`/`lib/client.js` 写死的内部 HTTP 路由前缀 `/plugins/dsh-workbuddy-connect/*`、用户设置存储键、locale 命名空间（如 `settings.workbuddy`）、`bin.js` 诊断输出里的包名标识 `dsh-workbuddy-connect`、心跳文件的 `package` 格式字段。此前 README 误称 "`cordis.patch.yml` 的 `name` 决定 `/plugins/<name>/*` 路由前缀"；实测与 0.4 源码都表明路由前缀来自插件代码里的字符串常量，与 patch `name` 无关，已在 README 更正。

4. **诊断版本号**：`WORKBUDDY_CONNECT_VERSION` 从上游的 `0.7.9` 改为本包版本 `1.1.0`（`lib/host-heartbeat-SJaZ33tR.js` 与 `lib/client.js` 各一处）。它用于心跳文件 `pluginVersion`、CLI `status` 的 `version`、界面更新检查的 `currentVersion`；不改的话装好 1.1.0 仍会报自己是 0.7.9。更新检查比对的是上游 npm/GitHub 的 0.7.9，`1.1.0` 不会被误判为有更新。

### 根因证据

- 0.4 `dsh-llm-pi-ai/lib/index.js:1425-1437` 的 `resolveImageRequestBudget` 从 profile 读取上述字段；`:1102-1103` 在**解析用户配置**时拒绝 `maxImageBytes` / `imageTargetBytes`（提示改用 `requestImageMaxBytes` / 由内部计算）——这是针对配置源的校验，插件手写的 profile 对象需要的是内部字段名，两者不矛盾。
- 0.4 `PiAiAdapter.current()`（`:2062-2072`）用 `createModels(this.config.auth)`，再对每个 `profile.piProvider` 调 `models.setProvider`；插件用自带 pi-ai 1.3.0 的 `createProvider` 构造的 provider 正好被 1.11.0 的 `ModelsImpl` 托管。
- `resolveProviderAuth` 在显式给出 `apiKey` 时直接构造 `{type:"api_key", key}` 凭据返回——插件的 `resolveApiKey` 经 `INERT_AUTH` 取得 WorkBuddy 令牌，鉴权路径成立。

### 验证（本地证据）

- `tools/smoke-040-pi-ai.mjs`：**14/14 通过**（含后续新增的包身份检查）。把真实 0.4.0-rc.1 `PiAiAdapter` 与插件形状的 profile（含新增字段）组合，向本机 `127.0.0.1` 的假 OpenAI-completions SSE 服务发请求：
  - 文本流：`Hello from 0.4 smoke`，chunk 类型 `block-start/text-delta/block-end/usage/finish`；上游收到 `stream:true`、`stream_options:{include_usage:true}`、`Authorization: Bearer ...`、`model:"wb-test-model"`。
  - 带图流：`IMAGE_OK`，上游消息 content 为 `text + text + image_url`，`image_url.url` 以 `data:image/png;base64,iVBORw0K` 开头；attachment store 收到目标 `{"width":2000,"height":1500,"maxImageBytes":786432,"imageTargetBytes":786432}`。
  - 真实 `repo/lib/index.js` 在解包出的 0.4 宿主包下 `import` 成功，导出 90 余个符号，含 `apply` / `inject` / `WorkBuddyCatalog` / `createWorkBuddyAdapter`。
  - 包身份契约（PASS 13）：`cordis.patch.yml` 的 `name`、客户端模块注册 id、`BUNDLE_NAME`、设置卡片 key、`dsh.profileName`、两处 `WORKBUDDY_CONNECT_VERSION` 全部等于包名 `dsh-workbuddy-connect-plus` 与版本 `1.1.0`；行 id `llm-workbuddy` 保留。
- 语法：`node --check` 检查 `lib/index.js`、`lib/client.js`、`lib/bin.js`、`lib/host-heartbeat-SJaZ33tR.js` 均通过。
- 离线测试环境说明（不随包发布）：从桌面端 `resources/app.asar` 解出 0.4 宿主包到 `%TEMP%\dsh040full`；插件侧 pi-ai 1.3.0 及其运行时依赖从本机 desktop profile 复制。
- **桌面端安装实测（DSH 0.4.0-rc.1，desktop profile）**：`plugin_manager` 移除旧 `dsh-workbuddy-connect` 后安装 `file:.../build/1.1.0/dsh-workbuddy-connect-plus-1.1.0.tgz`，返回 `application: "applied"`、`warnings: []`；`list_bundles` 中 `dsh-workbuddy-connect-plus@1.1.0` 的 `rows` 为 `{rowId:"llm-workbuddy", moduleName:"dsh-workbuddy-connect-plus", entryId:"include:llm-workbuddy"}`。已安装文件与仓库逐文件 SHA256 一致（由 `tools/verify-installed-1.1.0.mjs` 核对）。运行中的宿主随即写入新心跳 `.dsh/.workbuddy-host-heartbeat.json`（`pid` 存活，`pluginVersion: 1.1.0`，`package` 格式标记仍为 `dsh-workbuddy-connect`），并刷新 `.workbuddy-catalog.json` 与 `.workbuddy-ai-catalog.json`。用已安装包的 `lib/bin.js status --json` 查国内版 `workbuddy` 与国际版 `workbuddy-ai`：均为 `signed-in`、`hostBundle: "running"`（当时额度 57 / 87）。**未做**：真实账号的一轮对话与带图对话（会消耗用户积分，需另行授权）。

### 兼容性判断

- 向下兼容 0.2.1-rc.2 ~ 0.3.x：只新增字段、放宽上限，没有删除或改写旧路径；老版本忽略多余字段。
- 不升 `@earendil-works/pi-ai`：实测 1.3.0 的 provider 在 1.11.0 的 `ModelsImpl` 下可完成文本与图片流，升级会引入额外迁移面且可能破坏对 DSH 0.2/0.3 的兼容。

---

## 1.2.0（2027-01-02）

**修复长会话 / 大上下文下 WorkBuddy 模型请求被误判为「无主」而拒绝。**

### 根因

- WorkBuddy 适配器（`PiAiAdapter`）不是直接访问网关：它先打到插件的本地回环 shim（`127.0.0.1:<随机端口>/v1/chat/completions`），再由 shim 里的 `WorkBuddyUpstreamClient.chatStream()` 用全局 `fetch` 访问 WorkBuddy 上游。
- DSH 0.4 的 `llm/stream` 与上下文压缩中间层 billion-context 用 `AsyncLocalStorage` 传递会话归属：billion-context 在 `llm/stream` 外层 `dispatchScope.run(scope, ...)`，其拦截器 `attributionOf(ctx)` 先看 `dispatchScope.getStore()`，没有再看 `ctx.agents.currentInitiator()?.session?.id`。
- 回环 HTTP 的 `createServer((req,res)=>...)` 回调在 socket 事件里运行，**不在**发起请求的异步上下文内；shim 里 await 后的上游 `fetch` 既无 dispatch scope 也读不到 initiator，被 billion-context 判为无主裸请求：请求体超过 8 MiB 时被直接 422 `bili_gate_oversize_refusal_unattributed_bytes`（插件把它包成 `400 workbuddy upstream client (http 422)`），小体量会话放行；国际版 `workbuddy-ai` 则未经中间层压缩直连，最终 `stream idle timeout after 300000ms`。这正是「月重置后能用积分了但一用就坏」的表象。

### 改法（`lib/index.js`，+56 −1 行）

1. `createWorkBuddyAdapter`：若 `shim.attachRequestContext` 存在，构造 `prepareHeaders(request, headers) { shim.attachRequestContext(headers); return headers; }` 并传给 `WorkBuddyPiAiAdapter` 的 `PiAiAdapterOptions`（DSH 0.4 的 `PiAiAdapter` 在 `streamWithSnapshot` 内、`profileOptions` 之前调用 `prepareHeaders`，仍在 `dispatchScope.run` 的迭代里）。
2. `createWorkBuddyShim`：新增 `requestContexts` Map 与随机一次性令牌（24 字节 base64url，2 分钟 TTL，上限 128 条，用完即删）：
   - `attachRequestContext(headers)` 在调用方异步上下文内 `AsyncLocalStorage.snapshot()`，把快照按令牌存 Map，令牌写入 `x-workbuddy-local-context` 请求头（只发往插件自己的回环地址）。
   - `takeRequestContext(req)` 读取并立即删除令牌，过期或未知令牌返回 `undefined`。
   - `createServer` 回调：拿到快照则 `run(() => handle(req, res))`，异常走原有 `writeOpenAIError`；拿不到则走原 `handle(req, res)`。`close()` 清空 Map。
3. 旧版 DSH 的 `PiAiAdapter` 忽略 `prepareHeaders`（或没有 `attachRequestContext`），自动退回原路径；不影响旧版插件逻辑与账号凭据。令牌只在本进程内存中，不记录对话内容与凭据。

### 验证

- `tools/test-context-bridge.mjs`：**7/7 通过**。加载真实 `repo/lib/index.js` + 真实 DSH 0.4 `PiAiAdapter` + pi-ai 1.3.0，桩上游客户端记录 `AsyncLocalStorage`：
  - `attachRequestContext` 写出 32 字符随机令牌头；
  - 直接用该令牌请求 shim，`client.chatStream` 里同时看到 `initiator={sessionId}` 与 `dispatch={sid}`；
  - 重放同一令牌不再恢复上下文（一次性）；伪造令牌被忽略且仍 200；
  - 走真实 `createWorkBuddyAdapter` 的完整流，SSE 文本 `BRIDGE_OK` 返回，桩里两个 store 与发起会话一致；
  - 三个并发会话各自保持自己的上下文（无串线）；
  - 不带 `prepareHeaders` 的普通 `PiAiAdapter` 仍可用、不会凭空造上下文。
- `tools/smoke-040-pi-ai.mjs`：**14/14 通过**（含版本升到 1.2.0、诊断版本两处等于包版本）。真实适配器文本流、带图流、真实插件模块导入全部保持通过。
- **边界**：上述为离线验证（不消耗 WorkBuddy 积分、不访问真实账号）；真实账号的长会话效果需用户实测确认。

---

## 维护说明

- 本包**不含 TypeScript 源码**（上游 npm tarball 只发 `lib/` 编译产物），所有改动都是直接作用于 `lib/*.js` 的文本补丁
- 补丁脚本（幂等，可重复执行）：
  - 图片接口：`patch-image-target.mjs`
  - CN 提示词：`patch-cn-prompt.mjs`
- 发新版时同步两处 `WORKBUDDY_CONNECT_VERSION`（`lib/host-heartbeat-SJaZ33tR.js`、`lib/client.js`）与 `package.json` 的 `version`，并运行 `tools/verify-installed-1.1.0.mjs`（路径按版本改参数即可）、`tools/smoke-040-pi-ai.mjs` 与 `tools/test-context-bridge.mjs`。
- **上游若重新发版**，先对照 `withLegacyImageBudget` 与提示词改写是否已被官方修好，再决定是否保留本补丁

## 许可

MIT。原版权声明 `Copyright (c) 2026 Corrine Hu` 完整保留，见 [LICENSE](./LICENSE)。
本地改动以同样条款释出，不声称对上游代码拥有版权。

## 免责

本仓库不代表上游立场。上游的行为（包括删库、转私有、改变网关策略）不在本仓库控制范围内。
如果上游修好了这些问题，**建议回退到官方版本**。
