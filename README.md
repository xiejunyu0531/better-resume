# resume-skills · 简历大师（Resume Master Skill）

一个用于 AI Agent 的 **简历技能包**：直接编写可编辑的 HTML 简历源文件，并按职位描述（JD）定制内容，最终导出可打印的单页 PDF。

## 功能

- 通过多轮访谈收集用户经历，避免一次性索要全部信息
- 以 HTML 为源文件（可直接编辑、版本可控），而非二进制文档
- 遵循 STAR 原则撰写经历，用数字体现价值
- 自动排版：内容不足一页时增大字号/间距，超页时压缩，目标恰好一页
- 提供 5 套现成模板参考（HTML 源码 + 预览图 + PDF 成品）
- 附带 PDF 处理脚本：渲染、页数校验、PDF 转图片

## 目录结构

```
resume-skills/
├── SKILL.md                    # 技能主文件（角色、访谈原则、内容规范、工作流）
├── agents/openai.yaml          # Agent 界面与调用策略配置
├── assets/
│   ├── examples/jd.example.txt # JD 输入示例
│   └── template_refs/          # 5 套模板参考
│       ├── html/               #   可编辑 HTML 源文件
│       ├── images/             #   预览图（PNG）
│       └── pdf/                #   成品效果（PDF）
└── scripts/
    ├── render_pdf.py           # HTML → PDF 渲染
    ├── pdf_page_count.py       # 校验页数是否为 1
    └── pdf_to_images.py        # PDF → 图片（用于视觉复核）
```

## 模板一览

| 模板 | 风格 |
| --- | --- |
| 极简纯白 | 单栏、克制留白，适合多数岗位 |
| 沉稳双栏 | 左栏信息 / 右栏经历，适合经历丰富者 |
| 典雅酒红 | 正式稳重，适合金融、咨询、国企 |
| 清新蓝灰 | 清爽明快，适合互联网、教育、运营 |
| 极客风尚 | 技术感强，适合研发、算法岗位 |

## 使用

将本仓库放入 Agent 的 skills 目录（或在 `SKILL.md` 所在路径直接引用），随后向 Agent 提出需求即可，例如：

> 用 resume-master 帮我根据这份 JD 改一份简历，输出一份可打印的 PDF。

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
