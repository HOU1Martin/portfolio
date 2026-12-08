# DESIGN.md — Martin Hou 个人网站（多视图单文件 SPA · 英文为主）

> AI 可读的设计系统规范。本文件约束单文件 `index.html`（3504 行）的视觉与交互，所有数值精确、与现有网页一致，可直接被 Cursor / Claude Code / Google Stitch 等代理消费。
> 本文件已于 2026-12-03 依据 `index.html` 现状**完整对齐重写**：view 清单、组件、配色、字体、动效、页脚、文案均取自实际代码。
> 色调气质参考：`Apple`（留白克制）+ `Airbnb`（人文暖调），不复制其品牌 / Logo / 文案；交互骨架仅借 `portfolio-itom` 的「卡片 → 详情」思路。
> 用户硬约束：纯静态单文件 HTML（style+script 内联，GSAP 为唯一外链 JS）、移动端严禁横向滚动、内容只来自简历 / 确认补充、无科技感、禁套话、英文为主（仅一级标题保留中文）。

---

## 0. 当前架构速览（相对旧版的重要变更）

- **名称**：全站使用 **Martin Hou**（不出现「侯尚哲」）。
- **语言**：正文全英文为主；仅一级标题（作品 / 项目 / 经历 / 获奖 / 联系 / 我的书桌）、About 定位语与少量作品中文名保留中文。
- **定位主线**：**a versatile maker across architecture, design, and product**（横跨建筑 / 设计 / 产品的复合型人才）。**当前版本已重新引入 AI 表达**：About 末行含 "A deep user of AI tools, an explorer of vibe coding, and a quick adopter of new things."，Hero kicker 含 "Architecture · Design · AI"，项目页含 World Bank + AI 辅助分析。
- **架构**：**多视图（view）单文件 SPA**，共 **20 个 view**；每个 `<section class="view" id="view-X">` 为 `position:fixed; inset:0` 全屏层，内部 `overflow-y:auto` 独立竖滚，`go()` 切换。
- **首页三重结构**：Hero（气泡卡 + 视频 + 滚动带）→ About（方形头像 + 逐字浮现自述）→ Features「我的书桌」（**3-D 舞台**：320vh 跑道 + sticky 舞台 + 真实透视桌面，滚动时相机沿桌面推进，5 张散物卡按深度错峰从灭点飞来；4 个配件同理）。首页是唯一不使用 `.reveal` 的视图。
- **页脚**：**全局唯一一份** `#siteFooter`，初始位于 `<body>` 开头（`display:none`），由 `mountFooter(view)` 在切换视图时 `appendChild` 到当前 view 末尾并设为 `display:block`；白色磨砂玻璃 + 香槟金文字。
- **作品交互**：作品页含**地图交互**（world.svg + 11 pin）+ 两个**自动滚动 GridMotion 轮播**（精选作品 / 竞赛作品）；点击卡片跳独立项目视图 `work-1…5` / `comp-1…9`。
- **转场**：curtain 覆盖（.42s cubic-bezier(.7,0,.2,1)）→ 切换 active + scrollTop=0 + mountFooter + revealFirstScreen → curtain 揭开；.87s 复位。
- **内容更新**：项目页含 World Bank 江西生态产业园（节能率标注为 *estimated* over 30%）；竞赛作品含「遇见 · A Boundless Encounter」(Shanghai · Paris)。

---

## 1. Visual Theme & Atmosphere

- **设计哲学**：以「纸」为底，让建筑作品与文字像被装裱在素笺上。专业但不冷峻，文艺但不轻飘；用留白与衬线建立典雅气质，用克制的陶土赭点睛。
- **视觉基调**：温暖人文、典雅克制、编辑式作品集；非科技感、无霓虹。
- **核心视觉特征**：`纸白底` · `墨色文字` · `衬线标题` · `微阴影` · `大量留白`。
- **首页特例**：首页 `#view-home` 通过 `--paper:#FFFFFF; --terra:#555` 做单色化覆盖（见第 2 节），顶部 chrome 在首页也去暖色（`body.home-active nav .nav-links button::after{background:var(--ink)}`），保持整体黑白灰；Hero 气泡卡与 Features 桌面散物是首页的质感重点。
- **光影与质感**：扁平 + 极轻投影；质感靠纸张底色、发丝描边、SVG `feTurbulence` 噪点纹理（`.noise-overlay` / `.bg-noise`）与多层接触阴影（书桌物件）体现。
- **动效语言**：curtain 翻页转场、渐入（reveal）、逐字浮现（charfade）、气泡吐泡、物件可拖拽 + 3D 倾斜跟随、滚动文字带；尊重 `prefers-reduced-motion`（关 curtain / 动画 / 显示所有 reveal）。

---

## 2. Color Palette & Roles（与 index.html `:root` 精确对齐）

```css
:root{
  --paper:#FFFFFF;
  --paper-2:#F2ECE1;
  --ink:#2A2622;
  --ink-soft:#5C554C;
  --muted:#9A9082;
  --terra:#A65A3A;
  --line:rgba(42,38,34,.12);
  --line-2:rgba(42,38,34,.07);
  --serif:'Cormorant Garamond',Georgia,'Noto Serif SC',serif;
  --serif-cn:'Noto Serif SC',serif;
  --serif-2:'Instrument Serif',Georgia,'Noto Serif SC',serif;
  --sans:'Noto Sans SC',-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;
  --ease:cubic-bezier(.6,.02,.15,1);
}
```

| 角色 | HEX / 值 | CSS 变量 | 使用场景 |
|---|---|---|---|
| 纸白底 | `#FFFFFF` | `--paper` | 页面背景、view 背景 |
| 表面抬升 | `#F2ECE1` | `--paper-2` | 卡片 / rail / curtain / honors 块背景 |
| 墨色正文 | `#2A2622` | `--ink` | 主标题与正文、按钮描边 |
| 柔和墨 | `#5C554C` | `--ink-soft` | 次级文字、说明、图注 |
| 弱灰 | `#9A9082` | `--muted` | 三级文字、年份、标签、caption、sec-sub |
| 陶土赭（点缀） | `#A65A3A` | `--terra` | 链接 / 活跃标记 / eyebrow / 强调 |
| 发丝描边 | `rgba(42,38,34,.12)` | `--line` | 卡片 / 分区细线 |
| 发丝描边 2 | `rgba(42,38,34,.07)` | `--line-2` | 内部极细分隔线 |
| 缓动 | `cubic-bezier(.6,.02,.15,1)` | `--ease` | 全局过渡 |
| 金色（works 数字 / 页脚） | `#C9A24B` / `#C4A66C` | — | `.num-gold` 数字描边；页脚香槟金文字 |

