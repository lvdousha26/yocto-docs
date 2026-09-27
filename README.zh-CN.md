# Yocto 项目中文文档

本仓库的 `master` 保留上游英文文档，`docs-zh` 维护基于主干的中文译文。
上游仓库为 <https://git.yoctoproject.org/yocto-docs/>。

中文正文位于 `documentation/translations/zh_CN/`，相对路径与 `documentation/`
下的英文 RST 一一对应。每篇译文是完整文章，不使用 PO 翻译目录。
代码、命令输出、变量名、贡献者姓名、原始提交标题和自动生成的升级清单保留原文。
译文沿用原文的 CC BY-SA 2.0 UK 许可，版权归原作者所有。

## 构建

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r documentation/requirements-zh.txt
make -C documentation html-zh
python -m http.server 8767 --directory documentation/_build/zh/html
```

系统需要提供 `rsvg-convert`，例如在 Debian/Ubuntu 中安装 `librsvg2-bin`。
构建只解析文档，不执行教程中的 BitBake、镜像构建或硬件测试命令。

构建过程先以 Sphinx dummy builder 解析英文源文，建立章节、标签、代码块和图片清单，
然后生成中文 HTML。不会生成或发布英文 HTML 镜像；English 链接打开官方开发版原文。
英文原有的章节锚点会保留，已有跨章节引用继续有效。
缺少译文、章节结构变化、代码块或图片引用发生变化时，构建会拒绝发布。
生成后还会检查站内链接及页面锚点，避免导航进入 404 页面。

输出目录为 `documentation/_build/zh/html/`。
本地翻译过程可使用 `python documentation/tools/build-zh --allow-incomplete` 预览未完成内容；
此模式不用于发布，GitHub Actions 始终要求完整译文。

## 审阅与同步

对照完整英文文章审阅中文技术含义，同时检查渲染效果。
`documentation/translations/zh_CN/_meta/sources.json` 记录上游基准与逐文件摘要。
初译和自动结构验证不代替人工语言审阅。

上游更新时，先比较对应英文文件与记录的摘要，再更新中文文章。
保留引用目标、替换变量、原始代码和章节顺序。
修改构建基础设施后运行：

```sh
python -m unittest discover -s documentation/tools/tests
make -C documentation html-zh
```

## 发布

推送 `docs-zh` 会运行 `.github/workflows/docs-zh-pages.yml`。
GitHub Pages 的发布来源为 GitHub Actions，仅上传中文 HTML 目录。
生产站点为 <https://processmission.github.io/yocto-docs/>，由 Process Mission 维护。
