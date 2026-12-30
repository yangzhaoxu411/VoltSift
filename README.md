![VoltSift · AI 原理图审查工作台，点击审查发现定位原图中的器件](assets/voltsift.png)

**[下载 VoltSift 1.0.42 · Windows x64 安装包](https://github.com/yangzhaoxu411/VoltSift/releases/download/v1.0.42/VoltSift-1.0.42-Windows-x64-Setup.exe)**　·　[查看版本记录](https://github.com/yangzhaoxu411/VoltSift/releases)

**把嘉立创 EDA 或 OrCAD 工程交给电脑上已有的 AI Agent。** 在 VoltSift 里，你可以从一条审查发现跳到原图上的器件，沿着网络核对接法，改完再复查。

[第一次使用](#第一次使用)　·　[查看两张框图](#用两张图读懂整板)　·　[改版复查](#改完原理图后怎样复查)　·　[常见问题](#常见问题)

## 一颗指示灯，为什么电流会达到目标值的 5 倍多？

![12 秒演示，点击审查发现后跳到第 2 页，高亮 R2 和 D2，切换逻辑框图与电源框图](assets/locate.gif)

这块示例板希望指示灯工作在 **5 mA**。点开审查发现，图纸直接跳到第 2 页。沿着高亮的 R2 和 D2 看过去，限流电阻只有 **47 Ω**。按 3.3 V 输出、LED 正向压降 2.0 V 估算，电流约 **28 mA**。换成 **270 Ω** 后，估算值约为 **4.8 mA**。

演示使用独立样例工程和预设审查内容，画面取自 VoltSift 工作台。[查看高清工作台截图](assets/workbench.png)

> 如果 VoltSift 帮你在打板前发现了问题，欢迎点一下仓库右上角的 **☆ Star**，让更多硬件工程师找到它。

## 先选一个想解决的问题

| 你手上的任务 | 可以直接发给 AI 的话 | 重点看哪里 |
| --- | --- | --- |
| 接手陌生工程 | 按功能划分这块板，画出逻辑框图和电源框图，标出跨页连接。 | 点击框图中的模块，查看对应图页和器件 |
| 打板前检查 | 完整审查当前原理图，按优先级列出问题、依据和修改建议。把还需要确认的设计条件单独列出来。 | 从「审查发现」逐条核对原图 |
| 看懂一处电路 | 解释这个器件在当前电路中的作用。正常工作时它的输入和输出分别是什么？ | 从器件位号追到上游、下游和相关网络 |
| 修改后复查 | 审查原理图的更新，先说明改动影响了哪些电路，再核对上次的问题是否已经解决。 | 对照变更范围、旧问题和新增风险 |

## 第一次使用

首次安装请下载上面的 `.exe`，运行后按向导选择安装目录。已安装的用户可以在左下角菜单中选择 **检查更新**。

### 1. 选择电脑上的 AI Agent

启动 VoltSift 后，打开聊天输入框附近的模型菜单，查看自动检测到的 Agent 和可选模型。可以使用本机已有的 Codex、Claude Code 等工具。首次使用前，先确认所选 Agent 在本机可以正常对话，再回到 VoltSift 选择模型。

模型、联网检索、文件访问和可用额度取决于所选 Agent 及其账户配置。处理保密工程前，请确认所选服务的数据处理方式和允许访问的资料范围。

### 2. 导入原理图工程

| 工程来源 | 操作方式 |
| --- | --- |
| 嘉立创 EDA 专业版工程 | 在会话中添加 `.epro2` 工程文件 |
| OrCAD Capture 工程 | 在会话中添加 `.DSN` 原理图文件 |
| 嘉立创 EDA 在线版 | 打开「导入工程」，选择在线版，按界面提示连接并选择工程 |
| 本机嘉立创 EDA 工程 | 打开「导入工程」，选择本机工程路径 |

导入后，先在图页目录确认工程版本和页数，再点一条导线查看网络高亮。点击图纸空白处可以清除高亮，工具栏里的网络列表可以用来查找其他网络。

### 3. 补充图纸里看不到的设计条件

如果有产品规格书、电池包资料、适配器参数、负载要求或器件手册，可以在聊天输入框附近选择 **工程资料目录**。工程文件用来打开原理图，资料目录供 Agent 查阅设计条件，也用于存放本次审查生成的文件。

建议把关键条件直接写进第一条消息。比如一块带继电器的控制板，除了供电电压，还应说明上电、复位和掉电时继电器应该处于什么状态。下面这段可以按实际项目修改。

> 请先阅读工程资料目录中的产品规格和负载说明，再审查整板。重点检查电源输入范围、驱动能力和上电复位时的输出状态。每个问题请给出位号、相关网络、触发条件、判断依据和修改建议。资料不足的地方请列出缺少什么。

### 4. 从审查发现回到图纸

在 **审查发现** 中选择一项，查看相关图页和高亮区域。点击 AI 回复中可识别的位号，也可以回到对应器件。选中器件后，如果已有审查说明，可以查看它在当前电路中的作用和关键参数。

如果某条结论看起来过于保守，可以继续追问。

> 请沿着这条网络检查所有跨页连接和装配选项。哪些证据能确认问题一定发生？哪些情况下这个接法是合理的？

## 用两张图读懂整板

在聊天中提出绘图需求，完成后在图纸下方切换 **逻辑框图** 和 **电源框图**。

### 逻辑框图 · 谁在控制谁？

![继电器控制板逻辑框图，控制输入经 Q1 驱动 K1，指示灯输入经 R2 点亮 D2](assets/logic.png)

沿上面一行看，控制信号经过 Q1 驱动继电器 K1。下面一行是独立的指示灯支路。因此，**指示灯亮起只能说明指示灯支路有电流**。要确认继电器是否动作，还得检查 Q1、线圈供电和触点状态。

### 电源框图 · 电从哪里来？

![继电器控制板电源框图，12 V 输入直接供给线圈，另一路经 U1 降至 5 V](assets/power.png)

同一块板，换成电源视角就能看到，12 V 输入分成两路，一路直接给继电器线圈供电，另一路经过 U1 降到 5 V。排查继电器不动作时，即使 5 V 正常，仍要核对线圈两端的电压。

点击模块可定位并高亮关联电路。带有 **＋** 的模块可以展开，查看内部结构或重复通道。需要做设计评审或继续编辑时，可下载 `.drawio` 文件，用 draw.io 打开。

## 改完原理图后怎样复查

1. 在原设计工具中保存新版工程。
2. 回到原会话，确认绑定的工程来源，点击 **更新原理图**。如果提示选择来源，请指定当前工程对应的源文件或路径。
3. 发送「审查原理图的更新」，让 Agent 根据变更记录和已有审查结果，复查改动器件、相连网络及受影响的上下游电路。
4. 对照上次的发现，确认哪些已经解决、哪些仍需要验证。如果电源路径或模块关系发生变化，可以继续要求 AI 更新两份框图。

## 多智能体怎样协作

主 Agent 结合你的目标和工程资料安排审查。它可以把电源、接口、关键器件等任务分给不同的子 Agent，也可以安排独立复核。展开主会话下的子会话，可以查看各自的进度、追问依据或补充设计条件。

VoltSift 内置多组专业 Skill，为 Agent 提供工程资料核对、功能拆分、引脚检查、电气计算、反证复核和框图绘制的方法。实际检查范围取决于工程资料、任务要求和模型能力。对于影响打板的结论，请结合原图、器件手册和实际工况做最终确认。

## 常见问题

**为什么模型菜单里没有我想用的 Agent？**

先在本机打开对应的 Agent，确认已完成必要的安装和授权，并能正常发消息。再到 VoltSift 设置中刷新检测，查看该 Agent 的可用状态和提示。

**如果 AI 缺少数据手册怎么办？**

按 AI 提示的器件完整型号核对封装和版本，把对应的手册放入工程资料目录。在原会话中说明文件名和关联位号，请它补查此前缺少依据的项目。

**发布页有多个文件，第一次使用应该下载哪个？**

请选择文件名以 `Windows-x64-Setup.exe` 结尾的安装包。更新清单和更新压缩包供客户端升级使用。GitHub 自动生成的 Source code 归档对应这个公开发布仓库，VoltSift 应用源码由私有仓库管理。

<!-- voltsift-stable eyJmaWxlbmFtZSI6IlZvbHRTaWZ0LTEuMC40Mi1XaW5kb3dzLXg2NC1TZXR1cC5leGUiLCJmb3JtYXQiOiJ2b2x0c2lmdC13aW5kb3dzLXg2NC1zZXR1cC12MSIsIm5vdGVzIjoi5LyY5YyW6YC76L6R5qGG5Zu+5ZKM55S15rqQ5qGG5Zu+55qE5YiG5bGC5biD5bGA44CB6L+e57q/5ZKM5paH5a2X5pi+56S644CC5o+Q5Lqk5YmN5qOA5p+l5qih5Z2X6YeN5Y+g5LiO6L+e57q/56m/5qGG77yM5Y+N6aaI57uZIEFJIOS/ruato+OAguS/ruWkjSBXaW5kb3dzIOeql+WPo+WPs+S4iuinkumHjeWkjeaYvuekuuezu+e7n+aMiemSrueahOmXrumimOOAguacgOWwj+WMluWSjOaBouWkjeaXtuS/neaMgeWOn+eQhuWbvuS4juiBiuWkqeWMuueahOaYvuekuuWwuuWvuOOAgiIsInNoYTI1NiI6IjcxNjZiZDk0YTBjMzQyZjYxNmE0NTYwZDJhY2JkYTZiMzJjOTFmNGFhY2RmMzdlMmJjOWYyYmQ0ZWQ0MzkxYTkiLCJzaWduYXR1cmUiOiJTais1NUQ3L2lpb3lTYkRISVprVnowRWRBTXhXcE4vQ2FuNWhza05hSUNNM1hkLzFOTzdwN1JYcFdPUTlqdHY3Mi94NmlDUTVUTU1ERjB0S2JhYVBYdz09Iiwic2l6ZSI6Nzk2MjIzOTQsInRyZWUiOiJkN2Y4YjE5YmQ2Yjg5ZmIwMDc0OTc1YzE3N2I2OTY3OGY5ZTNkNzQxZDUxNDRhMjYzMGNmMjgwNDk0MWUwMjI4IiwidmVyc2lvbiI6IjEuMC40MiJ9 -->
