# 东南大学 Typst 课程报告模板

本模板修改自浙江大学实验报告模板 `typst-zju-lab-template`，沿用其报告排版和组件示例，封面已改用东南大学校名与校徽。原模板的 MIT 许可证及 Starlight0798 的版权声明见 [LICENSE](LICENSE)。

[查看示例 PDF](demo.pdf) · [查看示例源码](demo.typ)

## 编译示例

在仓库根目录运行以下命令。示例已使用 Typst 0.15.1 编译验证。首次编译需要联网下载 [Typst Universe](https://typst.app/universe/) 依赖。中文排版可使用宋体、Songti SC 或思源宋体（Noto Serif CJK SC）。

```sh
typst compile demo.typ
```

生成的 `demo.pdf` 包含封面、目录、插图目录和正文。修改示例时，可以运行 `typst watch demo.typ` 自动重新编译。

## 编写自己的报告

在仓库根目录新建 `main.typ`，与 `template.typ`、`imports.typ` 和 `img/` 同级。以下示例可以直接编译：

```typst
#import "template.typ": project

#show: project.with(
  course: "计算机网络",
  lab_name: "TCP/IP 协议分析实验",
  department: "计算机科学与工程学院",
  major: "计算机科学与技术",
  stu_name: "张同学",
  stu_num: "00000000",
  date: (2026, 6, 1),
  info_value_width: 220pt,
  watermark: "SEU",
)

= 实验目的

观察 TCP 建立连接时交换的报文。
```

运行 `typst compile main.typ` 生成报告。常用设置如下。

| 参数 | 用途 |
| --- | --- |
| `show_content` | 默认显示目录。设为 `false` 可直接从封面进入正文。 |
| `show_content_figure` | 设为 `true` 可在目录后列出带题注的插图。 |
| `section_figure_numbering` | 默认按章节给图表编号。设为 `false` 可使用连续编号。 |
| `show_major`、`show_stu_num` | 分别控制封面的专业栏和学号栏。页眉使用 `stu_num`，留空时只显示姓名。 |
| `info_value_width` | 设置封面信息栏的宽度，可为较长的院系名或多人署名留出空间。 |
| `watermark` | 设置正文水印文字，默认留空。 |

表格、公式、代码块、绘图和参考文献的完整写法见 [demo.typ](demo.typ)。示例使用的扩展包在 [imports.typ](imports.typ) 中列出，参考文献保存在 [works.bib](works.bib)。
