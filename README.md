# better-resume

一个面向 AI Agent 的简历技能包（Skill）：基于 5 套现成的精致模板，让 Agent 以**可直接编辑的 HTML** 编写简历源文件，通过多轮访谈挖掘经历亮点，按职位描述（JD）定制内容，最终导出排版恰好一页、可直接打印的 PDF。

## 背景

很多简历类 skill 生成的样式经不起改：换一段经历、增一行内容，排版就乱，还得用户自己慢慢调字号、间距和对齐。better-resume 把这件事反过来做：

- **5 套手工打磨的精致模板，直接能用**：每套都是完整可用的 HTML 成品（附预览图与 PDF 效果），选一套即可，产出就是"能拿去打印"的简历，而不是一个半成品草稿；
- **样式跟着内容走，不用手动调**：Agent 在模板基础上编写 HTML，并自动排版——内容不足一页时增大字号/间距，超页时压缩，目标恰好一页，改内容不会把版式改崩；
- **HTML 即源文件**：文本可编辑、可 diff、可纳入 Git 版本管理，改一处样式只需改一行代码；
- **Agent 负责提炼经历**：通过低压力的多轮访谈（每个问题带选项/示例）逐步挖出亮点，用 STAR 原则和量化数字重新表述；
- **一次产出、多处复用**：改 JD 就改 HTML 重新导出，简历永远有一版"最新可编辑源文件"。

## 作用 / 功能

- 多轮访谈式收集经历，避免一次性索要全部信息
- 按 JD 定制已有简历，突出匹配的经历与关键词
- STAR 原则撰写经历，用数字体现价值；亮点前移，HR 一眼可见
- 自动排版：内容不足一页时增大字号/间距，超页时压缩，目标恰好一页
- 内置 5 套精致模板，样式可直接使用（HTML 源码 + 预览图 + PDF 成品），按岗位风格任选
- 附带 PDF 处理脚本：渲染导出、页数校验、PDF 转图片（供 Agent 视觉复核旧简历）

## 目录结构

```
better-resume/
├── SKILL.md                    # 技能主文件（角色、访谈原则、内容/样式规范、工作流）
├── assets/
│   ├── examples/jd.example.txt # JD 输入示例
│   └── template_refs/          # 5 套精致模板
│       ├── html/               #   可编辑 HTML 源文件
│       ├── images/             #   预览图（PNG）
│       └── pdf/                #   成品效果（PDF）
└── scripts/
    ├── render_pdf.py           # HTML → PDF 渲染
    ├── pdf_page_count.py       # 校验页数是否为 1
    └── pdf_to_images.py        # PDF → 图片（用于视觉复核）
```

## 模板一览

5 套模板均为手工调好的成品样式，选中即可直接产出，无需再调格式：

| 模板 | 风格 |
| --- | --- |
| 极简纯白 | 单栏、克制留白，适合多数岗位 |
| 沉稳双栏 | 左栏信息 / 右栏经历，适合经历丰富者 |
| 典雅酒红 | 正式稳重，适合金融、咨询、国企 |
| 清新蓝灰 | 清爽明快，适合互联网、教育、运营 |
| 极客风尚 | 技术感强，适合研发、算法岗位 |

## 使用方法

**1. 安装**：将整个仓库放入 Agent 的 skills 目录（如 `~/.claude/skills/better-resume`），或在会话中直接引用 `SKILL.md` 所在路径。

**2. 调用**：向 Agent 提出需求即可，例如：

> 用 better-resume 帮我根据这份 JD 改一份简历，输出一份可打印的 PDF。

**3. 交互流程**（Agent 自动执行）：

- 新建简历：选模板 → 访谈收集经历 → 尽早给出 HTML 初稿 → 确认后导出 PDF
- 修改旧简历：读 JD 与旧简历（PDF 会先转图片逐页理解）→ 确定样式策略 → 编辑/重写 HTML → 导出 PDF
- 仅导出：已有 `.html` 时直接编译为 PDF

**4. 手动导出**（不依赖 Agent 时）：

```bash
python scripts/render_pdf.py --in resume.html --out resume.pdf --paper A4
```

## 依赖

- **Python 3**
- **Chrome / Chromium**：`render_pdf.py` 调用浏览器无头模式把 HTML 渲染为 PDF（脚本会自动探测系统已安装的 Chrome）
- **pypdf**：`pdf_page_count.py` 校验页数（无该库时回退到 poppler 的 `pdfinfo`）
- **PyMuPDF**（模块名 `fitz`）：`pdf_to_images.py` 转图（缺失时回退到 `pdftoppm` 或 ImageMagick）

```bash
pip install pypdf pymupdf
```

## License

MIT
