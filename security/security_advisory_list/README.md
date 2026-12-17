# openJiuwen安全公告归档目录

本目录用于归档 openJiuwen 社区发布的安全公告（Security Advisory，SA），与[社区安全披露页](../disclosure.md)的公告列表保持同步。

## 文件命名规范

| 文件 | 命名规则 | 说明 |
| --- | --- | --- |
| 中文公告 | `openJiuwenSA-20xx-xxxx.md` | 主版本，正文为中文，格式参见[安全公告模板](../disclosure_Template.md) |
| 英文公告 | `openJiuwenSA-20xx-xxxx_en.md` | 与中文公告一一对应的英文版本 |
| 汇总清单 | `sa_summary.csv` | 记录全部公告的关键字段，便于工具化检索与统计 |

- `20xx` 为公告发布年份，`xxxx` 为当年四位流水号（从 0001 递增）；
- 一个公告对应一次安全修复发布；同一 CVE 涉及多产品修复时，在公告"受影响的产品"章节中列明。

## 公告正文要求

公告须包含：发布日期、更新日期、标题、描述、受影响的产品与版本、修复版本、补丁或升级方式、CVE 编号（如适用）、参考信息（issue 链接、上报人致谢）。

涉及三方依赖但经评估**不受影响**的漏洞，不单独发布 SA，按[三方依赖漏洞 issue 分析规程](../cve_issue_analysis_guide.md)留档，并在 `sa_summary.csv` 中按需登记说明。

## 汇总清单字段

`sa_summary.csv` 的列定义：

| 列 | 说明 |
| --- | --- |
| `advisory_id` | 安全公告编号，如 openJiuwenSA-2026-0001 |
| `publish_date` | 发布日期，格式 YYYY-MM-DD |
| `title` | 公告标题 |
| `component` | 涉及的组件或仓库 |
| `affected_versions` | 受影响版本范围 |
| `fixed_versions` | 修复版本 |
| `cvss_score` | CVSS 评分 |
| `cve_id` | CVE 编号，多个以分号分隔；无则为空 |
| `doc_link` | 公告文件相对路径 |
