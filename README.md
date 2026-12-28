# Lay 作品集

双击 index.html 从序章开始，打开 QuantLab.html 直接进入量化研究，打开 Zetto.html 直接进入智能座舱。页面使用 Three.js 和 WebGL 2，字体、模型和纹理均已打包，推荐使用开启硬件加速的 Chrome 或 Safari 浏览。外部源码、原应用与 QuantLab 任意股票的在线行情读取需要联网。

## QuantLab AI

屏幕内可切换九种策略，拖动参数即时重算。选择“保留对照”后修改参数或策略，金色曲线保留先前的结果。切换区间会清空对照。点击放大图标进入大屏，Esc 收起。

- 顶栏可以搜索股票代码、中文名称或拼音首字母。默认和重置时显示 000001 平安银行。已打包的 21 只股票可以离线使用，输入其他六位代码后按回车会在线加载历史日线。切换股票保留策略和参数，并清除对照。
- 离线样本沿用原项目的 000001 前复权日线与沪深 300 基准。在线股票优先使用东方财富公开历史行情接口的前复权日线，接口暂时无响应时自动回退到腾讯公开前复权日线，并同时加载沪深 300 基准，按共同交易日对齐。浏览器需要联网，两个接口都不可用时会保留当前结果并显示错误提示。
- 净值、回撤、买卖点、交易、报告按所选策略计算。参数分析页固定为双均线组合，点选其一可载入参数。
- 下载按钮导出逐日资产、成交标记及参数 CSV。行情读取只发生在选择新代码时，策略和回测计算在本地完成，不包含交易下单能力。
- display.js 构建 3D 工作站。quant.js、quant.css 和 quant-engine.js 分别负责大屏、排版与回测，tickers.json 提供代码搜索目录。

## 智能座舱

进入第四章后，中控屏可以直接操作。进入第五章后，镜头沿同一条飞行轨迹抵达“人在商湖”，可以打开校园搭子产品演示。右上角的放大图标将当前产品放到画面中央，按 Esc 收起。

1. 在导航里切换时间优先、少红绿灯和避开拥堵，添加万象城作为途经点。地图上的播放键可模拟一段约 45 秒的行程。
2. 向副驾说“我有点累”，查看推荐的长途陪伴模式。切换到模式后点启用。
3. 在监测里切换状态，检查报告的安全评分和建议，导出本次行程的文本报告。
4. 在试点页为这次试驾评分。刷新后恢复初始数据。

演示选用原型的杭州市民中心至杭州东站路线。地图是离线绘制的示意图，副驾回复基于本地预设，里程、耗时、监测与评分均为模拟数据。未接入定位、摄像头、在线模型或真实车辆，评价不会提交。

## 内容

滚轮、上下滑动、方向键、底部进度条均可切换五个场景。拖动可改变观看角度，点击加号、展品或交互演示打开项目。按 Esc 返回。声音默认关闭。

本版收录四个真实仓库，并保留到 GitHub 的直达链接。

- [ai-quant-system](https://github.com/Lay052199/ai-quant-system) 提供 QuantLab AI 的 Streamlit/FastAPI 入口、回测导出和仓库内图像素材。
- [option-wall-workflow](https://github.com/Lay052199/option-wall-workflow) 提供 Bloomberg Agent 的期权链校验、gamma analysis 与 max pain 流程。Bloomberg 终端接入需要本地 blpapi 环境。
- [zetto-smart-cockpit-ai](https://github.com/Lay052199/zetto-smart-cockpit-ai) 提供智能座舱的前端原型与本地代理入口。
- [campus-buddy](https://github.com/Lay052199/campus-buddy) 提供校园搭子 uni-app 原型，包含校园服务首页、百事分类、结构化发帖、消息回执与个人服务记录。

站内演示根据真实仓库的入口和数据结构重新制作。QuantLab 按仓库策略和本地样本重新计算曲线。Bloomberg Agent、座舱与校园搭子使用 mock/dev 数据，不会连接 Bloomberg 终端、行情源、车辆传感器或真实校园账号。

## 修改

在 Node.js 22 或更高版本下运行 `npm ci` 和 `npm run build`，在 outputs 中生成 index.html、QuantLab.html 和 Zetto.html 三个独立网页。可将任一份放到静态站点根目录，支持子目录。直接编辑生成文件会在下次打包时被覆盖。

- layout.html 与 styles.css 控制界面与响应式布局。
- main.js 的 projects、chapters 定义项目文案、地址及章节。
- demos.js 与 demos.css 定义 Bloomberg Agent 的模拟体验。zetto.js、zetto.css 和 route-art.js 实现座舱中控和导航。
- world.js 管理相机、轨迹、灯光。sky.js、objects.js、bloomberg.js、cockpit.js、campus.js 描述场景内容。
- sound.js 管理 Web Audio 环境音。

## 素材

- [Astronaut by Poly](https://github.com/google/model-viewer/blob/master/packages/modelviewer.dev/examples/list.html)，[CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)，由 Google model-viewer 提供。展示中更改了模型比例、姿态、光照及材质参数。
- [月面贴图](https://science.nasa.gov/svs/cgi-moon-kit/) 来自 NASA Scientific Visualization Studio，NASA / GSFC / Arizona State University，采用自定义光照。
- Three.js、Lucide 及三款字体的许可证随 HTML 分发。
- 视觉和镜头组织参考 [Yogi Suria 的作品集](https://ysuriadesign.co/)，本项目自行实现。
