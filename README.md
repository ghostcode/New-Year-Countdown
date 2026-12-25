# New Year Countdown · 新年倒计时

零依赖的纯前端节日页面集，包含两个可直接双击打开的独立页面：

- `index.html`：实时倒计时到下一个新年零点，并用 Canvas 粒子系统默认持续呈现烟花秀；零点时自动切换为新年祝福语。
- `christmas-tree.html`：3D 旋转的绚丽圣诞树，带彩灯螺旋、星尘、飘雪与礼物盒。

无需构建、无需联网。

![项目预览：倒计时与烟花效果](assets/preview.png)

*预览图：倒计时与烟花同时呈现的画面*

## 功能特性

- **实时倒计时**：按本地时区计算距离 `次年 1 月 1 日 00:00:00` 的天、时、分、秒，每秒刷新；数字采用翻页牌（flip clock）3D 翻转样式，数值变化时旧值上半向下翻、新值下半向上翻，等宽数字排版避免跳动。
- **跨年切换**：倒计时归零后自动隐藏计时器与标题，显示红金渐变浮动的新年祝福语，烟花继续燃放。
- **Canvas 烟花秀**：默认打开页面即持续燃放；重力 + 空气阻力 + 随机衰减的粒子物理模拟，`destination-out` 半透明擦除形成拖尾（画布保持透明，CSS 背景渐变可见）；初始三连发，之后每 800 ms 随机发射。
- **点击互动**：点击页面任意位置，即可在鼠标处额外绽放一束烟花（操作字体选择器时不触发）。
- **字体可选**：右下角提供极简切换器（默认无衬线 / 宋体衬线 / 等宽 / 楷体 / 像素字体），通过 CSS 变量即时生效并记住选择；像素字体随项目本地提供，离线可用。
- **响应式与氛围**：暗色径向渐变背景、毛玻璃计时卡片、hover 交互、HiDPI 高清屏适配、移动端（≤ 600 px / `100dvh`）适配。

## 快速开始

```bash
# 方式一：直接双击打开
index.html

# 方式二：本地静态服务（可选）
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 项目结构

```text
New-Year-Countdown/
├── index.html                        # 新年倒计时 + 烟花（全部 HTML / CSS / JavaScript）
├── christmas-tree.html               # 3D 旋转圣诞树（单文件，零依赖）
├── assets/
│   ├── preview.png                   # 倒计时页面预览截图
│   ├── christmas-preview.jpg         # 圣诞树页面预览截图
│   ├── ark-pixel-12px-zh_cn.woff2    # 本地像素字体（简体中文）
│   └── OFL.txt                       # 像素字体许可协议
└── README.md                         # 项目说明
```

## 实现说明

| 模块 | 位置 | 说明 |
| --- | --- | --- |
| 主题与布局 | `index.html` CSS | 红金配色变量、`#fireworksCanvas`（`z-index: 0`，`pointer-events: none`）与 `.container`（`z-index: 10`）分层 |
| 倒计时 | `updateCountdown()` / `timerTimeout` | `new Date(year + 1, 0, 1)` 缓存本地时区目标时间；按 `1000 - Date.now() % 1000` 对齐整秒调度，切回前台时由 `visibilitychange` 立即校正 |
| 翻页牌 | `.flip-card` / `setFlipValue()` | 四层结构（静态上下半 + 翻转上下半），`flipTop` / `flipBottom` 两段各 0.3 s 的 `rotateX` 动画；仅数值变化时触发 |
| 粒子类 | `Particle` / `getParticleSprite()` | 随机半径、发射角与速度；`gravity = 0.06`、`friction = 0.97`、`decay = 0.01~0.025`；发光圆点预渲染为按颜色缓存的离屏精灵，用 `drawImage` 替代逐粒子 `shadowBlur` |
| 爆炸生成 | `explode(x, y)` | 从红/金/白/橙/绿中随机取主色，生成 60–80 个粒子，20% 概率混入白色闪烁粒子；总数超过 `MAX_PARTICLES`（800）时丢弃最旧粒子 |
| 动画循环 | `animateFireworks()` / `ensureAnimationRunning()` / `startFireworkShow()` | `requestAnimationFrame` + `destination-out` 半透明擦除形成拖尾（画布保持透明，CSS 径向渐变得以透出）；开场三连发后每 800 ms 随机发射，后台标签页暂停发射，全局只启动一条循环 |
| 点击触发 | `window` 的 `click` 监听 | 在 `event.clientX` / `event.clientY` 处调用 `explode()`，并复用同一条动画循环 |
| 字体切换 | `.font-picker` / `FONTS` / `applyFont()` | 修改 CSS 变量 `--font-family` 即时生效，像素模式另加 `body.font-pixel` 使用 12px 整数倍字号；选择结果存入 `localStorage`（`nyc-font`） |

