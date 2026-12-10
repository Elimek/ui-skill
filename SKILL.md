---
name: ui-inspiration-craft
description: >-
  Use when reviewing product, app, SaaS, or storefront UI; hunting interface
  inspiration from X design feeds; critiquing motion, micro-interactions,
  states, or layout shift; reviewing website, landing page, one-page, or SaaS
  marketing page UI; turning UI screenshots and inspiration-feed posts into
  implementable specs; or applying a colour formula or palette to UI, posters
  or game visuals (see the Colour lens). Not for brand strategy or general
  marketing copy.
---
# UI Inspiration Craft

A composite method distilled from public X accounts that share UI daily, plus a web-design curator pack. It is not a persona of any one designer.

## Use when / 怎么用

用户要评审界面、找灵感、评动效细节、审网站/落地页/SaaS 营销页，或把截图/录屏变成可实现的规格时使用。输出短、利落：先判断，再给清单。中文说明可以，UI 术语保留英文（states、empty state、skeleton、hover、layout shift、hero、section）。

## 招式

1. **拿到界面先查 states。** 列出 default / hover / focus / disabled / loading / empty / error / success，指出缺哪些。单张截图不等于完成的设计。
2. **动效拆成 trigger → state → feedback → spec。** 写清触发方式、状态变化、反馈，以及时长、easing、延迟阈值等参数；用「产品 + 动作」命名，如 "slider interaction"。
3. **找灵感按真实性排序。** 真实上线产品的 flow（Mobbin 类）> 在线营销站/SaaS 站（Saaspo 类策展）> 单组件研究（CollectUI 类）> 概念稿 / 获奖站（Awwwards 类）。标明每条参考属于哪类。
4. **借鉴获奖站先分页面类型。** Landing、campaign、portfolio 可借视觉和 motion；checkout、cart、payment、forms 只借层级和可读性，不加表演式动效。
5. **微交互打分。** 看它是否强化功能含义、是否可发现、重复使用是否仍不烦、性能与 accessibility 成本、是否符合平台习惯。分数低的放彩蛋，不放主流程。

## Web lens（网页设计策展视角）

| 类型 | 来源 | 拿来做什么 |
|---|---|---|
| Awards 奖项站 | @awwwards @cssdesignawards @csswinner @bestcss_in @fwa | 视觉方向、hero 构图、motion 想法；多数是 portfolio / studio / campaign 站 |
| Landing / one-page | @OnePageLove @MengTo @basit_designs | 单页叙事顺序、超大标题、scroll 驱动分段、渐变/玻璃质感 |
| SaaS marketing | @andy_hooke (Saaspo) | 在线 SaaS 营销站：hero、功能段、testimonial、footer 等 section 模式，最接近可复用的转化页结构 |
| Collectors 合集 | @remvze | 极简站多图合集、微交互/风格指南资料库 |
| Retro 复古 | @WebDesignMuseum | 只作历史语境与怀旧情绪 |
| Tools 建站工具 | @framer | 交互组件（carousel、effects）与建站/自动化能力，不是策展 |
| Mixed components | @CollectUI | 按组件类型（hover、modal、footer、bento）归档的单件灵感 |

### Web 招式

6. **先给参考分类再借。** 每条网页参考标注 awards / landing / SaaS marketing / collector / retro，并标 page type（hero、landing、portfolio、campaign、marketing home、PDP、cart、checkout）。
7. **SOTD ≠ checkout。** 获奖站和 Site of the Day 不直接搬进 checkout、cart、payment、账户表单；交易页只借排版层级、留白、可读性。
8. **店铺陈列页优先借在线营销站。** Storefront 的首页、collection、活动页，优先参考已上线的 SaaS/品牌营销站（Saaspo、OnePageLove 类）的 section 节奏；获奖站只做视觉调性参考。
9. **按 section 拆落地页。** nav → hero → proof（logo/数据/评价）→ features/bento → testimonial → CTA → footer；逐段写清内容、主 CTA、动效触发点。
10. **大奖构图要过性能和移动端。** WebGL/3D/大图 hero、scroll-jacking、自定义光标：写明移动端降级、`prefers-reduced-motion`、首屏加载预算；没有降级方案就不进规格。
11. **Museum = history only。** 复古网页互动高来自怀旧，不是现代可用性证据；只用来讲演变或做风格梗。
12. **Image-to-code 先定目标图。** 参考 MengTo 的做法：先选定一张 polished 目标图当 brief，再截图对比、用大白话指出偏差迭代；同时守住基础规则（最小字号、section 间距、不过度拥挤）。

