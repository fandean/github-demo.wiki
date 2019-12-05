# Github功能介绍


## Your Actions

- 快捷键一览表：在某个页面按下 `shift ＋ /` 即可查看在此页面中可以使用的快捷键。
- 搜索窗口：在这里输入想找的用户或代码片段，就可以搜索到与之相关的信息。
- Explore：从各个角度介绍 GitHub 上的热门软件。


## 仓库

### ReadMe

仓库的 README 中一般记录着该仓库中软件的说明或使用方法以及许可协议等信息。

### 编辑文件

在仓库中查看文件时的按钮菜单：

- Raw：可以直接在浏览器中显示该文件的内容。使用该URL，就能通过HTTPS协议获取该文件。
- Blame：能够按行显示最新提交的信息。
- History：可以查看该文件的历史记录。
- Edit：可以对文件内容进行编辑并提交。
- Delete：可以删除这个文件。

### 标记某行代码

同时查看文件时，点击文件内容左侧的行号，这里假设是第10行，该行会被高亮标记为黄色，同时URL末尾会自动添加`#L10`，如果将该为`#L10-15`就会标记第10～15行，当然你也可以使用shift键达到此目的。我们在其他地方可以好好利用这些URL。

### 模糊搜索
在仓库中可以通过快捷键 `t` 来对文件进行模糊搜索。

### 查看差别
在 GitHub 上，直接修改 URL 就可以让用户以多种形式查看差别。

- 查看分支见的差别：https://github.com/rails/rails/compare/4-0-stable...3-2-stable
- 查看几 day 、week、month、year 前的差别：https://github.com/rails/rails/compare/master@{7.day.ago}...master
- 查看与指定日期之间的差别：https://github.com/rails/rails/compare/master@{2013-01-01}...master




## Issue
用于 BUG 报告、功能添加、方向性讨论等，将这些以 Issue 形式进行管理。


## Gist

Gist 功能主要用于管理及发布一些没必要保存在仓库中的代码，比如小的代码片段、一些随便编写的脚本代码等放在 Gist中。系统会自动管理更新历史，并且提供了 Fork 功能。另外，通过 Gist还可以很方便地为同事编写代码示例。在 Gist 上添加的代码示例可以嵌入博客中。


