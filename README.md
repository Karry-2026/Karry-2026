# Karry · AI 内容运营 & AI 协作交付

成都 · AI 内容运营 / 内容策划 / AI 协作工程验收 · 作品集站：[krui.top](https://krui.top)

非编程科班出身，专注**把内容业务需求拆解为结构化 Prompt、Agent Skill 与可复跑的自动化验收链路**——核心不是“让 AI 生成东西”，而是用规则约束、多维评测与回归对账拦住 AI 的幻觉与静默错误。

---

## 精选公开项目

| 项目 | 定位 | 可核验亮点 | 链接 |
| :--- | :--- | :--- | :--- |
| **[pow-archer-reborn（爆裂弓箭手 v2）](https://github.com/Karry-2026/pow-archer-reborn)** | 路线 A 架构重构 · 模块化 3D 割草游戏 | 审计 v1 5 处数值静默缺陷后推倒重做；**单主武器 + 18 项职业过滤弹幕词条 + 4 职业基石 + 主动冲刺**；「单一真相源」无头战斗引擎 + 3 段 DPS 极差审计（≤1.38×）+ **27,000 次发牌蒙特卡洛** + Playwright 桌面/移动端 E2E CI | [在线试玩](https://karry-2026.github.io/pow-archer-reborn/) · [PRD](https://github.com/Karry-2026/pow-archer-reborn/blob/main/docs/PRD.md) · [复盘日志](https://github.com/Karry-2026/pow-archer-reborn/blob/main/docs/DEVLOG.md) |
| **[decision-lenses（决策透镜）](https://github.com/Karry-2026/decision-lenses)** | Agent Skill · 多思想家方法论测试器 | 把 6 维度 12 家经典方法论拆成实用决策协议，每次核对硬约束后调度 3 家相互制衡并附原典、实操动作与盲点代价；**`data/lenses.json` 单源生成与自动化 CI 校验** + **桌面/移动端零溢出 Playwright 实测** + 一键提问生成器 | [在线工作台](https://karry-2026.github.io/decision-lenses/) · [仓库](https://github.com/Karry-2026/decision-lenses) · [PRD](https://github.com/Karry-2026/decision-lenses/blob/main/docs/PRD.md) |
| **[pow-archer（爆裂弓箭手 v1）](https://github.com/Karry-2026/pow-archer)** | v1 单文件对比基线 · 3D 美漫割草游戏 | 零手写代码交付单文件 6,431 行（零图片、零音频文件、WebAudio 实时合成）；**51 次提交 / 21 个版本标签**；含 PRD、DEVLOG 与回归断言，现作为 v2 路线 A 重构的工程基线 | [在线试玩](https://karry-2026.github.io/pow-archer/) · [开发日志](https://github.com/Karry-2026/pow-archer/blob/main/docs/DEVLOG.md) |

> 筹备中：`ai-content-ops-kit`（全脱敏 AI 内容生产工作流 + 3 平台改写 Skill + 多模型短视频脚本横向评测框架，完成后公开）。

---

## AI 协作原则（实操方法论）

1. **先写约束再生成**：所有核心 Prompt 固定包含「目标、环境限制、验收标准、禁止动作」，高频规则固化为可复用的 Agent Skill。
2. **不信自评，用脚本与外部基准对账**：内容侧执行官方来源双源事实核查；造物侧用跨文件对账脚本（`audit_numbers.py` / `calc_curve.py`）与回归用例拦住模型改坏逻辑却不报错的静默缺陷。
3. **如实标注边界**：不伪装代码开发能力，重点交付**需求拆解 → 提示词约束 → 迭代验收 → 数据复盘**全闭环；每个公开项目同步记录未验证项与局限。

---

## 更多作品与联系

- 完整案例与交互式作品集（含 AI 内容生产线拆解、游戏玩法 39 页拆解与版本回看）：**[krui.top](https://krui.top)**
