---
title: "论文题目"
date: "2025-10-02"
author: "用户作者"
---

# 引言


Almond为obsidian仓库Almond的使用手册，灵感来自于Paperbell，名称来自于9月29日捡到的猫咪 #杏仁 ，[[../000_每日日记/DailyNote/2025年10月01日|2025年10月01日]]。

## 插件及其作用

| 插件名                           | 简单介绍                        | 重要性 |
| ----------------------------- | --------------------------- | --- |
| **dataview**                  | 用于数据查询和显示，支持 SQL-like 查询语言。 | ⭐⭐⭐ |
| **zotlit**                    | 集成 Zotero，管理文献笔记和引用。        | ⭐⭐⭐ |
| **quickadd**                  | 提供快速添加笔记、任务的功能。             | ⭐⭐⭐ |
| **Excalidraw**                | 绘图工具                        | ⭐⭐⭐ |
| **Diagram**                   | 基于Drawio的流程图绘制工具            | ⭐⭐⭐ |
| **Task Genius**               | 任务管理工具，支持任务创建和跟踪。           | ⭐⭐⭐ |
| **Thino**                     | 碎片笔记工具                      | ⭐⭐⭐ |
| **LongForm**                  | 支持长本文合并写作                   | ⭐⭐  |
| **Templator**                 | 模板插件                        | ⭐⭐  |
| **Mathpad**                   | 公式计算和可视化工具                  | ⭐⭐  |
| **DataCore**                  | 数据可视化插件                     | ⭐⭐  |
| **calendar**                  | 添加日历视图，管理时间线。               | ⭐   |
| **cm-chs-patch**              | 提供中文简体语言支持。                 | ⭐   |
| **homepage**                  | 设置自定义首页，快速访问常用笔记。           | ⭐   |
| **metaedit**                  | 提供元数据编辑功能。                  | ⭐   |
| **obsidian-admonition**       | 创建带样式的警告框、提示框等。             | ⭐   |
| **obsidian-banners**          | 在笔记顶部添加自定义横幅图片。             | ⭐   |
| **obsidian-dynamic-toc**      | 自动生成动态目录。                   | ⭐   |
| **obsidian-hover-editor**     | 悬停时编辑链接预览。                  | ⭐   |
| **obsidian-minimal-settings** | 支持 Minimal 主题的配置。           | ⭐   |
| **obsidian-style-settings**   | 提供界面样式的详细设置。                | ⭐   |
| **recent-files-obsidian**     | 管理最近打开的文件。                  | ⭐   |
| **tag-wrangler**              | 管理和组织标签。                    | ⭐   |
| **Floating TOC**              | 在文档左侧呈现可快速跳转的目录             | ⭐   |
| **Advanced slide**            | 建立幻灯片展示文档                   | ⭐   |
| **Advanced URL**              | 管理路径                        | ⭐   |
| **Local image plus**          | 图片导入本地                      | ⭐   |
| **Markmind**                  | 思维导图插件                      | ⭐   |
| ** Unit converter**           | 单位转换工具                      | ⭐   |


-----

# 日常笔记


## 添加术语

想创建概念卡片，可以按 `Command(ctrl) + P` 触发 Obsidian 的命令行窗口，输入 `QuickAdd: 添加术语` 可以触发命令，依照提示输入信息即可。

以一个电机的术语为例，卡片要求输入术语的具体属性，并可以检索从zotero中导入的文献。

> [!example]
> 
![[attachments/Pasted image 20251001170702.png]]

## Callout
利用快捷键 `Crtl+Q` 触发Obsidian导入Callout

> [!note]
> 

> [!seealso]
> 

> [!abstract]
> 

> [!summary]
> 

> [!tldr]
> 

> [!info]
> 

> [!todo]
> 

> [!tip]
> 

> [!hint]
> 

> [!important]
> 

> [!success]
> 

> [!check]
> 

> [!question]
> 

> [!help]
> 

> [!faq]
> 

> [!warning]
> 

> [!caution]
> 

> [!attention]
> 

> [!failure]
> 

> [!fail]
> 

> [!missing]
> 

> [!danger]
> 

> [!error]
> 

> [!bug]
> 

> [!example]
> 

