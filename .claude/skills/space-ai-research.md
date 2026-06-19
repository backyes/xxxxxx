---
name: space-ai-research
description: 天空具身智能与天空算力市场调研 skill。当用户请求太空AI、轨道算力、
  卫星智能、太空数据中心、在轨计算、Space Embodied AI、Orbital Compute、
  SpaceX投资、空间算力卡点、太空经济等相关领域的市场调研、行业分析、
  竞争格局、技术趋势、投资动态时触发。
  覆盖8大维度：天空具身智能、天空算力、前沿企业、投资生态（含SpaceX投资网络）、
  国内外政策对比、关键技术、空间算力卡点分析、经济性拐点推演。
tools: [WebSearch, WebFetch]
---

# space-ai-research（项目级入口）

完整 skill 定义见仓库根目录的 [`SKILL.md`](../../SKILL.md)。

本文件保留是为了让 Claude Code 在该项目工作目录下也能加载本 skill；当 skill 已通过
`~/.claude/skills/space-ai-research/SKILL.md` 全局安装后，本文件可作为项目级覆盖点。

## 调用方式

```
请使用 space-ai-research skill 进行天空算力市场调研
```

## 关联资源

| 路径 | 用途 |
|------|------|
| `SKILL.md` | 完整 skill 定义（方法论、数据源优先级、执行流程） |
| `prompts/research-prompt.md` | 8 维度详细子问题 + 搜索词库 |
| `templates/research_report_template.md` | 报告固定格式 |
| `reports/round-{1..N}-report.md` | 历史调研，作为基准事实与"金标准"参考 |
| `CLAUDE.md` | 项目元信息 |

## 同步规则

修改 `SKILL.md` 后请同步到全局：

```bash
cp SKILL.md ~/.claude/skills/space-ai-research/SKILL.md
```
