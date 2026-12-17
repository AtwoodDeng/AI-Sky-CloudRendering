# 云隙 · 实时云层渲染

**[打开网页演示](https://atwooddeng.github.io/AI-Sky-CloudRendering/)**　·　[下载离线单文件](https://github.com/AtwoodDeng/AI-Sky-CloudRendering/raw/refs/heads/main/Cloudbreak.html)

这个 Godot 4.7.2 实时场景分为 15 层，提供 38 项可调参数。可切换初始场景与 v06，观察云形、光照散射、薄云和镜头光晕的变化。建议在支持 WebGL 2.0 的桌面浏览器中开启硬件加速。

[![云隙网页演示，右侧可单独选择和调整图层](preview.png)](https://atwooddeng.github.io/AI-Sky-CloudRendering/)

## 试试噪声密度

1. 按 **P** 暂停动画，在右侧点选 **08 近景云墙**。
2. 将「噪声密度」从 0.25× 拖到 3.00×。观察左侧云墙，纹理会从大块起伏变得细密。默认值为 1.00×。
3. 按 **A** 比较两版。版本切换会保留图层开关和时间，两版分别记住各自的参数，刷新后恢复默认值。

04 顶部云幕、05 下层云海、06 远景积云、08 近景云墙都有独立的厚度、受光亮度、冷暖色调和噪声密度滑杆。点击眼睛显示或隐藏图层，点击叠层图标逐步构建，点击圆点单看。

| 快捷键 | 操作 |
| --- | --- |
| A / P | 切换原版与修改版 / 暂停动画 |
| 空格 / ← / → | 播放分步演示 / 上一步 / 下一步 |
| V / Shift + V | 切换云层调试通道 |
| C | 拖动分界线对照参考图 |
| L / H | 收起图层面板 / 隐藏界面 |
| R / Esc | 重置当前版本 / 退出当前模式 |

## 文件

GitHub Pages 从本仓库根目录加载 `index.html`。离线使用时，将 [Cloudbreak.html](Cloudbreak.html) 单独保存到本机后用浏览器打开即可。

场景以《光·遇》画面为参考，用于实时渲染研究。引擎使用 [Godot Engine](https://godotengine.org/license/)，中文界面使用 [Noto Sans SC 字体子集](OFL.txt)。