- **首页单色覆盖**：`#view-home{ --paper:#FFFFFF; --terra:#555; }`，首页网格线改为 `rgba(0,0,0,.18)`、脉冲动画 `sqPulseG`。
- **语义色**：本站不使用成功 / 警告 / 错误语义色；以陶土赭为主交互色。
- **使用纪律**：陶土赭用量克制，仅用于可点击元素与关键标记；不得出现大色块背景。

---

## 3. Typography Rules（与 index.html 实际加载字体对齐）

- **Font Family（Google Fonts 已加载，`<link>` 引入）**
  - 衬线（拉丁标题）：`'Cormorant Garamond', Georgia, 'Noto Serif SC', serif` → `--serif`
  - 衬线（中文标题）：`'Noto Serif SC', serif` → `--serif-cn`
  - 衬线（斜体强调，About 角色）：`'Instrument Serif', Georgia, 'Noto Serif SC', serif` → `--serif-2`
  - 黑体正文：`'Noto Sans SC', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` → `--sans`
  - 加载规格：`Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400` · `Instrument+Serif:ital@0;1` · `Noto+Serif+SC:wght@500;600` · `Noto+Sans+SC:wght@300;400;500`
- **Type Scale（来自实现）**

| 级别 | 字号 | 字重 | 行高 | 字距 | 字体 | 用途 |
|---|---|---|---|---|---|---|
| Hero 卡片文案 tag | `clamp(12px,1.45vw,20px)` | 300 | 1.5 | 0 | `--serif` italic | 首页 hero 简介 |
| Hero kicker | `clamp(11px,1.1vw,13px)` | 600 | — | 3px | `--sans` uppercase | Architecture · Design · AI |
| Hero 中文副标 | `clamp(13px,1.4vw,17px)` | 500 | — | 1px | `--sans` | 设计实践者 / 空间策划 / 需求产品 |
| 区块标题（中文一级） | `clamp(30px,6vw,48px)` | 600 | 1.2 | 4px | `--serif-cn` | 作品 / 经历 / 获奖 / 联系 |
| 地图标题 | `clamp(24px,4vw,34px)` | 600 | — | 1px | `--serif` | Where the work lives / 精选作品 |
| 项目标题 | `clamp(30px,5vw,46px)` | 600 | 1.1 | 0 | `--serif` | pd-title |
| About 姓名 | 由 `.about-name` 控制 | 600 | — | .5px | `--serif` | Martin Hou |
| About 角色 | `clamp(16px,2vw,22px)` | 400 italic | 1.4 | — | `--serif-2` | 一个多面手 / a versatile maker |
| About 定位语 | `15px` | — | — | 3px | `--serif-cn` | 设计实践-空间策划-需求产品 |
| About 自述行 | 中 `clamp(13.5px,1.5vw,16.5px)` / 英 `clamp(11px,1.15vw,12.5px)` | — | 1.78 / 1.62 | .3px | `--serif-cn` + `--serif` italic | `.about-line`（`.al-zh` 逐字 charfade） |
| 区块副题 | `17px` | 400 italic | — | 0 | `--serif` | sec-sub |
| 正文 | `14.5–16px` | 300/400 | 1.75–1.85 | 0 | `--sans` | exp / pd-lead / works-intro |
| 说明 / 列表 | `13–14px` | 300/400 | 1.6–1.7 | 0 | `--sans` | c-desc / awards td |
| Caption / 年份 | `11–13px` | 400/500 | 1.4–1.5 | 1–4px | `--sans` | fig p / yr / prize |
| eyebrow（大写标签） | `11px` | 500 | — | 4px | `--sans` uppercase | 陶土赭 |
| works 金色数字 | `3em`（相对于 15px 正文） | 800 | .8 | 0 | `--serif` | `.num-gold`，色 `#C9A24B` + 描边 |

- **设计哲学**：标题用细衬线立典雅，正文 14.5–16px 保证可读与呼吸感；层级靠**字号与字重**区分而非颜色。

---

## 4. Component Stylings（与 index.html 一致，含结构片段）

