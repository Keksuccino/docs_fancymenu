---
title: 文本格式
description: 了解如何使用 Markdown、Minecraft 格式代码和文本组件来设置文本格式。
sourceBlobSha: 8503c1b1c5e6c16cd0f79430cedd830ec339dd24
---
# 文本格式

FancyMenu 提供三种文本格式设置方式：

- **Markdown**，适用于[文本和提示框元素](/text-in-menus)：标题、列表、颜色、图片、表格等。
- **Minecraft 格式代码**，例如 `&c`，可快速设置颜色。几乎所有文本字段都支持这些代码，包括 Markdown 文本。
- **Minecraft 文本组件**，用于按钮和滑块标签。

> [!TIP]
> 本页重点介绍*如何编写*带格式的文本。要了解如何在菜单中添加文本、更改文本外观或让文本滚动，请参阅[菜单中的文本](/text-in-menus)。

<img width="800" alt="文本元素中的 Markdown" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_showcase.png?raw=true">

# Markdown

Markdown 通过在文本周围添加少量特殊字符来设置格式。例如，`**粗体**` 会显示为 **粗体** 文本。

Markdown 适用于[文本元素](/elements#text)和[提示框元素](/elements#tooltip)。你输入的字符决定了内容的*类型*（标题、列表、引用等），而元素的[外观](/text-in-menus#looks-and-styles)则决定了它的显示效果，例如颜色和大小。

## 快速概览

| 输入内容 | 显示效果 |
|---|---|
| `**粗体**` 或 `__粗体__` | 粗体文本 |
| `*斜体*` 或 `_斜体_` | 斜体文本 |
| `++下划线++` | 带下划线的文本 |
| `~~删除线~~` | 带删除线的文本 |
| `` `代码` `` | 行内代码 |
| `[打开网站](https://example.com)` | 可点击的链接 |
| `%#ff5555%红色文本%#%` | 彩色文本 |
| `# 标题` | 标题 |
| `- 项目` | 项目符号列表 |
| `1. 项目` | 编号列表 |
| `> 文本` | 引用 |
| `> [!TIP]` | 提示框 |
| `---` | 分隔线 |

## 文本样式

| 样式 | 写法 |
|---|---|
| **粗体** | `**文本**` 或 `__文本__` |
| **斜体** | `*文本*` 或 `_文本_` |
| **下划线** | `++文本++` |
| **删除线** | `~~文本~~`（两侧各用一个 `~` 也可以） |

样式可以组合使用，例如 `***粗体和斜体***`。

单词中的单个下划线会保留为普通下划线，因此 `my_cool_layout` 不会变成斜体。像 `C++` 这样的名称也会保持原样。

> [!TIP]
> 在文本编辑器中选中一段文本，然后按 `Ctrl + B`、`Ctrl + I` 或 `Ctrl + U`（macOS 上按 `Cmd`），即可将其设为粗体、斜体或加下划线。请参阅[格式设置快捷键](/text-in-menus#formatting-shortcuts)。

## 文本颜色（HEX）

在文本前添加 `%<HEX 颜色>%`，并在文本后添加 `%#%`：

```
%#77fc03%这段文本是绿色的！%#%
```

HEX 颜色必须以 `#` 开头。你也可以使用颜色名称：

```
%#red%这段文本是红色的！%#%
```

支持的名称：`black`、`silver`、`gray`、`grey`、`white`、`maroon`、`red`、`purple`、`fuchsia`、`magenta`、`green`、`lime`、`olive`、`yellow`、`navy`、`blue`、`teal`、`aqua`、`cyan` 和 `transparent`。

## 字体

要用其他字体显示文本，请在文本前添加 `%!!<字体名称>%`，并在文本后添加 `%!!%`。字体可以来自 Minecraft 或资源包。

```
%!!uniform%这段文本使用 uniform 字体%!!%
```

## 文本对齐

文本默认左对齐。要让文本居中或右对齐，请在文本行的前后各单独添加一行对齐代码：

- `^^^` 将文本行居中。
- `|||` 将文本行右对齐。

```
这一行左对齐。

^^^
这一行居中。
这一行也是。
^^^

|||
这一行右对齐。
|||
```

> [!TIP]
> 在文本编辑器中，按 `Ctrl + L`、`Ctrl + E` 或 `Ctrl + R`（macOS 上按 `Cmd`），即可将选中的行分别左对齐、居中或右对齐。

## 标题

在行首输入 `# `（最大）、`## `（较大）或 `### `（较小）：

```
# 欢迎！
## 新闻
### 小标题
```

## 列表

<img width="460" alt="Markdown 列表" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_lists.png?raw=true">

### 项目符号列表

在行首输入 `- `。每增加一级嵌套，就在前面添加两个空格：

```
- 第一项
- 第二项
  - 嵌套项
    - 更深一层
```

### 编号列表

在行首输入一个数字，再加句点或右括号：

```
1. 打开菜单栏
2. 点击“自定义”
3) 这种写法也可以
```

### 更新说明标记

行首也可以使用 `+`、`-`、`~` 或 `*`。每种符号都会显示为不同的标记，非常适合编写更新说明和变更日志：

```
+ 添加了新的主菜单
- 移除了旧徽标
~ 更改了按钮颜色
* 修复了启动时发生的崩溃
```

| 标记 | 含义 |
|---|---|
| `+` | 添加了内容 |
| `-` | 移除了内容 |
| `~` | 更改了内容 |
| `*` | 值得特别说明的内容 |

只有当同一个列表中也有 `+` 项时，`-` 项才会显示为“已移除”标记。否则，它就是普通的项目符号列表项。你可以通过 **Markdown -> Lists -> Extra Markers (+ - ~ \*) -> - Marker Used** 更改此行为。

> [!NOTE]
> 新建的文本和提示框元素默认启用编号列表、更新说明标记和[提示框](#callouts)。旧布局中的元素则默认关闭这些功能，以免文本显示突然发生变化。你可以在元素的 **Markdown** 菜单中启用它们：**Lists -> Numbered Lists**、**Lists -> Extra Markers (+ - ~ \*)** 和 **Callouts**。

## 引用

在行首输入 `> ` 即可创建引用。引用会一直延续到下一个空行：

```
> 这是一段引用。
这一行也属于引用内容。

这一行恢复为普通文本。
```

引用中的各行也可以以 `>` 开头；单独一行只包含 `>` 时，会在引用中添加一个空行：

```
> 引用的第一段。
>
> 引用的第二段。
```

## 提示框

提示框是带有图标和标签的彩色方框，非常适合显示提示和警告。创建一段引用，并将提示框类型写在第一行：

```
> [!WARNING]
> 别忘了保存布局！
```

<img width="640" alt="Markdown 提示框" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_callouts.png?raw=true">

共有五种类型：`[!NOTE]`、`[!TIP]`、`[!IMPORTANT]`、`[!WARNING]` 和 `[!CAUTION]`。

## 超链接

将文本放在 `[ ]` 中，并将链接放在后面的 `( )` 中：

```
[访问我们的网站](https://example.com)
```

链接可以打开网站（`https://` 或 `http://`）和新邮件（`mailto:`），其行为类似于[**在浏览器中打开 URL**](/action-scripts#open-url-in-browser)操作。

链接中可以包含圆括号，例如 `https://en.wikipedia.org/wiki/Minecraft_(video_game)`。若要在链接文本中显示方括号，请在方括号前添加 `\`：`[点击\[这里\]](https://example.com)`。

## 点击和悬停事件

文本也可以触发[监听器](/listeners)，而不是打开网站。使用 `click:` 或 `hover:` 前缀，并指定一个自选 ID：

```
[一些可点击的文本](click:unique_text_click_event_id)
[一些可悬停的文本](hover:unique_text_hover_event_id)
```

使用[**Markdown 文本被点击时**](/listeners#on-markdown-text-clicked)和[**鼠标悬停在 Markdown 文本上时**](/listeners#on-markdown-text-hovered)监听器来响应这些事件。两者都会通过 `$$text_event_id` 提供该 ID。

## 图片

使用 `![](` + 图片来源 + `)`，并将其单独放在一行：

```
![](https://example.com/image.png)
```

图片来源可以是网页 URL、本地文件（例如 `/config/fancymenu/assets/image.png`），也可以是资源包图片。有关所有来源类型，请参阅[资源](/resources)。

方括号中的文本会成为图片说明：

```
![我的精彩截图](/config/fancymenu/assets/screenshot.png)
```

如果元素的 **Markdown -> Images -> Caption** 选项已开启，图片说明会显示在图片下方。

要让图片可以点击，请将其放在链接中：

```
[![](https://example.com/image.png)](https://example.com)
```

## 表格

使用 `|` 分隔单元格。第一行是表头，第二行的每一列都需要使用 `---`：

```
| 物品 | 价格 |
|:---|---:|
| 钻石剑 | 10 |
| 金苹果 | 5 |
```

第二行中的冒号用于设置列对齐方式：`:---` 表示左对齐，`:---:` 表示居中，`---:` 表示右对齐。要在单元格中显示 `|`，请写作 `\|`。

<img width="640" alt="Markdown 表格和代码" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_table_code.png?raw=true">

## 分隔线

单独一行只写 `---`，即可在文本中绘制一条分隔线。

## 代码

代码会原样显示文本，不对其进行格式设置。

- **行内代码：** 用 `` ` `` 将一段行内文本括起来，例如 `` `/spawn` ``。
- **代码块：** 在代码前后各单独写一行 `` ``` ``。代码块中的行不会自动换行。

````
```
/give @p minecraft:diamond 64
```
````

你可以在第一组 `` ``` `` 后面写上语言名称，例如 `` ```json ``。FancyMenu 支持这种写法，但它不会改变代码的显示效果。

[占位符](/placeholders)在代码中仍会被替换。

## 纯文本

纯文本会按原样显示格式字符，但不会呈现代码样式。用 `;;` 将一段行内文本括起来：

```
这里会显示 ;;**星号**;;，而不是粗体文本。
```

要将整行设为纯文本，请在这些行的前后各单独写一行 `;;;`：

```
;;;
**不加粗**，_不倾斜_。
;;;
```

## 转义字符

要将格式字符显示为普通文本，请在它前面加上 `\`。例如，`\*不倾斜\*` 会显示为 `*不倾斜*`。

此方法适用于 `\` `` ` `` `*` `_` `{` `}` `[` `]` `(` `)` `#` `+` `-` `.` `!` `|` `>` `~` 和 `^`。

# Minecraft 文本格式

FancyMenu 的大多数文本字段都支持 Minecraft 格式代码。使用 `&` 替代 Minecraft 的 `§`。例如，`&c警告` 会显示为红色文本，而 `&l` 会将文本设为粗体。`&r` 会重置格式。

所有代码请参阅 [Minecraft Wiki](https://minecraft.wiki/w/Formatting_codes)。

Markdown 文本中也支持格式代码，但代码和纯文本区域除外。对于粗体和斜体等样式，Markdown 通常更易读；而格式代码则适合快速设置颜色。

# Minecraft 文本组件（原始组件系统）

Minecraft 文本组件是以 JSON 编写的格式化文本。它们适用于**按钮和滑块标签**等**单行**文本，但不适用于文本元素。

要使用文本组件，请将标签内容设为组件本身，不要添加其他内容：

```
{"text":"按钮标签文本","font":"uniform"}
```

这会使用 `uniform` 字体显示“按钮标签文本”。你可以在 `text` 值中使用[占位符](/placeholders)。

要了解更多信息，请参阅 Minecraft Wiki 上关于[文本组件格式](https://minecraft.wiki/w/Raw_JSON_text_format)和[字体](https://minecraft.wiki/w/Resource_pack#Fonts)的页面。
