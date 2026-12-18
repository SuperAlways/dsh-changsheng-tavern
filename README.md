# 长生 · 酒馆版（Changsheng · Tavern Edition）

> **酒馆 2.0 与长生的对照组**：一个用 dsh 插件技术栈重做的酒馆式修仙游戏，也是长生的器官供体。

- 日期：2026-12-18
- 状态：文档落盘（M0 未开工）

## 一句话

用 **dsh**（DeepSeek Harness）的插件技术栈——Host service + Client 面板 + GM preset/tools + `ctx.llm`——把「酒馆游戏」（LLM 当 GM 的对话式文字冒险）重做一遍，作为**仙途的拆解学习载体**、**酒馆游戏在 agent 时代的形态（酒馆 2.0）**，以及生成式游戏「长生」的**对照组与器官供体**。

## 它不是什么

- 不是「长生」本体：长生是「确定性内核 + 说书人原生 + Canon 审计」的生成式游戏探索（见工作区 `dsh-game/docs/00-purpose.md` 与 `修仙沙盒-dsh插件方案/`）。
- 不是仙途的复刻或换皮，也不是一上来就全量重构。
- 不搬运仙途的代码、提示词原文、设定文案与素材；只借鉴思想与手法（见 [docs/03-compliance.md](docs/03-compliance.md)）。

## 三代谱系

| | ① 仙途 · 酒馆 1.0 | ② 长生·酒馆版 · 酒馆 2.0 | ③ 长生 · 生成式游戏 |
|---|---|---|---|
| 权威 | LLM 直接改存档 | LLM，但过工具与闸门（唯一写入口 executor） | 确定性内核 + 事件日志（LLM 只提案） |
| AI 在场 | 每回合，一次生成 | 每回合，GM = dsh agent preset + tools | 章级节拍，说书人 plan / write / audit |
| 形态 | 整屏 SPA + 自带 API | dsh 插件（Host + Client 面板） | dsh 插件 → 独立 Web 壳 |
| 时间 | 模型在指令里写 | 先由模型写，接口留 tick | 年/月 tick + 章级节拍 |

## 三条护栏

1. **功能点是 discovery，不是 backlog**：每个功能点过两问——教了我们一条对长生也成立的守恒吗？不做它最小闭环会缺一块吗？都不行就砍或后置。
2. **从 M0 就留「换骨」的缝**：`core` 纯 TS 零 dsh/DOM；状态写入只走一个 executor；每次行动落一条事件日志；时间/节拍/状态读取都有稳定接口。
3. **蹭壳不蹭内核**：业务代码不 import dsh；适配层薄、锁版本；游戏状态不进 `SessionEvent`。

## 文档

| 文档 | 内容 |
|---|---|
| [docs/00-purpose.md](docs/00-purpose.md) | 定位、三代谱系、三条护栏、验收与失败模式 |
| [docs/01-tavern-plan.md](docs/01-tavern-plan.md) | 长生·酒馆版实施路线：包结构、接缝设计、M0–M3、学习节拍 |
| [docs/02-xianTu-reference.md](docs/02-xianTu-reference.md) | 仙途拆解参考：类型判断、机制与历史、可迁移 / 不迁移清单 |
| [docs/03-compliance.md](docs/03-compliance.md) | 许可与合规：仙途许可事实、三档用法、表达红线 |

## 许可证

[MIT](LICENSE)（本仓库代码与文档）。
本仓库不包含任何来自 XianTu 的代码、提示词文本、数据或素材。