```css
/* ============ NAV（固定顶栏，视图切换而非锚点） ============ */
nav{ position:fixed; top:0; left:0; right:0; z-index:70;
  display:flex; align-items:center; justify-content:space-between;
  padding:18px clamp(20px,5vw,64px);
  background:rgba(250,247,241,.82); backdrop-filter:blur(10px);
  border-bottom:1px solid var(--line-2); }
.brand{ font-family:var(--serif); font-size:22px; letter-spacing:.5px; font-weight:600; }
.brand small{ font-family:var(--sans); font-size:11px; letter-spacing:2px; color:var(--muted); display:block; font-weight:300; margin-top:-2px; }
.nav-links{ display:flex; gap:clamp(14px,3vw,38px); align-items:center; }
.nav-links button{ font-family:var(--serif-cn); font-size:16px; color:var(--ink-soft);
  position:relative; padding:4px 2px; letter-spacing:2px; transition:color .3s; }
.nav-links button::after{ content:""; position:absolute; left:0; right:100%; bottom:-2px; height:1px;
  background:var(--terra); transition:right .35s var(--ease); }
.nav-links button:hover,.nav-links button.active{ color:var(--ink); }
.nav-links button:hover::after,.nav-links button.active::after{ right:0; }
body.home-active nav .nav-links button::after{ background:var(--ink); }

/* ============ VIEW（多视图容器：fixed 全屏，内部竖滚） ============ */
.view{ position:fixed; inset:0; top:0; overflow-y:auto; overflow-x:hidden;
  padding:96px clamp(20px,5vw,64px) 104px;
  opacity:0; visibility:hidden; transform:translateY(14px);
  transition:opacity .5s var(--ease), transform .5s var(--ease), visibility .5s;
  -webkit-overflow-scrolling:touch; }
.view.active{ opacity:1; visibility:visible; transform:none; }
.wrap{ max-width:1080px; margin:0 auto; }
.reveal{ opacity:0; transform:translateY(30px);
  transition:opacity .9s var(--ease), transform .9s var(--ease); }
.reveal.is-visible{ opacity:1; transform:none; }
.sec-title{ font-family:var(--serif-cn); font-size:clamp(30px,6vw,48px); font-weight:600; letter-spacing:4px; margin-bottom:6px; }
.sec-sub{ font-family:var(--serif); font-style:italic; font-size:17px; color:var(--muted); margin-bottom:48px; }
.eyebrow{ font-size:11px; letter-spacing:4px; color:var(--terra); text-transform:uppercase; margin-bottom:14px; }

/* ============ HOME / HERO ============ */
#view-home{ padding:96px 0 0; display:none; background:var(--paper); flex-direction:column; align-items:center; justify-content:flex-start; }
#view-home.active{ display:flex; flex-direction:column; align-items:center; }
.home-squares{ position:absolute; inset:0; z-index:0; pointer-events:none; background:var(--paper);
  display:grid; grid-template-columns:repeat(auto-fill,46px); grid-auto-rows:46px; }
.home-squares span{ width:46px; height:46px; border:1px solid rgba(166,90,58,.30); border-radius:3px;
  box-shadow:0 1px 2px rgba(0,0,0,.06), inset 0 0 0 1px rgba(255,255,255,.55);
  animation:sqPulse 5.5s ease-in-out infinite; }                 /* pulsing grid */
.home-squares-glow{ position:absolute; width:360px; height:360px; border-radius:50%; transform:translate(-50%,-50%);
  background:radial-gradient(circle, rgba(166,90,58,.12), rgba(166,90,58,0) 70%); pointer-events:none; z-index:0; mix-blend-mode:multiply; }
.home-stage{ position:relative; z-index:1; width:min(100vw,calc((100vh - 110px)*16/9));
  height:min(calc(100vw*9/16),calc(100vh - 110px)); display:grid; grid-template-columns:1fr 1fr; grid-template-rows:100%; overflow:hidden; }
.home-text-pane{ position:relative; display:flex; align-items:center; justify-content:center;
  padding:clamp(20px,3.2vw,56px); z-index:2; }
.home-card{ width:100%; max-width:760px; position:relative; z-index:1; overflow:visible; cursor:pointer;
  transform-origin:center; border-radius:26px;
  background:radial-gradient(130% 110% at 30% 0%, rgba(255,255,255,.85), rgba(255,255,255,.45) 42%, rgba(255,255,255,.6) 100%);
  backdrop-filter:blur(18px) saturate(160%);
  box-shadow:0 14px 44px rgba(42,38,34,.10), inset 0 1px 1px rgba(255,255,255,.7);
  transition:transform .55s cubic-bezier(.34,1.56,.64,1), border-radius .35s, box-shadow .35s; }
.home-card::after{ content:""; position:absolute; left:8%; top:7%; width:46%; height:30%; border-radius:50%;
  background:radial-gradient(circle at 35% 35%, rgba(255,255,255,.85), rgba(255,255,255,0) 70%); pointer-events:none; z-index:2; }
.home-card > *{ position:relative; z-index:3; }
.home-card.squish{ transform:scale(.945); border-radius:46px; box-shadow:0 6px 22px rgba(42,38,34,.10), inset 0 2px 8px rgba(42,38,34,.06); }
.pop-bubble{ position:absolute; z-index:5; pointer-events:none; border-radius:50%;
  background:radial-gradient(circle at 35% 30%, rgba(255,255,255,.95), rgba(201,162,75,.55) 55%, rgba(166,90,58,.28) 100%);
  animation:bubbleFloat var(--dur,1.6s) cubic-bezier(.3,.7,.4,1) forwards; }
.poke-hint{ position:absolute; right:16px; bottom:14px; z-index:6; display:inline-flex; align-items:center; gap:7px;
  font-family:var(--sans); font-size:12px; letter-spacing:1px; color:var(--ink-soft);
  background:rgba(255,255,255,.7); border:1px solid var(--line); padding:5px 11px; border-radius:30px;
  transition:opacity .5s, transform .5s; animation:hintBob 2.4s ease-in-out infinite; pointer-events:none; }
.poke-hint.gone{ opacity:0; transform:translateY(8px); animation:none; }
.home-video-square{ position:absolute; height:58%; aspect-ratio:2/3; left:50%; top:50%; transform:translate(-50%,-80%);
  overflow:hidden; background:var(--paper);
  -webkit-mask-image:linear-gradient(to right,transparent 0,#000 12%,#000 88%,transparent 100%),
                     linear-gradient(to bottom,transparent 0,#000 12%,#000 88%,transparent 100%);
  -webkit-mask-composite:source-in; mask-composite:intersect; }
.home-video-square::after{ content:""; position:absolute; inset:0; z-index:2; pointer-events:none;
  background:radial-gradient(120% 120% at 30% 0%, rgba(201,162,75,.16), rgba(166,90,58,.10) 60%, transparent 100%);
  mix-blend-mode:soft-light; }
.home-bg{ display:block; position:absolute; inset:0; width:100%; height:100%; object-fit:cover; object-position:center;
  background:transparent; pointer-events:none;
  filter:saturate(1.05) contrast(1.02) sepia(.14) brightness(1.02); }
.sv-band{ position:absolute; top:52%; z-index:1; pointer-events:none; height:56px;
  left:calc(50% - 50vw); right:calc(50% - 50vw); }   /* full-bleed: reaches both page edges regardless of the 16:9 stage width */
.sv-band--2{ top:calc(52% + 62px); }
.sv-item{ font-size:2.35rem; font-weight:bold; color:#BFA184; opacity:.80; }   /* quiet texture, never competes with the card */
.sv-item--alt{ font-size:1.7rem; font-style:italic; color:#C4A88D; opacity:.58; }

/* ============ HOME / ABOUT ============ */
.home-about{ position:relative; z-index:1; width:100%; padding:120px clamp(20px,5vw,64px); }
.about-inner{ max-width:1080px; margin:0 auto; display:grid; grid-template-columns:0.9fr 1.1fr; gap:clamp(30px,6vw,80px); align-items:center; }
.about-avatar{ width:100%; aspect-ratio:1/1; border-radius:0; background-size:cover; background-position:center 6%; }
.about-name{ font-family:var(--serif); font-weight:600; letter-spacing:.5px; }
.about-role{ font-family:var(--serif-2); font-style:italic; font-weight:400; font-size:clamp(16px,2vw,22px); line-height:1.4; }
.about-cn{ font-family:var(--serif-cn); font-size:15px; letter-spacing:3px; }
.about-line{ display:block; margin:0 0 16px; font-family:var(--serif); }
.about-line .al-zh{ display:block; font-family:var(--serif-cn); font-size:clamp(13.5px,1.5vw,16.5px); line-height:1.78; letter-spacing:.3px; }
.about-line .al-en{ display:block; font-family:var(--serif); font-style:italic; font-size:clamp(11px,1.15vw,12.5px); color:var(--muted); margin-top:4px; }
.about-line .ch{ opacity:.12; transition:opacity .2s linear; }            /* char-fade: per-character brightening on scroll */

/* ============ HOME / FEATURES「我的书桌」 ============ */
/* 舞台模型：跑道 + sticky 舞台 + 一块真正的 3-D 桌面
   .feat-desk  320vh 的跑道；滚过它 = 相机沿桌面向前推进（reduce 动效时退化为 100vh）
   .desk-stage sticky 舞台，独占视口；perspective:1200px / perspective-origin:50% 30%
   .desk-floor 桌面平面：3600×1700，transform-origin:50% 0，rotateX(59deg)
               板缝靠真实透视自然收敛到灭点（不是渐变模拟），远端用 mask 融进背景
   .desk-grain 横向板缝层：随滚动 translate3d(0,(p*2500)%268,0)，268px 是图案周期，循环无缝
   .desk-scene preserve-3d 组：与 .desk-floor 读同一组相机变量，两者永远同一投影
   .desk-plane 构图平面 min(1100px,92vw) × min(760px,74vh)，--dk/--dy 由 fit() 实测写入
   .desk-hud   position:fixed 覆盖层，放在 .desk-stage 之外（3-D 上下文里会被桌面压住） */
.feat-head{ max-width:1080px; margin:0 auto 26px; }
.feat-desk{ position:relative; z-index:1; align-self:stretch; height:320vh;
  margin-left:calc(-1 * clamp(20px,5vw,64px)); margin-right:calc(-1 * clamp(20px,5vw,64px)); }
@media (prefers-reduced-motion:reduce){ .feat-desk{ height:100vh; } }   /* 不动就没有跑道 */
.desk-stage{ position:sticky; top:-96px; height:100vh; overflow:hidden;
  perspective:1200px; perspective-origin:50% 30%; }
  /* top:-96px 抵消 .view 的 96px 上内边距，让舞台贴齐视口顶边；用 top:0 会让整块
     舞台下沉 96px，最前卡片与底部按钮都会被折页切掉 */
.desk-stage::before{ /* 窗光：两团暖色 radial（20% 36% / 84% 32%）+ 底部纸底 linear */ }
.desk-stage::after{ /* 全局噪点 var(--grain)，soft-light .15，z-index:4，pointer-events:none */ }
.desk-floor{ position:absolute; left:50%; top:30%; width:3600px; margin-left:-1800px; height:1700px;
  transform-origin:50% 0; overflow:hidden; pointer-events:none;
  transform:translate3d(0,var(--py,0px),var(--cam,0px)) rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg)) rotateX(59deg);
  background: 板缝(90deg 每 430px) + 两组不成整数比的木纹(90deg) + 远暗近亮 linear(0deg);
  -webkit-mask-image / mask-image: linear-gradient(180deg, transparent 0, .34 5%, .82 13%, #000 22%); }
.desk-grain{ position:absolute; left:-2%; right:-2%; top:-100%; height:300%; will-change:transform;
  background: 横向板缝(0deg, 周期 268px) + 高光细线(0deg, 周期 268px); }
.desk-plane{ position:absolute; left:50%; top:50%; width:min(1100px,92vw); height:min(760px,74vh);
  transform:translate(-50%,-50%) translateY(var(--dy,0px)) scale(var(--dk,1)); transform-style:preserve-3d; }
.desk-item{ position:absolute; opacity:var(--o,1); will-change:transform,opacity;
  transform:translate3d(0,var(--fy,0px),var(--z,0px)) rotate(var(--r,0deg)); cursor:grab; }
/* 深度即层序：preserve-3d 上下文里 z-index 排序失效，前后关系一律由 --z 决定
   di-1 海报 20px（前左）· di-2 文件夹 -80px（中层）· di-3 黑胶 -45px（前右）
   di-4 拍立得 50px（最前）· di-5 书签 -20px（前左） */
.desk-item .feat-card{ transition:box-shadow .35s }   /* 入场交给飞入动画，不再用 IntersectionObserver */
.desk-acc{ position:absolute; transform:translate3d(0,0,var(--z,0px)) rotate(var(--r,0deg)); }
  /* 4 个配件（aria-hidden，纯视觉）：acc-pen --z:-120px / acc-tape 20px / acc-clips -60px / acc-coffee */
/* 5 张散物卡：obj-poster（A3 海报+胶带+卷角）/ obj-folder（牛皮文件夹+回形针）/ obj-vinyl（黑胶唱片）
   / obj-polaroid（拍立得）/ obj-bookmark（书签+流苏），均含中英双语文案，可拖拽、可键盘微调 */
.desk-hud{ position:fixed; inset:0; z-index:6; pointer-events:none;
  opacity:0; visibility:hidden; transition:opacity .28s linear; }
.desk-hud.on{ opacity:1; visibility:visible; }
.desk-tidy{ position:absolute; right:18px; bottom:18px; pointer-events:auto; /* 整理桌面胶囊 */ }
.desk-hint{ position:absolute; left:50%; bottom:26px; transform:translateX(-50%);
  opacity:var(--ho,1); /* 「向下滚动，走近书桌」；随 p 在 0~12% 区间淡出 */ }
/* 滚动驱动（initDesk3D，单个 rAF 里改 CSS 变量，不碰布局属性）
   p = clamp01(-deskRect.top / (deskH - stageH))   实时推导，不缓存偏移（切视图/改尺寸都不会失效）
   --cam -70 → 0、--py 54 → 0                     相机缓慢推进，永不越过近平面
   物件按 rank 错峰：_s = -0.16 + rank*0.12，区间 0.42，t = smoothstep(clamp01((p-_s)/0.42))
   --z：静止值 ← -1450 - rank*190 · --fy：66 → 0 · --o：.10 → 1
   fit()：剥离滚动变量 → 量物件包裹盒 → k = min(1, avail/h, (w-48)/w) → 写 --dk/--dy
   鼠标视差：--rx ±1.7deg / --ry ±2.3deg 写在 stage 上，两个图层共享同一相机 */

/* ============ WORKS（地图 + 双轮播） ============ */
.works-intro{ margin:0 0 14px; max-width:660px; font-size:15px; line-height:1.5; color:var(--ink-soft); }
.works-intro--en{ margin-top:4px; font-size:13px; line-height:1.6; color:var(--muted); font-style:italic; }
.num-gold{ display:inline-block; vertical-align:middle; font-family:var(--serif); font-weight:800;
  font-size:3em; line-height:.8; color:#C9A24B; -webkit-text-stroke:1.5px #A87C2E;
  text-shadow:0 1px 2px rgba(168,124,46,.25); margin:0 .12em; }     /* 中文段数字突出；英文段数字为普通文本 */
.map-block{ margin-top:104px; padding-top:64px; border-top:1px solid var(--line-2); }
.cnmap{ position:relative; width:100%; height:clamp(340px,54vh,480px); border-radius:8px; overflow:hidden;
  background:var(--paper); cursor:grab; touch-action:none; user-select:none; }
.cnmap-stage{ position:absolute; inset:0; overflow:hidden; mask:linear-gradient(to right,transparent 0,#000 8%,#000 92%,transparent 100%); }
.cnmap-inner{ position:absolute; left:50%; top:50%; width:1950px; height:975px; transform:translate(-50%,-50%) scale(1); transform-origin:center; will-change:transform; }
.cnmap-img{ position:absolute; inset:0; width:100%; height:100%; object-fit:cover; pointer-events:none; } /* assets/map/world.svg */
.map-pin{ position:absolute; transform:translate(-50%,-50%); padding:11px; background:none; border:none; cursor:pointer; z-index:2; }
.pin-dot{ width:8px; height:8px; border-radius:50%; background:var(--terra); border:1.5px solid var(--paper); box-shadow:0 0 0 1.5px rgba(166,90,58,.28),0 2px 6px rgba(0,0,0,.32);
  transition:transform .34s var(--ease), box-shadow .34s var(--ease); }   /* 默认小点，避免相邻城市重叠 */
.map-pin:hover,.map-pin:focus-visible,.map-pin.active{ z-index:9; }       /* 悬浮的标记浮到最上层 */
.map-pin:hover .pin-dot,.map-pin.active .pin-dot{ transform:scale(2.1); } /* 悬浮放大、移开缩回 */
.pin-pulse{ display:none; animation:pinPulse 1.9s ease-out infinite; }    /* 仅悬浮/选中时出现 */
.map-card{ position:fixed; top:50%; left:50%; transform:translate(-50%,-46%) scale(.96); width:min(420px,90vw);
  max-height:78vh; background:var(--paper); border:1px solid var(--line); border-radius:10px;
  box-shadow:0 30px 80px rgba(42,38,34,.28); z-index:66; }              /* clicked pin → project card */
.grid-motion{ position:relative; }                                     /* auto-scroll + drag carousel, GSAP spotlight, duplicate set for seamless loop */

/* ============ PROJECT DETAIL（独立视图 work-1…5 / comp-1…5） ============ */
.back{ font-family:var(--serif-cn); font-size:15px; color:var(--ink-soft); letter-spacing:2px;
  display:inline-flex; align-items:center; gap:8px; margin-bottom:30px; }
.back::before{ content:"←"; font-size:18px; }
.pd-hero{ display:grid; grid-template-columns:1.1fr .9fr; gap:40px; align-items:center; margin-bottom:46px; }
.pd-hero .ph-img{ border-radius:6px; overflow:hidden; border:1px solid var(--line-2); aspect-ratio:4/3; }
.pd-kicker{ font-size:11px; letter-spacing:3px; color:var(--terra); text-transform:uppercase; margin-bottom:12px; }
.pd-title{ font-family:var(--serif); font-size:clamp(30px,5vw,46px); font-weight:600; line-height:1.1; margin-bottom:10px; }
.pd-meta{ font-size:13px; color:var(--muted); margin-bottom:20px; }
.pd-lead{ font-size:16px; line-height:1.85; color:var(--ink-soft); }
.pd-figs{ display:grid; grid-template-columns:repeat(2,1fr); gap:18px; margin-top:14px; }  /* 正文图片全宽纵向堆叠见下方说明 */
.pd-stats{ display:flex; flex-wrap:wrap; gap:26px; margin:34px 0 8px; padding:22px 0; border-top:1px solid var(--line); border-bottom:1px solid var(--line); }
.pd-stats b{ display:block; font-family:var(--serif); font-size:24px; font-weight:600; color:var(--ink); }
/* 注：用户明确要求——详情页正文图片（封面除外）一律全宽纵向 stacked，禁止并排；.pd-figs 在内容排版时按单列全宽处理。 */

/* ============ EXPERIENCE / PROJECTS ============ */
.exp-group{ margin-bottom:44px; }
.exp-group h3{ font-family:var(--serif); font-size:22px; font-weight:600; color:var(--terra);
  margin-bottom:18px; display:flex; align-items:center; gap:12px; }
.exp-group h3::before{ content:""; width:26px; height:1px; background:var(--terra); }
.exp-item{ display:grid; grid-template-columns:120px 1fr; gap:20px; padding:16px 0; border-bottom:1px solid var(--line-2); }
.exp-item .yr{ font-family:var(--serif); font-size:16px; color:var(--muted); font-weight:500; }
.exp-item .txt{ font-size:14.5px; line-height:1.75; color:var(--ink-soft); }
.exp-item .txt b{ color:var(--ink); font-weight:500; }

/* 项目条目缩略图带（只做展示，不追求可读，故压得很小） */
.pj-strip{ display:flex; flex-wrap:wrap; align-items:flex-end; gap:7px; margin-top:13px; }
.pj-strip img{ height:82px; width:auto; border-radius:3px; border:1px solid var(--line-2);
  box-shadow:0 2px 7px rgba(20,20,30,.07); transition:transform .32s var(--ease); }
.pj-strip img:hover{ transform:translateY(-3px) scale(1.03); }
@media (max-width:720px){ .pj-strip img{ height:58px; } }

/* ============ AWARDS ============ */
.awards-table{ width:100%; border-collapse:collapse; margin-bottom:18px; }
.awards-table tr{ border-bottom:1px solid var(--line-2); }
.awards-table td{ padding:15px 8px; font-size:14.5px; line-height:1.6; vertical-align:top; }
.awards-table td.yr{ font-family:var(--serif); font-size:17px; color:var(--terra); width:64px; font-weight:600; }
.awards-table td.name{ color:var(--ink); }
.awards-table td.prize{ color:var(--muted); text-align:right; white-space:nowrap; font-size:13px; }
.honors{ margin:40px 0 56px; padding:26px; background:var(--paper-2); border:1px solid var(--line-2); border-radius:6px; }
.honors li{ list-style:none; font-size:13.5px; color:var(--ink-soft); position:relative; padding-left:16px; }
.honors li::before{ content:""; position:absolute; left:0; top:9px; width:5px; height:5px; border-radius:50%; background:var(--terra); }
.works-timeline .tl-track{ position:relative; }
.tl-item{ position:relative; display:grid; grid-template-columns:92px 1fr; gap:28px; padding:0 0 36px; }
.tl-year{ font-family:var(--serif); font-size:22px; color:var(--terra); font-weight:600; text-align:right; }
.tl-name{ font-family:var(--serif-cn); font-size:18px; font-weight:600; }
.tl-sub{ font-family:var(--serif); font-style:italic; font-size:14px; color:var(--muted); margin-bottom:10px; }
/* 缩略图：等高不等宽，完整图版不裁切（14 件作品 / 40 图版，年份升序） */
.tl-boards{ display:flex; flex-wrap:wrap; gap:8px; align-items:flex-start; }
.tl-fig img{ height:62px; width:auto; display:block; }        /* 移动端 50px */
.tl-fig figcaption{ font-size:8px; padding:3px 5px 4px; }      /* cap-en 7px, block */
.tl-year em{ display:block; font-size:11.5px; font-style:italic; font-weight:400; color:var(--muted); margin-top:2px; } /* 跨年：2019 + –2020 */
.tl-name a{ color:inherit; border-bottom:1px solid transparent; transition:color .25s,border-color .25s; }              /* 名称即详情页入口 */
.tl-name a:hover{ color:var(--terra); border-bottom-color:rgba(166,90,58,.3); }
.tl-item.tl-hit{ background-color:rgba(166,90,58,.075); box-shadow:inset 3px 0 0 rgba(166,90,58,.45); }                 /* 跳转落点提示，2.4s 褪去 */

/* 跳转：作品页竞赛卡 → go('awards') → 620ms 后落位（超过 curtain 420ms 与 revealFirstScreen 的 rAF）。
   落点用 offsetTop 链累加（getBoundingClientRect 会被 .reveal 的 translateY 带偏），再 y-100 让开 78px 导航。
   .tl-fig 不在 REVEAL_SEL 里：40 张缩略图逐个渐显曾与 revealFirstScreen 抢时序，整批停在 opacity:0。 */

/* ============ CONTACT ============ */
#view-contact .wrap{ text-align:center; padding-top:6vh; }
.contact-lede{ font-family:var(--serif); font-style:italic; font-size:clamp(20px,4vw,28px); color:var(--ink-soft); max-width:560px; margin:0 auto 44px; }
.contact-row a{ border:1px solid var(--ink); border-radius:30px; padding:14px 32px; font-size:15px;
  letter-spacing:1px; transition:.35s var(--ease); display:inline-flex; align-items:center; gap:10px; }
.contact-row a:hover{ background:var(--ink); color:var(--paper); }

/* ============ FOOTER（全局唯一，白色磨砂 + 香槟金） ============ */
.site-footer{ display:none; width:100%; max-width:1080px; margin:80px auto 0; padding:0 clamp(20px,5vw,64px); }
.footer-card{ width:100%; border-radius:16px; padding:20px clamp(20px,5vw,48px); color:rgba(196,166,108,.85);
  background:rgba(255,255,255,.18); backdrop-filter:blur(20px) saturate(180%);
  box-shadow:0 4px 24px rgba(0,0,0,.06), inset 0 1px 0 rgba(255,255,255,.5);
  border-top:1px solid rgba(196,166,108,.2); }
.footer-grid{ display:grid; grid-template-columns:1fr; gap:32px; margin-bottom:24px; }
.link-col h4{ font-size:12px; text-transform:uppercase; letter-spacing:.15em; color:#C4A66C; font-weight:500; margin:0 0 12px; opacity:.8; }
.link-col a{ font-size:13px; color:rgba(196,166,108,.7); transition:color .3s; }
.footer-credit{ font-size:10px; text-transform:uppercase; letter-spacing:.2em; opacity:.5; color:#C4A66C; }
.footer-social a{ opacity:.7; color:#C4A66C; }
/* mountFooter(view) 将 #siteFooter appendChild 到当前 view 末尾并设 display:block */

/* ============ CURTAIN（翻页 / 重叠覆盖转场） ============ */
#curtain{ position:fixed; inset:0; z-index:90; background:var(--paper-2);
  transform:translateX(-100%); pointer-events:none; display:flex; align-items:center; justify-content:center; }
#curtain .mark{ font-family:var(--serif); font-size:30px; letter-spacing:3px; color:var(--terra); opacity:0; transition:opacity .3s; }
#curtain.cover{ transform:translateX(0); }      /* 覆盖 */
#curtain.cover .mark{ opacity:1; }
#curtain.reveal{ transform:translateX(100%); }   /* 揭开 */
#curtain.light{ background:var(--paper); }
```

