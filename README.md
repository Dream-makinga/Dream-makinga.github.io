<div align="center">

# 城市行记 · City Chronicle

**选好想去的地方，把它们排成一趟旅行。**

[打开城市行记](https://dream-makinga.github.io/) · [去南昌](https://dream-makinga.github.io/#/nanchang) · [逛大理古城](https://dream-makinga.github.io/#/dali/attraction/gucheng) · [反馈问题](https://github.com/Dream-makinga/Dream-makinga.github.io/issues)

![Vue 3](https://img.shields.io/badge/Vue-3-32785F?style=flat-square&logo=vuedotjs&logoColor=white)
![Vite 6](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS 3](https://img.shields.io/badge/Tailwind_CSS-3-087CA7?style=flat-square&logo=tailwindcss&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-1557E5?style=flat-square&logo=github)

| 城市 | 景点 | 地方美食 | 精选路线 |
|:---:|:---:|:---:|:---:|
| **40** 座 | **902** 处 | **259** 道 | **250** 条 |

</div>

[![城市行记首页，点击进入在线网站](docs/screenshots/home.png)](https://dream-makinga.github.io/)

## 从哪里开始

城市行记是一份可以自己排行程的中国城市旅行指南。用手机或电脑打开网站，无需注册，就能查景点、挑美食、找拍照机位，还可以把游览计划保存到日历。

**已经选好目的地？** 进入城市页，在「行程规划」里按天数和主题挑一条路线，展开查看每一站的时间、用餐安排和备选方案。

**有几个特别想去的地方？** 试试「自己排一条」。比如周末去北京，想逛故宫、登景山、傍晚去什刹海，可以这样安排。

1. 在北京页勾选故宫博物院、景山公园和什刹海。
2. 选择周六出发，设好出发时间、天数和游览节奏，勾选「安排午饭」。
3. 选择「自动顺路」或「按勾选顺序」，查看预计到达时间、停留时长和交通安排。留意因闭馆或时间不足而跳过的景点。
4. 在「住在哪儿」里选择「我勾的」，按预算和地铁步行距离比较住宿区域。确定计划后，可以复制行程或导出日历。

![行程规划中的每日时间线](docs/screenshots/timeline.png)

## 旅行工具

| 想了解什么 | 在哪里看 |
| --- | --- |
| 哪些景点适合带孩子去？ | **景点索引** · 按区域、类型、亲子、免费、预约等条件筛选，点开详情查看交通和游览路线。 |
| 当地有什么值得吃？ | **城市美食** · 按类别挑选，查看口味、人均价格、推荐区域和点单建议。 |
| 什么时候去拍照？ | **拍照打卡** · 按光线和主题选机位，了解构图、到达时间和人流情况。 |
| 一天能玩几站？ | **行程规划** · 选一条现成路线，或用 1～3 天的自排行程估算游览与通勤时间。 |
| 住哪里更方便？ | **住在哪儿** · 结合景点分布、房型、预算和通勤时间，用卡片或比价表比较住宿区域。 |

## 界面预览

<p align="center">
  <img src="docs/screenshots/mobile-home.png" width="31%" alt="手机端首页">
  <img src="docs/screenshots/mobile-city.png" width="31%" alt="手机端泉州攻略">
  <img src="docs/screenshots/mobile-plan.png" width="31%" alt="手机端自排行程">
</p>

<details>
<summary><strong>展开查看桌面版 · 城市、景点、美食与行程</strong></summary>

| 景德镇攻略 | 大理古城详情 |
| --- | --- |
| ![景德镇攻略](docs/screenshots/city.png) | ![大理古城详情](docs/screenshots/detail.png) |
| **瓷都小吃** | **精选路线** |
| ![瓷都小吃](docs/screenshots/food.png) | ![路线详情](docs/screenshots/route.png) |
| **自排行程** | **住宿区域推荐** |
| ![自排行程](docs/screenshots/planner.png) | ![住宿偏好与推荐](docs/screenshots/stay.png) |

</details>

## 🌏 城市列表

目前已收录中国 40 座城市，覆盖历史古都、现代都市、滨海城市、江南水乡、自然风光及特色文化目的地。

| 区域 | 已收录城市 | 数量 |
|---|---|:---:|
| 华北 | 北京、天津、平遥 | 3 |
| 东北 | 哈尔滨、大连、沈阳 | 3 |
| 华东 | 上海、杭州、南京、苏州、青岛、厦门、威海、泉州、景德镇、扬州、黄山、福州、宁波、济南、无锡、绍兴、南昌 | 17 |
| 华中 | 长沙、武汉、洛阳 | 3 |
| 华南 | 广州、深圳、桂林、三亚、潮州 | 5 |
| 西南 | 成都、重庆、昆明、大理 | 4 |
| 西北 | 西安、敦煌 | 2 |
| 港澳台 | 香港、澳门、台北 | 3 |
| **合计** | | **40** |

更多城市正在陆续加入。

---

## 本地运行

这个仓库存放的是 GitHub Pages 使用的静态网站。网页已经构建完成，无需安装 npm 依赖、配置数据库或启动后端服务。

安装 Git 和 Python 3 后，在终端执行以下命令。

```bash
git clone --depth 1 https://github.com/Dream-makinga/Dream-makinga.github.io.git
cd Dream-makinga.github.io
python3 -m http.server 8080 --bind 127.0.0.1
```

浏览器打开 [本地首页](http://127.0.0.1:8080/)，按 `Ctrl+C` 停止服务。Windows 用户也可以用 `py -3` 代替 `python3`。

也可以从 GitHub 下载 ZIP，解压后在包含 `index.html` 的目录中运行最后一条命令。请通过本地服务器访问，以便浏览器加载分拆的 JavaScript 模块。

## 仓库与部署

网站使用 Vue 3、Vue Router 4、Vite 6 和 Tailwind CSS 3 开发。当前仓库提供部署文件，Vue 源码和单文件离线版另行维护。

| 路径 | 用途 |
| --- | --- |
| [index.html](index.html) | 网页入口 |
| [assets/](assets/) | 构建后的脚本、样式和各城市数据模块 |
| [images/](images/) | 景点、美食及城市图片 |
| [docs/screenshots/](docs/screenshots/) | README 界面截图 |
| [.nojekyll](.nojekyll) | GitHub Pages 静态发布标记 |

部署到其他静态服务器时，将 `index.html`、`assets/` 和 `images/` 一起放在同一站点目录，保留原有层级。网站使用相对资源路径和 Hash 路由，可以直接分享城市页和景点详情页。

## 反馈与更正

如果发现景点闭馆时间有变、图片与地点不符，或行程规划出现异常，欢迎[提交 Issue](https://github.com/Dream-makinga/Dream-makinga.github.io/issues/new)。请附上城市、景点名称和页面链接。若是行程问题，写明出发星期、时间和所选景点，方便复现。

## 图片与旅行信息

景点和美食配图优先选用实拍照片，部分页面使用 AI 生成图片作为视觉补充。图片、字体等第三方资源的权利归各自权利人所有。相关署名请查看网站中的来源说明，转载前请核对各项素材的许可条件。

门票、营业时间、预约要求和住宿价格可能变化。行程中的交通与游览耗时为估算值，出发前请核对景区公告和当地交通信息。

---

<p align="center"><a href="https://dream-makinga.github.io/"><strong>打开城市行记，挑选下一站 →</strong></a></p>
