# 专利 Skills常见问题

**[先试写一份交底](inventor-handoff.md)** · [安装一个包](installation.md) · [反馈困难](https://github.com/Tina-patentpro/oasis-patent-skills/issues/new?template=feature_request.yml) · [返回首页](../README.md)

### Q1　没有安装软件，可以先做什么？

用[铝壳样机练习](inventor-handoff.md)写一份交底补充。只需要原稿和一条新反馈，无需安装。也可以直接[下载空白 Word 表](https://github.com/Tina-patentpro/oasis-patent-skills/raw/refs/heads/main/docs/inventor-handoff.docx)。

### Q2　怎样取得与示例一致的版本？

从[固定预发布](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1)取 `2026.11.07-rc1`，按[固定目录](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/catalog.json)核对文件。主分支会继续更新，新增练习和常见问题见当前文档。[安装与配置](installation.md) · [输入输出示例](usage-and-io.md)

### Q3　哪些工具能加载专利 Skill？

需要能识别 `SKILL.md` 和整个技能目录的工具。上游曾用 Codex Desktop `26.1103.32239` 和内置 CLI `0.167.0-alpha.3.2` 在临时项目识别 15 个包。其他工具、全局安装和完整业务效果仍需分别核对。见 [Skills 安装说明](https://github.com/Tina-patentpro/oasis-patent-skills/blob/main/docs/installation.md)。

### Q4　可以把 YML 导入正在使用的 Dify 吗？

请在独立环境试验。12 份设计源通过了 YAML 语法解析，DSL 版本从 `0.1.2` 到 `0.6.0`。未验证具体 Dify 版本的导入兼容性。保留必要节点，依赖未齐时先记录缺项。见[导入指南](https://github.com/Tina-patentpro/oasis-dify-workflows/blob/main/docs/import-guide.md)。

### Q5　这 12 份设计源与线上应用是什么关系？

它们来自设计文件。另有历史实例发布记录，文件与线上版本不能按名称或数量相同来对应。[设计目录](https://github.com/Tina-patentpro/oasis-dify-workflows/blob/e1c170acc829ea4ae748ea81daa9b51eaf13e17a/catalog.json)逐项注明选版依据。

### Q6　哪些步骤会产生费用？

看文档、复制模板、下载公开文件均免费。真实模型、检索、图像和第三方工具可能收费，费用和数据处理规则取决于服务商。这里不提供公共推理接口或模型密钥。

### Q7　照着示例写完就能直接递交申请吗？

示例用于练习如何向同事交接。技术事实和未决问题需要相关人员确认，申请文件和保护范围由专业人员复核。参见[这套资料的验证范围](verification-and-limits.md)。

### Q8　Flow-1-1 里的认证占位值怎么处理？

固定版第 330 行只有占位值。使用对应服务前，在获准的环境中配置自己的认证及其他依赖。已做的静态差异核对只涉及请求头，无法说明导入或请求结果。请不要把密钥写入公共文件。详见[依赖说明](https://github.com/Tina-patentpro/oasis-dify-workflows/blob/main/docs/dependencies.md)。

### Q9　可以上传真实技术交底吗？

公开区域请只用虚构材料。本地部署也可能调用外部模型。处理真实材料前，须核对使用权限、请求去向、留存和保密要求。不能确定时，先停在手工练习。

### Q10　旧文档中的价格仍然有效吗？

历史价格不能当作当前报价。在线服务请先看对应页面的计费说明，团队服务按双方确认的范围和价格办理。

### Q11　怎么反馈我卡住的地方？

只读文档时，请用[建议表单](https://github.com/Tina-patentpro/oasis-patent-skills/issues/new?template=feature_request.yml)，描述看了哪一节、想做什么和第一次卡在哪里。若是[技术问题](https://github.com/Tina-patentpro/oasis-patent-skills/issues/new?template=bug_report.yml)，再加具体版本、环境、缺少的依赖、可复现步骤、预期与实际结果。示例、日志和截图都不要出现真实案件、姓名、内部地址或凭据。

### Q12　可以怎样参与改进？

欢迎改进说明、给出独立的虚构示例或报告兼容性问题。先读[贡献说明](../CONTRIBUTING.md)。改动规则或文件后要标明新版本，保留原有校验值与差异记录。

### Q13　安全问题在哪里私密报告？

请按[安全政策](../SECURITY.md)在仓库的 **Security** 页面选择 **Report a vulnerability**。若看不到入口，请先停止提交，不要改用公开 Issue、PR 或商业咨询渠道发送敏感细节。

### Q14　团队希望咨询、培训或评估私有部署，怎么联系？

请通过[官网联系页](https://oasisintwrite.com/contact/)联系顾问。说明团队类型、希望解决的问题和环境限制即可，无需提供客户文件。培训、试点与部署等按需求收费，范围和验收办法另行确认。

### Q15　反馈时应该写哪个版本？

记录你实际看到的标签或提交。示例中的 [M10](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-technical-confirmation/SKILL.md) 为 `0.3.0-rc.4`。核对包名、包版本和清单摘要。查看新版说明时，请附页面链接或标题，区别主分支与固定版。

---

[安装与配置](installation.md) · [输入输出示例](usage-and-io.md) · [验证说明](verification-and-limits.md) · [来源与许可](sources-and-licenses.md) · [另一套资料](https://github.com/Tina-patentpro/oasis-dify-workflows)