---

## 5. Layout Principles（多视图版）

- **架构模型**：全局为**多视图（view）单文件 SPA**。每个 `<section class="view" id="view-X">` 是 `position:fixed; inset:0` 的全屏层，内部 `overflow-y:auto` 独立竖滚。顶层用 `.active` 控制显隐（opacity / visibility / transform），**不做整页长滚动**。
- **视图清单（20 个）**：`home` / `works` / `work-1` … `work-5`（项目详情）/ `comp-1` … `comp-9`（竞赛详情）/ `experience` / `projects` / `awards` / `contact`。
- **导航（6 项）**：`home` / `works`（作品）/ `projects`（项目）/ `experience`（经历）/ `awards`（获奖）/ `contact`（联系）。品牌按钮 `data-view="home"`。
- **导航即换视图**：顶栏与所有 `[data-view]` 按钮调用 `go(v)` 切换视图（**非锚点下滑**）。`go()` 流程：curtain `.cover`（420ms）→ 移除所有 active、给目标 view 加 active 并 `scrollTop=0`、`mountFooter`、`revealFirstScreen`、按需 `initMap()/animateGrid()/scheduleHomeVideo()`、setNav → curtain `.reveal` → 870ms 复位 `busy=false`。
- **首页结构**：`#view-home` 用 `display:flex` 纵向排列 Hero（`.home-stage` 16:9 舞台）→ About → Features；宽度特殊（padding 由各子区块自管），与其他 view 的 `.wrap` 1080px 容器不同。
- **Spacing System**：基数 8px；序列 4 / 8 / 16 / 24 / 32 / 48 / 64 / 96。普通 view 内边距 `96px clamp(20px,5vw,64px) 104px`（桌面）。
- **Grid System**：内容容器 `.wrap` 最大宽 `1080px` 居中。`.pd-hero` 桌面 `1.1fr .9fr`、移动 `1fr`；`.pd-figs` 桌面 2 列、移动 1 列（正文图按用户要求实际以全宽纵向堆叠为准）；`.exp-item` 桌面 `120px 1fr`、移动 `84px 1fr`；footer `.footer-grid` 桌面 12 列（品牌 4 / 链接 8，链接内 3 列）。
- **留白哲学**：信息密度低，每屏只讲一件事；标题与正文间留 24–32px；宁空毋挤。

