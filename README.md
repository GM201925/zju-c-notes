<div align="center">

<img src="figures/cover.jpg" alt="Cover" width="100%" />

<h1>C 语言复习讲义</h1>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Typesetting-XeLaTeX-008080?style=flat&logo=latex&logoColor=white" alt="Typesetting"></a>
  <a href="https://github.com/GM201925/zju-c-notes/releases/latest"><img src="https://img.shields.io/github/v/release/GM201925/zju-c-notes?label=PDF%20Release&color=F57C00&style=flat" alt="Release"></a>
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans"><img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-0288D1?style=flat" alt="License"></a>
</p>

</div>

---

## 简介

这份讲义整理自我大一修读 C 语言期间记录的零散 Markdown 笔记全书采用 $\LaTeX$（`ElegantBook` 模板）重新编排。

相比从零讲起的入门教材，本讲义更适合**对语法已有基础了解、需要系统梳理底层逻辑的同学用于复习**。其中数组名退化、数组指针与二维数组、指针数组是我当时琢磨得最久的部分，希望能帮大家少走弯路。


## 获取完整讲义 PDF

普通读者无需克隆本仓库或配置 $\LaTeX$ 环境，请直接前往 [**Releases 页面**](https://github.com/GM201925/zju-c-notes/releases/latest) 下载编译好的 `C_note_release.pdf`。

## 构建与编译

若只需阅读讲义，请直接下载 Release 中的 PDF；若希望修改源码并在本地重新编译，需要准备：


1. **TeX 环境**：需安装完整版 **TeX Live 2024 / 2025+**（包含 `elegantbook` 文档类及内置 `latexminted` 的新版 `minted` 宏包）。
2. **可选字体**：源码默认优先调用 [**霞鹜新晰黑**](https://github.com/lxgw/LxgwNeoXiHei)（`LXGWNeoXiHei.ttf`）、[**霞鹜文楷 GB Lite**](https://github.com/lxgw/LxgwWenKai-Lite)（`LXGWWenKaiGBLite-Regular.ttf`）与 [**思源宋体 / Noto Serif SC**](https://github.com/notofonts/noto-cjk/tree/main/Serif)（`NotoSerifSC-VF.ttf`）；若系统未安装上述字体，会自动回退至 TeX Live 内置的 `Fandol` 字库与 `JetBrains Mono` 等宽字体，无需额外配置亦可正常编译。

在仓库根目录下执行两次编译以生成代码高亮与目录：

```bash
xelatex -shell-escape C_note_release.tex
xelatex -shell-escape C_note_release.tex
```


## 勘误与贡献

受限于个人水平，讲义中难免仍有疏漏或表述不够严谨之处：

发现错别字、代码 Bug 或概念问题，欢迎在 [**Issues**](https://github.com/GM201925/zju-c-notes/issues) 中留言指正（附上正文页码即可），也可通过校内论坛 CC98（ID: `_GM_`）交流。

熟悉 $\LaTeX$ 的同学欢迎直接 Fork 本仓库，修改 `C_note_release.tex` 或 `figures/` 下的 `.svg` 矢量原图后提交 **Pull Request**。修改 `.svg` 后请同步导出同名 `.pdf`，因为讲义实际嵌入的是 PDF 插图。

如果你只是想体验一下 **Pull Request** 的流程，哪怕只是顺手修正一个标点符号、一处空格排版或一句注释，也完全不用有心理负担，非常欢迎提交！你也可以成为 contributor！（之所以这样做，也是因为我的第一个 contribution 也差不多是这样，所以希望能给想体验的朋友一个体验的途径）

## 许可协议

本作品采用 [**CC BY-NC-SA 4.0**](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)（知识共享：署名—非商业性使用—相同方式共享 4.0 国际许可协议）发布。欢迎自由传阅、打印与非商业性分享；严禁任何形式的商业售卖或抹去署名的转载。