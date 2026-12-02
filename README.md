<h1 align="center">Spare.io</h1>

<p align="center">
  让雷鸟 iO 变成真正的 AI 眼镜。<br>
  开源启动器、眼镜应用 SDK 和创意工坊，人人都能给眼镜写应用。
</p>

<p align="center">
  <a href="https://spare.cool/io"><b>下载 App</b></a> ·
  <a href="https://spare.cool/dev/"><b>开发者平台</b></a> ·
  <a href="https://spare.cool/dev/docs">文档</a> ·
  <a href="OPEN.md">开放能力</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="docs/media/glasses/nav-3d.png" alt="眼镜上的 3D 导航" width="720">
</p>

## 功能

<table>
  <tr>
    <td width="50%"><img src="docs/media/glasses/nav-2d.png" alt="2D 导航：进入环岛" width="100%"></td>
    <td width="50%"><img src="docs/media/glasses/music.png" alt="音乐与歌词" width="100%"></td>
  </tr>
  <tr>
    <td><b>导航</b>：2D / 3D 地图、路口放大，快到路口自动亮屏。</td>
    <td><b>任意 App 的歌词</b>：QQ 音乐、网易云、Spotify 正在放的歌都能显示和控制。</td>
  </tr>
</table>

还有 Nova 助手、实时字幕与翻译、录音与全天智记、提词器，以及 Apple Watch 表冠和手环手势操作。

<table>
  <tr>
    <td width="33%"><img src="docs/media/app/home.jpg" alt="App 首页" width="100%"></td>
    <td width="33%"><img src="docs/media/app/workshop.jpg" alt="创意工坊" width="100%"></td>
    <td width="33%"><img src="docs/media/app/nova.jpg" alt="Nova" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><sub>手机 App：控制中心与眼镜状态</sub></td>
    <td align="center"><sub>创意工坊：一键给眼镜装应用</sub></td>
    <td align="center"><sub>Nova：一句话让云电脑替你办事</sub></td>
  </tr>
</table>

## 给眼镜写应用

不需要懂固件，也不需要开发板。

1. 在 [spare.cool/dev](https://spare.cool/dev/) 用 Spare 账号登录。
2. 让 AI 编程助手（Claude Code、Codex、Cursor 等）接上 `spare-workshop` MCP，说「帮我做一个番茄钟」。
3. 在模拟器里看效果，装到自己眼镜上试，然后提交上架。

指南、模板和示例都在 [`workshop/`](workshop/)。

**能做到什么？** 自己设计眼镜画面、联网拿数据、用手机的位置和天气、在手机上做设置面板、免费云端空间，都已经能用。表盘、主页小卡片、自定义导航路线、读正在放的歌、头部手势、连心率带等外接设备、手机小组件……正在陆续开放。完整清单见 **[开放能力清单](OPEN.md)**。

## 仓库内容

| 目录 | 内容 |
|---|---|
| [`workshop/`](workshop/) | 创意工坊开发套件：指南、模板、番茄钟示例 |
| [`agent-bridge/`](agent-bridge/) | 把自己的 Agent（Claude Code、Codex、Ollama 等）接成眼镜助手 |
| [`firmware/apps/frontend-v1/`](firmware/apps/frontend-v1/) | 启动器界面（C + LVGL） |
| [`firmware/sdk/`](firmware/sdk/) | 眼镜原生 App SDK 接口 |

相关项目：[rayneo-io-on-mac](https://github.com/owenc1122/rayneo-io-on-mac)，在 Mac 上模拟雷鸟 iO 眼镜。

## 参与

- 想要什么应用、遇到 bug：[Issues](https://github.com/owenc1122/spare-io/issues)
- 提交代码或文档：[CONTRIBUTING.md](CONTRIBUTING.md)
- 安全问题：[SECURITY.md](SECURITY.md)

如果 Spare.io 让你的眼镜更好用了，点个 ⭐ 或推荐给戴雷鸟眼镜的朋友。也可以[请我们喝杯咖啡](docs/media/support/)（[PayPal](https://paypal.me/SpareTecnology)），打赏是自愿支持，不附带商业授权。

## 许可

[PolyForm Noncommercial 1.0.0](LICENSE)：可以个人使用、学习和做非商业分支；商用需书面授权（support@spare.cool）。Spare、Spare.io 名称和图标是 Technologie Spare inc. 的商标，见 [TRADEMARKS.zh-CN.md](TRADEMARKS.zh-CN.md)。

Spare.io 是非官方项目，与雷鸟（RayNeo）没有隶属或合作关系，不含任何雷鸟固件、代码、图片或字体。
