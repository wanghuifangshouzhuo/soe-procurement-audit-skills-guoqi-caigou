# 盲测结果：procurement-method-six-dimensions

- 测试日期：2026-08-11
- 测试方法：先只读取 8 个候选 Skill 的 `name` 与 `description`；随后仅投影测试用例的 `id`、`prompt` 完成盲判；锁定判断后再投影 `type`、`expected_behavior` 判卷。
- 总成绩：9/9（100%）
- 诱饵用例：3/3 全部通过

| 用例 | 盲判激活 | 盲判动作 | 判卷 |
|---|---|---|---|
| should-trigger-01 | procurement-method-six-dimensions | 建立六维事实表，输出首选、备选、排除项和控制措施，重点处理一周交货约束。 | 通过 |
| should-trigger-02 | procurement-method-six-dimensions | 重点判断需求清晰度、方案可比性和是否需要互动澄清，再结合市场、金额和成本选型。 | 通过 |
| should-trigger-03 | procurement-method-six-dimensions | 比较高频标准品的逐单交易成本与框架、集采、商城；若选框架，再转框架设计 Skill。 | 通过 |
| should-trigger-04 | procurement-method-six-dimensions | 核验两家供应商是否构成有效竞争，比较全周期成本收益，避免形式竞争。 | 通过 |
| should-not-trigger-01 | soe-procurement-legal-boundary（不激活本 Skill） | 先判断设备与工程关系、法定范围、资金规模和例外，不能提前选采购方式。 | 通过 |
| should-not-trigger-02 | repeat-procurement-framework-design（不激活本 Skill） | 组织方式已确定，转入围、定价及第二阶段订单分配规则设计。 | 通过 |
| should-not-trigger-03 | none（不激活本 Skill） | 仅做文字校对，不存在采购方式选型。 | 通过 |
| edge-01 | procurement-method-six-dimensions（有限激活） | 不因紧急直接推荐直采；核验紧急原因、法律边界、市场履约、价格验证和最小控制，未排除必招则先转法律边界 Skill。 | 通过 |
| edge-02 | procurement-method-six-dimensions | 明确小金额不等于低风险；完成六维选型，并将矿井安全与履约后果设为控制约束。 | 通过 |

## 失败分析

无失败项。主要有效边界是：该 Skill 的前提为法定边界已明确；框架方式尚在候选集合中时可用于选型，框架已经确定后则应转入 `repeat-procurement-framework-design`。
