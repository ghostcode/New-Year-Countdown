# New Year Countdown · 新年倒计时

一个零依赖的单文件网页：实时倒计时到下一个新年零点，并用 Canvas 粒子系统默认持续呈现烟花秀；零点时自动切换为新年祝福语。直接用浏览器打开 `index.html` 即可运行，无需构建、无需联网。

![项目预览：倒计时与烟花效果](assets/preview.png)

*预览图：倒计时与烟花同时呈现的画面*

## 功能特性

- **实时倒计时**：按本地时区计算距离 `次年 1 月 1 日 00:00:00` 的天、时、分、秒，每秒刷新；数字采用翻页牌（flip clock）3D 翻转样式，数值变化时旧值上半向下翻、新值下半向上翻，等宽数字排版避免跳动。
- **跨年切换**：倒计时归零后自动隐藏计时器与标题，显示红金渐变浮动的新年祝福语，烟花继续燃放。
- **Canvas 烟花秀**：默认打开页面即持续燃放；重力 + 空气阻力 + 随机衰减的粒子物理模拟，半透明黑色逐帧覆盖形成拖尾发光效果；初始三连发，之后每 800 ms 随机发射。
- **点击互动**：点击页面任意位置，即可在鼠标处额外绽放一束烟花（操作字体选择器时不触发）。
- **字体可选**：右下角提供极简切换器（默认无衬线 / 宋体衬线 / 等宽 / 楷体），通过 CSS 变量即时生效并记住选择。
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
├── index.html         # 全部 HTML / CSS / JavaScript
├── assets/
│   └── preview.png    # 预览截图
└── README.md          # 项目说明
```

## 实现说明

| 模块 | 位置 | 说明 |
| --- | --- | --- |
| 主题与布局 | `index.html` CSS | 红金配色变量、`#fireworksCanvas`（`z-index: 0`，`pointer-events: none`）与 `.container`（`z-index: 10`）分层 |
| 倒计时 | `updateCountdown()` / `timerInterval` | `new Date().getFullYear() + 1` 生成目标年份；`setInterval(updateCountdown, 1000)` 调用 `setFlipValue()` 更新四张翻页牌 |
| 翻页牌 | `.flip-card` / `setFlipValue()` | 四层结构（静态上下半 + 翻转上下半），`flipTop` / `flipBottom` 两段各 0.3 s 的 `rotateX` 动画；仅数值变化时触发 |
| 粒子类 | `Particle` | 随机半径、发射角与速度；`gravity = 0.06`、`friction = 0.97`、`decay = 0.01~0.025` |
| 爆炸生成 | `explode(x, y)` | 从红/金/白/橙/绿中随机取主色，生成 60–80 个粒子，20% 概率混入白色闪烁粒子 |
| 动画循环 | `animateFireworks()` / `ensureAnimationRunning()` / `startFireworkShow()` | `requestAnimationFrame` + `rgba(0,0,0,0.15)` 覆盖形成拖尾；开场三连发后每 800 ms 随机发射，全局只启动一条循环 |
| 点击触发 | `window` 的 `click` 监听 | 在 `event.clientX` / `event.clientY` 处调用 `explode()`，并复用同一条动画循环 |
| 字体切换 | `.font-picker` / `FONTS` / `applyFont()` | 修改 CSS 变量 `--font-family` 即时生效，选择结果存入 `localStorage`（`nyc-font`） |

## 自定义配置

所有参数都集中在 `index.html` 的 `<script>` 中，按需修改：

| 想改什么 | 改哪里 |
| --- | --- |
| 关闭默认烟花，仅跨年燃放 | 注释掉文件末尾的 `startFireworkShow();` |
| 指定固定的目标年份 | 修改 `const year = new Date().getFullYear();`，例如写死为 `2027` |
| 更改主题配色 | 修改 CSS `:root` 中的 `--primary-color`、`--accent-color`、`--bg-color` 及 `explode()` 的 `colors` 数组 |
| 调整发射频率 / 粒子数量 | 修改 `startFireworkShow()` 中的 `800`（毫秒）与 `explode()` 中的 `particleCount` |
| 调整烟花物理手感 | 修改 `Particle` 中的 `gravity`、`friction`、`decay` 与 `speed` |
| 调整翻牌动画速度 | 修改 `.flip-card.flipping .card-flip-*` 的 `0.3s`（以及 `setFlipValue()` 中对应的 `600` ms 落定时长） |
| 增删可选字体 | 修改 `FONTS` 对象与 `#fontSelect` 下拉项；默认字体改 CSS 变量 `--font-family` |

> 提示：`startFireworkShow()` 带 `showStarted` 幂等守卫，重复调用不会叠加动画循环或发射定时器；文件末尾的 `startFireworkShow();` 默认启用，因此打开页面即燃放烟花。

## 兼容性

使用原生 HTML5 Canvas、CSS `backdrop-filter`、`requestAnimationFrame` 与 ES6 `class`，推荐在较新版本的 Chrome / Edge / Firefox / Safari 中打开。