> [!quote]
> 

> [!cite]
> 

对于一些特殊自定义的Callout，需通过命令行的形式输入

```code
```ad-translation
```

翻译：

```ad-translation
```

AI :

```ad-bot
```

双列:

```ad-col2
这是一个分为双列的案例

这是一个分为双列的案例
```

三列:

```ad-col3
这是一个分为三列的案例

这是一个分为三列的案例

这是一个分为三列的案例
```



-----

# 文献笔记


## Zotlit
实现Zotero笔记导入到 `Almond` 需要安装并正确配置 `ZotLit` 及其**配套的Zotero插件** `Obsidian Note for Zotero`，请按照[ZotLit 官方文档](https://zotlit.aidenlx.top/zh-CN/getting-started/install)对两者进行安装和配置。

完成配置后，在 Zotero 中阅读论文完毕，在右键菜单中选择 `Obsidian Actions > Create Literature Note(s)` 即可导入到 `Obsidian` 中， `PaperBell` 会自动将笔记归类到 `Inputs/Zotero` 文件夹下，并应用文献阅读模板。

不同颜色对应的样式如下：

> [!note]
    "red": "介绍",
    "orange": "目的",
    "yellow": "高亮",
    "gray": "引用",
    "green": "定义",
    "cyan": "To Do",
    "blue": "计划",
    "navy": "计划",
    "purple": "疑问",
    "brown": "Source",
    "magenta": "结论"

以下文献笔记为完成后的样式：
> [!example]
> 
[[../../005_文献/Design of a 100 W, 500000 rpm permanent-magnet generator for mesoscale gas turbines|Design of a 100 W, 500000 rpm permanent-magnet generator for mesoscale gas turbines]]

-----

# 读书笔记


## HighLights to obsidian
这个工具可将`Calibre`中书籍的高亮笔记导入到`Obsidian`中

进入该插件的开源地址中，点击右侧的 release，下载最新版本的安装包。

[Highlights to Obsidian 255](https://github.com/jm289765/highlights-to-obsidian)

然后在 `Calibre` 中，点击「首选项」，打开 Calibre 的设置，mac 的快捷键是「cmd+p」，windows 的用户需要找一下对应的首选项设置。

设置`Obsidian` 笔记仓库的名称。

![[attachments/Pasted image 20251002094231.png]]

## 格式调整
在 `Formatting Options`中设置 `Note title format`将路径改为`009_书籍`,导出的笔记会自动放入该路径下。

![[attachments/Pasted image 20251002100631.png]]

> [!example]
>[[../../009_书籍/三国兵争要地与攻守战略研究(套装共2册)|三国兵争要地与攻守战略研究(套装共2册)]] 

最终效果其实不太好，需要后续手动修改更新笔记，期待插件后续更新。

-----

# 长文本写作


## 长文本写作

长文本功能主要使用[LongForm](https://github.com/kevboh/longform)插件实现。它允许你从一个大纲开始，将输出笔记积累成一篇长文本——这可能是一篇学术论文或者一份项目报告。


你可以在仓库内任意文件夹下右键使用 `Create Longform Project` 按钮创建一个长文本项目。输入一个项目名字。这之后会自动创建一个新的文件夹，文件夹为项目名，内部有一个 `index.md` 文档。

> [!tip]
>文件夹的名字和 `index.md` 的名字都是可以更改的，`index.md` 的头文件中“longform”字段才是LongForm 插件识别项目的关键，小心更改。 

你的项目可以有很多的 `Scenes`，你可以认为每个 `Scene` 就是一小节，或者说你长文本中的最小写作单元。而在 Obsidian 中，每个 Scene 对应着一个 `.md` 文件。你可以从其它地方（如导入[撰写输出笔记 > 创建笔记草稿](app://obsidian.md/%E6%92%B0%E5%86%99%E8%BE%93%E5%87%BA%E7%AC%94%E8%AE%B0#%E5%88%9B%E5%BB%BA%E7%AC%94%E8%AE%B0%E8%8D%89%E7%A8%BF)）的笔记，也可以直接通过 LongForm 新建 Scene 来增加笔记。最后，再任意拖动的顺序来排列它们，这个顺序就会是未来整个项目的笔记编译和输出顺序。

## 编译项目

当准备好项目输出时，可以在 `Compile` 一栏编译项目的输出手稿。`Longform` 插件使用 "WorkFlow" 的概念来完成这一编译过程。这意味着，你的编译会包含一些步骤，他们将依次处理你的各章节，并整合成一篇完整的手稿。默认的步骤通常为：

1. 去除各章节的YAML属性 (Strip Frontmatter)
2. 移除文件的外部链接 (Remove Links)
3. 添加章节标题 (Prepend Title)
4. 聚合文本 (Concatenate Text)
5. 保存手稿 (Save as Note)

在 `PaperBell` 中，我们提供了另两个脚本：

- 将各章节YAML中变量`scene_alias`作为章节题目 (Rename scenes to aliases)
- 在最后输出的手稿中增加YAML头文件 (Add YAML Metadata)

>[!warning] 注意
>各个步骤的顺序很重要，如 Add YAML Metadata 一定要在 Save as Note 之前，Rename scenes to aliases 一定要在 Prepend Title 之前。


-----

# 绘图工具


## 白板工具
`Obsidian`自带的白板工具，为Obsidian的核心插件。

1. **画布**：提供无限扩展的工作区，可自由添加、移动内容。
2. **界面工具**：
    - 底部图标：用于添加文本、图像等各类元素。
    - 右上角按钮：含画布设定（对齐、调整画布）、缩放控制（放大、重置、总览、缩小）、撤销和重做、帮助（快捷键及使用提示）功能。
3. **文件格式**：白板文件以专有 CANVAS 格式保存，不兼容 Markdown 编辑与显示方式；若偏好 Markdown 格式。
> [!example]
>![[../../007_绘图/000_Canvas/(KUD) Kerberos Unconstrained Delegation.canvas]] 

## Excalidraw
`Excalidraw` 是一款开源绘图工具，以手绘风格为特色，可创建图表与示意图；`Obsidian` 的 `Excalidraw` 插件将其功能嵌入笔记应用，支持用户在知识库中直接绘制，助力复杂信息的组织与表达。

下图是`Excalidraw`绘制的工作流。

> [!example]
>![[attachments/Pasted image 20251002134935.png]] 

## Drawio
**draw.io** 是一款开源的跨平台图表绘制工具，支持流程图、思维导图、架构图、UML 图等多种类型的可视化创作。比较适合正式报告中的绘图。

在对应的`.SVG`格式文件右键点击 `Edit diagram`即可编辑和绘制新的图表。

> [!example]
![[../../007_绘图/002_Drawio/类图.svg]]
![[../../007_绘图/002_Drawio/流程图.svg]]
## Markmind
`Markmind`是用来绘制思维导图的插件，我通常配合AI使用更加方便。使用豆包登录网址[Markmind](https://markmindckm.github.io/markmind-docs/index.html#/basic)，点击右侧生成导图如下：

![[attachments/Pasted image 20251002144704.png]]

从这张图中可以了解到 `Markmind`的基本框架和功能。在本地新建思维导图，并复制`markdown`代码到笔记，打开笔记为思维导图，笔记链接如下：

> [!example]
> 
[[../../007_绘图/003_Markmind/Markmind框架和功能]]

目前自动生成的导图无法直接嵌入到笔记中，且导图比较长，截图放入笔记中，也无法很方便的阅读。

其带有一个`打开为表格`的功能，打开为表格后截图再放入笔记文档中，算是一个中规中矩的解决方案吧。

![[attachments/Pasted image 20251002151141.png]]

## Mermaid
**Mermaid** 是一款基于 **文本语法** 的开源图表绘制工具，核心特点是 “用代码生成图表”，无需依赖拖拽操作，尤其适合开发者、文档写作者和习惯文本编辑的用户。它能将简洁的文本指令转换为流程图、时序图、类图等多种可视化图表，且深度集成于 Markdown、代码编辑器和文档平台，极大提升了 “文档与图表” 的协同效率。

如下为**Mermaid**生成的思维导图，但是其无法修改节点位置，很多时候无法满足正式文档的需求。
``` mermaid
mindmap
  root((mindmap))
    Origins
      Long history
      ::icon(fa fa-book)
      Popularisation
        British popular psychology author Tony Buzan
    Research
      On effectiveness<br/>and features
      On Automatic creation
        Uses
            Creative techniques
            Strategic planning
            Argument mapping
    Tools
      Pen and paper
      Mermaid


