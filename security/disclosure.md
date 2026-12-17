# openJiuwen社区安全披露

openJiuwen社区安全披露页是社区对外的统一安全信息发布入口，用于发布社区安全公告（Security Advisory，SA）、说明安全漏洞报告渠道与处理流程，并汇总社区安全漏洞等信息。

openJiuwen社区非常重视社区版本的安全性。尽管业界共识安全漏洞不可避免，但社区将秉承"主动管理、开放协同"的原则，积极消减安全漏洞的潜在风险，并遵循**负责任的披露（Responsible Disclosure）**原则开展安全工作。

openJiuwen 是面向 AI Agent 的智能体平台，运行在云服务、边缘与终端等多种场景，涉及模型、工具调用、Skill 与多租户等场景，需要满足各场景下的应用安全性。我们也提供了关键组件的安全运行建议，详见各仓库根目录下的 `SECURITY.md`。

## 1. 安全漏洞报告

如果您在 openJiuwen 社区中发现疑似安全漏洞，请**不要**在公开的 issue、论坛、聊天群或其他公开渠道中直接披露漏洞细节，以避免漏洞信息在修复完成前被恶意利用。

社区提供以下安全漏洞报告渠道：

| 渠道 | 说明 |
| --- | --- |
| 私有 issue | 在发现问题的社区仓库中创建 issue 并标记为`安全问题`，创建时请选择**"私有"** issue |
| 社区公共邮箱 | [contact@openjiuwen.com](mailto:contact@openjiuwen.com) |
| 加密邮件（可选） | 通过公共邮箱联系安全响应工作组获取 PGP 公钥后，使用 PGP 加密敏感内容再发送 |

为了便于快速验证和定位问题，请在报告中按照[疑似安全漏洞上报模板](template/report-template_zh_cn.md)（[英文版](template/report-template_en.md)）撰写包含但不限于以下内容：

1. 受影响的项目、组件及版本号（如 agent-core x.y.z）；
2. 漏洞类型及可能的影响（如远程代码执行、信息泄露、提权等）；
3. 漏洞触发的详细步骤，建议附带可复现的最小化样例（代码、配置、请求报文等）；
4. 若已知，可提供漏洞利用条件与缓解措施建议；
5. 报告者的联系方式（用于后续沟通与致谢，可自愿提供）；
6. 报告者可能的漏洞披露计划。

安全响应工作组将在 **1 个工作日**内对您的报告予以确认。

## 2. 安全漏洞处理流程

openJiuwen社区遵循 ISO/IEC 30111、ISO/IEC 29147 等标准建立完整的安全漏洞处理流程，完整流程详见[社区安全漏洞治理及披露](../contribute/社区安全漏洞治理及披露.md)。核心环节如下：

