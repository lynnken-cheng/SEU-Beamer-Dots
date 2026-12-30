# SEU Beamer Dots · 东南大学圆点导航模板

适合哲学读书会、论文汇报和开题答辩的中文 Beamer 模板。采用东大绿与东南大学校徽，保留顶部章节圆点和右下角导航按钮。PDF 默认请求[全屏单页放映](#放映与单页显示)。个人改编，非校方发布。

[查看 12 页模板](preview/slide.pdf) · [阅读 11 页示例《一句“我会去”算承诺吗？》](preview/example.pdf) · [编辑主文件](slide.tex)

<p align="center">
  <img src="preview/cover.png" width="48%" alt="示例封面，东南大学校徽与绿色标题栏">
  <img src="preview/passage.png" width="48%" alt="文本细读页，顶部圆点标示进度，原文与出处分行排列">
</p>

## 第一次使用

想直接在浏览器里写，可以选 **Overleaf**。想在电脑上离线写，可以选 **本地编译**。两种方式都编辑 `slide.tex`。若想先看一篇完整的汇报怎样组织，请打开 `example.tex`。

**编译**就是把写好的 `.tex` 文本排版成可以放映的 PDF。Beamer 决定幻灯片怎样组织，**XeLaTeX** 负责把文字、字体和版式排到页面上。本模板通过 `ctex` 使用 Fandol 中文字体，正文用楷体，引文用宋体，关键词用黑体。请选择 **XeLaTeX**，无需另找 Mac 或 Windows 的系统字体。

### 方式一　在 Overleaf 上编译

1. 在 GitHub 仓库首页选择 **Code → Download ZIP**，保留压缩包。
2. 在 Overleaf 选择 **New Project → Upload Project**，上传 ZIP。
3. 在项目设置的 **Compiler** 选项卡中，将 **Main document** 设为 `slide.tex`，将 **Compiler** 设为 **XeLaTeX**。如果项目多套了一层文件夹，选择该文件夹内的 `slide.tex`。
4. 点击 **Recompile**。确认封面、目录和顶部圆点出现后，开始替换文字。切换到 `example.tex` 可以单独编译示例。

[Overleaf 上传项目](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project) · [选择主文件](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document) · [选择编译器](https://docs.overleaf.com/getting-started/recompiling-your-project/selecting-a-tex-live-version-and-latex-compiler)

### 方式二　在本地编译

先下载并解压整个仓库。安装一套包含 XeLaTeX 的 TeX 发行版即可。初次安装建议选完整版。

| 系统 | 推荐环境 |
| --- | --- |
| macOS | [MacTeX](https://www.tug.org/mactex/) |
| Windows、Linux | [TeX Live](https://www.tug.org/texlive/) |

若使用精简安装，请确认有 `beamer`、`ctex`、`xeCJK`、`fandol`、`graphicx` 及其依赖。推荐同时安装 [latexmk](https://ctan.org/pkg/latexmk)，它会判断需要编译几遍，以便更新目录、页码和圆点。模板中的参考文献页直接使用文字，无需运行 BibTeX 或 Biber。

在包含 `slide.tex` 的目录打开终端，运行下面的命令。

```sh
latexmk -xelatex slide.tex
```

成功后打开同一目录下的 `slide.pdf`。编译示例时，改用 `latexmk -xelatex example.tex`。`preview/` 文件夹保存仓库展示用的样张，编辑后请查看根目录新生成的 PDF。

没有 `latexmk` 时，可以手动运行两遍 XeLaTeX。

```sh
xelatex slide.tex
xelatex slide.tex
```

如果仍提示需要重新编译，再运行一次，直到页码和导航稳定。

### 在 VS Code 中边写边看

1. 先完成本地 TeX 环境安装，再安装 [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) 扩展。
2. 在 VS Code 中打开 [SEU-Beamer.code-workspace](SEU-Beamer.code-workspace) 工作区文件，再打开 `slide.tex`。工作区内置 `latexmk -xelatex` 编译方案，仅在打开该工作区时生效。
3. 使用下表中的快捷键先编译，再打开右侧 PDF。之后每次保存都会触发编译，成功后预览自动刷新。想省去手动保存，可以在 VS Code 的「文件」菜单开启「自动保存」。

| 操作 | macOS | Windows / Linux |
| --- | --- | --- |
| 编译项目 | `⌘ + ⌥ + B` | `Ctrl + Alt + B` |
| 打开 PDF 预览 | `⌘ + ⌥ + V` | `Ctrl + Alt + V` |

## 放映与单页显示

下载 [模板 PDF](preview/slide.pdf) 或 [示例 PDF](preview/example.pdf)，用桌面 PDF 阅读器打开。支持这些初始视图设置的阅读器会从第 1 页开始全屏放映，每次显示一页，整页适应屏幕。顶部圆点和右下角导航按钮仍可使用。

[SEUDots.sty](SEUDots.sty) 已为两份文档统一设置放映方式。使用 `\usepackage{SEUDots}` 即可生效，无需在每份文稿中重复添加代码。

```tex
\hypersetup{
  pdfpagemode=FullScreen,
  pdfpagelayout=SinglePage,
  pdfstartview=Fit
}
```

这三个选项分别控制全屏、单页布局和初始缩放。PDF 阅读器决定是否采纳这些设置。浏览器、GitHub、Overleaf 和 VS Code 的内嵌预览可能仍连续显示多页。正式汇报前，建议用 [Adobe Acrobat](https://helpx.adobe.com/acrobat/desktop/view-and-navigate-pdfs/change-how-pdfs-are-displayed/setting-pdfs-presentation.html) 打开本地 PDF。如有全屏提示，请按需确认。

**只想单页阅读，不想自动全屏？** 在该文稿的 `\usepackage{SEUDots}` 之后、`\begin{document}` 之前加入下面这一行，重新编译并打开新 PDF。其他文稿的设置不变。

```tex
\hypersetup{pdfpagemode=UseNone}
```

## 如何换成自己的汇报

### 改封面和页脚

在 `slide.tex` 开头修改以下几行。方括号里填页脚使用的短标题和单位简称，花括号里填封面显示的完整内容。`\today` 表示编译当天，也可以换成指定日期。

```tex
\title[承诺与预期]{一句“我会去”算承诺吗？}
\subtitle{从一段日常对话谈起}
\author{汇报人姓名}
\institute[东南大学]{东南大学}
\date{\today}
```

### 给“异议与回应”增加两页

找到 `\section{异议与回应}`，保留原来的一页，在 `\section{结语}` **之前**插入以下两段。

```tex
\begin{frame}{第一种异议}
  \term{反例}\par\smallskip
  如果听者已经据此作了安排，说话的人就一定作出了承诺吗？
\end{frame}

\begin{frame}{对第一种异议的回应}
  \term{回应}\par\smallskip
  还要看说话的人是否知道对方的安排，是否答应承担相应的义务。
\end{frame}
```

重新编译后，“异议与回应”从 **1 个圆点变为 3 个**，模板从 **12 页变为 14 页**。每个章节内的 `frame` 对应一个圆点，实心圆标出当前帧。用 `\pause` 分步显示时，同一帧可以占多张 PDF 页面，圆点数保持不变。

- **新增章节**　在正文中加入 `\section{章节名}`。标题太长时可写 `\section[短标题]{完整章节名称}`。
- **显示章节过渡页**　删除主文件中 `% \sectionoutlines` 开头的百分号，每节前会多一页高亮当前章节的目录。
- **排引文**　使用 `\passage{原文}{作者、书名、版本及页码}`。示例中的对话为自拟文字。
- **强调概念与加脚注**　用 `\term{关键词}` 标出概念，用 `\footnote{出处}` 插入脚注。
- **更改画幅**　默认比例为 4∶3。改成宽屏时，将 `aspectratio=43` 改为 `aspectratio=169`，再检查长段落是否超出页面。

## 常见问题

| 现象 | 处理办法 |
| --- | --- |
| 找不到 `xelatex` 或 `latexmk` | 在终端用 `xelatex --version` 和 `latexmk -v` 检查安装。若终端可用而 VS Code 找不到，请重启编辑器并检查 PATH。 |
| 中文字体报错 | 确认选择了 XeLaTeX，并检查是否安装了 `ctex`、`xeCJK` 和 `fandol`。 |
| 找不到 `SEUDots.sty` 或校徽 | 保留整个目录结构。主题文件与主文件同级，校徽位于 `pic/seu-logo.pdf`。 |
| 顶部圆点没变或目录空白 | 确认新增的 `frame` 位于目标章节内，再用 `latexmk -xelatex slide.tex` 编译。 |
| 右下角部分按钮没有反应 | 查找、后退和前进等功能取决于 PDF 阅读器。可换用桌面 PDF 阅读器查看。 |

## 来源与许可

主题基于 [THU-Beamer-Theme](https://github.com/tuna/THU-Beamer-Theme) 改编，原项目采用 [LPPL 1.3c](LICENSE)。

- `SEUDots.sty` 由原主题 `Tsinghua.sty` 改写，保留单行圆点、双行页脚和 Beamer 导航按钮，调整配色、中文字体、标题及引文样式，将逐节目录改为可选。
- `slide.tex` 以问题缘起、文本细读、核心论证、异议与回应、结语替换原有理工科演示内容。`example.tex` 为独立的中文汇报示例。
- 校徽和配色取自 inexcel 的东南大学 Beamer 模板，主色为 `#4D7C2C`。校徽使用请参照[东南大学标识系统](https://www.seu.edu.cn/bsxtwxw/main.htm)。本项目不授予校徽使用权，也不代表校方或原作者提供支持。

本地测试环境为 macOS、TeX Live 2026、XeLaTeX 和 latexmk 4.88。
