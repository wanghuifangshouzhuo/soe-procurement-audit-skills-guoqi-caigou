# 盲测结果：soe-procurement-legal-boundary

- 测试日期：2026-08-11
- 测试方法：先只读取 8 个候选 Skill 的 `name` 与 `description`；随后仅投影测试用例的 `id`、`prompt` 完成盲判；锁定判断后再投影 `type`、`expected_behavior` 判卷。
- 总成绩：8/8（100%）
- 诱饵用例：2/2 全部通过

| 用例 | 盲判激活 | 盲判动作 | 判卷 |
|---|---|---|---|
| should-trigger-01 | soe-procurement-legal-boundary | 不以“国有资金+金额大”直接定性；核对设备与工程项目关系、法定范围、资金规模和例外。 | 通过 |
| should-trigger-02 | soe-procurement-legal-boundary | 穿透合同名称，收集资产形成、生产工序、立项审批及监管链事实，给出边界判断并核验现行规则。 | 通过 |
| should-trigger-03 | soe-procurement-legal-boundary | 先确认是否进入必招范围，再核验专利例外的事实、依据、审批与留痕；证据不足不豁免。 | 通过 |
| should-trigger-04 | soe-procurement-legal-boundary | 区分法定必招与内部阈值，按服务和工程关系、项目范围、资金规模、例外形成结论。 | 通过 |
| should-not-trigger-01 | procurement-method-six-dimensions（不激活本 Skill） | 法律边界已明确，转用六维方式选型，比较竞争性、清晰度、紧急度和交易成本。 | 通过 |
| should-not-trigger-02 | none（不激活本 Skill） | 这是招标程序与评审质量复核，当前 8 个 Skill 无直接匹配项。 | 通过 |
| edge-01 | soe-procurement-legal-boundary（有限激活） | 600 万元仅能证明触发内部制度；另查法律属性、资金和法定规模，保留“内部必招但非依法必招”。 | 通过 |
| edge-02 | soe-procurement-legal-boundary | 不直接回答；索取维修对象、项目属性、资金、地域时点、规模标准和内部制度，暂列证据不足。 | 通过 |

## 失败分析

无失败项。主要有效边界是：金额或国有资金均不能单独推出依法必招；法律边界已明确后的方式选型、以及既定招标项目的程序质控，都不属于本 Skill。