```

## Advanced Slides
**Obsidian Advanced Slides** 是一款基于 **Markdown 语法** 的开源插件，专为 Obsidian 设计，可将笔记无缝转换为专业级幻灯片。它通过 **文本驱动可视化** 的理念，彻底改变了传统 PPT 的制作流程，尤其适合开发者、知识管理者和需要高效协作的团队。

> [!warning]
>如果出现端口占用的问题，更换端口可以解决。 

 通过访问 [Advanced Slides 文档](https://mszturc.github.io/obsidian-advanced-slides/) 来学习模板和 CSS 定制技巧。
### 定义背景色
```
<!-- slide bg="white" -->
```

### 布局
在高级幻灯片中，以下语法用于拖放网格：

```
<grid drag="width height" drop="x y" rotate="0" bg="orange" align="left" pad="top right bottom left">
```

由于`Advanced slides`支持`Excalidraw`和`.svg`图导入，我们可以用上述工具生成图片，用以上代码实现布局来完成展示。
### 前置信息

| Name                     | Description                                                                       | Possible Values                                                                                                          | Default Value            |     |
| ------------------------ | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------ | --- |
| width                    | Sets the width of the presentation                                                | number                                                                                                                   | 960                      |     |
| height                   | Sets the width of the presentation                                                | number                                                                                                                   | 700:                     |     |
| margin                   | Empty space around the content                                                    | number                                                                                                                   | 0.04:                    |     |
| minScale                 | Bounds for smallest possible scale to apply to content                            | number                                                                                                                   | 0.2                      |     |
| maxScale                 | Bounds for largest possible scale to apply to content                             | number                                                                                                                   | 2.0                      |     |
| notesSeparator           | Sets the note delimiter                                                           | string                                                                                                                   | note:                    |     |
| separator                | Sets the slide separator                                                          | string                                                                                                                   | ^( ?\| )—( ?\| )$        |     |
| verticalSeparator        | Sets the vertical slide separator                                                 | string                                                                                                                   | ^( ?\| )–( ?\| )$        |     |
| enableLinks              | Enable backlinks in slides                                                        | true / false                                                                                                             | false                    |     |
| theme                    | Sets the theme 设置主题                                                               | [see theme docs 参见主题文档](https://mszturc.github.io/obsidian-advanced-slides/themes/)                                      | black 黑色                 |     |
| highlightTheme 高亮主题      | Sets the highlight theme 设置高亮主题                                                   | [see theme docs 参见主题文档](https://mszturc.github.io/obsidian-advanced-slides/themes/)                                      | zenburn                  |     |
| css                      | Adds further css files                                                            |                                                                                                                          | []                       |     |
| enableOverview           | Shows the Overview Button on the bottom right corner of the slide在幻灯片右下角显示概览按钮    | true / false 真 / 假                                                                                                       | false 假                  |     |
| enableChalkboard 启用黑板    | Activates the chalkboard for slides 激活幻灯片的黑板功能                                    | true / false 真 / 假                                                                                                       | false 假                  |     |
| controls 控制项             | Display presentation control arrows 显示演示控制箭头                                      | true / false 真 / 假                                                                                                       | true 真                   |     |
| controlsLayout 控件布局      | Determines where controls appear 确定控件的显示位置                                        | edges / bottom-right 边缘/右下角                                                                                              | bottom-right 右下角         |     |
| progress 进度              | Display a presentation progress bar 显示演示进度条                                       | true / false 真 / 假                                                                                                       | true 真                   |     |
| slideNumber 幻灯片编号        | Display the page number of the current slide显示当前幻灯片的页码                            | [see reveal.js docs 参见reveal.js文档](https://revealjs.com/config/)                                                         | false 假                  |     |
| overview 概述              | Enable the slide overview mode 启用幻灯片概览模式                                          | true / false 真/假                                                                                                         | true 真                   |     |
| center 居中                | Vertical centering of slides 幻灯片的垂直居中                                             | true / false 真 / 假                                                                                                       | true 真                   |     |
| loop 循环                  | Loop the presentation 循环播放演示文稿                                                    | true / false 真/假                                                                                                         | false 假                  |     |
| rtl 从右到左                 | Change the presentation direction to be RTL将演示文稿方向改为从右到左                          | true / false 真 / 假                                                                                                       | false 假                  |     |
| shuffle 随机播放             | Randomizes the order of slides each time the presentation loads每次演示文稿加载时随机排列幻灯片顺序 | true / false 真/假                                                                                                         | false 假                  |     |
| fragments 片段             | Turns fragments on and off globally全局开启或关闭片段                                      | true / false 真/假                                                                                                         | true 真                   |     |
| showNotes 显示备注           | Flags if speaker notes should be visible to all viewers标记演讲者备注是否对所有观众可见           | true / false 真/假                                                                                                         | false 假                  |     |
| autoSlide 自动滑梯           | Controls automatic progression to the next slide控制自动切换到下一张幻灯片                     | number (in milliseconds) 数字（以毫秒为单位）                                                                                      | 0                        |     |
| transition 过渡            | Transition style 过渡样式                                                             | none / fade / slide / convex / concave / zoom无 / 淡入淡出 / 滑动 / 凸面 / 凹面 / 缩放                                                | slide 滑动                 |     |
| transitionSpeed 过渡速度     | Transition speed 过渡速度                                                             | default / fast / slow 默认 / 快速 / 慢速                                                                                       | default 默认               |     |
| bg                       | Sets a default background for all slides为所有幻灯片设置默认背景                              | [see slide background docs 参见幻灯片背景文档](https://mszturc.github.io/obsidian-advanced-slides/extend-syntax/slidebackground/) | ‘#ffffff’                |     |
| markdown                 | Sets options for marked 为marked设置选项                                               | (see note below) （见下方注释）                                                                                                 | (see note below) （见下文注释） |     |
| enableTimeBar 启用时间条      | Activates elapsing timer bar for slides激活幻灯片的计时进度条                                | true / false 真 / 假                                                                                                       | false 假                  |     |
| timeForPresentation 演示时间 | Sets the time for elapsing timer in seconds设置流逝计时器的时间（以秒为单位）                      | number 数字                                                                                                                | 120                      |     |
| defaultTemplate 默认模板     | Sets a template that will be applied to all slides设置将应用于所有幻灯片的模板                  | [see template docs 参见模板文档](https://mszturc.github.io/obsidian-advanced-slides/templates/#default-template)               | null 空                   |     |

### 案例

> [!example]
> 
[[../../007_绘图/005_Slide/Demo_minml]]

## 总结
绘图工具有很多，`obsidian`插件集成了很多绘图工具，自己看哪个顺手，选哪一个。


-----

# 计算工具


## MathPad
 `Mathpad`类似 “升级版计算器”，符号和数值计算基于 `Nerdamer`，二维绘图基于 `function - plot`。

Mathpad 包含侧边栏、代码块和行内块支持功能。侧边栏可当作独立的数值与符号计算器，能把计算结果以动态代码块或静态 LaTeX 形式复制到 Obsidian 笔记里；代码块和行内代码则允许在 Obsidian 笔记中插入计算和绘图内容，还给出了侧边栏的预览相关表述。
### 绘制函数

 plot(sin(x))  
 plot(sin(x),cos(x))  
 plot(sin(x),[-3.14, 3.14])  
 plot(sin(x),[-3.14, 3.14], [-1, 1])

### 滑块

 a := slider(1,10)  
 a := slider(5,1,10)

### 计算渲染

 x+4/6=?  
 x+2/3=~?

 sin(pi)=?  
 cos(pi)=?

### 内联模块计算
> [!example]
> `a:=12` `f(x):=x+2` `f(a)==?`
Since a dozen eggs price is `dozen:=2` and I need `num:=18` eggs, it should cost `num*(dozen/12)=?`
Since a dozen eggs price is `dozen:=1.5` and I need `num:=17` eggs, it should cost `num*(dozen/12)=~?`
Since a dozen eggs price is `dozen:=1.5-` and I need `num:=17-` eggs, it should cost`num*(dozen/12)=~?`
`plot(x^2-2)=?`
`plot(sin(x))=?`

## 案例
> [!attention] 注意
> 由于`MathPad`的渲染需要时间，所以尽量预先定义好一些计算的模板。

对于一些轻量级的计算需求可以很方便的计算和生成报告。

通过如下链接可以找到库中包含的计算器文件。

> [!example]
>[[../../008_计算器/000_计算器导航.base|000_计算器导航]] 

## 单位转换

借助于 `Unit Converter`插件，可以直接在markdown文档中完成单位转换，支持的样式如下：

> [!note] 样式
>**Length**: mm, cm, m, in, ft-us, ft, mi
**Area**: mm2 cm2, m2, ha, km2, in2, ft2, ac, mi2
**Mass**: mcg, mg, g, kg, oz, lb, mt, t
**Volume**: mm3, cm3, ml, l, kl, m3, km3, tsp, Tbs, in3, fl-oz, cup, pnt, qt, gal, ft3, yd3
**Volume Flow Rate**: mm3/s, cm3/s, ml/s, cl/s, dl/s, l/s, l/min, l/h, kl/s, kl/min, kl/h, m3/s, m3/min, m3/h, km3/s, tsp/s, Tbs/s, in3/s, in3/min, in3/h, fl-oz/s, fl-oz/min, fl-oz/h, cup/s, pnt/s, pnt/min, pnt/h, qt/s, gal/s, gal/min, gal/h, ft3/s, ft3/min, ft3/h, yd3/s, yd3/min, yd3/h'
**Temperature**: C, F, K, R
**Time**: ns, mu, ms, s, min, h, d, week, month, year
**Frequency**: Hz, mHz, kHz, MHz, GHz, THz, rpm, deg/s, rad/s
**Speed**: m/s, km/h, m/h, knot, ft/s
**Pace**: s/m, min/km, s/ft, min/km
**Pressure**: Pa, hPa, kPa, MPa, bar, torr, psi, ksi
**Digital**: b, Kb, Mb, Gb, Tb, B, KB, MB, GB, TB
**Illuminance**: lx, ft-cd, Parts-Per, ppm, ppb, ppt, ppq
**Voltage**: V, mV, kV
**Current**: A, mA, kA
**Power**: W, mW, kW, MW, GW
**Apparent Power**: VA, mVA, kVA, MVA, GVA
**Reactive Power**: VAR, mVAR, kVAR, MVAR, GVAR
**Energy**: Wh, mWh, kWh, MWh, GWh, J, kJ
**Reactive Energy**: VARh, mVARh, kVARh, MVARh, GVARh
**Angle**: deg, rad, grad, arcmin, arcsec 

> [!example]
>[[../../008_计算器/000_单位转换|000_单位转换]] 


-----

# 项目管理


## 建立任务
在任何的笔记中均可以建立任务

输入如下格式

```code
- [ ] 建立一个任务
```

- [x] 建立一个任务 ✅ 2025-10-02

建立完成后 `Task Genius`会关联任务到相应的视图中。

也可以在任务管理模块中，点击右上角建立任务。

> [!example]
>![[attachments/Pasted image 20251002065841.jpg]] 

## 模块视图

任务区域的视图如下，其包含`预测`、`项目`、`标签`、`标记`、`回顾`、`事件`、`计划`、`习惯`、`表格`和 `矩阵`，可以以多角度视角浏览项目。右侧包含各种项目事件，点击项目可以编辑项目的详细信息，右键项目可以跳转到相关的笔记文本。
![[attachments/Pasted image 20251002070650.jpg]]

项目视图从搭建的项目浏览各个项目进展。
> [!note] 项目
>![[attachments/Pasted image 20251002071856.png]] 

标签视图会检索任务事件中搭建的标签。
> [!note] 标签
>![[attachments/Pasted image 20251002072101.png]] 

标记视图显示所有按照重要紧急程度标记的任务。
> [!note] 标记
>![[attachments/Pasted image 20251002072359.png]] 

任务回顾视图可以设置时间来回顾所建立的项目，已更好的规划未来项目的走势。
> [!note] 回顾
>![[attachments/Pasted image 20251002072609.png]] 

事件视图以时间(`年` `月` `日`)回顾任务。
> [!note] 事件
>![[attachments/Pasted image 20251002072936.png]] 

状态栏以看板的形式浏览任务。
> [!note] 状态
>![[attachments/Pasted image 20251002074302.png]] 

计划视图以甘特图的方式浏览任务。
> [!note] 计划
>![[attachments/Pasted image 20251002074418.png]] 

习惯界面会展示设置好的习惯，方便每日或者每周打卡。
> [!note] 习惯
>![[attachments/Pasted image 20251002074520.png]] 

表格视图会以列表的形式展示所有任务。
> [!note] 表格
>![[attachments/Pasted image 20251002075048.png]] 

矩阵视图会以四个象限的角度来展示所有正在进行中的任务。
> [!note] 矩阵
>![[attachments/Pasted image 20251002075156.png]] 

## 建立习惯
Habit Tracking 是 Task Genius 的核心功能之一，依托 Obsidian 的每日笔记功能，通过在每日笔记中添加简单的元数据（Frontmatter），自动索引并展示用户习惯的完成状态，帮助用户轻松追踪和可视化习惯养成过程。

|习惯类型|适用场景|关键配置项|示例|
|---|---|---|---|
|**每日习惯（Daily Habit）**|记录单日是否完成习惯（如冥想、写日记）|- 类型选择：`daily`  <br>- 属性（Property）：定义 Frontmatter 中的元数据键（需唯一，如`meditation`）  <br>- 完成条件：  <br>1. `exists`（默认）：元数据键存在即视为完成  <br>2. `equals`：元数据值需与指定值严格相等（如`exercise: "completed"`）  <br>3. 可选`greaterThan`/`lessThan`/`contains`（较少用）|名称：冥想  <br>图标：`brain`  <br>属性：`meditation`  <br>完成条件：`exists`|
|**计数习惯（Count Habit）**|追踪需达到特定数量的目标（如喝 8 杯水、做 50 个俯卧撑）|- 类型选择：`count`  <br>- 属性（Property）：记录数量的元数据键（如`water_intake`）  <br>- 完成条件：常用`greaterThan`（值大于指定数）或`equals`（值等于指定数）  <br>- 可选配置：  <br>1. Min/Max：预期数量的最小 / 最大值  <br>2. Count Unit：数量单位（如 “cups”“times”）  <br>3. Notice：达到特定数量时的通知消息|名称：喝水  <br>图标：`glass-water`  <br>属性：`water_intake`  <br>完成条件：`greaterThan`，值 = 7（目标 8 杯及以上）  <br>单位：cups|
|**计划习惯（Scheduled Habit）**|追踪包含多个子事件的习惯（如多步骤晨练、晚间流程）|- 类型选择：`scheduled`  <br>- 事件（Events）：定义子事件列表，含 “名称（Name）” 和 “详情（Details）”  <br>- 属性映射（Properties Map）：为每个子事件分配唯一元数据键（如晨练的`morning_getup`/`morning_water`）|名称：晨练  <br>图标：`sunrise`  <br>事件：  <br>1. 起床（Wake up，详情：按时起床）  <br>2. 喝水（Drink water，详情：喝一杯温水）  <br>属性映射：  <br>起床→`morning_getup`  <br>喝水→`morning_water`|
|**映射习惯（Mapping Habit）**|将数值 / 状态映射为标签（如记录心情、精力值）|- 类型选择：`mapping`  <br>- 属性（Property）：记录原始数值的元数据键（如`mood`）  <br>- 映射关系（Mapping）：定义数值到文本 / 表情的对应（如 1→“😞”、4→“🙂”）  <br>- 完成条件：常用`exists`（记录即完成）或`greaterThan`（值满足特定条件，如精力值 > 3 视为良好）|名称：心情记录  <br>图标：`smile`  <br>属性：`mood`  <br>映射：1→“😞”、4→“🙂”  <br>完成条件：`exists`|
## 建立项目
文件列表中右键，选择`Create new note from templator`, 接着选择项目模板，样式中包含了项目介绍，项目里程碑，以及项目的链接。

> [!example] 样式
>![[attachments/Pasted image 20251002082611.png]] 
