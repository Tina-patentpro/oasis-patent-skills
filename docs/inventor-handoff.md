# 给代理师的交接单

同事接手时，能否找到原文、看出改动、知道哪句话还不能写？这道虚构练习由 AI 辅助编写，沿用此前公开示例中的留言。把原稿和留言复制到本地即可练习，无需运行模型。

**[下载 Word 空表](https://github.com/Tina-patentpro/oasis-patent-skills/raw/refs/heads/main/docs/inventor-handoff.docx)** · [打印 PDF](inventor-handoff.pdf) · [复制文本](#空白交接单)

[查看示例](#填写示例) · [返回专利 Skills](../README.md)

## 先自己试一次

**材料 A　原技术说明《记录仪样机说明》v1**

> 第 2 段 · 外壳。记录仪的外壳为塑料件，内部装有采集板。
>
> 第 3 段 · 验证计划。拟在高温环境下检查记录仪能否持续采集数据。

**材料 B　研发人员后来的留言**

> 样机外壳已经换成铝材，耐热测试还没做。

先只看 A 和 B。想象你要把这条留言交给没参加讨论的代理师。请试写一段交底补充、列出关键部件和依据，再写下需要问谁、问什么。**填不出的地方写“待确认”。**

## 空白交接单

**复制到本地填写。** 可以编辑 Word、打印 PDF，或复制下框文字。页面上的方框只供对照。练习时只填虚构内容。需要索取资料时，写明所缺的图纸、记录或数据。真实项目请在获准的环境处理，**不要把填好的交接单发到 GitHub**。

```text
技术交底补充

1. 原稿
文件、版本和段落：
原句：

2. 新反馈
来源和原话：
能确定的变化：
涉及的样机或版本：

3. 怎么改
部件、关系与依据：
有依据可写的内容：
还不能确认的内容：
谁同意改哪版哪处：

4. 还要问谁
问谁、问什么：
缺图纸、记录或数据：

5. 交给下一位同事
现在可以做什么：
补齐什么再改哪处：
```

## 填写示例

<details>
<summary><strong>填好后展开，看看另一位同事可以怎样接手</strong></summary>

### 一段可以交给代理师的补充说明

据研发留言，样机外壳已改用铝材。《记录仪样机说明》v1 第 2 段仍写“塑料件”。请先标出这处差异，待研发确认样机编号及对应的材料清单、负责人同意修改后，再调整相应版本的材料描述。第 3 段保留为验证计划。耐热测试尚未进行，现有信息无法说明换材是否改善耐热性能。

### 技术要素表

| 要核对的内容 | 依据和处理 |
| --- | --- |
| 外壳用料 | A 第 2 段写塑料，B 说已换铝材。只记录留言涉及的样机，适用版本待核。 |
| 采集板与外壳的关系 | A 提到采集板装在外壳内。B 没提安装方式，不推断固定结构也变了。 |
| 高温下持续采集 | A 第 3 段是计划，B 明确尚未测试。没有实测结论，也没有新旧样机的对比数据。 |

### 待确认清单

- [ ] **问样机负责人**　哪一版记录仪改用了铝材？能否提供该版图纸或材料清单，标出外壳所在位置？
- [ ] **问结构工程师**　换材时，采集板的安装位置或固定方式有没有变化？若有，请指出对应图号和改动处。
- [ ] **问测试负责人**　计划用什么温度、持续时间和判定标准检查采集功能？若要比较两种外壳，能否提供同等条件下的新旧样机记录？

**接手动作**　代理师现在可以标记第 2 段的用料差异，列出要追问的对象。拿到对应版本的清单后，先确认谁可以改稿、允许改哪一段，再改材料描述。即使已确认铝材，也要等到有适用的试验依据，才能评价性能变化。

</details>

## 怎样判断这份说明够不够用

把你的记录交给另一位同事，请对方指出三件事。

1. 要打开哪一版文件，核对哪一句？
2. 哪项事实有来源，哪项效果仍待验证？
3. 下一步该问谁，对方给出什么材料才有帮助？

请同时标明谁同意修改哪一版稿件。收到反馈本身并不代表有权改稿。若同事还得猜，补上缺的那一句。若只有留言没有原稿，先索取相应版本和段落，保留原话，不猜原文。

## 选一条规则继续

- **有原稿和新反馈**　读 [M10 技术沟通与确认](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-technical-confirmation/SKILL.md)，把原稿与新反馈分开提供。示例见[独立调用请求](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-technical-confirmation/examples/usage.md)。要先核对输入，可读[独立使用说明](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-technical-confirmation/references/standalone-contract.md)。
- **手头是零散研发材料**　读 [M05 技术交底整理](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-technical-disclosure/SKILL.md)，把问题、部件关系、做法和效果依据对应起来。原始说明、图纸和测试数据分别保留出处。
- **已经有申请稿**　读 [M13 申请文件终检](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-final-check/SKILL.md)，对照同版的权利要求、说明书、摘要和引用附图。材料不全时标出未检查范围。

三项都可以按手头材料单独选用。交接单只用于手工整理。实际使用 Skill 时，请按对应版本的输入和输出要求操作，后续修改和递交由专业人员复核。

[固定预发布](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1) · [在自己的工具里试用](installation.md) · [常见问题](FAQ.md) · [查看 Dify 设计](https://github.com/Tina-patentpro/oasis-dify-workflows)

**哪一步不清楚？** 打开[文档建议表](https://github.com/Tina-patentpro/oasis-patent-skills/issues/new?template=feature_request.yml)。登录 GitHub 后，写标题、希望改进的步骤，以及页面或版本、目标和第一个难点，再勾选两项确认。例如“交接单第 3 栏问谁能同意改稿，我不知道应当找谁”。也可选填同事能否接手、换题后能否再用。请勿上传填好的表格、真实文件、客户信息、凭据或未公开发明。
