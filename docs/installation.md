# 安装专利 Skill

如果只是想写一份交底补充，请先[用原稿和留言练习](inventor-handoff.md)。准备安装时，先从 M10 的 `patent-technical-confirmation` 目录开始。

[固定预发布](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1) · [文件目录](https://github.com/Tina-patentpro/oasis-patent-skills/blob/ff5caabbdc3c29a2c703bacb193450d495ee6c4a/catalog.json) · [常见问题](FAQ.md) · [返回首页](../README.md)

## 准备工作

一个 Skill 是一整套供 AI 工具读取的说明与资料。先确认工具能加载整个 Skill 目录，再下载固定版本。此处称这种工具为 Host。阅读文档不需要模型，实际运行请先检查材料权限、模型费用和数据去向。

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

解压后，请在含有 `catalog.json` 和 `skills/` 的根目录做校验。每个包的 `manifest.json` 逐文件记录字节数与 SHA-256。

```bash
python3 - <<'PY'
import json, hashlib, pathlib, sys
root = pathlib.Path("skills")
bad_total = []
for d in sorted(root.iterdir()):
    if not d.is_dir(): continue
    mf = json.loads((d/"manifest.json").read_text(encoding="utf-8"))
    declared = {f["path"] for f in mf["files"]}
    actual = {p.relative_to(d).as_posix() for p in d.rglob("*") if p.is_file()} - {"manifest.json"}
    problems = []
    for f in mf["files"]:
        p = d/f["path"]
        if not p.is_file():
            problems.append(f"missing {f['path']}"); continue
        b = p.read_bytes()
        if len(b) != f["bytes"] or hashlib.sha256(b).hexdigest() != f["sha256"]:
            problems.append(f"hash mismatch {f['path']}")
    problems += [f"unlisted {x}" for x in sorted(actual - declared)]
    print(f"{mf['skill_id']:>4} {mf['version']:<14} {'OK' if not problems else 'FAIL'}")
    for x in problems: print("      ", x)
    bad_total += problems
sys.exit(1 if bad_total else 0)
PY
```

`manifest.json` 自身不在自己的文件清单里（自引用），校验脚本已排除它。若出现 `hash mismatch`，
说明文件被改动过——**不要**通过修改 `manifest.json` 里的 expected hash 来"修好"，
那只会掩盖不一致。

核对结果应包含 15 行 `OK`，其中 M10 为 `0.3.0-rc.4`。若输出缺少项目，或出现 `FAIL`，先对照固定版本目录找出差异。即使文件一致，也要单独验证工具能否加载它们。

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