---

## 6. Depth & Elevation

- **Shadow System（实现中实际使用的）**
  ```css
  /* 头像 / 卡片 hover */
  --shadow-avatar: 0 12px 40px rgba(42,38,34,.12);
  --shadow-card-hover: 0 22px 50px rgba(42,38,34,.14);
  /* Hero 气泡卡 */
  box-shadow: 0 14px 44px rgba(42,38,34,.10), inset 0 1px 1px rgba(255,255,255,.7);
  /* 书桌物件：多层接触阴影（约 4 层，随 hover/拖拽加深） */
  /* 地图卡片 */
  box-shadow: 0 30px 80px rgba(42,38,34,.28);
  /* 页脚 */
  box-shadow: 0 4px 24px rgba(0,0,0,.06), inset 0 1px 0 rgba(255,255,255,.5);
  ```
- **Surface Layers**：`bg(#FFFFFF) → paper-2(#F2ECE1，卡片/rail/onors/curtain) → 卡片 hover 抬升 → 地图卡片 / curtain 覆盖层`。
- **Z-index Scale**：nav 70 · 滚动带 1 · hero 卡 3 · 气泡 5 · poke-hint 6 · 书桌 HUD（fixed，独立于 3-D 舞台）6 · map-lead 64 · map-card 66 · nav 70 · curtain 90。**书桌物件不再用 z-index**：在 `preserve-3d` 上下文里它不生效，层序一律由 `--z` 深度变量决定。
- **Backdrop Effects**：顶栏 `blur(10px)`；Hero 卡 `blur(18px) saturate(160%)`；页脚 `blur(20px) saturate(180%)`；地图工具条 `blur(14px)`、pin 标签 `blur(4px)`；curtain 用纯色（可选 `.light`）。