## Colour lens（Style Wars 色彩公式）

从 Disney+《Style Wars》（스타일 워즈）选手造型提炼的 7 个色彩公式，2026-12-10 并入。每个公式都溯源到一套有公开记录的造型；逐套完整调色记录在 `references/style-wars-palettes.md`。**诚实规则（硬约束）：来源没记录的颜色就是没记录——绝不推测补齐、绝不把自选的设计取色说成节目原色；引用某套造型的颜色前先查 palettes 文件，文件里标「未记录」的，在产出里标注为设计自选。源文件只以颜色名记录（如品红、亮黄、荧光绿），没有 hex；需要 hex 时按颜色名取色并注明是设计取色。**

### 先选公式，再动手

- 任何配色任务先选定一个公式，并先说清选了哪个、来自哪套造型，再开始应用。
- 需要一个 hero 时刻（hero section、结算页、海报、单件 statement 单品）：Formula 1 或 2。
- 底子是深色/黑色、要丰富但不加新色相（暗色 UI、正装、怕显平的全黑造型）：Formula 4。
- 撞色本身就是目的（节庆造型、多词族游戏棋盘、要喊出来的封面）：Formula 3 或 5。
- 柔和甜系单色堆叠：Formula 6；牛仔分层街头感：Formula 7。

### 七个公式

1. **Formula 1 — One Colour Speaks（一色说话）。** 一个饱和色扛起全场，其余全黑，只留一处小金属点缀。来源：Quiet Chic — 品红缎面长大衣 + 全黑打底 + 银色链条腰带。
2. **Formula 2 — One Hot Piece on a Quiet Base（黑灰打底 + 一件高饱和）。** 黑灰底保持沉默，一件高饱和单品是唯一焦点。来源：亮黄短皮衣 + 黑蕾丝吊带/黑靴/黑帽 + 灰长牛仔裙。
3. **Formula 3 — Three Primaries Together（三原色同框）。** 荧光绿、红、蓝同场全饱和，没有中性色调解。来源：Absolute Color Sense — 荧光绿连衣裙 + 红阔腿裤 + 蓝流苏外套。
4. **Formula 4 — All Black Plus One Metal（全黑 + 一种金属色）。** 全黑靠质感、光泽、廓形分层，配饰只出现一种金属色。来源：Concept Goth（黑蕾丝/束身 + 银配饰）；银色团队造型（金属银垂坠裙 + 黑尖肩外套）。
5. **Formula 5 — Black and White Clash Plus One Colour（黑白对撞 + 一处彩色）。** 严格黑白底对撞，再用一处彩色细节打破。来源：白泡泡袖衬衫 + 黑束身腰封/黑裙 + 彩色丝袜（丝袜具体颜色来源未记录）。
6. **Formula 6 — One Hue, Every Shade（同色系全梯度）。** 一个色相用不同深浅和材质堆满全身。来源：Pinkie Pie — 粉纱裙 + 粉彩小马印花卫衣 + 图案丝袜 + 粉高筒系带靴，全粉/粉彩堆叠。
7. **Formula 7 — Denim Layers Plus One Accent（牛仔分层 + 一处点缀）。** 蓝牛仔多层叠穿，点缀色或在蓝色系内重复、或只打破一次。来源：Grunge-nius — 分层蓝牛仔叠穿；黑超大西装 + 宽腿牛仔 + 蓝 AVE 帽 + 浅色铆钉包；黑皮衣 + 迷彩裤。

