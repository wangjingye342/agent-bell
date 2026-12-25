# AgentBell

给 Claude Code 和 Codex 做的一个桌面小门铃。

同时跑着几个任务时，不用来回切窗口看进度。电脑收到完成通知后，桌上的 ESP32-C3 会响一声或振一下，OLED 上能看到是哪台电脑、哪个对话发来的通知。

![亮屏的 AgentBell、装入后盖的主板和焊好的样板][bell]

平时它是个小钟。收到多条通知时，转动旋钮就能逐条看，按一下清空。开了勿扰就只亮屏。

## 怎么接上电脑

让门铃和电脑连到同一个 Wi-Fi，下面两种方式选一种就行。多台电脑可以共用一个门铃。

- **桌面应用**　运行 [AgentBell Bridge](tools/agent-bell-bridge/)，允许它读取系统通知。它会自动发现门铃，按应用名筛选并转发通知。支持 Windows 和 macOS。
- **命令行**　把 [Python 脚本](tools/agent-bell/) 接到 Claude Code 的 `Stop` 或 Codex 的 `notify`，每轮结束时直接通知门铃。

两种方式都通过局域网向设备发送 `POST /notify`。想先试一下，在仓库根目录运行这条命令就能发一条示例通知。

```sh
python tools/agent-bell/notify.py --demo
```

## 硬件和外壳

我把 ESP32-C3 SuperMini 放在 48 × 24 mm 双层板的背面，正面装旋转编码器、蜂鸣器和振动马达。OLED 用四根线接到主板，装进前壳后正好在旋钮右边。

| PCB 布线 | 焊好屏幕的样板 |
| :---: | :---: |
| ![嘉立创 EDA 中的双层板布线][pcb] | ![三块主板与 OLED 的接线][assembly] |
| **外壳效果图** | **装配三视图** |
| ![带齿形旋钮的黄色外壳][case] | ![装配三视图，锂电池位于 PCB 和后盖之间][battery] |

旋钮和屏幕朝上时，**电池装在 PCB 下方、后盖内侧**。图中电池外形和板下间隙仅作示意。打印前请按实际电池厚度核对净空，USB 开口和固定孔尺寸见[原始尺寸图](外壳/三视图-USB口与定位孔.png)。

- [v2 载板说明](hardware/v2-release/) · [物料清单](hardware/v2-release/AgentBell-BOM.csv) · [Gerber](hardware/v2-release/AgentBell-Gerber.zip)
- [前壳 STL](外壳/前壳-带USB口-打印用.stl) · [后盖 STL](外壳/后盖-带固定柱M2-打印用.stl) · [3MF 和尺寸图](外壳/)

## 界面

在菜单里转动旋钮选择，短按确认，长按返回。通知音量和旋钮反馈可以分开调。128 × 64 的待机屏分成左右两格，可以一边放转圈的宇航员，一边放时钟。

<table>
<tr>
<td width="69%" align="center">
<img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/bridge.png" alt="Bridge 桌面设置面板"><br>
桌面端 Bridge<br><br>
<img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/tools/astro_preview.png" width="65%" alt="宇航员待机动画的 24 帧位图"><br>
<a href="tools/gen_astronaut.py">宇航员动画的 24 帧位图</a>
</td>
<td width="31%" align="center">
<img src="https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/console.png" alt="设备网页控制台预览"><br>
网页控制台
</td>
</tr>
</table>

截图使用演示数据。网页控制台的截图来自修正脚本后的本地预览。当前固件的网页可能停在“连接中”，请先用旋钮或 Bridge 调整设置。

## 自己做一个

1. 按 [v2 载板资料](hardware/v2-release/) 装配，核对[固件](agent_bell/agent_bell.ino)里的引脚定义。
2. 安装 Arduino CLI、ESP32 开发板支持包和 U8g2 库。在仓库根目录执行以下命令，把 `COM5` 换成实际串口。

   ```sh
   arduino-cli compile --fqbn esp32:esp32:esp32c3:PartitionScheme=huge_app --output-dir agent_bell/build agent_bell
   arduino-cli upload -p COM5 --fqbn esp32:esp32:esp32c3:PartitionScheme=huge_app --input-dir agent_bell/build agent_bell
   ```

3. 首次开机按屏幕提示连接 `AgentBell-XXXX` 热点，在 `http://192.168.4.1` 配好 Wi-Fi，再从电脑发一条测试通知。

[bell]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/prototype.jpg
[pcb]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/pcb.jpg
[assembly]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/assembly.jpg
[case]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@c2f583a6a944b5b5a71ff88b461b2b8c61ae6ad4/docs/showcase/design.jpg
[battery]: https://cdn.jsdelivr.net/gh/wangjingye342/agent-bell@3d4f925c4676d40854c025520a317316be3abb88/docs/showcase/battery.png
