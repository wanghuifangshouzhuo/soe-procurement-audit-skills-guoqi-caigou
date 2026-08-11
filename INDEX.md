# 国有企业采购合规与采购方式规范解读 — Skill Index

> 本课程由 cangjie-skill 蒸馏，共产出 **8 个 Skills**。处理时间：2026-08-11。

## 关于本课程

- **讲者**：未提供
- **授课/发布时间**：未提供；内容语境延伸至 2026 年
- **一句话主旨**：国企采购应先依法分类，再按项目特征选择采购方式，由采购人承担主体责任，并用公开留痕和供应链管理同时实现合规、效率与价值。
- **术语词典**：[GLOSSARY.md](./GLOSSARY.md)
- **精华长文**：[DIGEST.md](./DIGEST.md)

## Skill 列表

### 一、先判断边界与方式

- [`soe-procurement-legal-boundary`](./soe-procurement-legal-boundary/SKILL.md) — 先判断是否依法必须招标，再进入企业自主采购空间。
- [`procurement-method-six-dimensions`](./procurement-method-six-dimensions/SKILL.md) — 用六类项目特征替代“只按金额”选择采购方式。
- [`repeat-procurement-framework-design`](./repeat-procurement-framework-design/SKILL.md) — 将高频重复采购重组为框架或集中采购机制。

### 二、承接自主权与责任

- [`autonomous-procurement-readiness`](./autonomous-procurement-readiness/SKILL.md) — 用制度、能力和平台判断企业是否具备扩大自主采购的条件。
- [`procurement-owner-accountability`](./procurement-owner-accountability/SKILL.md) — 把需求、组织、评审、定标和结果责任重新锚定到采购人。
- [`procurement-transparency-traceability`](./procurement-transparency-traceability/SKILL.md) — 用公开、留痕、复核和追责建立可审计证据链。

### 三、管理结果与防止异化

- [`supplier-rating-application-loop`](./supplier-rating-application-loop/SKILL.md) — 让供应商评价真正影响订单、合作、限制与退出。
- [`procurement-metric-anti-gaming`](./procurement-metric-anti-gaming/SKILL.md) — 识别高招标率、高集采率等指标背后的口径包装与行为扭曲。

## 引用图

```mermaid
graph LR
    A["法律边界三步判定"] -->|"depends-on before"| B["采购方式六维选型"]
    D["制度—能力—平台前提"] -->|"enables"| B
    D -->|"enables"| E["采购人主体责任"]
    B -->|"selects when repeated"| C["重复采购框架化"]
    E ==>|"composes-with"| F["公开—留痕—追责"]
    D -->|"enables"| G["供应商评价应用"]
    F ==>|"provides evidence"| H["采购指标反异化"]
    G ==>|"checked by"| H
    B -.->|"project decision vs aggregate KPI"| H
```

## 推荐使用顺序

1. **法律边界三步判定**：先排除法定程序误用。
2. **制度—能力—平台前提**：确认企业是否有能力承接自主权。
3. **采购方式六维选型**：在自主空间内匹配采购工具。
4. **重复采购框架化**：遇到高频同类需求时进一步重组交易结构。
5. **采购人主体责任**：确认每个关键决策由谁负责。
6. **公开—留痕—追责**：把责任转化为可验证的证据链。
7. **供应商评价应用**：将履约信息反馈到未来采购。
8. **采购指标反异化**：从汇总层面检查指标是否扭曲行为。

## 安装与使用

安装方法、调用示例和质量说明见 [README.md](./README.md)。
