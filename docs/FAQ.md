<a name="常见问题"></a>

# 专利 Skills常见问题

**[先试写一份交底](inventor-handoff.md)** · [安装一个包](installation.md) · [反馈困难](https://github.com/Tina-patentpro/oasis-patent-skills/issues/new?template=feature_request.yml) · [返回首页](../README.md)

先查 [怎样填写](#q1没有安装软件可以先做什么) · [下载哪一版](#q2怎样取得与示例一致的版本) · [工具支持](#q3哪些工具能加载专利-skill) · [反馈步骤](#q11怎么反馈我卡住的地方)

## Q1　没有安装软件，可以先做什么？

用[铝壳样机练习](inventor-handoff.md)把原句、改动和待补依据分开。只读时可以复制文本，编辑请用 [Word 空表](https://github.com/Tina-patentpro/oasis-patent-skills/raw/refs/heads/main/docs/inventor-handoff.docx)，打印请用 [PDF](inventor-handoff.pdf)。表格只在本地填写。

## Q2　怎样取得与示例一致的版本？

从[固定预发布](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1)下载 `2026.11.07-rc1`，按[安装指南](installation.md#3-校验下载完整性)核对 15 项、223 个文件。交接单和新版指南在默认分支单独更新。

## Q3　哪些工具能加载专利 Skill？

需要能识别 `SKILL.md` 和整个技能目录的工具。上游曾用 Codex Desktop `26.1103.32239` 和内置 CLI `0.167.0-alpha.3.2` 在临时项目识别 15 个包。其他工具、全局安装和完整业务效果仍需分别核对。见 [Skills 安装说明](https://github.com/Tina-patentpro/oasis-patent-skills/blob/main/docs/installation.md)。

## Q4　可以把 YML 导入正在使用的 Dify 吗？

请先阅读[工作流的导入限制](https://github.com/Tina-patentpro/oasis-dify-workflows/blob/main/docs/import-guide.md)。Flow-1-3 存在缺失节点，只宜先读设计。试用独立 Skill 无需导入任何 YML。

## Q5　这 12 份设计源与线上应用是什么关系？

这 12 份是独立设计快照，服务实例另有版本。详见[工作流版本与范围](https://github.com/Tina-patentpro/oasis-dify-workflows/blob/main/docs/FAQ.md#q5这-12-份设计源与线上应用是什么关系)。

## Q6　哪些步骤会产生费用？

看文档、复制模板、下载公开文件均免费。真实模型、检索、图像和第三方工具可能收费，费用和数据处理规则取决于服务商。这里不提供公共推理接口或模型密钥。

## Q7　照着示例写完就能直接递交申请吗？

示例用于练习如何向同事交接。技术事实和未决问题需要相关人员确认，申请文件和保护范围由专业人员复核。参见[这套资料的验证范围](verification-and-limits.md)。

## Q8　Flow-1-1 里的认证占位值怎么处理？

独立 Skills 的练习无需填写。要研究该工作流，请看[认证占位值与依赖](https://github.com/Tina-patentpro/oasis-dify-workflows/blob/main/docs/FAQ.md#q8flow-1-1-里的认证占位值怎么处理)。

## Q9　可以上传真实技术交底吗？

公开区域请只用虚构材料。本地部署也可能调用外部模型。处理真实材料前，须核对使用权限、请求去向、留存和保密要求。不能确定时，先停在手工练习。

## Q10　旧文档中的价格仍然有效吗？

历史价格不能当作当前报价。在线服务请先看对应页面的计费说明，团队服务按双方确认的范围和价格办理。

## Q11　怎么反馈我卡住的地方？

[打开建议表](https://github.com/Tina-patentpro/oasis-patent-skills/issues/new?template=feature_request.yml)。登录 GitHub 后，写标题、希望改进的步骤，以及页面或版本、目标和第一个难点，再勾选两项确认。例如“想在交接单里标出原句和新反馈，但不知道要写哪版样机”。同事能否接手、能否换题再用可选填。请勿贴真实交底或填好的表格。

[报告技术问题](https://github.com/Tina-patentpro/oasis-patent-skills/issues/new?template=bug_report.yml)请另按表填写版本、依赖、复现步骤、预期与实际结果。复现层级不清楚时保留“未确定”。

## Q12　可以怎样参与改进？

欢迎改进说明、给出独立的虚构示例或报告兼容性问题。先读[贡献说明](../CONTRIBUTING.md)。改动规则或文件后要标明新版本，保留原有校验值与差异记录。

## Q13　安全问题在哪里私密报告？

请按[安全政策](../SECURITY.md)在仓库的 **Security** 页面选择 **Report a vulnerability**。若看不到入口，请先停止提交，不要改用公开 Issue、PR 或商业咨询渠道发送敏感细节。

## Q14　团队希望咨询、培训或评估私有部署，怎么联系？

请通过[官网联系页](https://oasisintwrite.com/contact/)联系顾问。说明团队类型、希望解决的问题和环境限制即可，无需提供客户文件。培训、试点与部署等按需求收费，范围和验收办法另行确认。

## Q15　反馈时应该写哪个版本？

记录你实际看到的标签或提交。示例中的 [M10](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-technical-confirmation/SKILL.md) 为 `0.3.0-rc.4`。核对包名、包版本和清单摘要。查看新版说明时，请附页面链接或标题，区别主分支与固定版。
<a name="延伸阅读两仓现有文件"></a>

---

[安装与配置](installation.md) · [输入输出示例](usage-and-io.md) · [验证说明](verification-and-limits.md) · [来源与许可](sources-and-licenses.md) · [另一套资料](https://github.com/Tina-patentpro/oasis-dify-workflows)