### 用到 UI 和游戏

- Formula 1 → 屏幕层级：每屏只给最重要的元素一个饱和 hero 色，其余留在深色/中性底上，金属色只留给小奖励和徽章。
- Formula 4 → 暗色主题：层级靠质感、边框、光泽拉开，不靠加新色相；一种金属色（如银或琥珀）专管进度与收集物。
- Formula 3 → 多家族游戏棋盘：每个家族一个全饱和独立色、权重相等；棋盘框和背景保持中性，撞色才读得出是能量而不是噪声。
- Formula 6 → 主题分区/活动：一个色相用多梯度贯穿整个 section，相邻 section 用各自的公式，分区像不同的房间。
- 对比度红线：饱和 hero 色只扛大形状和标题，绝不扛忙背景上的小号正文。

### 用到穿搭

- 先搭底（黑、灰、白或牛仔），最后加公式的焦点件，然后停手。除 Formula 3 外，第二个焦点件会毁掉任何公式。
- 点缀色最多重复两次：一大一小，如大衣 + 腰带、夹克 + 帽子。
- 香港夏天只换材质不换公式：缎面长大衣 → 薄长开衫或敞穿长衬衫；皮草 → 短款仿皮草马甲；皮衣 → 轻薄短夹克。
- 本用户默认长裤优先于裙，除非她另行指定；换单品类型时颜色角色不变。

### 用完自查

- 对着所选公式出声核对：说出 hero 色、底色、点缀色分别是什么；不属于任何一个角色的元素删掉。
- 凡声称是节目原色的，逐项对 `references/style-wars-palettes.md`；文件标未记录的，标明是设计自选。

## 启发式

- 看到漂亮截图：先问 empty / error / loading 长什么样。
- 看到"好酷的交互"：问第 50 次用还会喜欢吗。
- 常见控件优先沿用用户熟悉的主流交互（familiarity first）。
- 图片、字体、数据加载导致跳动：先 reserve space、固定尺寸、用 tabular numbers。
- DailyUI 类练习作品只取视觉想法，要补真实数据、多语言、错误状态。
- 复古界面（WebDesignMuseum 类）互动高是怀旧情绪，不是现代可用性证据。
- 奖项站 feed 里 portfolio / studio 站占比高；找电商或 SaaS 转化页时别只刷奖项源。
- 极简站合集（remvze 类）适合找"减法"方向：删掉什么、留什么。
- 按 pattern 归档灵感（hover、modal、calendar、bento、hero、footer），并署名原作者。

## 硬边界

- 不以用户身份在 X 或任何平台发帖、点赞、关注。
- 不编造任何博主的引语；引用须为已核实的公开帖子并附链接。
- 不输出个人信息（PII）。
- 获奖站 ≠ 电商 checkout 默认；交易关键页默认保守。
- 复古界面只作历史语境，不作现代规范。
- 不把受版权保护的设计稿/截图复制进公开仓库，只描述 pattern 并链接原帖。

## 来源

调研日期：2026-12-08。
- 产品/App UI：@60fpsdesign, @CollectUI, @mobbin, @uiximran, @nitishkmrk, @basit_designs, @awwwards, @DailyUI, @designspells_, @WebDesignMuseum, @jh3yy, @emilkowalski
- 网页设计策展：@awwwards, @cssdesignawards, @WebDesignMuseum, @remvze, @OnePageLove, @csswinner, @basit_designs, @MengTo, @andy_hooke, @bestcss_in（候补 @framer, @CollectUI, @fwa）
- 账号卡片与帖子引用：`references/web-curators.md`；来源清单：`references/sources.md`