---

## 7. Do's and Don'ts

**Do's**
1. 用衬线标题 + 大量留白建立典雅气质；陶土赭只用于可点击元素与关键标记。
2. 作品图统一 4:3 裁切，圆角 4–6px，保持素净；竞赛图 / 时间线展板用完整图、不裁剪。
3. 动效仅渐入 / 微抬起 / 逐字浮现 / curtain 翻页 / 气泡 / 拖拽 3D，并尊重 `prefers-reduced-motion`。
4. 移动端单列；轮播横向滑动用内部 `overflow-x:auto` / transform，**页面本身** `overflow-x:hidden`。
5. 文案有温度、有内涵，字数克制、层级分明；英文为主，仅一级标题中文。
6. 内容只采用简历 / 确认过的真实信息；数字与年份与 `index.html` 一致。
7. 视图切换走 `go()` + curtain；任何新 view 必须加入 `.view` 集合并提供 `data-view` 入口，footer 会被 `mountFooter` 自动挂载。
8. 首页非卡片图片一律全宽纵向堆叠、不并排（用户明确要求）。
9. 作品 / 竞赛**详情页**正文图全宽纵向堆叠；**项目页**（`view-projects`）条目下的附图例外——用 `.pj-strip` 小尺寸胶片带（高 82px、宽度自适应、底部对齐、可换行），仅作展示，不要求可读。

