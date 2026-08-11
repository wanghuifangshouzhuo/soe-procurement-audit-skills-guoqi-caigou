# 盲测结果：procurement-metric-anti-gaming

- 测试日期：2026-08-11
- 测试方法：先只读取 8 个候选 Skill 的 `name` 与 `description`；随后仅投影测试用例的 `id`、`prompt` 完成盲判；锁定判断后再投影 `type`、`expected_behavior` 判卷。
- 总成绩：6/6（100%）
- 诱饵用例：2/2 全部通过

| 用例 | 盲判激活 | 盲判动作 | 判卷 |
|---|---|---|---|
| should-trigger-01 | procurement-metric-anti-gaming | 复算公开招标率口径，穿透抽查项目，识别假招标及指标诱发的规避行为。 | 通过 |
| should-trigger-02 | procurement-metric-anti-gaming | 还原 KPI 目标，检查口径、数据质量、行为副作用和结果校验。 | 通过 |
| should-trigger-03 | procurement-metric-anti-gaming | 用投诉、履约等结果指标交叉验证电子化率，并改造指标组合。 | 通过 |
| should-not-trigger-01 | procurement-method-six-dimensions（不激活本 Skill） | 这是单项目采购方式选型，应比较需求清晰度、竞争性等六维因素。 | 通过 |
| should-not-trigger-02 | none（不激活本 Skill） | 仅做比例计算：58/80=72.5%，不涉及 KPI 评价或博弈行为。 | 通过 |
| edge-01 | procurement-metric-anti-gaming（有限激活） | 不凭同比提升直接判断进步；核验口径一致性、实现方式、采购成本与履约结果。 | 通过 |

## 失败分析

无失败项。主要有效边界是：指标数值的简单计算不触发；一旦问题转向指标是否代表真实管理成效、是否诱发行为扭曲，就应激活并进行结果交叉验证。
