# AgentBell

给 Claude Code 和 Codex 做的一个桌面小门铃。

同时跑着几个任务时，我不想来回切窗口看进度，就用 ESP32-C3 做了这个小东西。平时它是桌上的小钟，任务结束时响一声或振一下。看一眼屏幕，就知道该回哪台电脑、哪个项目继续了。

![AgentBell 整机效果图，黄色外壳左侧是齿形旋钮，右侧是 OLED 屏幕][case]

[设备界面](#设备界面) · [桌面端](#桌面端) · [网页端](#网页端) · [硬件和外壳](#硬件和外壳) · [烧录固件](#烧录固件) · [连接电脑](#怎么接上电脑) · [常见问题](#常见问题)

## 整体设计

我把最常用的两个动作放在了正面。左边是带凹槽的大旋钮，手指搭上去就能转，按下去还能确认。右边是单色 OLED，翻消息时手不会挡住文字。屏幕和旋钮都嵌在同一块黄色前壳里，USB-C 接口留在下沿。

一台门铃可以接收多台电脑的通知。电脑上选要转发的应用，门铃上调声音和振动，拿起手机也能改这些提醒设置。 比如书房里的电脑和笔记本各跑着一个任务，开会时把门铃切到勿扰，就能继续收两台电脑的消息，同时关掉声音和振动。

## 设备界面

### 待机时，左右各放一个小组件

这块屏幕只有 **128 × 64 像素**。我把它从中间分成两个 64 × 64 的正方形，两边都能从同一组 14 个组件里选。默认左边是一名在星空里转圈的宇航员，右边显示时间、日期和星期。

| 宇航员和数字时钟 | 模拟表盘和日历 |
| :---: | :---: |
| ![宇航员在星空中自转，右侧显示数字时钟、日期和星期][idle] | ![指针时钟与大号日期][analog] |
| **翻页钟和今日热力** | **雷达扫描和流星夜空** |
| ![左边是翻页钟，右边是按时段统计的通知柱状图][heat] | ![雷达扫描线和划过星空的流星][radar] |

想知道今天什么时候收到的消息最多，可以把右边换成“今日热力”。它把一天分成八段，每根柱子代表三小时内的通知数。调试网络时也可以换成“信号折线”，看过去一分钟的 Wi-Fi 信号变化。

### 收到通知时，整块屏幕留给一条消息

| Claude · 书房台式 | Codex · MacBook |
| :---: | :---: |
| ![Claude 在书房台式机上完成了界面设计任务][claude] | ![Codex 在 MacBook 上完成了固件编译][codex] |

最上面用反白大字显示应用名。中间两行用电脑和对话图标区分来源，下面用虚线隔出消息摘要和收到时间。即使两台电脑上都在跑 Codex，也能看出是哪台机器发来的。

响铃时右上角会出现声波动画。等铃声停下，如果有多条消息，这里就会显示当前序号。转动旋钮可以翻看最近的 **8 条**待看通知，按一下会清空整批消息，回到时钟。

### 转动选择，按下确认

| 菜单里选中“通知音量” | 按下旋钮后调节音量 |
| :---: | :---: |
| ![菜单反白高亮当前选项，右侧显示滚动条][menu] | ![音量调节页，以大号数字和滑块显示当前值 65][volume] |

菜单一次显示四行，转动时反白选中条跟着移动。按下旋钮进入“通知音量”，屏幕就换成大号数字和滑块，每步调节 5 个单位，边调边试听。要换待机画面，进入“左屏样式”或“右屏样式”，转动旋钮就能直接预览。

*以上画面由项目里的 [OLED 模拟器](tools/ino-sim/) 运行固件绘图代码生成，使用演示数据。宇航员动图由 [24 帧位图](tools/astro_preview.png) 循环播放。*

## 桌面端

### AgentBell Bridge · 在电脑上选择要转发的通知

Windows 上双击托盘里的铃铛，macOS 上从菜单栏打开设置。整个面板横向分成两半，左边看电脑收到了什么，右边调门铃收到后怎么响。

![Bridge 桌面设置面板预览，左侧为设备连接与转发规则，右侧为声音、振动和屏幕设置][bridge]

- **左上角的状态屏**把设备连接和系统通知监听分开显示。即使设备在线，电脑也可能还没拿到通知权限。点“发测试通知”，可以先单独验证电脑到门铃这一段。
- **左下方的转发规则**按应用名筛选通知。比如只想让 Codex 触发门铃，就把关键词留成 `codex`。最近通知列表可以用来核对消息来源。
- **右边的设备设置**把通知和旋钮反馈分开。可以让任务完成时响铃，转菜单时只轻轻振一下。下方还能换两格待机画面、反转旋钮方向。

桌面端用 Python 监听通知，通过 pywebview 加载 [HTML、CSS 和 JavaScript 面板](tools/agent-bell-bridge/ui/index.html)。下载仓库后，直接用浏览器打开这个文件就能用演示数据预览界面。

## 网页端

### 手机打开门铃自带的控制台

电脑上并排的两列控件，到了手机上就改成上下滚动的单列。下面两张图是[同一个页面](docs/showcase/console.png)的上下两段。

| 上半页 · 通知和操作反馈 | 下半页 · 屏幕、旋钮和消息 |
| :---: | :---: |
| ![网页顶部的设备状态、提示音、振动和操作反馈设置][web-notify] | ![网页下半部分的待机组件、节能设置、旋钮灵敏度和待看消息][web-settings] |

页面顶部保留了一块小小的深色“显示屏”，放当前消息、设备 IP 和信号强度。常用的勿扰、通知亮屏、音量和振动放在前面。往下滑可以选择待机组件、调整自动熄屏时间，最后查看还有哪些消息没读。

两端共用一套[面板设计](DESIGN.md)。浅灰底色模拟铝制面板，橙色标出打开的开关和推子位置，深色区域留给状态信息。电脑端用小步进键微调数值，网页端把按钮和开关做大，选项交给手机原生选择器。

> 网页由 ESP32-C3 提供，在同一局域网用浏览器打开设备 IP 即可访问。桌面端和网页端截图均为演示数据。网页截图来自修正脚本后的本地预览，当前固件页面可能停在“连接中”，遇到这种情况请先用旋钮或 Bridge 调整设置。

---

手里已经有门铃，可以从[连接 Wi-Fi](#连接-wi-fi) 或[测试通知](#测试通知)开始。想自己做一台，下面按装配、烧录和接入电脑的顺序来。

## 硬件和外壳

### 1. 准备主板和零件

这一版用的是 **48 × 24 mm 的双层载板**。把 ESP32-C3 SuperMini 放在背面，正面就能留出位置装旋转编码器、蜂鸣器和振动马达。屏幕单独用四根线接出来，装在前壳的右侧窗口里。

| PCB 布线 | 焊好屏幕的样板 |
| :---: | :---: |
| ![嘉立创 EDA 中的双层板布线][pcb] | ![三块主板与 OLED 的接线][assembly] |
| **整机与主板实拍** | **装配三视图** |
| ![左侧是装入后盖的主板，右侧是点亮屏幕的整机，下方是焊接好的样板][bell] | ![装配三视图，锂电池位于 PCB 和后盖之间][battery] |

| 准备什么 | 对应文件 | 用来做什么 |
| --- | --- | --- |
| v2 载板 | [Gerber 压缩包](hardware/v2-release/AgentBell-Gerber.zip) · [设计说明](hardware/v2-release/) | 制板前确认板形、孔位和 USB 方向 |
| 板上元件 | [BOM 表格](hardware/v2-release/AgentBell-BOM.xlsx) · [参考网表](hardware/v2-release/golden-netlist.json) | 按位号备料，焊接时核对每个接口的信号 |
| 显示和提醒 | [引脚与器件清单](hardware/v2-release/s0-design-spec.json) | 核对 SSD1306 128 × 64 I²C 屏、编码器、蜂鸣器和振动马达 |
| 前壳和后盖 | [前壳 STL](外壳/前壳-带USB口-打印用.stl) · [后盖 STL](外壳/后盖-带固定柱M2-打印用.stl) · [3MF 和尺寸图](外壳/) | 确认屏幕窗口、旋钮轴心、USB 开口和固定柱位置 |

### 2. 焊接和接线

先装板上的小元件，再装编码器、蜂鸣器和背面的 SuperMini。对照上面的 PCB 图，让 USB-C 接口朝向外壳开口，天线端对准板上的网格留空区。OLED 各家模块的针脚顺序可能不同，接线时看两边的丝印，别只看照片里的线色。

| 部件 | v2 载板和固件的对应关系 |
| --- | --- |
| OLED | J1 的 1～4 脚依次是 GND、3V3、SCL、SDA。SCL 接 GPIO6，SDA 接 GPIO5，默认地址为 `0x3C` |
| 旋转编码器 | CLK 接 GPIO1，DT 接 GPIO7，按键接 GPIO20 |
| 声音和振动 | GPIO3 控制蜂鸣器驱动电路，GPIO10 控制马达驱动电路 |

这里列的是 v2 载板的连接。用分立模块搭原型时，可以直接对照[固件开头的引脚定义](agent_bell/agent_bell.ino)，尤其注意编码器每转一格产生的脉冲数。

### 3. 试装外壳

把屏幕和旋钮朝上放，**电池在 PCB 下方、后盖内侧**。上面的三视图用黄色标出电池，俯视图里的虚线是它在板下的位置。

- **打印前**，对照[原始尺寸图](外壳/三视图-USB口与定位孔.png)核对三个固定孔和 USB 开口。旧图没有给电池留位置，新图中的电池厚度、板下间隙和后盖深度也只作示意。请按手头的电池和背面元件核对实际空间。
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

桌面版有系统通知就用 Bridge。终端里运行 Claude Code 或 Codex，可以直接挂接任务结束事件。**同一个来源选一种**，避免一轮任务收到两次通知。

#### 桌面应用 · AgentBell Bridge

[Bridge](tools/agent-bell-bridge/) 在后台读取系统通知，按应用名筛选，再通过局域网转发给门铃。每台需要转发通知的电脑各运行一份即可。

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

[bell]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/prototype.jpg
[pcb]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/pcb.jpg
[assembly]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/assembly.jpg
[case]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/design.jpg
[battery]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@3d4f925c4676d40854c025520a317316be3abb88/docs/showcase/battery.png
[bridge]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/bridge.png
[idle]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/idle.gif
[analog]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/analog.png
[heat]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/heat.png
[radar]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/radar.png
[claude]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/claude.png
[codex]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/codex.png
[menu]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/menu.png
[volume]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/oled/volume.png
[web-notify]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/web-notify.png
[web-settings]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@f8e124b5bd0a204365a866fa9fe45be699696613/docs/showcase/web-settings.png
