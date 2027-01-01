# 雪夜信号

![浣熊站长提起手灯，信号由红变绿。红色蒸汽机车驶入雪夜站台。](preview.gif)

[看成片](demo.mp4) · [下载离线播放器](https://github.com/Haihe2026/solstice-night-signal/archive/refs/heads/main.zip) · [English](README.md)

**只看剪影，还认得出站长吗？** 看看手灯提梁里的小空隙。把角色缩到 32 像素，这块空隙也应该保留。

1. 解压下载包，在 Chrome 打开 `index.html`。开启减少动态效果时点 **Play**。全片 8 秒，无声。
2. 点 **At arrival** 停在 7.50 秒。用 **Sprite** 切换轮廓、红制服和蓝制服。将进度拖回 2 秒可查看举灯姿势。
3. **Save PNG** 导出 960 × 600 的整座车站。**Save 32 × 32 PNG** 单独导出当前透明背景角色。用彩色版做[提示词练习](prompts.md)的源图。

场景按 160 × 100 整数像素绘制。角色有独立画布。动画可离线运行。Outline 仅标出角色与透明区的边界，模型所需的边缘图由作者的脚本另行计算。

## 做一张对照图

在 [Teruns 前后对比工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=night_signal&utm_campaign=before-after-studio) 依次放入[前图](before.png)和[后图](after.png)。选 **Side by side**，展开 **Adjust individual images**，让两张图完整显示，再导出 1920 × 1080 PNG。网页工具负责排版。动画和源文件由离线播放器生成。

## 来源与范围

练习灵感来自 [Solstice 62M ControlNet](https://huggingface.co/ThalisAI/solstice-62m-controlnet)。作者提供五种控制分支。这里用 Canvas 手绘可作输入的角色，三种视图均未运行模型。

[更多动态案例](https://github.com/Haihe2026/awesome-ai-motion-examples) · [原创代码与媒体使用 MIT 许可](LICENSE)
