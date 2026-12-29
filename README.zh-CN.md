# WaiLun · 水滴作品集

**[在线体验作品集](https://profile-of.soowailun0709.workers.dev/)** · [English](README.md) · [GitHub 主页](https://github.com/waylone123)

我是 Soo Wai Lun。这个作品集从一滴水开始。向下滚动，水滴会变成太阳、展开成论文手账的窗口，再带你走进一颗可以漫游的小星球。

## 如何体验

用支持 JavaScript 和 WebGL 的浏览器打开 `index.html`。无需安装依赖或构建项目。也可以在项目目录运行 `python -m http.server 8000 --bind 127.0.0.1`，再打开[本地网页](http://127.0.0.1:8000/)。

- 拖动或轻点首页星球。电脑可以滚动或点击导航栏，手机可以上下滑动翻页。
- 在 Paper Den 页面体验筛选交互。完整的论文工具见 [Paper Den 仓库](https://github.com/waylone123/paper-den)。
- 点击「开始游戏」，直接在网页里玩[星尘引力](https://github.com/waylone123/star-dust)。
- 在小星球上拖动旋转视角，轻点地面行走，找齐六滴水，还可以切换昼夜。
- 在实验页合并和分开水滴，或切换到星尘模式。点击右上角的「中」或「EN」切换语言。

## 技术实现

九个页面共用一个 WebGL 场景。着色器模拟玻璃对背景和文字的折射，JavaScript 弹簧动画控制水滴运动，Canvas 2D 绘制文字和飞溅效果。字体和游戏内嵌在 HTML 中。小星球的收集进度保存在本机浏览器里。

## 使用说明

学习和改编前请阅读[项目使用条款](LICENSE.md)。内嵌字体和 Three.js 适用[各自的许可证](THIRD-PARTY-NOTICES.txt)。