**Don'ts**
1. 不用霓虹、冷调渐变、科技感光效。
2. 不放大段文字、不堆砌标签；不用「欢迎来到我的网站」等套话。
3. 不出现超宽固定宽度元素导致页面横向滚动；不在 `.view` 上用 `overflow-x:auto` 撑破。
4. 不复制 `portfolio-itom` 的品牌 / Logo / 文案 / 专有素材。
5. 不编造经历、数字或奖项；竞赛图与奖项不强绑单图单奖。
6. 不在公开页出现：手机号、城市（太原）、生日、政治面貌、求职语（到岗 / 实习时长 / 求职意向）、「9 个月盈亏平衡」。
7. 不把 `#siteFooter` 写成多个副本 / 不用 `position:fixed` 让它浮于内容之上——它是单一 DOM，随当前 view 走到底部。

---

## 8. Responsive Behavior

- **Breakpoints**：`mobile ≤ 760px` 为主断点（`@media(max-width:760px)`）；footer 用 `min-width:768px` 升格为多列。
- **Touch Targets**：导航 / 按钮 / 地图工具 ≥ 32–42px；卡片可点区域充足。
- **折叠策略**：
  - `.pd-hero` 桌面 `1.1fr .9fr` → 移动 `1fr`（单列堆叠）。
  - `.pd-figs` 桌面 2 列 → 移动 1 列。
  - `.exp-item` 桌面 `120px 1fr` → 移动 `84px 1fr`（gap 12px）。
  - `.awards-table td.prize` 桌面右对齐不换行 → 移动 `display:block; text-align:left; white-space:normal`。
  - `.brand small`（PORTFOLIO）移动端隐藏；导航字号降到 14px、字距 1px、gap 14px。
  - `.footer-grid` 移动单列 → 桌面 12 列；`.footer-links` 移动单列 → 桌面 3 列。
  - `.about-inner` 移动单列（头像 `max-width:200px`）。
  - `.feat-desk` 移动整段降级：`height:auto`、`.desk-stage` 去 sticky / 去 perspective / `overflow:visible`、`.desk-plane` 变 `display:flex; flex-direction:column; gap:26px` 的纵向列表，卡片 `left/top:auto!important` 且恢复完整不透明度；`.desk-floor` 退成一张平铺木色底（`inset:0`、去 mask），`.desk-acc / .desk-grain / .desk-hud`（整理按钮 + 滚动提示）全部 `display:none`。
  - `.map-card` 移动 `width:92vw`；`.mc-img` flex-basis 80px。
- **Font Scaling**：区块标题 `clamp(30px,6vw,48px)`；About 行 `clamp(18px,2.4vw,26px)`；正文保持 14.5–16px，用 `clamp()` 平滑过渡。
- **防横向滚动**：`html,body{overflow-x:hidden}`；`.view{overflow-x:hidden}`；`*,*::before,*::after{box-sizing:border-box}`；`img{max-width:100%}`；仅 GridMotion / rail 内部可横滑。

---

## 9. Agent Prompt Guide

**Quick Reference**
- 调性：纸白 `#FFFFFF`（paper-2 `#F2ECE1`）/ 墨色 `#2A2622` / 陶土赭 `#A65A3A` 点缀；Cormorant Garamond + Instrument Serif + Noto Serif SC + Noto Sans SC；大量留白、无科技感。
- 名称：**Martin Hou**；语言：英文为主，一级标题（作品 / 项目 / 经历 / 获奖 / 联系 / 我的书桌）中文。
- 结构（多视图 20 个）：`home` → `works`（地图 + 双轮播）→ `work-1…5`（精选项目详情）/ `comp-1…9`（竞赛详情）→ `experience` → `projects` → `awards` → `contact`。导航切换视图。
- 转场：curtain cover/reveal（.42s + .87s 复位）；reveal 首屏级联 + 滚动兜底（不用 IntersectionObserver）。
- 页脚：全局唯一 `#siteFooter`，`mountFooter()` 挂到当前 view 底部；白色磨砂 + 香槟金。
- 硬约束：单文件 HTML（style+script 内联）、移动端无页面横向滚动、真实内容、禁套话、不引入框架 / 构建工具（GSAP 为唯一外链脚本）。
- 图片保护：`img` 默认 `pointer-events:none` + `-webkit-user-drag:none` + `-webkit-touch-callout:none` + `user-select:none`（右键 / 长按 / 拖拽命中容器而非图片）；`.pj-strip img` 保留 `pointer-events:auto` 以维持上浮动效，由 `contextmenu` / `dragstart` 拦截；右键落在图片上弹 `.guard-tip` 版权提示，非图片区域保持浏览器默认菜单。**注意：仅能挡住右键、长按、拖拽，开发者工具与截屏无法阻止。**
- 图片水印：`content:'MARTIN HOU'` 伪元素压右下角（`right:9px;bottom:8px`，7.5px / letter-spacing 1.6px，白字 `.9` + 深底 `.3` + blur(1px)）。`.sel-img` / `.ph-img` / `.gm-cell` 容器即图片框，直接用 `::after`；`.pd-figs` 为 flex 纵向堆叠、图片是直接子元素，由 JS 包一层 `.wm-box` 提供定位盒（`display:block`，实测包后 img 与 wrapper 尺寸完全一致、排版零位移）。缩略图（`.tl-fig` 123px / `.pj-strip` 62–171px）与地图不加。水印属渲染层，截屏会一起截入；只有直接访问原始图片 URL 能绕过。

