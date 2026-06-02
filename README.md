# Formation

给 Claude Code 用的 multi-agent 阵法 skill。

同一个任务,用不同的 agent 编队方式,产出会发生质变。Formation 把这件事固化成三个可复用的阵法,让你按任务形状选编队,而不是每次临场拍脑袋。

## 三个阵法

- **长蛇阵(深度迭代)**—— 子 agent 搜索、主 agent 对抗式监控,关键词逐轮演化。适合深度调研、复杂问题、写作、长任务监管。
- **四象阵(广度并行)**—— 先把问题拆成 4 个互斥子题,同一条消息并行发 4 个 agent,再由"监军"砍冗余、标矛盾。适合广度调研、code review、多假设 debug。
- **七杀阵(收敛淘汰)**—— 多个候选方案并行产出,分轮评审淘汰,最后收敛到一个 winner。适合方案竞争、技术选型、性能优化、决策。

公理只有一句:阵法 ⊥ 任务,形状塑造产出,收益必须超过协调税。具体编队、各阶段的 prompt 纪律、退化形与对抗变体,都在 [`Formation/SKILL.md`](Formation/SKILL.md) 里。

## 安装

Claude Code 会自动加载 `~/.claude/skills/` 下的 skill:

```bash
git clone https://github.com/nmhjklnm/formation.git
cp -r formation/Formation ~/.claude/skills/
```

重启 Claude Code,输入 `/Formation` 即可调用,描述匹配到 multi-agent 任务时也会自动触发。

## 用法

把它当成"选阵法"的入口。开一个需要多 agent 协作的任务时调用它,它会根据任务类型推荐阵法并给出编队和 prompt 模板。并行的本质是**同一条消息里发多个 tool call** —— skill 里默认用这套 agent:

| 角色 | agent |
|------|-------|
| 通用执行 | `general-purpose` |
| 只读搜索 | `Explore` |
| 第二实现/诊断 | `codex:codex-rescue` |

`codex:codex-rescue` 需要装 [codex 插件](https://github.com/anthropics/claude-code);没装的话用 `general-purpose` 替代即可,阵法逻辑不变。

## License

MIT
