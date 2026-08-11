# 国有企业采购审计 Skills 工具包

一套面向国有企业采购审计、采购监督和制度审核场景的 Codex Skills，共包含 8 个相互配合的原子 Skill。

它帮助审计人员把采购检查从“有没有招标、资料齐不齐”，推进到：

- 法律边界判断是否准确；
- 采购方式是否与项目特征匹配；
- 采购人主体责任是否落实；
- 非招标采购是否具备替代控制；
- 供应商评价结果是否真正应用；
- 采购管理指标是否诱发形式主义或数据包装。

## 包含的 Skills

| Skill | 主要用途 |
|---|---|
| `soe-procurement-legal-boundary` | 判断采购项目是否属于依法必须招标 |
| `procurement-method-six-dimensions` | 从六个维度选择招标、询比、谈判、竞价或直接采购 |
| `repeat-procurement-framework-design` | 将高频重复采购重组为框架或集中采购机制 |
| `autonomous-procurement-readiness` | 判断企业能否承接更大的自主采购权限 |
| `procurement-owner-accountability` | 审查采购人、代理机构和专家之间的责任边界 |
| `procurement-transparency-traceability` | 设计公开、全过程留痕和事后追责证据链 |
| `supplier-rating-application-loop` | 审查供应商评价是否影响订单、限制和退出 |
| `procurement-metric-anti-gaming` | 识别招标率、集采率等指标异化与数据包装 |

完整关系和推荐使用顺序见 [INDEX.md](./INDEX.md)，课程蒸馏精华见 [DIGEST.md](./DIGEST.md)。

## 安装到 Codex

### Windows

将仓库中的 8 个 Skill 子目录复制到：

```text
C:\Users\你的用户名\.codex\skills\
```

### macOS / Linux

将 8 个 Skill 子目录复制到：

```text
~/.codex/skills/
```

安装后的目录结构应为：

```text
.codex/skills/
├── soe-procurement-legal-boundary/
│   ├── SKILL.md
│   ├── test-prompts.json
│   └── test-results.md
├── procurement-method-six-dimensions/
│   └── ...
└── supplier-rating-application-loop/
    └── ...
```

不要把本仓库最外层目录作为一个 Skill 安装；需要复制的是 8 个包含 `SKILL.md` 的子目录。

## 调用示例

安装后直接用自然语言提问，Codex 会根据每个 Skill 的 `description` 自动选择：

```text
某国企采购一套500万元的生产设备，是否依法必须招标？请说明判断路径。
```

```text
这个项目不属于依法必招，需求不清晰，市场只有两家供应商，应该采用什么采购方式？
```

```text
企业公开招标率达到99%，但怀疑存在大量假招标，应该怎么审查？
```

一个复杂问题可能按顺序组合调用多个 Skill：

```text
法律边界 → 企业成熟度 → 采购方式 → 主体责任 → 公开留痕 → 结果与指标
```

## 测试与质量控制

每个 Skill 均包含：

- `SKILL.md`：触发条件、执行步骤、适用边界和案例；
- `test-prompts.json`：正向、诱饵和边界测试；
- `test-results.md`：独立盲测结果。

本版本 8 个 Skill 的盲测通过率均为 100%，且跨 Skill 混淆诱饵全部通过。

## 重要边界

本工具包提供审计判断框架和检查程序，不替代正式法律意见。法律法规、金额标准、文件效力和年度监管政策可能变化；处理具体项目时，应核对采购行为发生时有效的正式文件。

原始培训转写未收入本仓库。本工具包只发布经过重新组织、三重验证和压力测试的方法论产物。

## 版本

- `v1.0.0`：首个公开版本，包含 8 个国企采购审计 Skills。

