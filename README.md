# AgentBell

给 Claude Code 和 Codex 做的桌面小门铃。平时显示时间，任务完成时响一声或振一下，屏幕上会显示电脑名和项目名。

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/design.jpg" width="49%" alt="AgentBell 黄色外壳效果图，左侧为齿形旋钮，右侧为 OLED 屏幕">
  <img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/prototype.jpg" width="49%" alt="整机与主板实拍，包含亮屏的门铃、装入后盖的主板和焊好的样板">
</p>

<p align="center"><sub>左图 · 外壳效果图　　右图 · 整机与主板实拍</sub></p>

[硬件和外壳](#硬件和外壳) · [整体设计](#整体设计) · [设备界面](#设备界面) · [桌面端](#桌面端) · [网页端](#网页端) · [自己做一个](#自己做一个) · [常见问题](#常见问题)

## 硬件和外壳

我想把旋钮和屏幕都放在正面，又不想让门铃占太多桌面空间。最后用了一块 **48 × 24 mm 的双层 PCB**，把 ESP32-C3 SuperMini 装在背面，正面留给旋转编码器、蜂鸣器和振动马达。

| 嘉立创 EDA 布线图 | 接好 OLED 的样板 |
| :---: | :---: |
| ![PCB 布线，左侧为编码器，右侧为屏幕接口][pcb] | ![三块样板各用四根线连接一块 OLED][assembly] |

屏幕通过四根线接到主板，装进前壳右边的窗口。左边的旋钮做成齿形，方便手指拨动。翻看消息时，手也不会挡住屏幕。

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@3d4f925c4676d40854c025520a317316be3abb88/docs/showcase/battery.png" width="72%" alt="装配三视图，锂电池位于 PCB 和后盖之间">
</p>

旋钮和屏幕朝上时，**电池在 PCB 下方、后盖内侧**。图中的黄色区域标出电池位置，俯视图里的虚线表示它藏在主板下面的部分。电池厚度和后盖深度仅作示意，打印前要按实物核对。

## 整体设计

我做 AgentBell，是因为同时开着几个 AI 对话时，总得来回切窗口看进度。现在，只要还在同一个局域网里，就可以带着门铃离开电脑等消息。

- **电脑选来源。** 每台电脑各自决定转发哪些应用的通知，也可以让命令行工具在一轮对话结束时直接发消息。
- **门铃看结果。** 几台电脑可以共用一个门铃。它收到消息就切换画面，转一下旋钮就能翻到上一条。
- **手机改设置。** 设备自带局域网网页，常用的音量、振动和勿扰开关都放在页面上方。

比如笔记本上的 Codex 在编译，书房电脑上的 Claude 在改界面。两边先后完成时，门铃会把两条消息分开显示。开会前只要在门铃上打开勿扰，两台电脑的消息照收，声音和振动一起关掉。

## 设备界面

### 待机时是一只小钟

128 × 64 像素的 OLED 正好分成左右两个正方形。两边各自从 **14 个小组件**里选一个。默认左边是会转圈的宇航员，右边显示时间、日期和星期。喜欢传统表盘的话，也可以换成指针钟配日历。

| 宇航员和数字时钟 | 模拟表盘和日历 |
| :---: | :---: |
| ![宇航员待机动画，右侧显示数字时钟、日期和星期][idle] | ![指针时钟与大号日期][analog] |

<details>
<summary>再看两种搭配 · 翻页钟与今日热力、雷达与流星</summary>

| 翻页钟和今日热力 | 雷达扫描和流星夜空 |
| :---: | :---: |
| ![翻页钟和按时段统计通知数量的柱状图][heat] | ![雷达扫描线和划过星空的流星][radar] |

“今日热力”把一天分成八段，每根柱子代表三小时内收到的通知数。如果想观察网络，也可以换成“信号折线”，看看过去一分钟的 Wi-Fi 信号变化。

</details>

### 来消息时，整块屏幕显示一条通知

| Claude · 书房台式 | Codex · MacBook |
| :---: | :---: |
| ![Claude 发来界面设计任务的完成通知][claude] | ![Codex 发来固件编译通过的通知][codex] |

顶栏用反白大字显示应用名，中间两行分别写电脑名和项目名，底部留给消息摘要和时间。响铃时右上角会出现声波动画。铃声停下后，如果还有其他消息，这里就会显示当前序号。

转动旋钮可以翻看最近的 **8 条**待看消息。按一下会清空这一批，回到待机画面。

### 一个旋钮完成选择和调节

| 转到“通知音量” | 按下后调节音量 |
| :---: | :---: |
| ![四行菜单里反白选中通知音量][menu] | ![音量调节页用大号数字和滑块显示当前值 65][volume] |

菜单一次显示四行，反白条跟着旋钮移动。以音量为例，短按进入调节页，每转一步改变 5 个单位，同时试听。换待机组件时也能边转边看，选好后按下确认。

*设备画面由 [OLED 模拟器](tools/ino-sim/) 运行固件绘图代码生成，使用演示数据。宇航员动画由 [24 帧位图](tools/astro_preview.png) 循环播放。*

## 桌面端

**AgentBell Bridge** 常驻 Windows 托盘或 macOS 菜单栏。打开面板，左侧管理电脑上的通知来源，右侧调整门铃的提醒方式。

![Bridge 桌面设置面板，左侧为设备连接与转发规则，右侧为声音、振动和屏幕设置][bridge]

面板左上角单独显示设备连接和通知监听的状态。门铃明明在线却没响时，可以先点“发测试通知”。如果测试能响，就回到左侧检查系统通知权限和应用关键词。

右侧给“任务完成”和“操作旋钮”各留了一组推子。比如想让任务结束时响铃、转菜单时只轻轻振一下，就可以把两种反馈分开调。桌面端的 [前端页面](tools/agent-bell-bridge/ui/index.html) 也能在本地浏览器里用演示数据打开。

## 网页端

门铃和手机连在同一局域网时，在浏览器里输入设备 IP 就能打开控制台。手机上把桌面端的双栏改成单列，常用开关放在前面，屏幕、节电和旋钮设置往下排。

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/web-notify.png" width="39%" alt="网页上半页的通知和操作反馈设置">
  <img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/web-settings.png" width="39%" alt="网页下半页的屏幕、节电、旋钮和待看消息">
</p>

<p align="center"><sub>同一个网页的上下两段　·　左图为通知与反馈，右图为屏幕设置和待看消息</sub></p>

两端沿用同一套[面板设计](DESIGN.md)。深色区域显示设备状态，橙色标出已开启的开关和推子位置。桌面上用步进键微调数值，手机上则用更大的触控按钮和系统选择器。

> 桌面端和网页端均使用演示数据。网页截图来自修正脚本后的[本地预览](docs/showcase/console.png)。当前固件的网页可能停在“连接中”，遇到这种情况请先用旋钮或 Bridge 调整设置。

---

## 自己做一个

第一次装配可以从物料表开始。已有门铃的话，直接跳到[连接 Wi-Fi](#连接-wi-fi)、[测试通知](#测试通知)或[接入电脑](#怎么接上电脑)。

[物料和接线](#1-准备主板和零件) · [烧录固件](#烧录固件) · [日常使用](#日常使用) · [常见问题](#常见问题)

### 1. 准备主板和零件

| 准备什么 | 对应文件 | 用来做什么 |
| --- | --- | --- |
| v2 载板 | [Gerber 压缩包](hardware/v2-release/AgentBell-Gerber.zip) · [设计说明](hardware/v2-release/) | 制板前确认板形、孔位和 USB 方向 |
| 板上元件 | [BOM 表格](hardware/v2-release/AgentBell-BOM.xlsx) · [参考网表](hardware/v2-release/golden-netlist.json) | 按位号备料，焊接时核对每个接口的信号 |
| 显示和提醒 | [引脚与器件清单](hardware/v2-release/s0-design-spec.json) | 核对 SSD1306 128 × 64 I²C 屏、编码器、蜂鸣器和振动马达 |
| 前壳和后盖 | [前壳 STL](外壳/前壳-带USB口-打印用.stl) · [后盖 STL](外壳/后盖-带固定柱M2-打印用.stl) · [3MF 和尺寸图](外壳/) | 确认屏幕窗口、旋钮轴心、USB 开口和固定柱位置 |

### 2. 焊接和接线

先装板上的小元件，再装编码器、蜂鸣器和背面的 SuperMini。对照[PCB 布线图](#硬件和外壳)，让 USB-C 接口朝向外壳开口，天线端对准板上的网格留空区。OLED 各家模块的针脚顺序可能不同，接线时看两边的丝印，别只看照片里的线色。

| 部件 | v2 载板和固件的对应关系 |
| --- | --- |
| OLED | J1 的 1～4 脚依次是 GND、3V3、SCL、SDA。SCL 接 GPIO6，SDA 接 GPIO5，默认地址为 `0x3C` |
| 旋转编码器 | CLK 接 GPIO1，DT 接 GPIO7，按键接 GPIO20 |
| 声音和振动 | GPIO3 控制蜂鸣器驱动电路，GPIO10 控制马达驱动电路 |

这里列的是 v2 载板的连接。用分立模块搭原型时，可以直接对照[固件开头的引脚定义](agent_bell/agent_bell.ino)，尤其注意编码器每转一格产生的脉冲数。

### 3. 试装外壳

- **打印前**，对照[原始尺寸图](外壳/三视图-USB口与定位孔.png)核对三个固定孔和 USB 开口。原图未预留电池空间，请结合[装配三视图](#硬件和外壳)和实物核对电池与背面元件的间隙。
- **试装时**，先把主板放到固定柱上，确认 USB 插头能插到底、旋钮能自由转动和按下、屏幕四边没有被挡住。
- **合盖前**，先用 USB 供电，完成下面的烧录和测试。确认屏幕、声音、振动都正常后，再整理屏幕排线和电池引线。

## 烧录固件

### 4. 准备编译环境

下载仓库并进入根目录。下文的命令都从能看到 `agent_bell/` 和 `tools/` 的目录执行。

```sh
git clone https://github.com/wangjingye342/agent-bell.git
cd agent-bell
```

先安装 Arduino CLI，再用下面的命令安装 ESP32 开发板支持包和 U8g2 显示库。这里列的是本项目编译通过的版本，已经装好依赖可以跳到下一步。

```sh
arduino-cli core update-index --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core install esp32:esp32@3.3.10 --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli lib install "U8g2@2.36.19"
```

Wi-Fi 可以在开机后用手机配置，不用把密码写进代码。如果想预先写入网络信息，复制 [secrets.example.h](agent_bell/secrets.example.h) 为同目录下的 `secrets.h`，只在本地填写。

### 5. 编译并上传

用能传数据的 USB 线连接 SuperMini。先列出串口，再编译固件。

```sh
arduino-cli board list
arduino-cli compile --fqbn esp32:esp32:esp32c3:PartitionScheme=huge_app --output-dir agent_bell/build agent_bell
```

编译成功后，固件会放到 `agent_bell/build/`。把下面的 `COM5` 换成刚才查到的串口。如果有多个串口，拔插一次开发板，比较两次列表就能找到它。

```sh
arduino-cli upload -p COM5 --fqbn esp32:esp32:esp32c3:PartitionScheme=huge_app --input-dir agent_bell/build agent_bell
```

上传后，OLED 会显示“正在连接 WiFi”。第一次开机还没配网时，等大约 20 秒，屏幕会显示热点名称和密码。

## 连接 Wi-Fi

### 6. 用手机配网

1. 手机连上屏幕显示的 `AgentBell-XXXX` 热点，输入屏幕上的密码。手机如果提示没有互联网，保持连接即可。
2. 在弹出的配网页中填入家里或办公室的 **2.4 GHz Wi-Fi** 名称和密码。没有自动弹出时，手动打开 `http://192.168.4.1`。
3. 点 **保存并连接**。门铃会重启并加入刚才填写的网络，手机和电脑也切回同一个局域网。
4. 转动旋钮进入菜单，打开 **WiFi 状态**。看到网络名、IP 和信号强度就说明连上了。记下这个 IP，下一步会用到。

`192.168.4.1` 只在配网热点里使用。日常访问门铃要用 **WiFi 状态** 里的地址。换路由器时，选 **重新配网** 就能再次打开热点，无需重刷固件。

## 测试通知

### 7. 先试门铃，再试电脑

**先在门铃上试。** 从菜单选择 **模拟通知**，应该能看到“Claude / 本机测试 / 对话演示”。在关闭勿扰、启用声音和振动的情况下，门铃会响并振动。按一下旋钮清空这条消息。

**再从电脑上试。** 确认电脑装有 Python 3。发送脚本只用标准库，不用安装 Bridge 或其他依赖。系统里如果使用 `python3`，把下文的 `python` 换成 `python3`。

```sh
python tools/agent-bell/notify.py --demo
```

脚本默认访问 `agent-bell.local`。终端显示“已发送”，门铃出现“Claude / 仿真器”，就说明电脑已经能把消息送到设备。这里的“仿真器”是示例里的项目名。

如果提示“未送达”，把下面的示例 IP 换成门铃的实际地址再试一次。

```sh
python tools/agent-bell/notify.py --host 192.168.1.23 --demo
```

脚本在发送失败时也会正常退出，避免影响正在跑的任务。调试时看终端文字和门铃屏幕，两边都确认后再接入应用。

## 怎么接上电脑

### 8. 选择通知来源

桌面应用能发出系统通知时，可以用 Bridge。终端里运行 Claude Code 或 Codex，可以直接挂接任务结束事件。**同一个来源选一种**，避免一轮任务收到两次通知。

#### 桌面应用 · AgentBell Bridge

[Bridge](tools/agent-bell-bridge/) 在后台读取系统通知，按应用名筛选，再通过局域网转发给门铃。每台需要转发通知的电脑各运行一份即可。它用 Python 监听通知，通过 pywebview 加载本地 HTML、CSS 和 JavaScript 设置面板。

- **Windows**　安装 Python 后双击 [install.bat](tools/agent-bell-bridge/install.bat)。它会安装依赖、注册当前用户开机自启并启动 Bridge。双击托盘铃铛打开面板，通过“通知权限”确认允许应用访问通知，改完权限后重启 Bridge。
- **macOS**　按 [Mac 版说明](tools/agent-bell-bridge/README.md#macos-版) 构建或安装应用。Bridge 从菜单栏打开，通过读取通知中心数据库获取消息，需要为应用授予“完全磁盘访问权限”并重启。如果只想接命令行任务，可以直接用下面的脚本。

打开面板后，依次检查以下几项。

1. **设备**显示在线。Bridge 会通过 UDP 广播找门铃。搜不到时，在“手动地址”中填入设备 IP，点击“连接”。
2. 点击 **发测试通知**。门铃响了，说明 Bridge 到设备的连接正常。
3. 打开 **转发通知到设备**，检查“应用关键词”。默认的 `claude, codex` 匹配系统通知里的应用名，忽略大小写。
4. 让应用完成一轮任务。先看电脑通知中心是否出现消息，再看门铃。测试按钮能响但实际任务没提醒时，优先检查应用有没有发送系统通知。

#### 命令行 · Claude Code 和 Codex

两个适配脚本都用项目目录名帮助区分对话，并在能取到时附上回复摘要。配置文件里请使用脚本的**绝对路径**，这样在其他项目目录里运行也能找到它。

<details>
<summary>Claude Code 使用 Stop hook</summary>

把下面的内容合并到 `~/.claude/settings.json`，只对某个项目启用时使用该项目的 `.claude/settings.json`。已有的 hook 请保留。将示例路径换成 [claude_stop_hook.py](tools/agent-bell/claude_stop_hook.py) 所在位置。

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python \"D:/projects/agent-bell/tools/agent-bell/claude_stop_hook.py\""
          }
        ]
      }
    ]
  }
}
```

</details>

<details>
<summary>Codex 使用 notify</summary>

在 `~/.codex/config.toml` 的顶层设置 `notify`，放在第一个 `[分组]` 之前。如果已经有这个配置项，先检查现有用途，避免重复定义。把路径换成 [codex_notify.py](tools/agent-bell/codex_notify.py) 所在位置。

```toml
notify = ["python", "D:/projects/agent-bell/tools/agent-bell/codex_notify.py"]
```

适配脚本只处理 `agent-turn-complete` 事件。

</details>

如果测试时只有指定 IP 才能送达，可以先在终端里设置门铃地址，再从**同一个终端**启动 Claude Code 或 Codex。下面两条命令按系统选一条，IP 换成自己的。

Windows PowerShell

```powershell
$env:AGENT_BELL_HOST = "192.168.1.23"
```

macOS / Linux

```sh
export AGENT_BELL_HOST=192.168.1.23
```

让助手完成一轮对话，看看门铃上是否出现了应用名和当前项目名。

#### 其他脚本也能用

想在编译结束时也听到一声提醒，可以在构建脚本里调用 `notify.py`。例如，在编译成功后运行下面这条命令，屏幕就会显示“Build / agent-bell / 固件编译完成”。

```sh
python tools/agent-bell/notify.py --agent Build --conversation agent-bell --message "固件编译完成"
```

如果想自己写发送端，向设备的 `/notify` 发 HTTP POST 即可。表单使用 `application/x-www-form-urlencoded`，字段为 `computer`、`agent`、`conversation` 和 `message`。实现见 [notify.py](tools/agent-bell/notify.py)。设备按局域网使用设计，通知里可能含有对话内容，请在可信网络内使用。

## 日常使用

### 9. 用一个旋钮查看消息和调整设置

| 当前画面 | 转动旋钮 | 按下旋钮 |
| --- | --- | --- |
| 待机 | 进入菜单 | 短按进入菜单 |
| 菜单 | 上下选择或调节数值 | 短按进入或确认，长按返回 |
| 通知 | 翻看待处理的消息，最多保留 8 条 | 按一下清空整批消息，回到待机 |
| WiFi 状态 | 返回菜单 | 短按重连，长按返回 |

**通知和按键反馈可以分开调。** 比如想让任务完成时响铃，转菜单时保持安静，可以保留“通知音量”，把“反馈方式”设为“无”。临时开会就打开“勿扰”，消息仍会留在屏幕上。

**待机屏分左右两格。** 128 × 64 的 OLED 可以同时放两个 64 × 64 的画面。在“左屏样式”和“右屏样式”里分别选宇航员和数字时钟，就能还原上面的默认待机画面。也可以换成日历、信息面板或雷达扫描。

**熄屏后还能收通知，关机后收不到。** 想让门铃平时黑屏、有消息才亮，可以启用“自动熄屏”和“通知亮屏”，保持“自动关机”关闭。如果已经进入深度睡眠，转动旋钮开机，等 Wi-Fi 连上后再发通知。

## 常见问题

| 现象 | 先检查这里 |
| --- | --- |
| 开机后屏幕一直不亮 | 核对 J1 线序、SCL 和 SDA。若屏幕实际地址为 `0x3D`，修改固件的 `OLED_ADDR` 后重新编译烧录 |
| 一直回到配网热点 | 用手机重新填写 2.4 GHz 网络名称和密码，留意大小写 |
| 电脑搜不到门铃 | 在浏览器打开 `http://设备IP/healthz`。能看到 `ok` 就可以直接用 IP 连接。打不开时检查电脑和门铃是否能在局域网内互访 |
| 有画面但没响 | 先看勿扰、蜂鸣器开关和通知音量。连续消息间隔很短时，固件在 1.2 秒内只更新画面，不重复响铃 |
| 测试通知正常，实际任务没反应 | Bridge 用户检查通知权限、转发开关和关键词。命令行用户检查脚本绝对路径、Python 命令和 `AGENT_BELL_HOST` |
| 同一条消息来了两次 | 看看同一应用是否同时启用了 Bridge 和命令行脚本 |

[pcb]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/pcb.jpg
[assembly]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/assembly.jpg
[bridge]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/bridge.png
[idle]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/idle.gif
[analog]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/analog.png
[heat]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/heat.png
[radar]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/radar.png
[claude]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/claude.png
[codex]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/codex.png
[menu]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/menu.png
[volume]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/volume.png
