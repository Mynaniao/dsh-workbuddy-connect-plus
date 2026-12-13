# 来源与衍生声明 NOTICE

本仓库为 **Mynaniao** 维护的第三方改造版。

## 上游作品

| 项 | 内容 |
|---|---|
| 名称 | `dsh-workbuddy-connect` |
| 作者 | **Corrine Hu**（GitHub: [corrinehu](https://github.com/corrinehu)） |
| 许可 | MIT |
| 原仓库 | https://github.com/corrinehu/dsh-workbuddy-connect （截至 2026-12-13 已返回 404） |
| 最后发版 | `0.7.9`，2026-10-19 |
| npm 包 | `dsh-workbuddy-connect@0.7.9`（仍可正常安装） |

## 衍生声明

依照 MIT 许可的要求，原作者 **Corrine Hu** 的版权声明已在 [LICENSE](./LICENSE) 中**完整保留**。

本仓库对上游代码的修改（见 [LOCAL-FORK.md](./LOCAL-FORK.md)）同样以 MIT 条款释出：

```
Copyright (c) 2026 Mynaniao (local modifications only)
```

**本仓库不声称对上游代码拥有任何版权或著作权**，也不代表上游作者的立场或授权范围。

## 改动参考的第三方来源

以下来源**仅用于印证实测结论**，本仓库未复制其源代码：

| 来源 | 许可 | 用到了什么 |
|---|---|---|
| [dingminhua/dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy) | MIT（Copyright (c) 2026 dingminhua） | `1.0.0` 的国内版 11128 处理参照了它对网关行为的实测结论：content 开头前缀匹配、大小写不敏感、补中性开头即可放行。实现（`cnRewriteOnce` / `cnHasBlockedPrefix` / `cnEnsureNeutralHead` / `cnScrubContent`）为本仓库独立编写。 |
| [simlerick/dsh-wb400-fix](https://github.com/simlerick/dsh-wb400-fix) | MIT | 仅参考其**踩坑记录**：递归改写所有字符串会破坏 `tool_calls` 参数。本仓库据此显式排除 `tool` 角色与 `tool_calls` 字段。 |

规则表中被拦截的**句子原文**（如 `You are an AI agent powered by DeepSeek Harness`）来自 DeepSeek Harness 自身的系统提示词，
不属于上述任何项目，也不构成对第三方作品的复制。

## 授权范围

- 根据 MIT 许可，任何人均可自由使用、修改、分发本仓库，包括商业用途，无需额外授权。
- 条件是保留上述版权声明与许可声明。
- MIT 原文明确声明软件「按原样提供」，**不含任何担保**。

## 免责声明

本仓库为个人维护的非官方分支，存在以下风险，使用者需自行判断：

1. **上游不可追溯**：原 GitHub 仓库已不可访问，无法回溯上游后续的修复或改动。
2. **改动未经上游审核**：`local.2` 的图片接口补丁与 `local.3` 的国内版提示词补丁均为本地实现，上游不曾认可。
3. **网关策略可能变化**：WorkBuddy 国内版的提示词审查策略由服务方控制，可能随时调整，届时提示词补丁可能失效。
4. **无维护承诺**：作者可能随时停止维护。
5. **上游若重新发版并被官方修好，建议回退到官方版本。**
