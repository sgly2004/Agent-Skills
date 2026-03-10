# docx skill（Anthropics）

用于 .docx 的读取、编辑、批注与打包。来源：[anthropics/skills/docx](https://github.com/anthropics/skills/tree/main/skills/docx)。

## 依赖

```bash
pip install defusedxml lxml
```

可选：`pandoc`（正文提取）、`npm install -g docx`（新建文档）、LibreOffice（接受修订/转 PDF）。

## 使用方式（在 skill 根目录下执行）

**解包**（编辑前必做）：

```bash
cd openclaw-obsidian/Areas/Agent-skills/Tools/docx
PYTHONPATH=scripts python3 scripts/office/unpack.py "路径/文档.docx" ./unpacked/
```

**打包**（编辑 XML 后）：

```bash
PYTHONPATH=scripts python3 scripts/office/pack.py ./unpacked/ "路径/输出.docx" --original "路径/原文档.docx"
```

**添加批注**（先解包，再在 document.xml 中按 SKILL.md 插入 marker）：

```bash
PYTHONPATH=scripts python3 scripts/comment.py ./unpacked/ 0 "批注内容（XML 转义：&amp; &#x2019;）"
```

详细步骤、XML 约定和新建文档用法见 **SKILL.md**。