1. **感知接收**：安全响应工作组通过私有 issue、公共邮箱、cve-manager（上游开源软件漏洞同步）、安全漏洞扫描工具等渠道接收疑似安全漏洞；
2. **确认响应**：安全响应工作组收到报告后，会在 **2 个工作日内**予以响应，与报告者沟通确认漏洞有效性；
3. **验证评估**：组织对应 SIG 的 maintainer 对漏洞有效性进行验证，并按第 3 章原则采用 [CVSS v3.1](https://www.first.org/cvss/calculator/3.1) 标准评估漏洞严重等级；
4. **修复**：根据评估结果组织修复，在主动维护期内修复全量安全漏洞；漏洞可能产生舆情或被外部利用时，社区将提升处理优先级；
5. **披露**：漏洞修复后，社区发布安全公告（SA），同步 CVE 编号（如适用），并知会漏洞报告者。

在漏洞修复发布之前，社区与报告者共同遵循**保密期（Embargo）**约定：漏洞细节、受影响版本范围、补丁内容等信息均不提前对外披露。

涉开源三方件漏洞由 cve-manager 扫描并自动创建安全漏洞 issue，其影响判定、评审与关单操作详见[三方依赖漏洞 issue 分析规程](cve_issue_analysis_guide.md)。

## 3. 安全漏洞严重性评估

业界普遍使用 CVSS（Common Vulnerability Scoring System）标准评估漏洞的严重性。openJiuwen 社区采用 CVSS v3 对漏洞进行评估，评估时需设定漏洞攻击场景，基于该攻击场景下的实际影响进行评分。漏洞严重等级评估是指针对漏洞利用难易程度，以及利用后对机密性、完整性、可用性的影响进行评估，并生成一个评分值。

### 3.1 评估标准

| 向量 | 说明 |
| --- | --- |
| 攻击向量（AV） | 表示攻击的"远程性"以及如何利用此漏洞 |
| 攻击复杂性（AC） | 描述攻击执行的难度以及成功攻击需要哪些因素 |
| 用户交互（UI） | 确定攻击是否需要用户参与 |
| 所需权限（PR） | 记录成功攻击所需的用户身份验证级别 |
| 范围（S） | 确定攻击者是否可以影响具有不同权限级别的组件 |
| 机密性（C） | 衡量信息泄露给非授权方后导致的影响程度 |
| 完整性（I） | 衡量信息被篡改后导致的影响程度 |
| 可用性（A） | 衡量用户在需要访问数据或服务时受影响的程度 |

### 3.2 评估原则

1. 评估漏洞的严重等级，不是评估风险；
2. 评估时必须基于攻击场景，且保证在该场景下，攻击者成功攻击后能对系统造成机密性、完整性、可用性影响；
3. 当安全漏洞有多个攻击场景时，应以造成最大影响的攻击场景为依据，即取 CVSS 评分最高的结果；
4. 被嵌入调用的库存在漏洞时，要根据该库在产品中的使用方式确定漏洞的攻击场景后再进行评估；
5. 安全缺陷不能被触发或不影响 CIA（机密性/完整性/可用性）的，CVSS 评分为 0 分。

### 3.3 评估步骤

1. 设定可能的攻击场景，基于攻击场景评分；
2. 确定漏洞组件（Vulnerable Component）和受影响组件（Impact Component）；
3. 选择基础评估指标的值：对可利用指标（攻击向量、攻击复杂度、所需权限、用户交互、范围）和受影响指标（机密性、完整性、可用性）给出漏洞影响评估。

确认为漏洞但无法复现或不受影响的场景，须按[三方依赖漏洞无影响评审模板](template/security_assessment_report_template.md)填写评估结论，并按下述流程处理：需评审的无影响结论须经 SIG/技术委员会评审后留档；无需评审的无影响结论由漏洞接口人确认后关闭。

### 3.4 严重等级划分

| 严重等级（Severity Rating） | CVSS 评分（Score） |
| --- | --- |
| 致命（Critical） | 9.0 - 10.0 |
| 高（High） | 7.0 - 8.9 |
| 中（Medium） | 4.0 - 6.9 |
| 低（Low） | 0.1 - 3.9 |
| 无（None） | 0.0 |

## 4. 安全公告（Security Advisory）

安全漏洞修复完成后，社区通过本页面发布安全公告。安全公告命名规则为 `openJiuwenSA-20xx:xxxx`，公告模板参见 [disclosure_Template.md](disclosure_Template.md)。

### 4.1 安全公告归档

安全公告采用目录式归档，统一存放在 [security_advisory_list](security_advisory_list/README.md) 目录下：

- 中文公告：`security_advisory_list/openJiuwenSA-20xx-xxxx.md`
- 英文公告：`security_advisory_list/openJiuwenSA-20xx-xxxx_en.md`
- 汇总清单：`security_advisory_list/sa_summary.csv`，用于工具化检索与统计

已发布的安全公告如下：

| 安全公告编号 | 发布日期 | 标题 | 受影响版本 | CVSS评分 |
| --- | --- | --- | --- | --- |
| （暂无，公告发布后在此登记并同步归档至 `security_advisory_list/`） | - | - | - | - |

## 5. 支持的版本

openJiuwen社区对不同应用类型软件包采用差异化的安全漏洞处理策略：

| 软件包类型 | 安全漏洞感知 | 安全漏洞修复 | 安全漏洞披露 |
| --- | --- | --- | --- |
| LTS版本 & Release版本 | 支持 | 在主动维护期内修复全量安全漏洞<br>在被动维护期内修复CVSS评分7.0及以上的安全漏洞 | 发布SA和CVE |

版本生命周期及各版本维护状态请参考：[openJiuwen生命周期发布公告](https://gitcode.com/openJiuwen/release-management/blob/main/openJiuwen%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E5%8F%91%E5%B8%83%E5%85%AC%E5%91%8A.md)。请始终使用处于主动维护期内的最新版本，以获得及时的安全修复。

安全漏洞扫描覆盖的版本范围由 [Supported_Version_List.yaml](config/Supported_Version_List.yaml) 维护。

## 6. 安全响应工作组

openJiuwen社区安全响应工作组负责社区安全漏洞与安全事件的响应处理，由理事会与技术委员会联合授权组建，成员包括各核心 SIG 的 maintainer 及社区安全专家。

- 联系邮箱：[contact@openjiuwen.com](mailto:contact@openjiuwen.com)
- 安全事件（如供应链投毒、仓库被入侵、密钥泄露等非漏洞类问题）处理流程参见：[网络安全事件管理](../contribute/网络安全事件管理.md)

## 7. 相关文档

- [社区安全漏洞治理及披露](../contribute/社区安全漏洞治理及披露.md)：漏洞治理理念、处理策略与完整处理流程；
- [网络安全事件管理](../contribute/网络安全事件管理.md)：安全事件上报与 PDCERF 应急响应流程；
- [安全公告模板](disclosure_Template.md)：安全公告发布格式；
- [安全公告归档目录](security_advisory_list/README.md)：安全公告命名与归档规范；
- [疑似安全漏洞上报模板](template/report-template_zh_cn.md)：漏洞报告填写格式；
- [三方依赖漏洞 issue 分析规程](cve_issue_analysis_guide.md)：cve-manager 漏洞 issue 的分析、审核与关单操作；
- [三方依赖漏洞无影响评审模板](template/security_assessment_report_template.md)：判定为不受影响时的评审记录模板；
- [禁止内容与禁用词扫描说明](blacklist.md)：仓库内容安全红线要求；
- [开源安全设计指南](security_design_guild_zh_cn.md)：指导开发者进行安全设计、避免高安全设计风险；
- [Python 安全编码规范](coding_guild_python_zh_cn.md)、[C++ 安全编码规范](coding_guild_cpp_zh_cn.md)：编码阶段安全要求；
- [代码检视 Checklist 运作机制](code_review_checklist_mechanism.md)：Committer 检视必检项与可选项；
- [三方依赖管理要求](third_party_dependency_management.md)：三方依赖引入、使用与退出管理要求；
- [社区安全要求与责任](community_security_requirements_and_responsibilities.md)：社区各角色安全职责与仓库安全要求。
