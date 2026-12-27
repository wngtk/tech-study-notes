---
name: publish-notes
description: 把 lecture-to-notes 生成的笔记 PDF 发布到笔记网站。负责命名、目录、拉取请求和上线核对，不负责生成笔记。
---

# Publish Notes

用于发布由 [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes) 生成的笔记 PDF。本技能负责发布，不负责生成笔记。按当前环境已有的仓库与授权方式操作；不依赖未随仓库提供的其它技能或专用工具。

1. 确认输入：从用户及已有上下文确定目标仓库、课程和最终 PDF；记录来源 URL、讲次、页数、字节数、SHA-256，并检查验证报告。
2. 统一命名：使用英文小写文件名，例如 `<course>_01_getting_started_zh.pdf`。保留中文展示标题。重命名不改变 PDF 内容。
3. 上传文件：使用当前环境获准的仓库通道。已在该仓库工作的 Cloud Agent 只是一种可选方式。GitHub App 授权不等于本地 `gh` 登录，不要因此索要密码。按当前附件限额分批上传，只包含最终笔记、必要元数据，以及（若提供）可重编译的讲次源文件。
4. 更新网站：遵循现有目录结构，同步课程元数据、目录、统计、缩略图及 PDF 路径；保留已有内容、阅读器和许可证。测试根路径和部署子路径，实际打开首尾两讲，核对全部新 PDF 哈希。若同时发布源文件，按下方「讲次源文件」布局存放，并在对应 `course.json` 讲次条目写入可选 `"tex"` 字段。不要改 `docs/data/catalog.json` 的既有字段来承载源路径，也不要把 `.tex` 或原始配图放进 `docs/`。
5. 提交与合并：新发布使用新分支和 PR，同次修改复用原 PR。尽量首次推送前整理为一个提交。经用户批准后，先把该 PR 的提交 squash 成一个，再 rebase 合并。已推送历史的改写须单独说明并获确认，不擅自强推。
6. 验证上线：等待部署成功，核对线上目录、阅读器、缩略图和全部新 PDF 哈希，再交付阅读链接。明确区分已提交 PR、已合并和已上线。

## 讲次源文件

源文件是可选项，推荐在有 `.tex` 与教学配图时一并入库，便于日后用 `xelatex` 重编译，以及后续 Next.js 静态网页版读取同一套相对路径。旧课程可以没有源文件，也不必补 `"tex"` 字段。GitHub Pages 只发布 `docs/`，因此源文件不得进入 `docs/`。

每讲使用独立、自包含目录，单讲课程与多讲课程都用编号文件夹，避免 `cover.jpg` 与 `figures/` 互相覆盖：

```text
content/courses/<course-id>/source/<nn>_<lecture-slug>/
  <stem>.tex
  cover.jpg          # 若封面使用该图
  figures/           # 仅包含该讲 .tex 中 \includegraphics 实际引用的图片
```

约定：

- `<nn>` 为两位讲次编号，例如 `01_<slug>/`、`02_<slug>/`。
- `<stem>.tex` 的主文件名必须与 `docs/pdfs/` 中对应 PDF 的英文小写主文件名相同，例如 PDF 为 `oauth2_oidc_keycloak_zh.pdf` 时，源文件为 `oauth2_oidc_keycloak_zh.tex`。
- 图片路径一律相对该讲目录，禁止本机或私有绝对路径。
- 配图只用 `.jpg` / `.png`。`xelatex` 不能直接使用 `.webp`；网页构建可以稍后再优化为 WebP。
- `\notedate` 必须写成固定日期，不要使用 `\today`。
- 不要提交未被引用的抽帧、`frames/`、`contact/`、原始音视频，或 LaTeX 编译产物。
- 在 `content/courses/<course-id>/course.json` 的对应讲次条目上，可写可选字段 `"tex"`，值为相对该课程目录的路径，例如 `"tex": "source/01_<slug>/<stem>.tex"`。省略该字段的旧课程记录保持有效。

参考示例：`content/courses/oauth2-oidc-keycloak/source/01_oauth2_oidc_keycloak/`。
