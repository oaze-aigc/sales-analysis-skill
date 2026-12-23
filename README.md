# 销售分析 Skill · Sales Analysis

触发词：**「帮我分析销售数据」**

销售数据分析：GMV/净收入/退款口径、客单价、转化漏斗、复购与 RFM、品类与渠道结构、量价拆解，同比环比与异常归因，不编造数据、口径先行。Analyze sales data with explicit metric definitions: revenue, AOV, funnel, repeat purchase, RFM and price-volume decomposition.

这是「百个 Skill」计划中的数据分析类通用中文 skill，适用于 Muse / Claude Code 等支持 Agent Skills 的工具。把数据、口径与目标说清，agent 会按 SKILL.md 的边界、步骤、公式口径与质量检查执行，并如实报告样本量、显著性与不确定性。

## 安装

```bash
git clone https://github.com/oaze-aigc/sales-analysis-skill.git
# 方式一：把仓库里的 SKILL.md 放进你的 skills 目录（目录名用下划线名）
mkdir -p ~/workspace/custom-skills/sales_analysis
cp sales-analysis-skill/SKILL.md sales-analysis-skill/skill.yaml ~/workspace/custom-skills/sales_analysis/
# 方式二：支持 skills/<name>/SKILL.md 布局的工具，直接使用仓库内镜像
cp -r sales-analysis-skill/skills/sales-analysis ~/.claude/skills/  # 路径按你的工具调整
```

安装后对 agent 说「帮我分析销售数据」并附上数据与目标即可触发。

## 仓库结构

- `SKILL.md` — skill 本体（边界 / 需求确认 / 步骤流程与公式口径 / 输出格式 / 质量检查）
- `skills/sales-analysis/SKILL.md` — 同内容镜像，兼容按目录发现的工具
- `skill.yaml` — 元数据（版本 0.1.0）
- `examples/example.md` — 使用示例（示例数据为虚构演示，已标注）
- `CHANGELOG.md` / `LICENSE`（MIT）

## 边界

- 不编造数据：无来源数字不写成事实，估算标注方法与区间。
- 样本量、显著性、覆盖范围如实说明；结论分级（事实/推断/不能得出）。
- 个人数据只做聚合与脱敏。



## License

MIT © 2026 oaze-aigc