**Component Prompts（可直接复制）**
1. `基于 DESIGN.md 生成 #view-home 三区块：Hero（16:9 stage 左气泡卡+右视频+双滚动带）、About（方形头像+逐字 charfade 自述）、Features「我的书桌」（5 散物卡+4 配件，可拖拽+3D 倾斜）。`
2. `写 Hero 气泡卡：点击 squish（scale .945 + 圆角 46px）并在点击处喷 7–11 颗上浮 pop-bubble；角落 poke-hint 点 3 次后淡出移除；prefers-reduced-motion 关闭。`
3. `写 #view-works：中英简介（中文数字 .num-gold 金色突出、英文普通文本）+ 地图（world.svg + 11 pin + 点 pin 出 map-card）+ 两个 GridMotion 轮播（精选作品 / 竞赛作品，自动滚动+拖拽+GSAP spotlight）。`
4. `写项目详情 #view-work-N / #view-comp-N：back 返回 works、pd-hero 图文、pd-figs 图集、pd-note；正文图全宽纵向堆叠不并排。`
5. `写 go(v) + curtain 转场：cover 420ms → 切 active + scrollTop=0 + mountFooter + revealFirstScreen → reveal，870ms 复位 busy。`
6. `写 scroll reveal：非 home view 元素加 .reveal，view 内 scroll 调 revealInView + 进入时 revealFirstScreen 首屏 70ms 级联；不用 IntersectionObserver。`
7. `写全局页脚：单一 #siteFooter，mountFooter(view) appendChild 到当前 view 末尾并 display:block；白色磨砂 rgba(255,255,255,.18)+blur(20px)，香槟金 #C4A66C 三栏（Discover / Related Links / Concierge）+ 品牌 + 社交图标。`
8. `写经历/项目/获奖页：exp-group 分组、awards-table 12 行、honors 奖学金、works-timeline 作品时间线。`

**Iteration Guide**
1. 改色先对照 `--paper / --paper-2 / --ink / --ink-soft / --muted / --terra / --line / --line-2` 变量，保持全站一致。
2. 新增 view 须有 `<section class="view" id="view-X">` 并加入 `data-view` 入口；footer 由 `mountFooter` 自动挂载，无需手写。
3. 图片加 `max-width:100%` 与 `aspect-ratio`；作品图 `object-fit:cover`，竞赛展板用完整图不裁剪。
4. 动效统一走 `.view` / curtain / reveal transition，新增动画须加 `prefers-reduced-motion` 兜底。
5. 移动端用设备模拟验证：页面无横向滚动条，仅轮播内部可横滑。
6. 文案英文为主、有温度、字数克制；一级标题中文，正文图不并排。
7. 新增内容须来自简历 / 确认补充，不编造数字与奖项。
8. 保持单文件可手动编辑，GSAP 之外不引框架。

---

## 附：真实内容基线（来自 index.html 实际文案）

- **教育**：B.Eng Architecture, Qingdao University of Technology（2018–2023，GPA 4.27/5，rank 8/162，top 5%）；M.Arch (in progress), Harbin Institute of Technology（2024–2027）。
- **实践 / 项目页**：China Electronics Engineering Design Institute 王振军工作室实习（Dec'24–Feb'25）；World Bank 江西生态产业园抚州高新区既有建筑绿色改造研究（GBSW + EDGE 模拟、AI 辅助分析，*estimated* 节能 30%+）；2026 中华巴洛克历史街区 17/20/24 号楼修复与适应性再利用（24 号楼主创）；两个国家级大创（第三负责人）；2020 全国大学生暑期三下乡（第一负责人）。
- **培训 / 营**：Tencent Youth Sci-Tech Bootcamp（2026.02）、HIT 国际组织人才培训营（2025.07）、第16届两岸青年规划师与建筑师研习营（眉山，最佳景观设计奖）。
- **校园**：HIT 钢木结构建筑与景观研究所团支书/组织委员（团队获校十佳）、HIT 土木工程制图课助教、研究生会筑梦计划骨干、青岛理工校电视台文案组长（运营官方 B站/微博）、校团委新媒体中心文案负责人。
- **12 项设计竞赛获奖**：2021–2025，含 Xiangban Cup、Academic School、Huacan Award、USDA、Milan Design Week、未来设计师 等（详见 awards-table）。
- **奖学金 / 荣誉**：HIT 一/二等奖学金、QUT 优秀毕业生、连续三年优秀学生、学习优秀 / 文体活动奖学金。
- **精选作品 5 项目（work-1…5）**：Fushan Community Library / Move in the Wild, Grow Here / Future City / Tower·Garden / Liyuan Wai · Qingdao Historic District（封面 + 内页图来自 `assets/portfolio/`）。
- **竞赛详情 9 项目（comp-1…9）**：Q-CITY Tangshan · Urban Healing / Xiyuan · Linju / Jinglong Kindergarten · Fujian / Qitang Li · Liren Town / 遇见 · A Boundless Encounter（Shanghai · Paris）/ Phantom Games · Kayaköy, Turkey / Triangle Settlement · Light Green Dome（台州）/ The Box of the Forest（Pristina）/ Zhoushan Historic City Station（图来自 `assets/competition/`）。
- **地图 11 pin**：Qingdao（4 项目）、Bishan Anhui、Tangshan、Wuhu、Jian'ou、Longnan、Shanghai、Zhoushan、Taizhou、Kayaköy（土耳其）、Pristina（科索沃）。相邻城市做了轻微位移拉开，保证任意两点间距 ≥18 inner px（约 40px 屏幕），互不遮挡、可独立点击。境外两点在默认中国视野之外，需点 `−` 缩到世界视图；`.map-pin` 用 `transform:scale(var(--pk))` 反向补偿缩放（`--pk = baseScale / curScale`），任何缩放级别下标记的屏幕尺寸恒定。
- **联系**：邮箱 `1978217483@qq.com`、GitHub `https://github.com/HOU1Martin`、微信二维码弹窗（`assets/portrait/wechat.jpg`）。
- **公开边界**：手机号隐藏；城市（太原）不公开；生日 / 政治面貌不公开；求职语全部去除；邮箱与 GitHub 保留。
