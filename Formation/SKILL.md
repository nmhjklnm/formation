---
name: Formation
description: Multi-agent 阵法。深度迭代 (长蛇阵)、广度并行 (四象阵)、收敛淘汰 (七杀阵)。同一任务用不同阵法产生质变不同的产出。
---

# Formation

公理：阵法 ⊥ 任务；形状塑造产出；收益必须超过协调税。
并行 = 同一条消息发多个 tool call。Agents: `general-purpose` (claude)、`codex:codex-rescue` (codex)、`Explore` (只读)。

## 速查

| 任务 | 阵法 |
|------|------|
| 深度调研 / 复杂问题 / 写作 / 长任务监管 | 长蛇阵 |
| 广度调研 / code review / debug 多假设 | 四象阵 |
| 方案竞争 / 选型 / 性能优化 / 决策 | 七杀阵 |
| 高代价决策 | 四象阵 → 七杀阵 |
| 大项目 / 迁移 | 四象阵 × 长蛇阵 |

---

## 长蛇阵（深度迭代）

```
[Stage 1] 子 agent 搜索 → 主 agent 监控对齐
   ↓ 没对齐
[Stage 2] 主 agent 演化关键词 → 子 agent 再搜
   ↓
[Stage 3] 同上 — 默认 3 轮上限
[result]
```
主 agent **对抗心态** 质疑否决不盲从；关键词演化记录"已否决/已采纳"清单。退化形 (loop=1) = Pipeline 分阶段加工。critic-executor 变体: 子执行 + 主双盲监督（长任务监管）。

## 四象阵（广度并行）

```
[Stage 0] codex 哨探: 分解 4 个互斥子题 (anchor)
   方位: 青龙·创新 / 白虎·实证 / 朱雀·周边 / 玄武·根源
   ↓
[Stage 1] 同消息 4 个 parallel call:
   Agent(general-purpose, 青龙)
   Agent(codex:codex-rescue, 白虎)
   Agent(codex:codex-rescue, 朱雀)
   Agent(codex:codex-rescue, 玄武)
   ↓
[Stage 2] claude 监军: anchor + 4 reports → 砍 → 留 → 标矛盾
[brief]
```
监军 prompt **砍→留→标矛盾** 顺序、禁总结段；worker prompt **禁止做其他子题的活**。对抗变体 (N=2 对立 prompt + 仲裁) 用于 debug/决策；递归变体 子题各自再 P+M 自底向上合并、schema 严格。

## 七杀阵（收敛淘汰）

```
[Stage 1] 3 agents 出候选 (parallel)
   ↓
[Stage 2] 评审砍 1 → 剩 2
   ↓
[Stage 3] 剩 2 各自优化方案
   ↓
[Stage 4] 评审再砍 1 → 剩 1 winner
```
默认 2 轮淘汰 (3→2→1)，每轮砍 1 个。评审固定评分维度防偏向更长方。保留全候选历史，允许早死回查。

---

度量基线: 阵法收益/成本必须超过 单 agent / 单 agent ×N + 投票 / 单 agent + self-critique。否则是协调税。
