<h1 align="center">Spare.io</h1>

<p align="center">
  让雷鸟 iO 变成真正的 AI 眼镜。<br>
  开源启动器、眼镜应用 SDK 和创意工坊，人人都能给眼镜写应用。
</p>

<p align="center">
  <a href="https://spare.cool/io"><b>下载 App</b></a> ·
  <a href="https://spare.cool/dev/"><b>开发者平台</b></a> ·
  <a href="https://spare.cool/dev/docs">文档</a> ·
  <a href="API.md"><b>接口清单 API</b></a> ·
  <a href="OPEN.md">开放能力</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="docs/media/glasses/nav-3d.png" alt="眼镜上的 3D 导航" width="720">
</p>

## 开放能力一览

> 📋 **接口清单（函数名、参数、权限）：[API.md](API.md)** · 大白话版：[OPEN.md](OPEN.md) · 在线文档：[spare.cool/dev/docs](https://spare.cool/dev/docs)

| 能做什么 | 举例 |
|---|---|
| **表盘和主页卡片** | 换掉时间页做动态表盘；主页小卡片：股票、倒数日、天气、待办 |
| **眼镜画面和操作** | 自由画布、列表菜单、动画；旋钮、单击、双击、长按、点头摇头、手环和 Apple Watch 表冠 |
| **眼镜系统** | 常亮 / 到点亮屏、闹钟、亮度音量、通知卡片、控制中心快捷按钮、语音打开应用 |
| **导航** | 给眼镜导航提供自己的路线（骑行、跑步、景区），在地图上标自己的地点 |
| **音乐** | 读正在放的歌和歌词，控制播放切歌，提供自己的歌词来源 |
| **声音和 AI** | 听写、实时字幕、朗读；平台自带 AI，不用自己准备 key |
| **手机能力** | 位置天气、日历、健康数据、拍照扫码、到地点或开车时自动触发 |
| **手机上的页面** | 应用在 Spare App 里有自己的页面、桌面小组件、Siri 快捷指令 |
| **外接设备** | 心率带、踏频器、体重秤、其他蓝牙设备、HomeKit / Home Assistant |
| **开发工具** | 免登录开发，同一 Wi‑Fi 自动装到眼镜，实时预览，免费云端空间 |

自己做、自己用，什么都不用申请；上架到创意工坊时再登录提交审核。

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

1. 打开 [spare.cool/dev](https://spare.cool/dev/)，不用注册登录就能开始（上架时才需要登录）。
2. 让 AI 编程助手（Claude Code、Codex、Cursor 等）接上 `spare-workshop` MCP，说「帮我做一个番茄钟」。
3. 在模拟器里看效果，装到自己眼镜上试，然后提交上架。

指南、模板和示例都在 [`workshop/`](workshop/)。

**能做到什么？** 见上面的[开放能力一览](#开放能力一览)和完整的 **[接口清单 API.md](API.md)**。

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
