# Spare.io 接口清单（API Reference）

给雷鸟 iO 眼镜写应用时能调用的全部接口：脚本事件和内建函数、界面元素、手机数据请求（`kind`）、清单字段、权限。

- 在线版（随时最新）：[spare.cool/dev/docs](https://spare.cool/dev/docs#开放接口参考) · English: [spare.cool/dev/docs/en](https://spare.cool/dev/docs/en)
- 大白话版的「能做什么」：[OPEN.md](OPEN.md)
- 模板和示例：[`workshop/`](workshop/)

## 目录

- [应用结构：app.json / 界面元素 / main.ss / 权限](#应用结构)
- [组件：看板卡片与表盘](#组件看板卡片与表盘)
- [眼镜画面与交互规范](#眼镜画面与交互规范)
- [手机数据桥：基础请求](#手机数据桥)
- [新开放接口（runtime 4 / 5）](#新开放接口runtime-4--5)
  - [版本 `min_api` / `has()`](#版本min_api-和-has)
  - [新事件和内建](#眼镜脚本新事件和内建min_api-4)
  - [画面升级](#画面升级min_api-5)
  - [新请求种类 `kind`](#新请求种类)
  - [新清单字段](#新清单字段)
  - [权限五级](#权限五级)
  - [开发工具](#开发工具)

## 应用结构

```
my-app/
├── app.json      清单 + 界面（必需）
├── main.ss       SpareScript 脚本（必需）
├── icon.png      44×44 灰度图标（列表里 2×3 格子用）
├── assets/       可选图片：PNG，宽为偶数，≤ 128×128
└── scenarios/    模拟器场景（每次云端构建都会跑）
```

### app.json

| 字段 | 说明 |
|---|---|
| `id` | 平台分配的 `dev.<handle>.<slug>`，不要改 |
| `name` | 列表里的名字，≤ 23 字节（约 7 个汉字） |
| `version_name` | 展示版本，semver，如 `1.0.0` |
| `version` | 不用管：平台按构建号自动写（眼镜要求每次更新变大） |
| `data_version` | 持久数据格式版本；变了，更新时眼镜清掉旧数据 |
| `description` | 商店说明 |
| `permissions` | 权限白名单，见下 |
| `requests` | 让手机代取的数据，见 [手机数据桥](#手机数据桥) |
| `ui` | 界面元素数组 |

### 界面元素

最多 48 个。公共字段：`id`（脚本里直接用这个名字）、`type`、`x` `y` `w` `h`、`hidden`。

| 类型 | 字段 |
|---|---|
| `text` | `size` 12–96、`bold`、`align`（left / center / right）、`text`（≤ 63 字节）、`gray` |
| `rect` | `radius`、`gray`（填充）、`border`（> 0 只描边）、`children`（坐标相对它） |
| `bar` | 进度条：`value` 0–100、`gray`、`track`（底色，默认 55）、`radius` |
| `image` | `src` = `assets/` 里的文件名；不写 `src` 是空框，`image(el, -1)` 放手机传来的图 |

### main.ss

SpareScript 写法像 JavaScript，只有 **32 位整数** 和 **短字符串**（≤ 63 字节）两种值。

```js
var left = 1500;                 // 全局变量（≤ 64 个）
persist var done = 0;            // 持久变量：关掉、重启后还在；改完 save()
fn fmt(s) { return pad(s / 60, 2) + ":" + pad(s % 60, 2); }

on open()    { text(time, fmt(left)); }
on crown(d)  { left = clamp(left + d * 60, 60, 3600); text(time, fmt(left)); }
on click()   { timer(0, 1000, 1); }
on timer(id) { left -= 1; text(time, fmt(left)); }
```

事件：`open` `close` `crown(d)` `click` `timer(id)` `data(seq)`。语句：`var`、赋值、`if/else`、`while`、`break`、`continue`、`return`。

| 内建 | 作用 |
|---|---|
| `text` `show` `gray` `move` `size` `value` `image` | 改界面 |
| `anim_x` `anim_opa` `anim_scale` | 本地动画（≤ 2000 ms） |
| `timer(id, ms, repeat)` | 计时器 0–3，≥ 100 ms；ms = 0 停止 |
| `now()` `clock()` `seconds()` | 毫秒计时 / 当天分钟数 / 当前秒 |
| `str` `num` `len` `sub` `pad` | 字符串 |
| `min` `max` `clamp` `abs` `rand` | 数学 |
| `data` `request` `connected` | 手机数据桥 |
| `battery` `save` `exit` | 电量 / 写盘 / 退出 |

### 权限白名单

| 权限 | 用途 | 审核 |
|---|---|---|
| `network:<域名>` | `http_json` 请求的主机；必须是公网域名，URL 必须 https | 人工确认主机 |
| `location` | `location` / `weather` 请求；`http_json` URL 里的位置占位符（还要 `network:<主机>`） | 必须人工审；用了占位符另标「会把用户位置发给 <主机>」 |
| `notifications` | `notify_count` 请求 | — |
| `mic_text`（旧名 `microphone`，两个都能用） | `dictate` 听写、`agent` 请求的 `voice`、眼镜笔记 | 必须人工审 |
| `spare_notes` | 眼镜笔记相关 | 必须人工审 |
| `agent` | `agent` 请求：用户自己接入的 Agent；接收 Agent 推来的数据 | 必须人工审 |

只申请真正用到的权限。新开放的权限（按键、亮屏、通知卡、导航、音乐、智记、字幕、健康、蓝牙等）见下文 [权限五级](#权限五级)。

## 组件：看板卡片与表盘

一个作品除了「应用」，还能做**看板卡片**和**表盘**。写法和应用一样（`app.json` + `main.ss`），区别只在画布大小、入口事件和刷新方式。一个仓库可以同时包含多种，在 `app.json` 的 `components` 里各写一条：

```json
"components": [
  { "kind": "card", "name": "倒数日", "refresh": 1800 },
  { "kind": "face", "name": "翻页钟" }
]
```

构建时平台会把每种各编成一个独立包（卡片哈希 `id#card`、表盘 `id#face`）。眼镜上名额独立：应用 8、卡片 8、表盘 4。

### 看板卡片（card）

抬眼就能看到的一小块信息，住在看板上，没有输入（收不到 `crown` / `click`）。

- **画布 260 × 96**，单色绿。重要内容别贴到最下沿。
- **入口事件 `on refresh()`**：眼镜按你声明的间隔叫它重画一次。`app.json` 里 `refresh` 单位是秒，范围 **300–65535**（5 分钟到约 18 小时），不写默认 300。想省电就写大一点。
- **要控制卡片**（比如倒数日设目标、小猫喂食）：卡片本身没有输入，用**手机网页 / 设置页**改，见在线文档[「手机网页、设置页与托管后端」](https://spare.cool/dev/docs)。改动最多等一个刷新周期才体现。
- 其余（`app.json` 字段、界面元素、`main.ss` 语法、内建、权限、手机数据桥）和应用完全一样。

```js
// 倒数日卡片
on refresh() {
  var days = (slot("target") - time()) / 86400;
  text(big, days);
  text(label, "天后");
}
```

### 表盘（face）

整张主页时间页，随你怎么设计。装上后在工坊里「设为表盘」即可换上；不想要了换回系统默认页。

- **画布 540 × 220**，单色绿，和应用同尺寸；**重要内容放在 y ≤ 195**。
- **入口事件 `on tick()`**：默认**每整分钟**叫一次（时钟走一分钟重画一次）。可用 `time()` `clock()` `battery()` `slot()`。

```js
on tick() {
  var m = clock();
  text(h, pad(m / 60, 2));
  text(min, pad(m % 60, 2));
}
```

#### 动态表盘（固件 2.1.8+）

想让表盘动起来（秒针、波形、呼吸光），在那一条组件上声明帧间隔：

```json
{ "kind": "face", "name": "动态时钟", "frame_ms": 100 }
```

- **`frame_ms`**：每帧毫秒数，**100–1000**（即 **≤ 10 fps**，固件会夹到这个范围）。不写或 0 = 不动，仍每整分 `on tick`。
- **入口事件 `on frame()`**：按 `frame_ms` 节奏叫。整分的 `on tick` 照常触发（用来对时）。`on frame` 里多一个内建 **`uptime_ms()`**（开机以来毫秒），配合它做动画相位。
- **每帧预算更紧**：`on frame` 每次 **≤ 4000 条指令、≤ 64 次界面调用**（`on tick` 仍是 20000 / 256）。连续 3 帧超限或出错，固件会**关掉这个表盘的动画**（整分 tick 继续），所以每帧要轻。
- **固件强制的省电规则**（你不用管，但要知道动画什么时候不跑）：只有**屏幕亮着、当前主页就是这个表盘、上面没有通知卡 / AI 卡 / 控制中心 / 应用 / 看板**时才发帧；熄屏、开应用、来通知立刻停，回来补一帧。电量 **< 15%** 停动画只留整分 tick，> 20% 恢复。
- **能力探测**：老固件不支持动态表盘（它只认 `on tick`）。手机装动态表盘前会查眼镜固件支不支持，不支持就提示「眼镜软件还不支持动态表盘」。

```js
// 一条随开机时间起伏的波形装饰
on frame() {
  var t = uptime_ms() / 100;
  move(wave, 0, sinm(t * 3600) / 200);
}
on tick() { /* 对时，画时钟数字 */ }
```

## 眼镜画面与交互规范

- **屏幕**：540 × 220，单色，亮度 0–255 显示为绿色。**重要内容放在 y ≤ 195**（最下面约 10 px 会被裁）。
- **图标**：44×44 灰度，出现在眼镜应用列表的 2×3 格子里，用简单、粗线条的形状。
- **手势**：转表冠 = `crown(+1 / -1)`，单击 = `click`。默认双击退出应用、长按唤起 AI；声明 `keys` 权限并写 `on dblclick()` / `on longpress()` 可以接管（按住 3 秒永远能退出），见下文。
- **一屏一件事**：一个大字（64–96 px）+ 一行提示（20–24 px，亮度 100–160）。亮度对比就是层次。
- **对用户安全**：用户在走路、说话，不要闪烁，不要需要盯着看的小字。
- **配额**：每次事件 ≤ 20,000 条指令、≤ 256 次界面调用；包 ≤ 32 KB；眼镜最多装 8 个应用。超配额会显示「应用出错」。
- **只在打开时运行**：关掉后不占电。

## 手机数据桥

眼镜不联网。应用在 `requests` 里逐条声明数据，眼镜只说「第几个请求 + ≤ 10 字节参数」，URL 永远来自 `app.json`。

```json
"permissions": ["network:api.example.com"],
"requests": [{ "name": "quote", "kind": "http_json",
  "url": "https://api.example.com/q?s={arg}", "fields": { "px": "price" } }]
```

```js
on open()    { request(quote, "AAPL"); }
on data(seq) {
  if (data("_err") != "") { text(px, "--"); return; }
  text(px, data("px"));
}
```

| `kind` | 返回 | 权限 |
|---|---|---|
| `http_json` | `fields` 映射的键（可写 `"method": "POST"`；URL 可用位置占位符，见在线文档[「让你的服务器拿到用户实时位置」](https://spare.cool/dev/docs)） | `network:<主机>`（用占位符再加 `location`） |
| `agent` | `fields` 映射的键（`voice` 请求另回 `tx`） | `agent`（`voice` 另需 `microphone`） |
| `dictate` | `tx` `st`（过程中 `st=rec`，结束 `st=done`，取消 `st=stopped`；见在线文档[「语音听写」](https://spare.cool/dev/docs)） | `microphone` |
| `location` | `lat` `lon` `city` `acc`（精度，米） `age`（定位是几秒前的） | `location` |
| `weather` | `temp` `text` `icon` | `location` |
| `time_sync` | `tz` | — |
| `notify_count` | `count` | `notifications` |
| `captions_subscribe` | `st`；之后推 `n` `cap` `tr`（见在线文档[「字幕订阅、字幕插件、原始音频」](https://spare.cool/dev/docs)） | `captions` |
| `caption_plugin` | `st` | `caption_plugin` + `network:<主机>` |
| `mic_raw` | `fields` 映射的键 + `st` `ms`；过程中推 `st` `vad` | `mic_raw` + `network:<主机>` |

失败时只回一个键 `_err`（`bad` / `kind` / `perm` / `auth` / `net`；`http_json` 另有 `http` = 服务器回了非 2xx、`big` = 回应超过 256 KB、`json` = 回应不是 JSON，`net` 只表示连不上 / 超时；`agent` 请求还有 `noagent`，听写还有 `empty` / `busy`，见在线文档[「语音听写」](https://spare.cool/dev/docs)）。`_err=http` 时还会多回一个键 `_code` = HTTP 状态码（十进制字符串，如 `404`、`500`），用它区分「数据不存在 / 已过期」（404）和「服务器出错」（5xx）；其他错误不带 `_code`。apps.spare.cool 配对码中转的数据在最后一次写入 7 天后过期，过期读取是 `_err=http`、`_code=404`。手机限频 ≤ 1 次/秒。离线时 `data()` 是上次的缓存，`connected()` 为假，记得显示「等待连接」。

### 接入用户自己的 Agent

用户可以在 Spare App「设置 › 开发者」接入自己的 AI Agent（协议：[spare.cool/io/agent](https://spare.cool/io/agent/)）。`agent` 请求发给**这个用户自己的** Agent，应用里不写地址，所以同一个应用谁装都能用，适合多 Agent 控制台、审批队列、家居控制器。需要 Spare App 2026-11-10 之后的版本（iOS 1233+、Android 1232+）。

```json
"permissions": ["agent", "microphone"],
"requests": [
  { "name": "list",    "kind": "agent", "path": "tasks", "fields": { "n": "n", "t0": "items.0.label", "s0": "items.0.status" } },
  { "name": "approve", "kind": "agent", "path": "tasks/{arg}/ok", "method": "POST", "fields": { "st": "status" } },
  { "name": "answer",  "kind": "agent", "path": "tasks/{arg}/answer", "method": "POST", "voice": true, "fields": { "st": "status" } }
]
```

- 地址是 `{用户的 Agent}/v1/spare/app/<path>`；`path` 是相对路径，只能用字母、数字、`- . _ ~ / ? = &` 和 `{arg}`，不能有 `..`、协议或主机。
- `method` 可以是 `GET` 或 `POST`；POST 请求体是 `{"app", "arg", "time"}`，`"voice": true` 的请求先听写，再把整句话放进 `text`。
- 一定要处理 `_err=noagent`（手机没接 Agent），提示用户去 Spare App 接入。
- Agent 还能推 `spare.data` 给装了这个应用的眼镜（开着就触发 `on data(0)`）；推送是尽力而为，打开时自己再读一次。
- 完整的「多 Agent 控制台」示例（眼镜应用 + 服务端）见 [spare.cool/io/agent](https://spare.cool/io/agent/#dashboard)。

### 语音听写（`dictate` 和 `"voice": true`）

用眼镜麦克风听用户说一段话，用户在 Spare App 里设的语音识别服务转成文字；音频不出手机，Agent 只收到文字。iOS 和安卓返回完全一样：

| 时机 | 序号 | 键 |
|---|---|---|
| 开始收音 | 0（推送） | `tx=""` `st=rec` |
| 说话过程中（约 0.3 秒一次，文字变了才推） | 0（推送） | `tx`=听到的话的最后 63 字节 `st=rec` |
| `dictate` 说完 | 请求的序号 | `tx`=最后 63 字节 `st=done` |
| `voice` 说完并且 Agent 回复了 | 请求的序号 | `fields` 映射的键 + `tx`（整句 POST 给 Agent 的 `text`，不截断） |
| 取消（`"stop"`、应用被关、眼镜断开） | 请求的序号 | `st=stopped`，没有 `tx`；`voice` 不会再发给 Agent |
| 失败 | 请求的序号 | 只有 `_err`：`empty` 没听到字 / `busy` 已有听写（包括眼镜笔记）或原始音频 `mic_raw` 在用麦/ `perm` 没声明 `microphone` / `kind` 手机版本不支持 / `bad` 参数不认识；`voice` 另有 Agent 的 `noagent` `auth` `net` |

- 参数：`""` 开始，`"end"` 马上结束并保留听到的话（`end` 这次请求也回 `tx` + `st=done`；没在听写回 `_err=empty`），`"stop"` 取消（回 `st=stopped`），别的值回 `_err=bad`。`end` / `stop` 不受 1 次/秒限频。
- 说完的判断：有字以后停顿约 1.5 秒，或从开始算 **最长 30 秒**；一结束手机立刻放开眼镜麦，之后的「嘿 Nova」唤醒和实时字幕照常。
- `voice` 的请求总是 POST；`fields` 里不要用 `tx` 这个键。
- 脚本里先看 `_err`，再看 `st`：`rec` 显示听到的字，`done` 显示结果，`stopped` 回到初始界面。

```c
on data(seq) {
  var err = data("_err");
  if (err == "empty") { text(hint, "没听清，再说一次"); return; }
  if (err != "")      { text(hint, "听写不可用：" + err); return; }
  if (data("st") == "rec")     { text(hint, data("tx")); return; }
  if (data("st") == "stopped") { text(hint, "已取消"); return; }
  text(hint, data("tx"));      // st=done
}
```

模拟器里测：`data 0 tx=写短一点 st=rec` 假装正在听写，`reply tx=写短一点 st=done` 假装说完，`reply _err=empty` / `reply _err=busy` / `reply st=stopped` 假装没听到、忙、取消。

### 字幕订阅、字幕插件、原始音频

三种请求把实时字幕和眼镜麦克风开放给应用，iOS 和安卓返回完全一样。上架时 `captions` 按 L3、`caption_plugin` 和 `mic_raw` 按 L4 审核（开发者实名 + 人工终审）。

| `kind` | 参数 | 回复 | 推送（序号 0） | 权限 |
|---|---|---|---|---|
| `captions_subscribe` | `""` 订阅 / `stop` 退订 | `st=on`（字幕在跑）/ `idle`（没在跑，开始后再推）/ `off` | 每句定稿 `n`（本场句号）`cap`（原文最后 63 字节）`tr`（译文，没有为空）；译文后到时同一个 `n` 再推一次 | `captions` |
| `caption_plugin` | `on` / `off` / `""` 查询 | `st=on` / `off` | — | `caption_plugin` + `network:<主机>` |
| `mic_raw` | `""` 开始 / `stop` 结束 | 结束：`fields` + `st=done` `ms`；`stop`：`st=stopped` | 开始 `st=rec vad=0`，之后 `vad=1` / `vad=0` | `mic_raw` + `network:<主机>` |

- **字幕订阅**只是副本：字幕先上眼镜，再推给你，不会拖慢字幕；只在你的应用开着时推，关了自动退订。
- **字幕插件**（`"op": "translate"` 或 `"correct"`，`url` 必须 https 且主机在 `network:` 里）：`on` 之后，字幕每句定稿翻译前先 POST 给你的地址
  `{"app", "mode", "text", "from", "to", "context"}`，你在 **300 毫秒** 内回 `{"text": "..."}`；`translate` 直接当译文，`correct` 当纠正后的原文再由内置翻译。
  超时、出错、空 `text` 一律用内置翻译。全手机只有一个插件（后设的覆盖），应用关了也一直生效，卸载自动取消。不翻译时不调。
- **原始音频**：只能在应用开着时开始，每次最长 **60 秒**，结束马上放开眼镜麦。手机每秒 POST 一块 16 kHz 单声道 16 位 PCM 到 `url`，
  请求头带 `X-Spare-Session`、`X-Spare-Seq`（从 0）、`X-Spare-Rate: 16000`，最后一块加 `X-Spare-Final: 1`；最后一块的 JSON 回应按 `fields` 取值回给眼镜。
  应用关了或断开立即停止、不再上传、不回眼镜。已有听写、眼镜笔记或另一个 `mic_raw` 在用麦克风回 `_err=busy`；反过来 `mic_raw` 在跑时，听写、`voice` 和眼镜笔记也都回 `busy`。
- 错误照常只有 `_err`：`perm`（没声明权限 / 主机不在 network / mic_raw 不在前台）、`kind`（手机版本不支持）、`bad`（参数、`op` 或 URL 不对）、`busy`、`net`。
- 说话检测 `vad` 先在 `on data(0)` 里读；以后固件会把它变成 `on vad` 事件。

模拟器里测：`data 0 n=0 cap=你好 tr=Hello` 假装字幕推来一句，`data 0 vad=1` 假装开始说话，`reply t=转写 st=done ms=3200` 假装原始音频结束。

## 新开放接口（runtime 4 / 5）

2026-12-03 起全部可用：眼镜固件 2.1.97、安卓 App 2.0.40、iPhone App 3.1.0（审核中）及以上。旧眼镜收到用了新接口的应用会提示「眼镜固件太旧」，不会装坏。编译器认识所有接口，写错会在构建时报出来。

### 版本：`min_api` 和 `has()`

| `min_api` | 带来什么 |
|---|---|
| 1–3 | 现有的应用、卡片、表盘、动态表盘 |
| 4 | 双击 / 长按接管、滑动、系统状态、保持亮屏、控制正在放的歌 |
| 5 | 画面升级：线 / 圆 / 弧 / 画布、列表 / 菜单 / 确认框、多页面和返回、文字溢出 |

不写 `min_api` 时编译器按你用到的写法自动定。脚本里可以用 `has("名字")` 问这副眼镜有没有某个能力（1 有 / 0 没有），没有就退回旧写法。

### 眼镜脚本：新事件和内建（`min_api` 4）

| 写法 | 说明 | 权限 |
|---|---|---|
| `on dblclick()` / `on longpress()` | 应用在前台时把表冠双击 / 长按交给应用；没写就照旧（双击是系统动作，长按退出）。**按住 3 秒永远能退出** | `keys` |
| `on swipe(dir)` | 手环滑动，`dir` 0 上 / 1 下 / 2 左 / 3 右；没写就照旧当表冠 | — |
| `on sys(name)` | 系统值变了：`screen` `dnd` `charging` `worn` `folded` `brightness` `volume` | — |
| `sys(name)` | 读系统值（整数；读不到 -1） | — |
| `has(name)` | 能力在不在：`runtime4`、`swipe`、`keys`、`dblclick`、`screen`、`media`、`sys.<名>` | — |
| `screen(mode, sec)` | `1` 保持亮屏 sec 秒（最多 3600）、`2` sec 秒后点亮一次（最多 86400）、`0` 释放；应用退出自动释放 | `screen` |
| `device(name)` | 这副眼镜是什么样：`screen_w` `screen_h` `runtime` `text_min` `text_max` `speaker` `camera` `imu` `compass` 等，大字号 `text_scale`、朗读模式 `read_aloud`；不认识 -1（`min_api` 5，卡片表盘也能用） | — |
| `media(cmd)` | 控制手机上正在放的歌：0 切换 / 1 播放 / 2 暂停 / 3 下一首 / 4 上一首；回 1 已交给眼镜 / 0 没有 | `media` |

卡片和表盘也能用 `sys` / `has`（只读）；它们没有按键事件，`screen()` 不起作用。

### 画面升级（`min_api` 5）

`ui` 里新增元素：`line`（`rising: true` 从左下画到右上）、`circle`、`arc`、`canvas`（形状 / 画布 `w × h ≤ 32768`）、`list`、`menu`、`confirm`（`items: ["甲", "乙"]`，每个包最多 4 个）；`text` 可写 `"overflow": "clip" | "dots" | "wrap" | "scroll"`。
事件 `on back(page)`（返回手势退一页）、`on select(v)`（`v = 元素号 << 8 | 行号`）。内建：`spring(el, kind, to)` 弹簧动画、`nav_push(page)` / `nav_pop()` 页面栈、`focus(el)`、`commit()`、`lines(el)`、`z(el, front)`、`items(el, row, text)`、`draw(el, op, a, b, c, d)`、`pen(el, level, width)`、`path(el, "x,y x,y")`、`sel(el, row)`、`overflow(el, mode)`。

### 语言增量（任何版本都能用）

`const N = 25;` 常量、`for (var i = 0; i < N; i += 1) { … }` 循环（`break` / `continue` 照常）、`a > b ? a : b` 三元、`%=`。只是写法更方便，编出来的包和以前一样。

### 新请求种类

失败时都只回一个 `_err`（`perm` 没权限、`bad` 参数不对、`busy`、`net` 等），`on data` 照常触发。

| `kind` | 能做什么 | 权限 |
|---|---|---|
| `card` / `card_clear` | 往眼镜发通知卡：`key`、`card: {title, big, icon, lines ≤ 3, buttons ≤ 3, pin, countdown_s, alert_at}`。上限按眼镜实际能显示的：`title` ≤ 47 字节、`big` ≤ 15 字节、每行 ≤ 63 字节、按钮 `label` ≤ 15 字节，超了构建报错（不会悄悄截掉）；`icon` 只能是 `info` `check` `clock` `pin` `flag` `car` `nav` `alert` `spark` `none`；`countdown_s` 1–86400 秒；`alert_at` 是 Unix 秒（一般用 `{arg}` 传），发送时必须在之后 1 秒到 24 小时内，到点弹出一次，超出范围被忽略。按钮被按时 `on data` 收到 `_card = "<key>:<按钮 id>"` | `cards` |
| `now_playing` / `media_control` | 读正在放的歌（`st title artist album pos dur src lyric lyric_next ctl`）/ 控制（参数 `play` `pause` `toggle` `next` `prev`） | `media` |
| `route_source` / `poi_layer` | 给导航提供路线 / 在地图上加地点（`url` 是你的服务器，可用 `{lat}` `{lon}` `{arg}`） | `navigation` + `network:<主机>` |
| `nav_state` | 订阅导航进度（`st mn md rd rt road mode src`） | `nav_state` |
| `captions_subscribe` | 订阅实时字幕（每句推 `n cap tr`） | `captions` |
| `caption_plugin` | 你的服务器做字幕翻译 / 纠错（`op: translate / correct`，300 毫秒内回） | `caption_plugin` + `network:<主机>` |
| `mic_raw` | 眼镜麦克风原始声音上传到你的服务器（16 kHz，每次 ≤ 60 秒，只在前台） | `mic_raw` + `network:<主机>` |
| `memo_read` | 读全天智记（`tool` 只能是 9 个只读工具之一，如 `get_memo_day`、`search_memo`） | `memo_read` |
| `memo_write` | 新增笔记 / 待办（`op: note / todo`；不能改、不能删已有内容） | `memo_write` |
| `ai` | 平台 AI 回一句话（`prompt` 可用 `{arg}`，`max_tokens` ≤ 2048） | `ai` |
| `say` / `audio_play` | 眼镜朗读 / 播放一段声音 | `audio` |
| `notifications` / `phone_notify` | 逐条读通知（用户逐个 App 勾选）/ 在手机上发通知 | `notifications_read` / `phone_notify` |
| `calendar` / `calendar_write` / `health` | 读写日历；读健康数据（`item: "steps"` 等） | `calendar` / `calendar_write` / `health:<项>` |
| `input` | 让用户在手机上打字：`prompt`（必填，可用 `{arg}`）、`mode` text / number、`choices`（≤ 8 个候选）、`only_choices`、`max_len` 1–63、`dictate`（有麦权限时给「用眼镜麦说」）；回 `tx` | — |
| `timeline` | 往眼镜时间线写条目：`entries: [{start（Unix 秒或 {arg}）, minutes, icon, done, title, sub}]`，或 `url` 由你的服务器回 `{"entries": […]}` | `timeline` |
| `phone` / `channel` | 交给手机后台逻辑 / 走三端数据通道 | — / `channel` |
| `ble_sensor` / `home_scene` | 标准蓝牙传感器（`op`：`heart_rate` `cadence` `power` `weight`）/ 智能家居场景 | `ble_sensor:<类型>` / `home_scene` |
| `gatt` | 经手机读写其他蓝牙设备：`service`（服务 UUID）、`char`（特征 UUID）、`op` `read` / `write` / `notify` / `unnotify`、`value`（十六进制）；不能是键盘鼠标、固件升级、门锁类服务 | `gatt:<服务 UUID>`（每个服务一条） |
| `sensor` / `clipboard` / `camera` / `photo` / `files` | 手机传感器（`op`：`activity` / `steps` 要 `motion`，`pressure` 要 `barometer`，`heading` 要 `compass`）/ 剪贴板（读每次手机确认）/ 拍照扫码 / 选照片 / 应用私有文件 | `motion` `barometer` `compass` / `clipboard` / `camera` / `photos` / `files` |
| `open_url` / `share` / `kv_set` / `live` | 在手机上打开链接 / 系统分享 / 写小组件数据 / 实时活动（后两个要清单有 `phone` 段） | `open_url` / `share` / — / — |
| `posture` | 佩戴姿势：回 `worn_min`（今天戴了几分钟）、`down_min`（低头几分钟）、`long_downs`（长时间低头几次）、`pitch`（当前低头角度，一位小数；没校准回 `none`）；没声明权限回 `_err=perm` | `posture` |
| `perm` | 查询（参数 `""`）或请求（参数 `ask`）`op` 写的权限，如 `{"kind": "perm", "op": "location"}`；回 `st` = `on` / `off` / `none` / `wait` | — |

### 新清单字段

- `secrets: [{"id": "token", "label": "API 令牌", "hosts": ["api.example.com"]}]`：用户在手机上填自己的密钥，存在手机钥匙串里；`http_json` 的 `headers` 写 `"Authorization": "Bearer {secret.token}"`，只发给声明的主机，日志打码。
- `phone`：`page`（包里的网页或 `https://apps.spare.cool/<应用>/…`；包里的网页放在子目录里，构建时整个目录单独下发给手机，不占眼镜空间）、`ui`（原生页面，可写 `"phone/ui.json"`，构建时读进包里）、`worker`（`{"src": "phone/worker.js", "timers": […]}` 手机后台逻辑，要 `phone_worker`）、`channel`（`{"topics": […], "cloud": true}`，要 `channel`）、`oauth`（`[{"provider": "github", "scopes": […]}]`，要 `oauth:<提供方>`，**只用于登录**）。手机端写法见 Spare App 开发文档。
- `lyrics_source: {"url": "https://<主机>/?t={title}&a={artist}", "timeout_ms": 3000}`：提供歌词。
- `prompter_source: {"name": "我的稿件"}`（权限 `prompter_source`）：给提词器供稿。
- `triggers`（权限 `triggers`，每个应用最多 8 个）：`{"id", "when", …, "request" 或 "do"}`。when：`arrive` / `leave` / `geofence`（`lat` `lon` `radius` 100–5000 米，要 `location`）、`time`（`at` "HH:MM"、`days` 1–7）、`calendar` / `calendar_before`（`before_min` 0–120）、`activity`（walking / running / cycling / driving / still）、`headphones` / `charging` / `worn`（`state` on / off）、`connect` / `disconnect` / `wake`。`do: "open"` 或不写 = 打开应用，写请求名 = 手机代办这个请求；触发不能开麦。
- `exported`：`true`（只能不带页打开）或页面名数组，对应深链 `spare://app/<id>/<页>?k=v`。
- `http_json` 的 `method` 可以是 GET / POST / PUT / DELETE；URL 主机写 `{user}`（`https://{user}/api/{arg}`）= 用户在手机上填自己的服务器，要权限 `network:user`。
- `tiles: [{"id", "label", "icon", "kind": "button" | "toggle"}]`（权限 `tiles`，每个应用最多 2 个，文字最多 12 字节）：控制中心快捷按钮，按下时 `on data` 收到 `_tile`。
- `notif_rules: [{"source", "title_contains", "text_contains", "action": "drop" | "rewrite" | "merge", "title", "text", "window"}]`（权限 `notif_rules`，4 级）：手机通知发到眼镜前按规则拦下、改写或合并，每个应用最多 8 条，不能无条件丢掉所有通知。
- `pack`：主题 `{"type": "theme", "levels": [满, 中, 暗, 淡, 分隔线]}`（不能太暗：满 ≥ 160…）、图标包 `{"type": "icons", "icons": {"music": "icons/music.png", …}}`（20×20 PNG）、字体包 `{"type": "font", "file": "x.ttf", "px": 96}`（只用来画时钟数字）、音效包 `{"type": "sound", "sounds": {"tap" | "success" | "fail" | "alert": "s/x.wav"}}`（手机播放，wav / caf / m4a / mp3 / ogg，每个 ≤ 1 MB）。
- `home_layout`：给用户的主页布局，一行一个元素（格式同主页设置），只能用 `clock` `date` `battery` `slot` `card` `line` 六种。
- `components` 里的 `{"kind": "native", "wasm": "native/x.wasm", "memory_pages": 16}`：原生模块（WebAssembly），**在手机上运行、眼镜只负责显示**；≤ 256 KB，只能用平台给的接口，4 级（开发者实名 + 人工终审）。
- `locales.<语言>.strings: {"原文": "译文"}`：界面文字翻译，手机按系统语言替换。
- 技能 intent 加 `"direct": true` 就是**语音直达**：用户说的整句话和说法对上就直接执行、回答，不经过 AI。每个应用最多 16 条说法；说法开头至少 2 个字的固定文字，不能以「打开、播放、导航、天气」等系统命令词开头。

### 权限五级

| 级 | 例子 | 审核 |
|---|---|---|
| 0 | 显示、按键、计时、存储、电量、时间、滑动 | 不用声明 |
| 1 | 通知卡 `cards`、手机页面、发手机通知、时间线、`photos` `share` `open_url` `files` | 声明即可，自动检查 |
| 2 | `network`、`location`、`keys`、`screen`、`media`、`navigation`、`nav_state`、`posture`、`audio`、`phone_worker`、`channel`、`oauth:<提供方>`、`triggers`、`tiles`、`prompter_source`、`motion` `barometer` `compass` `clipboard` | 用户授权一次；首次上架人工确认 |
| 3 | `mic_text`、`captions`、`memo_read`、`notifications_read`、`calendar`、`health:<项>`、`ai`、`ble_sensor:<类型>`、`home_scene`、`camera` | 每次权限变更人工终审；使用时有提示 |
| 4 | `memo_write`、`mic_raw`、`caption_plugin`、`gatt:<服务 UUID>`、`home_device`、`notif_rules`、`native` | 开发者实名 + 人工终审 |

### 开发工具

| 做什么 | 怎么做 |
|---|---|
| 改代码自动刷新 | 命令行 `spare dev --watch`：存盘就构建，通过后自动出现在 App「创意工坊 › 开发者」 |
| 看真眼镜画面、远程按键 | App「创意工坊 › 开发者」打开「调试通道」，AI 用 MCP `mirror_debug`（或 `spare mirror screen / click / tap x y`）。三击不开放，10 分钟不用自动关 |
| 私测链接 | MCP `create_test_link` / `spare testlink create`：朋友用 Spare App 打开链接就能装（默认 7 天、20 人，随时 `revoke_test_link` 作废） |
| 数据和崩溃 | MCP `get_app_stats`（安装、活跃、出错）和 `get_crashes`（按原因归并，带函数号和位置，用 `spac dump` 对照找到代码） |

