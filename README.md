# AgentBell · AI 编程助手的桌面门铃

**把任务交给 Claude Code 或 Codex，离开屏幕，等桌上的门铃叫你回来。**

AgentBell 是一台基于 ESP32-C3 的实体提醒器。电脑收到任务完成通知后，它会亮屏、蜂鸣或振动。多台电脑共用一台门铃时，OLED 会显示通知里提供的电脑名、智能体和对话标题，方便你判断该回到哪个窗口。

![AgentBell 实物，左侧为装入后盖的主板，右侧为亮屏整机，下方为焊接好的样板](docs/showcase/prototype.jpg)

*同一张桌上的三个装配阶段。从下方的焊接样板，到左侧装入后盖的主板，再到右侧正在显示时钟的整机。*

[工作原理](#工作原理) · [电路与装配](#电路与装配) · [外壳设计](#外壳设计) · [屏幕与旋钮](#屏幕与旋钮) · [软件界面](#软件界面) · [快速开始](#快速开始)

## 工作原理

电脑端负责识别通知，设备端负责决定怎么提醒。两种接入方式共用同一个局域网接口。

```mermaid
flowchart LR
    A["Claude / Codex 桌面通知"] --> B["AgentBell Bridge<br/>筛选应用、控制间隔"]
    C["Claude Code Stop / Codex notify"] --> D["Python 适配脚本"]
    B -->|POST /notify| E["ESP32-C3"]
    D -->|POST /notify| E
    E --> F["OLED 显示来源"]
    E --> G["按设置蜂鸣或振动"]
```

- **桌面应用**可以直接用 [Bridge](tools/agent-bell-bridge/)。它通过 UDP 广播寻找设备，按应用名筛选系统通知。应用需要先发出系统通知，Bridge 才能转发。
- **命令行工作流**可以接入 [Claude Code 和 Codex 适配脚本](tools/agent-bell/)，由任务结束事件直接触发。为避免同一条消息响两次，建议每个来源选一种方式。

> **版本说明**　公开版以局域网直连为主。开发中的跨网方案由设备主动连接 Bridge，通过 SakuraFrp 的 WSS 隧道和设备令牌接收通知，支持自动、仅局域网、仅公网三种模式。隧道只转发通知，不开放设备网页和管理 API。下方步骤适用于公开版。

## 电路与装配

| 嘉立创 EDA 中的双层 PCB 布局 | 接好 OLED 的三块实物样板 |
| :---: | :---: |
| ![PCB 布线和天线禁布区](docs/showcase/pcb.jpg) | ![主板与 OLED 之间的四线连接](docs/showcase/assembly.jpg) |

为了把旋钮、屏幕和提醒器件放进同一个小外壳，v2 载板把 **ESP32-C3 SuperMini 放在背面**，正面留给旋转编码器、蜂鸣器和振动马达。左图上方的网格区域为无线天线预留，右侧的四针接口连接 OLED。

| 设计部分 | 实现 |
| --- | --- |
| 板形与定位 | 48 × 24 mm 双层板，左上角 R10 圆弧与旋钮同心，三处定位孔固定主板 |
| 供电 | TP4054 锂电充电电路，SS34 管理 USB 与电池供电路径 |
| 提醒 | 蜂鸣器与振动马达分别驱动，可单独关闭，也可在勿扰模式下只亮屏 |
| 显示与输入 | SSD1306 单色 OLED 通过 I²C 连接，带按键的旋转编码器负责选择与确认 |

[查看 v2 设计说明](hardware/v2-release/) · [BOM 物料清单](hardware/v2-release/AgentBell-BOM.csv) · [Gerber 制板文件](hardware/v2-release/AgentBell-Gerber.zip) · [板级自检程序](tools/board_selftest/)

## 外壳设计

| 整机外观效果图 | USB 开口和主板定位三视图 |
| :---: | :---: |
| ![黄色外壳、齿形旋钮与屏幕窗口](docs/showcase/design.jpg) | ![外壳剖面、USB 开口及三个定位孔的尺寸关系](外壳/三视图-USB口与定位孔.png) |

左手边的大旋钮可以盲操作，右侧屏幕在转动时仍然可见。前壳为屏幕和 USB 插头留出空间，后盖用 M2 固定柱支撑主板。装配前可对照[尺寸图](外壳/尺寸图-固定柱与USB口.png)核对接口位置。

[前壳 STL](外壳/前壳-带USB口-打印用.stl) · [后盖 STL](外壳/后盖-带固定柱M2-打印用.stl) · [全部 3MF 和打印文件](外壳/)

## 屏幕与旋钮

[Arduino / C++ 固件](agent_bell/agent_bell.ino)把待机、菜单和通知分成不同状态。同一个旋钮在不同画面下有不同用途。

| 当前画面 | 旋转 | 按下 |
| --- | --- | --- |
| 待机时钟 | 进入菜单 | 短按进入菜单 |
| 设置菜单 | 选择菜单项或调节数值 | 短按确认，长按返回 |
| 收到通知 | 前后翻看待处理的消息 | 清空本批通知，回到待机画面 |

通知画面把智能体名称放在顶栏，下面依次显示电脑、对话、消息摘要和时间。待机时，128 × 64 像素的屏幕分成左右两格，可以把动画和时钟、日历自由组合。闲置后可自动熄屏或进入深度睡眠，转动旋钮即可唤醒。

<p align="center"><img src="tools/astro_preview.png" width="450" alt="宇航员绕自身中轴旋转的 24 帧单色位图"></p>

<p align="center">待机动画的 24 帧位图，由 <a href="tools/gen_astronaut.py">Python 脚本</a>生成，固件逐帧绘制。</p>

## 软件界面

### 桌面端 · AgentBell Bridge

Windows 从系统托盘进入，macOS 从菜单栏进入。Python 处理通知监听和设备通信，pywebview 加载 HTML、CSS 和 JavaScript 设置面板。左侧管理转发规则和连接状态，右侧调整设备提醒与旋钮反馈。

![Bridge 桌面面板预览，含连接状态、应用筛选、通知列表与设备参数](docs/showcase/bridge.png)

*桌面前端使用内置演示数据。可直接打开 [index.html](tools/agent-bell-bridge/ui/index.html) 预览布局。*

### 设备端 · Web 控制台

<table>
<tr>
<td width="44%"><img src="docs/showcase/console.png" alt="设备网页控制台的窄屏布局预览"></td>
<td valign="top">

**通知和操作反馈分别设置**

任务完成时可以响铃，转动菜单时只给轻微振动。两个场景分别设置音量和振动强度。

**手机和电脑共用一套控件**

控制台嵌入固件，由 ESP32-C3 提供网页。它和桌面端共用浅灰面板、橙色开关与深色状态屏，窄屏下按操作顺序纵向排列。

**预览说明**

截图使用模拟设备数据。当前公开版控制台脚本缺少一个闭合花括号，原页面可能停在“连接中”。本图仅在临时预览中补齐括号以展示布局。实际设置请使用旋钮或 Bridge。

[界面设计规范](DESIGN.md) · [本地预览工具](tools/console-preview/serve.py)

</td>
</tr>
</table>

## AI 辅助开发与验证

项目使用 Claude Code 和 Codex 辅助设计与编程。开发中把板形、引脚、屏幕尺寸和通知字段作为明确约束，再用设计文件、界面预览和样板检查结果。

- **从电路到实物**　通过 EasyEDA 自动化工具完成布局布线迭代，人工确认接口朝向和安装位置，保留[参考网表](hardware/v2-release/golden-netlist.json)及制板文件。
- **从像素到交互**　用脚本生成单色动画帧，用模拟通知检查两端界面，再将旋钮输入、屏幕刷新和提醒逻辑整合到固件中。
- **从联调到分发**　针对 Wi-Fi 掉线时菜单卡顿、设备发现慢等问题，调整重连逻辑，用 UDP 广播替代逐个地址探测。通过 [GitHub Actions](.github/workflows/build-installers.yml) 构建 Windows 和 macOS 安装包。

## 快速开始

1. **准备硬件。** 使用 v2 载板时以[对应版本设计资料](hardware/v2-release/)为准。自行搭建原型时可参考[接线表](agent_bell/WIRING.md)，并与当前固件引脚定义核对。
2. **烧录固件。** 安装 Arduino CLI、ESP32 开发板支持包和 U8g2 库。可将 [secrets.example.h](agent_bell/secrets.example.h) 复制为本地的 `agent_bell/secrets.h` 填写 Wi-Fi 信息。请勿提交个人凭据。在仓库根目录运行以下命令，将 `COM5` 换成实际串口。

   ```sh
   arduino-cli compile --fqbn esp32:esp32:esp32c3:PartitionScheme=huge_app --output-dir agent_bell/build agent_bell
   arduino-cli upload -p COM5 --fqbn esp32:esp32:esp32c3:PartitionScheme=huge_app --input-dir agent_bell/build agent_bell
   ```

3. **连接网络。** 未连上 Wi-Fi 时，按屏幕提示连接 `AgentBell-XXXX` 热点，打开 `http://192.168.4.1` 完成配网。让电脑和门铃加入同一可信局域网。
4. **发送第一条通知。** 按 [Bridge 安装说明](tools/agent-bell-bridge/README.md) 启动程序并授予通知权限。设备显示在线后，点击“发测试通知”，检查屏显和提醒，再用实际任务验证转发。

更多资料可查阅[固件说明](agent_bell/README.md)、[命令行接入指南](tools/agent-bell/README.md)和[桌面端源码](tools/agent-bell-bridge/)。
