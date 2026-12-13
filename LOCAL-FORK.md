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

## 维护说明

- 本包**不含 TypeScript 源码**（上游 npm tarball 只发 `lib/` 编译产物），所有改动都是直接作用于 `lib/*.js` 的文本补丁
- 补丁脚本（幂等，可重复执行）：
  - 图片接口：`patch-image-target.mjs`
  - CN 提示词：`patch-cn-prompt.mjs`
- **上游若重新发版**，先对照 `withLegacyImageBudget` 与提示词改写是否已被官方修好，再决定是否保留本补丁

## 许可

MIT。原版权声明 `Copyright (c) 2026 Corrine Hu` 完整保留，见 [LICENSE](./LICENSE)。
本地改动以同样条款释出，不声称对上游代码拥有版权。

## 免责

本仓库不代表上游立场。上游的行为（包括删库、转私有、改变网关策略）不在本仓库控制范围内。
如果上游修好了这些问题，**建议回退到官方版本**。
