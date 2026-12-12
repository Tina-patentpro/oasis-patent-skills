<a name="安装与配置指南"></a>

# 安装专利 Skill

如果只是想写一份交底补充，请先[用原稿和留言练习](inventor-handoff.md)。准备安装时，先从 M10 的 `patent-technical-confirmation` 目录开始。

[固定预发布](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1) · [文件目录](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/catalog.json) · [常见问题](FAQ.md) · [返回首页](../README.md)

<a name="0-一句话前提"></a>

## 准备工作

一个 Skill 是一整套供 AI 工具读取的说明与资料。先确认工具能加载整个 Skill 目录，再下载固定版本。此处称这种工具为 Host。阅读文档不需要模型，实际运行请先检查材料权限、模型费用和数据去向。

<a name="1-已验证与未验证的-host"></a>

## 1. 哪些工具有识别记录？

上游记录中，Codex Desktop `26.1103.32239` 和内置 CLI `0.167.0-alpha.3.2` 曾在临时项目识别全部 15 个包。该记录只覆盖当时的目录识别。全局安装、其他工具的兼容性和业务效果仍需验证。

目录与 `SKILL.md` 的头部字段参考 [Agent Skills 规范](https://agentskills.io/specification)。本仓库不附带宿主软件、模型凭据、命令行安装程序、镜像或托管服务。

## 2. 下载

可用[发布页的 ZIP](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1)，也可以用 Git 取同一标签。下面的命令适用于终端中的 Bash 或 zsh。

```bash
git clone --branch 2026.11.07-rc1 --single-branch https://github.com/Tina-patentpro/oasis-patent-skills.git
cd oasis-patent-skills
```

离线使用时请保留 `skills/<name>/` 整个目录，不要只取 `SKILL.md`——
`references/` 里的合同与规则是运行时必需依赖。

## 3. 校验下载完整性

**先确认下载的是固定版。** 在[预发布附件](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1)中选择下列具名 ZIP 或 tar.gz。GitHub 自动生成的 Source code 压缩包采用不同的打包方式，请直接核对解压后的目录。

**第一步，验压缩包。** 在下载目录运行下列命令。使用 tar.gz 时换成相应文件名。将输出的前 64 位与下面同名文件的 SHA-256 逐位比较。若不一致，请停止解压。

```bash
shasum -a 256 oasis-patent-skills-2026.11.07-rc1.zip
```

- `oasis-patent-skills-2026.11.07-rc1.zip`

  `a425098af796c59305613a5c32f472ff41fb21eb386f07a07649b95a06ab2981`

- `oasis-patent-skills-2026.11.07-rc1.tar.gz`

  `88340bd860d7af81ac35ffb0c00f6709db64f77cb644786c6421f04b8f68f471`

**第二步，验整个目录。** 解压后或按上方命令克隆固定标签后，进入含有 `catalog.json` 的根目录。应有 **15 项、223 个文件**。检查覆盖 15 份 `manifest.json`、各 Skill 的规则与示例，还包括清单本身、许可、声明和隐藏文件。默认分支的文档已经更新，不能用它替换固定版文件。

<details>
<summary><strong>展开复制完整目录校验命令（Python 3.8 以上，Bash 或 zsh）</strong></summary>

这段命令只读本地文件，不联网，也不运行包内程序。先验证固定目录摘要，再按相对路径汇总每个文件的字节数和 SHA-256，与固定版的整体摘要对照。只跳过根目录的 `.git/`，遇到符号链接或特殊文件会停止。

```bash
python3 -I - <<'PY'
from pathlib import Path
import hashlib, json, os, stat, unicodedata

def sha(b):
    return hashlib.sha256(b).hexdigest()

def scan(root):
    for path in root.iterdir():
        mode = path.lstat().st_mode
        if stat.S_ISDIR(mode):
            if path != Path('.git'):
                yield from scan(path)
        elif stat.S_ISREG(mode):
            yield path
        else:
            raise SystemExit(f'停止，发现链接或特殊文件 {path!r}')

rows = {}
for path in scan(Path('.')):
    key = unicodedata.normalize('NFC', path.as_posix())
    if key in rows:
        raise SystemExit('停止，文件名重复')
    data = path.read_bytes()
    rows[key] = [len(data), sha(data)]
    if key == 'catalog.json':
        catalog = data

if len(rows) != 223:
    raise SystemExit(f'文件数不符，应有 223，实际 {len(rows)}')
if rows.get('catalog.json', [0, ''])[1] != 'a3608488cae1cf0214e1c9907427a9baea0f7568ea84fb4bb11514c4b77a0296':
    raise SystemExit('catalog.json 缺失或已变更')
if len(json.loads(catalog)['skills']) != 15:
    raise SystemExit('目录条目数不符')

payload = json.dumps(rows, ensure_ascii=False, sort_keys=True,
                     separators=(',', ':')).encode('utf-8')
if sha(payload) != '37d465c13913281709eb810989a12df703b755e06ee5798873018fa300c7d1e8':
    raise SystemExit('文件名、大小或内容与固定版不符')
print('一致 · 2026.11.07-rc1 · 15 项 · 223 个文件')
PY
```

</details>

只有看到 `一致 · 2026.11.07-rc1 · 15 项 · 223 个文件` 才算文件核对通过。如有差异，请用全新目录检查版本、隐藏文件和换行转换，勿手工修改预期摘要。结果只说明文件一致，不证明可以安装、运行或直接用于申请。

<a name="4-安装到-host"></a>

## 4. 只安装需要的一个包

1. 确认你的 Host 从哪里发现 Skill 目录（各 Host 不同，请查该 Host 自己的文档）。
2. 复制**你需要的单个包目录**过去，保持目录名与 `SKILL.md` 的 `name` 一致：

   ```bash
   # 路径仅为示意，不是任何 Host 的官方命令
   cp -R skills/patent-technical-confirmation /path/to/your/host/skills/
   ```

3. 按 Host 的入口触发（通常是自然语言任务描述，Skill 由 `description` 决定是否命中）。
4. 一次只放一个包即可验证自包含性。包**不依赖**父目录、其他 Skill、符号链接或私有目录。

**不要**把整个 `oasis-patent-skills` 仓库目录直接当作一个 Skill 塞进去：仓库根不是 Skill 目录，
根下没有 `SKILL.md`。

确认能识别后，用[练习的两份材料](inventor-handoff.md#先自己试一次)分开填写输入，参考[固定版 M10 用法](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/skills/patent-technical-confirmation/examples/usage.md)。核对结果是否保留样机版本待查、耐热测试未做这两个限制。

## 5. 配置

| 项目 | 是否需要 | 说明 |
|---|---|---|
| 环境变量 / 密钥 | ❌ 不需要 | 包内无任何凭据、Token、服务器地址 |
| 模型配置 | 由 Host 负责 | 包不指定模型、不调用模型接口 |
| 检索 / 图像服务 | 仅部分模式需要 | `I01` 的 generate/edit、`M03` 的实检模式等，需你自行准备工具与账户 |
| 私有知识库 | ❌ 未随包分发 | 包内 `sources.json` 是重新制作的元数据，不是知识库内容 |

导入后若 Host 报告"引用找不到"，先确认是否**只复制了 `SKILL.md`**：
`references/standalone-contract.md`、`core-rules.md` 等是核心必需引用。

## 6. 常见误区

| 误区 | 正确做法 |
|---|---|
| "15 个包都装了就得到一套完整专利系统" | 它们是 15 个**独立候选**能力单元，默认互不调用；不是一条已验证的生产流水线 |
| "改一下提示词就能提升效果，hash 不用管" | 任何字节改动都会让 `manifest.json` 失效；请使用新的具名版本并记录差异 |
| "包里有 LICENSE 说明全部内容都可任意再分发" | 许可只覆盖有权授予的自有指令／代码／文档；第三方材料须逐项判断 |
| "示例是实测案例" | `examples/usage.md` 是自编最小题面，不含真实案件、评价答案或评分材料 |
| "装到 Host 就等于专业质量通过" | 发现／加载、模型行为、工具模式、专业审阅、用户接受是**不同证据层**，见 [验证范围与限制](verification-and-limits.md) |

## 7. 卸载

先备份本地改动，再按工具说明移除自己复制的包目录。本仓库不写全局配置、不装依赖、不常驻进程。
