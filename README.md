# 实中校园模型

青岛西海岸新区实验初级中学（实中）的三维校园模型，可以在浏览器里自由漫游。

### ▶ [在线打开](https://overture-2021.github.io/SYCZ/)

无需下载和安装，推荐使用电脑上的 Chrome 或 Edge。加载完成后单击画面即可开始。

当前版本：**0.2.8**（2026 年 12 月 25 日） · [English](#english)

![从空中看校园](docs/campus.jpg)

| 校门 | 水杉大道 |
| --- | --- |
| ![校门](docs/gate.jpg) | ![水杉大道](docs/avenue.jpg) |

（图片均为模型画面。）

## 下载到电脑（离线使用）

在线版打不开或加载太慢时，也可以下载后离线使用，内容完全相同。

1. **下载**：点击 **[下载压缩包](https://github.com/Overture-2021/SYCZ/archive/refs/heads/main.zip)**（约 3 MB），得到 `SYCZ-main.zip`。也可以点本页上方绿色的 **Code** 按钮，再选 **Download ZIP**。
2. **解压**：Windows 右键压缩包，选“全部解压缩”；macOS 双击压缩包。请不要在压缩包里直接打开。
3. **打开**：进入解压出来的 `SYCZ-main` 文件夹，双击 `index.html`。推荐使用电脑上的 Chrome 或 Edge；如果默认打开的是别的浏览器，请右键 `index.html`，在“打开方式”里选择。
4. **开始**：等加载完成后单击画面，移动鼠标环顾四周。按 `H` 查看或隐藏操作说明，按 `Esc` 释放鼠标。

只有 `index.html` 是必需的，可以单独复制到别的电脑或 U 盘里使用。

**更新**：重新下载压缩包，用新的 `index.html` 替换旧的。**卸载**：删除文件夹即可。

## 操作

| 按键 | 作用 |
| --- | --- |
| `W` `A` `S` `D` | 移动 |
| 鼠标 | 环顾四周 |
| `Shift` / `X` | 冲刺 / 慢走 |
| `空格` | 跳跃；在空中按住可滑翔 |
| `Z` 或鼠标右键 | 放大画面 |
| `V` | 切换第一人称和第三人称视角 |
| `N` 或 `F4` | 观察者模式：可穿过墙壁和楼板，`空格` 上升，`Shift` 下降，滚轮调节速度 |
| `M` | 切换小地图、大地图和隐藏地图 |
| `[` / `]` | 将时间回退 / 前进 30 分钟 |
| `1` `2` `3` | 低、中、高画质 |
| `H` | 显示或隐藏操作说明 |
| `Esc` | 释放鼠标 |

更多说明见 `README.txt`。

## 遇到问题

- **一直显示“加载中…”**：换用新版 Chrome 或 Edge，并在浏览器设置里开启硬件加速（图形加速）。
- **画面卡顿**：按 `1` 选择低画质，笔记本请接上电源。带独立显卡的 Windows 笔记本，请在“设置 → 系统 → 屏幕 → 显示卡”里把浏览器设为“高性能”，再重启浏览器。按 `F3` 可以查看当前使用的显卡。
- **看久了头晕**：按 `=` 扩大视野，少用冲刺和滑翔，隔一段时间休息一下。

本版本仅供浏览校园模型，不含照片和声音。

使用 three.js、three-mesh-bvh 和 Rapier 制作，许可证见 `THIRD_PARTY_LICENSES.txt`。

<a id="english"></a>

## English

A 3D model of the campus of Qingdao West Coast New Area Experimental Junior Middle School (实中) that you can walk around in a web browser.

**[Open it online](https://overture-2021.github.io/SYCZ/)** in Chrome or Edge on a computer. Nothing to download or install.

To keep a copy that runs offline:

1. **Download** the [ZIP](https://github.com/Overture-2021/SYCZ/archive/refs/heads/main.zip) (about 3 MB), or use the green **Code** button → **Download ZIP**.
2. **Unzip it.** Do not open the page from inside the ZIP.
3. **Double-click `index.html`** in the `SYCZ-main` folder. Chrome or Edge on a computer is recommended.
4. When it has loaded, **click the picture** and move the mouse to look around. `H` shows or hides the controls (in Chinese), and `Esc` releases the mouse.

Controls: `WASD` move · `Shift` sprint · `X` walk · `Space` jump, hold in the air to glide · `Z` zoom · `V` first/third person · `N` fly through walls (`Space` up, `Shift` down) · `M` map · `[` `]` time of day · `1` `2` `3` quality.