## 自定义配置

所有参数都集中在 `index.html` 的 `<script>` 中，按需修改：

| 想改什么 | 改哪里 |
| --- | --- |
| 关闭默认烟花，仅跨年燃放 | 注释掉文件末尾的 `startFireworkShow();` |
| 指定固定的目标年份 | 修改 `const year = new Date().getFullYear();`，例如写死为 `2027` |
| 更改主题配色 | 修改 CSS `:root` 中的 `--primary-color`、`--accent-color`、`--bg-color` 及 `explode()` 的 `colors` 数组 |
| 调整发射频率 / 粒子数量 | 修改 `startFireworkShow()` 中的 `800`（毫秒）与 `explode()` 中的 `particleCount`；总量上限改 `MAX_PARTICLES` |
| 调整拖尾长短 | 修改 `animateFireworks()` 中 `destination-out` 擦除的 `rgba(0, 0, 0, 0.15)`（数值越小拖尾越长） |
| 调整烟花物理手感 | 修改 `Particle` 中的 `gravity`、`friction`、`decay` 与 `speed` |
| 调整翻牌动画速度 | 修改 `.flip-card.flipping .card-flip-*` 的 `0.3s`（以及 `setFlipValue()` 中对应的 `600` ms 落定时长） |
| 增删可选字体 | 修改 `FONTS` 对象与 `#fontSelect` 下拉项；默认字体改 CSS 变量 `--font-family` |

> 提示：`startFireworkShow()` 带 `showStarted` 幂等守卫，重复调用不会叠加动画循环或发射定时器；文件末尾的 `startFireworkShow();` 默认启用，因此打开页面即燃放烟花。

## 字体许可

像素字体使用 [方舟像素字体 / Ark Pixel Font](https://github.com/TakWolf/ark-pixel-font) 12px 比例模式简体中文版（`ark-pixel-12px-proportional-zh_cn`，作者 TakWolf），采用 **SIL Open Font License 1.1**，许可全文见 `assets/OFL.txt`。切换至该字体时页面使用 12px 的整数倍字号（12 / 24 / 36 / 48 / 72 px），以保证点阵栅格清晰。

## 旋转圣诞树页面

![圣诞树预览：经典红金配色](assets/christmas-preview.jpg)

*预览图：`christmas-tree.html` 的经典红金主题*

直接用浏览器打开 `christmas-tree.html` 即可，同样是零依赖单文件。

- **3D 旋转树体**：手写透视投影（绕 Y 轴自动旋转 + 可调俯仰角），16 层松枝、2100 个松针粒子、3 条共 600 余颗彩灯的螺旋灯带，按深度排序绘制，近亮远暗；顶部五角星带自转星芒，周围有 110 颗环绕飞舞的星尘、旋转地面光环与礼物盒。
- **氛围**：深蓝星空、偶发流星、雪地暖色反光，以及 4 种预渲染的六角晶体雪花（蕨状 / 星状 / 板状 / 针状），按三层景深做大小、透明度、旋转、摇摆与翻滚变化；发光圆点同样按颜色预渲染为离屏精灵，用 `drawImage` 替代逐粒子 `shadowBlur`。
- **经典圣诞音乐**：Web Audio API 实时合成两首公有领域名曲《铃儿响叮当》（钟琴主旋律 + 和弦 + 铃铛节奏）与《平安夜》（柔和八音盒音色），无需音频文件、完全离线；点击「播放音乐」启动（遵循浏览器自动播放策略），可随时停止或切曲，彩灯与顶星会随节拍轻微律动。
- **交互**：拖拽旋转视角、滚轮缩放、点击任意位置撒出彩光、空格或底部按钮暂停/继续旋转；底部可切换「经典红金 / 冰霜银蓝 / 霓虹幻彩」三套配色与两首曲目。
- **自定义**：`THEMES` 改配色，`TREE_H` / `TREE_R` 改树形，`SONGS` 增删曲目或改 `tempo` / 音符序列，`drawables` 前的 `angle += dt * 0.32` 改旋转速度，`needles` / `orbitDust` / `snow` 的 `length` 改粒子密度。

## 兼容性

使用原生 HTML5 Canvas、CSS `backdrop-filter`、`requestAnimationFrame` 与 ES6 `class`，推荐在较新版本的 Chrome / Edge / Firefox / Safari 中打开。
