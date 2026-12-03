# 图稿中的 WebGL

如何把着色器效果（火、水、光、辉光）放进一幅等轴测图形里，让它读起来像是同一个物体的一部分，并且透过同一台相机被看见。有两个已发布的示例做到了这一点：`examples/raptor-engine/`（火箭发动机下方的羽流、激波、飞溅和蒸汽）和 `examples/ripple-tank/`（焦散、阴影和有波纹的水面）。请对照本页阅读它们的 `live.js`。

用户很喜欢第一个着色器图形，但注意到颜色在各个阶段之间瞬间变化，仿佛效果被剪断了一样。所以标准是：**不突跳、不切断，一切都处在图稿的透视之中。** 下面每一条规则都来自一个打破这条标准的 bug。

## 目录
1. 着色器何时才有立足之地
2. 图层堆叠
3. 相机约定
4. 等轴测相机中的光线步进
5. 让着色器内容与 SVG 对齐
6. API 与一个最小页面
7. 工艺规则，每条都附带教会它的那个 bug
8. 浅色主题（8b. 旋转组上的着色器）
9. 验证
10. 性能

## 1. 着色器何时才有立足之地

把着色器用在线条画不出来的东西上：发出的光与辉光、火焰与尾气、水面、焦散、真实灯具投下的柔和阴影、烟雾和蒸汽。这些都是连续的场，而且它们本身就是主体，或者就是主体的行为。

不要把着色器用在：
- **实体。** 零件、边缘、刻度和螺钉都用 kit 里的 SVG 来画。着色器绝不绘制 SVG 能画的零件。
- **装饰。** 闪烁、背景渐变、每条边上的泛光，或者为了让图形看起来更"丰富"而加的噪声。如果这个效果删掉之后讲解依然成立，那就删掉它。
- **SVG 已经表现得很清楚的东西。** 发光的 LED 是一个 `lit` 圆点，而不是着色器。

SVG 必须仍然能独立成立。没有 WebGL 的 Raptor 依然能展示发动机，有轮廓光和 CSS 甲板辉光。波纹水槽把它的波峰和节线画成 SVG 线条（`model.mjs` 中的 `patternOf`），裁剪到水槽投在纸面上的阴影轮廓之内，并且一旦 WebGL 运行，就用 `.rt-stage[data-gl] .rt-fallback { display: none }` 把它们隐藏起来。

## 2. 图层堆叠

着色器无法与 SVG 进行深度测试，所以你要改用图层排序。基本的堆叠是在一个 `position: relative` 的舞台里放三个图层，它们都使用相同的 viewBox：

```
back SVG     what the effect covers        (k.figureSvg: role="img" and the label)
canvas       the effect                     (position:absolute; inset:0; pointer-events:none)
front SVG    what covers the effect        (aria-hidden)
```

对每个零件，问一个问题：**它会不会被效果遮住，还是它会遮住效果？** 会被遮住的零件放进后层 SVG，会遮住效果的放进前层 SVG。如果一个零件两者兼有，你有三种选择：

- **拆分图稿。** 把零件切成几块，把每一块送到它所属的图层，以及该图层中它该在的槽位。波纹水槽的电机电缆分成了三组 `tubePieces`：跨过桥架的那段放在前层 SVG 中、位于横杆之前；沿近侧边框的那段放在前层 SVG 中、位于近侧端盖之后；沿左腿向下接到控制盒的那段放在中层 SVG 中。
- **在着色器里建模。** 如果零件是简单形状（盒体、圆柱、圆环），并且留在后层 SVG 里，就把那个形状作为遮挡体交给着色器。Raptor 的立柱是不透明盒体（`columnNear`），所以每一条空气积分都从 `max(tGround, tColumn)` 开始。喷淋环是 `groundHit` 内部的一个圆环（torus），因此飞溅会照亮它的内侧，而外侧保持暗。
- **拆分效果。** 当效果从前层 SVG 的零件前面经过时，在前层 SVG 之上再加一个画布。用一个遮挡零件的解析代理，为每个采样点决定它是去后层画布（权重 `1 − f`）还是前层画布（权重 `f`）。每个采样点只绘制一次，所以没有接缝。代理要做得很宽松：在真实轮廓之外，两层看起来是一样的。

### 实例：Raptor
```
back SVG    deck, feet, flame cone, deluge ring, columns, ladder, cable tray
canvas      .rp-plume: plume volume, shock (back half), flash, splash, ground ring, steam behind the engine
front SVG   every engine item (depth-sorted .it groups), pipes, harness, crosshead
glow SVG    .rp-glow: the two nozzle-lip rims, screen-blended so they can only add light
canvas      .rp-veil: steam and shock samples that lie in front of the engine
div         .rp-flash: a CSS radial gradient (closest-side) for the ignition flash
```
发动机代理是 `engineR(z)`，一个关于喷管（bell）、燃烧室和泵的半径函数。`inFront(p, V)` 判断采样点 `p` 是否位于发动机和观察者之间。`side(front, veil)` 把采样点送到其中一个画布。

### 实例：波纹水槽
```
back SVG    base plate, feet, ruler, label plate, paper sheet with tape, lamp cable over the base edge, SVG fallback pattern
canvas      .rt-paper-gl: lamp light on the paper and base, caustics, shadows of the legs, post, bridge, motor, control box and foam beach, refraction
middle SVG  post, arm, lamp and its cables, control box, motor cable down the left leg in clips, legs with levelling screws,
            far rails, three corner posts, far glass, foam beach, plain-water fill
canvas      .rt-water-gl: window reflection and room-light glints, meniscus tilt at the walls, dipper contact rings,
            the water band behind the near glass, glass tint, the lamp's beam (dark only)
front SVG   far caps, motor cable over the bridge, far pillar and spring, bar, dippers, motor, near spring, near rails,
            glass bottom, water lines, near glass, near caps, motor cable on the rim, near corner post, near pillar, beam
```
两个画布处在两个深度，因为有两个高度上的两种效果：纸面上的光（在腿的下方），以及水面（在水槽内部）。控制盒立在水槽旁边的底座上，位于水画布之下，所以它属于中层 SVG；近侧角柱要在它所站立的端盖之后绘制。

这个堆叠的 CSS（改写自 `ripple.css`）：
```css
.fx-stage { position: relative; touch-action: pan-y; }
.fx-stage > svg, .fx-stage > canvas { display: block; width: 100%; height: auto; }
.fx-stage > .fx-layer { position: absolute; inset: 0; height: 100% !important; pointer-events: none; }
.iso:not([data-theme="light"]) .fx-gl { mix-blend-mode: screen; }
```
滤色（screen）混合只能提亮。一个还必须压暗其所覆盖内容的画布（波纹水槽的水，它会给透过它看到的纸面染色）在深色主题下也保持普通的预乘混合：只有 `.rt-paper-gl` 使用滤色混合。
如果前层 SVG 必须接收悬停（Raptor 的零件就是这样），就给它设置 `pointer-events: none`，并给它的子项设置 `pointer-events: visiblePainted`，这样画布和空白区域就不会截获指针。

## 3. 相机约定

`kit/gl.mjs` 会在你的片段着色器前面加上 `GLSL_ISO`。它声明了各种 uniform 和函数，使着色器看到与 `iso()` 相同的相机：

| 名称 | 含义 |
|---|---|
| `uCanvas` | 画布尺寸，以设备像素计。 |
| `uView` | viewBox 的尺寸 `[W, H]`。 |
| `uOrigin`, `uK` | 投影原点，以及每个世界单位对应的屏幕单位数（`glCamera(P).k`，等于 `scaleOf(P)`）。 |
| `uCam` | 方位角和仰角的 `(sinA, cosA, sinE, cosE)`。 |
| `uTime` | 你传给 `draw` 的时间。 |
| `viewOf(gl_FragCoord.xy)` | 设备像素到 viewBox 点的转换（它会翻转 y）。 |
| `project(vec3 p)` | 世界坐标到 viewBox，与 kit 的 `iso()` 完全一致。 |
| `towardViewer()` | 单位三维视线方向，`(cosA·cosE, sinA·cosE, sinE)`。每个 `p + t·towardViewer()` 都落在同一个像素上。它与 kit 的 JS 函数 `towardViewer(P)` 不同，后者返回的是二维地面方向。 |
| `rayOf(vb)` | `vb` 正下方、位于经过原点且面向相机的竖直平面上的世界坐标点，因此 `rayOf(vb) + t·towardViewer()` 就是该像素的光线。 |
| `pixelOf()` | 屏幕上每个画布像素对应的世界单位数，`(uView.x / uCanvas.x) / uK`。 |
| `lightDir()` | kit 的光照方向，等于 `lightOf(P)`，因此着色器的明暗与 SVG 的色调一致。 |
| `onFloor(vb, z)` | 该像素正下方、高度为 `z` 的水平面上的世界坐标点。 |
| `onWallX(vb, x)`, `onWallY(vb, y)` | 该像素正下方、竖直平面 `x = const` 或 `y = const` 上的世界坐标点。 |
| `hash12`, `hash13`, `noise2`, `noise3`, `fbm2`, `fbm3` | 哈希函数与值噪声，外加 4 个倍频的 fbm。 |
| `window(x, a, b, soft)` | 在 `[a + soft, b − soft]` 内为 1，在 `[a − soft, b + soft]` 外为 0：在每个边界上以边界为中心、宽度为 `2·soft` 的 smoothstep，因此在 `a` 和 `b` 处取值为 0.5。 |
| `tonemap(c, exposure)` | `1 − exp(−c·exposure)`。用它代替 `clamp`。 |

`onFloor` 和各墙面函数与 `iso()` 能精确往返：`project(onFloor(vb, z)) == vb`。正是这一点让着色器内容能够与 SVG 线条对齐。

**为什么用世界空间。** 图形的透视就是投影。如果你在屏幕空间里画效果（凭肉眼定尺寸的椭圆、以像素为单位的辉光柱），它就无法与图稿保持一致。它会飘在地面上方、穿过甲板，或者在相机变化时保持同样的形状。所有东西都要用世界坐标点和世界尺寸来构建。屏幕尺寸只能由世界单位乘以 `uK` 得到。

以世界单位为单位的抗锯齿：`pixelOf()` 是屏幕上每个设备像素对应的世界单位数。在地面沿深度方向，把它除以 `uCam.z`（sinE）；沿墙面向上时除以 `uCam.w`（cosE）。把对齐的边缘柔化大约 `0.7 * px`，这样出来大约是一个像素的柔和度：像 SVG 一样清晰，但不会有锯齿。在折射拉伸图像的地方，固定的柔和度会出现阶梯；波纹水槽启用了 `GL_OES_standard_derivatives`，并用 `length(fwidth(q.xy)) / length(fwidth(rest))` 来加宽阴影的半影，也就是偏移点的足迹相对于未偏移点的足迹，在静止时恰好为 1，并带有 `#ifdef GL_OES_standard_derivatives` 的回退分支。

## 4. 等轴测相机中的光线步进

相机是正交的，且缩放均匀：投影的两行都是正交归一的。由此得到三点。

- **每个像素都是一条直线光线** `p(t) = p0 + t·V`，其中 `V = towardViewer()`，`p0` 是该像素正下方的任意世界坐标点。可以取 `p0 = onFloor(vb, h)`，或者 kit 的 `rayOf(vb)`，即经过原点且面向相机的竖直平面上的那个点（Raptor 的光线状态就从这里开始：`S.g0 = rayOf(vb)`）。`t` 越大越靠近观察者。
- **到各点的距离就是屏幕距离。** 屏幕距离除以 `uK` 就是该像素光线到某个世界坐标点的精确垂直距离。球形闪光、激波壳层或辉光球都可以根据这个距离来计算，并且仍然符合世界坐标。最近接近点参数是 `tc = dot(C − p0, V)`。
- **遮挡体后面的可见比例。** 如果光线上的第一个不透明表面位于 `tLow`，那么以 `tc` 为中心、宽度为 `sigma` 的高斯函数的可见比例为 `1/(1 + exp(2.41·(tLow − tc)/sigma))`（Raptor 的 `beyond`）。这给出的是柔和的切断，但仍然是几何上的切断。

要对一个体积进行步进：
1. **找到光线上的第一个不透明命中点**：地面，以及 SVG 绘制的任何高度场。Raptor 从火焰锥顶端上方到甲板步进 28 次，然后在一个 `ground(r)` 高度场上二分 7 次，该高度场用与 SVG 旋转轮廓相同的数值构建。只有命中点之前的那段光线（`t > tLow`）才是空气。
2. **用一个简单形状限制步进范围**（Raptor 使用一个半径为 132 的圆柱，从地面命中点一直到射出平面）。把每一项在该边界之前都限定为精确的零，因此这个边界只是一种优化。
3. **带抖动地采样。** 使用 `t = ta + (i + hash12(gl_FragCoord.xy))·dt`，这样 28 个采样点就不会出现条带。
4. **用每一项自身的弦长对其进行归一化**，这样无论步数多少，中心像素都能得到预期的亮度。对于竖直轴体积，`r² = u² + (t·cosE)²`，因此半径为 `σ` 的高斯沿光线的积分为 `σ√π / cosE`：给每个采样点加权 `dt·cosE/(σ·1.772)`。
5. **要预料到均匀圆柱看起来会更柔和。** 它的投影轮廓是平方根形状的，因此失去了平面绘图原有的清晰边缘。在深色主题下，加一层边缘壳层（Raptor 在 `0.9·Re` 处的橙色剪切层）把边缘找回来。在浅色主题下，同样的壳层会在空心火焰周围画出一条轮廓线，所以那里要把主体向轴线加权（第 8.4 节）。

有些项不需要步进：
- 沿光线看过去的薄水平圆盘就是一个精确的椭圆。Raptor 的马赫盘保持解析形式：`u² + ((s0 − sc)/tanE)² < rm²`。
- 沿光线积分的薄球壳会在边缘增亮：亮度正比于 `rs·w / sqrt(rs² − d² + 2·rs·w)`。把归一化后的轮廓平方，否则内部会读起来像一个乳白色的气泡。

## 5. 让着色器内容与 SVG 对齐

任何位于某个平面上的东西都必须与该平面的 SVG 线条精确对齐。
- **同一套数值。** 通过 `DATA` 把 SVG 的平面位置和高度传给着色器（波纹水槽传的是 `inside`、`outside`、`paper`、`base`、`round`、`z`，以及所有投下阴影之物的平面位置），并作为 `fixed` uniform 一次性交给 `glLayer`（即它的 `FIXED`）。用有符号距离 `sdRect` 针对同样的圆角矩形做测试，这样被照亮的纸面角落就会正好收在画出来的圆角半径上。
- **同一个平面。** 波纹水槽用 `onFloor(vb, uZ.x)`（纸面）、`onFloor(vb, uZ.z)`（水面），以及 `onWallX(vb, uNear.x)` 和 `onWallY(vb, uNear.y)`（两面临近的玻璃壁）来处理玻璃后面的水带。绝不要使用屏幕偏移。
- **透过开口看到的内容，要遮罩两次。** 位于更近平面上某个开口之后的内容（观察窗、窗口、凹槽、表圈下的仪表盘面）要被它自己的平面（`onWallY(vb, back)`）遮罩，也要被在开口所在平面中测试的开口（`onWallY(vb, face)`）遮罩，两个柔和遮罩相乘。一次盲测中，只在后平面遮罩时，观察窗的油和玻璃溢出到顶缘之外约 0.4 px，落在了本体表面上；在底部，这个偏移还在开口内露出了一条裸露的本体。把凹槽的内壁画在前层 SVG 中，并按朝向着色（`craft.md` 第 10 节），这样两个平面之间的偏移就会读成墙，而不是裸露的表面。
- **只有偏差部分才移动。** 如果某个效果使看到的东西发生位移（涟漪造成的折射），只应用与静止状态不同的那部分。波纹水槽会计算被起伏水面和静水弯折的视线，只应用两者之差。静止时，水下的纸面与 SVG 的纸面对齐。当指向纸面的视线从某条腿附近几个单位内经过时（`legClear`），位移也会淡出到零，这样被折射的纸面就不会从中层 SVG 覆盖在其上的腿后面滑出来。
- **高度场与旋转轮廓一致。** Raptor 的 `ground(r)` 是甲板圆盘加上火焰锥轮廓，其半径和高度与 `build.mjs` 中的 `G.solidOf` 轮廓相同。锥体后面的流动被几何地隐藏起来，硬边只出现在 SVG 画有真实轮廓的地方。

用 4× 检查对齐情况（第 9 节）。

## 6. API 与一个最小页面

```js
import { GLSL_ISO, glCamera, glLayer, smooth, burst, settle } from "../../kit/gl.mjs";
import { kitScript, glScript } from "../../scripts/inline-kit.mjs";
```

| 函数 | 作用 |
|---|---|
| `glCamera(P)` | 针对 kit 投影的 `{ origin, k, cam }`。在 Node 和浏览器中都能用。把它放进页面的 `DATA`。 |
| `glLayer({ canvas, fragment, view, camera, uniforms = [], fixed = {}, extensions = [], maxRatio = 1.5, onError })` | 在 `canvas` 上用预乘 alpha 的 WebGL1 上下文编译 `GLSL_ISO + fragment`。`view` 是 viewBox 的 `[W, H]`，`camera` 是 `glCamera(P)`，`uniforms` 列出你每帧发送的 uniform 名称。`fixed` 是 `{ name: value }`，用于创建时设置一次的 uniform（几何、主题常量）。`extensions` 列出 GLSL 扩展（`["GL_OES_standard_derivatives"]`）；上下文拥有的每个扩展都会被启用，并作为 `#extension` 指令前置。返回 `{ gl, extensions, set(values), draw(values, time), clear() }`，其中 `extensions` 列出实际启用的扩展；当 WebGL 缺失或着色器编译失败时返回 `null`（`onError` 默认为 `console.error`，会收到日志）。 |
| `set(values)` | 只设置 uniform，不绘制。 |
| `draw(values, time)` | 把画布尺寸设为它的 CSS 盒子 × `min(maxRatio, devicePixelRatio)`，设置相机 uniform，设置 `uTime = time`，设置 `values` 中的每一个值，并绘制一个全屏三角形。 |
| `clear()` | 仅在有内容被绘制过时，清空为透明。 |
| `smooth(a, b, x)`, `burst(age, rise, fall)`, `settle(state, target, dt, seconds, calm)` | 每个着色器 uniform 都应乘坐的 JS 包络（第 7 节和 `motion.md`）。`settle` 在仍在运动时返回 true。 |
| `glScript()` | 去掉 `export` 的 `kit/gl.mjs` 源码，用于在 `kitScript()` 之后内联进一个独立页面。该页面上的实时代码直接使用 `glLayer`、`smooth`、`burst` 和 `settle`，不得自行声明这些名字。 |

uniform 的值（在 `fixed`、`set` 或 `draw` 中）可以是数字（float）、长度为 2–4 的数组（`vec2`–`vec4`），或者长度大于 4 的数组或 `Float32Array`，通过 `uniform1fv` 发送给 `uniform float name[N]`：一段 24 个采样的历史就是一个 `uH[24]`。这些调用不支持整数、矩阵或采样器。当数据超过 uniform 数组的容量时，改用纹理：`sampler2D` 默认读取单元 0，所以在 `layer.gl` 上创建并更新它。波纹水槽把一段 32 × 2 的历史打包进一张 RGBA8 纹理，每个值 16 位（`PACK`、`put`、`unpack`），每个图层一张纹理，因为每个图层都有自己的上下文。未知的名字以及被编译器优化掉的 uniform 会被跳过。

你的片段着色器声明自己额外的 uniform，以及一个写入**预乘** `gl_FragColor` 的 `main()`。画布必须覆盖与 SVG 完全相同的盒子，并且宽高比相同，因为 `viewOf` 假定使用统一的缩放。

一个最小页面：一块发热的板子在方形甲板顶部发光。这块板子与半径为 40 的 SVG 圆环对齐（`k.ring(0, 0, 40, 0, P, 72)`），辉光在甲板的圆角边缘处停止，因为边缘之外没有东西可以照亮。

`build.mjs`：
```js
const P = k.fitProjection(points, W, H, { pad: 28, azimuth: 40 });
const DECK = { x: -90, y: -90, w: 180, d: 180, r: 8 };
const DATA = { W, H, camera: glCamera(P), plateR: 40, deck: [DECK.w / 2, DECK.r] };
const backSvg = k.figureSvg({ width: W, height: H, label: LABEL, body: back });
const frontSvg = `<svg xmlns="http://www.w3.org/2000/svg" class="iso-svg fx-layer" viewBox="0 0 ${W} ${H}" aria-hidden="true">${front.join("")}</svg>`;
const stage = `<div class="fx-stage" tabindex="0">${backSvg}<canvas class="fx-layer fx-gl" aria-hidden="true"></canvas>${frontSvg}</div>`;
const page = k.pageHtml({ title, theme, body: `<style>${CSS}</style>${k.plateHtml({ ...card, body: stage })}`, script: kitScript() + glScript() + LIVE.replace("__DATA__", JSON.stringify(DATA)) });
```

`live.js`：
```js
const D = __DATA__;
const stage = document.querySelector(".fx-stage");
const still = matchMedia("(prefers-reduced-motion: reduce)");
const LIGHT = document.body.dataset.theme === "light" ? 1 : 0;
const FRAGMENT = `
uniform float uHeat;
uniform float uLight;
const float R=${D.plateR.toFixed(1)};
const vec2 DECK=vec2(${D.deck[0].toFixed(1)},${D.deck[1].toFixed(1)});
float deckDist(vec2 p){vec2 q=abs(p)-DECK.x+DECK.y;return length(max(q,0.))+min(max(q.x,q.y),0.)-DECK.y;}
void main(){
  vec2 vb=viewOf(gl_FragCoord.xy);
  float px=pixelOf()/uCam.z;
  vec3 p=onFloor(vb,0.);
  float r=length(p.xy);
  float disc=1.-smoothstep(R-.7*px,R+.7*px,r);
  float onDeck=1.-smoothstep(-.7*px,.7*px,deckDist(p.xy));
  float halo=exp(-pow(r/(R*1.6),2.))*onDeck;
  vec3 col=tonemap(vec3(1.,.42,.12)*(disc*.9+halo*.35)*uHeat,1.2);
  float a=max(col.r,max(col.g,col.b));
  vec4 dark=vec4(col,a);
  vec4 light=vec4(vec3(.62,.24,.08)*a*.8,a*.8);
  gl_FragColor=mix(dark,light,uLight);
}`;
const layer = glLayer({ canvas: stage.querySelector(".fx-gl"), fragment: FRAGMENT, view: [D.W, D.H], camera: D.camera, uniforms: ["uHeat"], fixed: { uLight: LIGHT } });
if (layer) stage.setAttribute("data-gl", "");
const heat = { x: 0, v: 0 };
let target = 1, clock = 0, last = 0, frame = 0, visible = false;
function tick(now) {
  const dt = last ? Math.min((now - last) / 1000, 1 / 30) : 1 / 60;
  last = now;
  clock += dt;
  const moving = settle(heat, target, dt, 0.35, still.matches);
  if (layer) heat.x > 1e-3 ? layer.draw({ uHeat: heat.x }, still.matches ? 0.8 : clock) : layer.clear();
  frame = visible && moving ? requestAnimationFrame(tick) : 0;
}
const run = () => { if (!frame && visible) { last = 0; frame = requestAnimationFrame(tick); } };
new IntersectionObserver((entries) => { visible = entries[entries.length - 1].isIntersecting; if (visible) run(); }, { rootMargin: "120px 0px" }).observe(stage);
```
没有 `uTime` 动画时，热度稳定后这个循环就会停止。对于有动画的场（闪烁、流动），要在效果高于其活动阈值且可见时继续运行，否则就停止。

## 7. 工艺规则，每条都附带教会它的那个 bug

### 不突跳
每个 uniform 都沿着时间上的平滑包络变化，有起音（attack）和衰减（decay）。绝不要在一帧之内把某个值设为 1。

- **一次性事件使用 `burst`。** 第一次点火闪光在一帧之内从 0 跳到满值，把整张卡片刷成了白色。现在每个事件（闪光、激波、地面环、关机突跳、卡片抖动）都使用 `kit/gl.mjs` 中 kit 的 `burst(age, rise, fall)`：先 smoothstep 起音，再指数衰减：
  ```js
  const flash = calm ? 0 : burst(sinceMain, 0.08, 0.13);
  ```
  起音时间为 50–90 ms（起始处斜率为零）。alpha 函数 `t·e^(−t)` 把衰减和上升绑在一起，保持白色的时间太长。整卡闪光也要压低：一次闪光加上不透明度 0.9 的 CSS 遮罩，把整张卡片刷白达六帧，所以现在遮罩是 `flash × 0.32`。
- **阶段变化是由物理量驱动的交叉淡化。** 一个独立的预燃室项在主羽流增长时消亡，读起来就像瞬时的颜色切换。现在颜色、亮度、参差不齐度、舌状火焰长度和飞溅都是燃烧室压力的函数，而压力沿着弹簧朝每个阶段的目标移动。
- **颜色有自己的慢包络。** 即使由压力驱动，在较快的弹簧作用下，橙色到紫色的变化也会在约 0.23 s 内穿过它的 smoothstep 窗口，而且亮度下降了 33%，又在 130 ms 的闪光之内回升：这是一次被闪光掩盖的切断。修正方法是：
  - 色相有自己临界阻尼包络，即 kit 的 `settle`：`settle(burn.hue, lit && burn.pc > 0.2 ? 1 : 0, dt, lit ? 0.32 : 0.5, calm)`，作为 `uHue` 发送。
  - 亮度是一个独立的 `uGlow`，在 JS 中计算，因此随着色相上升，它从 1.15 单调下降到 1.0。
  - 压力弹簧是临界阻尼的（刚度 20，阻尼 2√20），因此不会过冲到 318 bar。
- **淡出期间的亮度只下降。** 关机时羽流又重新旺起来变成橙色火焰，因为当 `b < a` 时，`mix(a, b, hue)` 会随着色相衰减而回升。现在关机开始时辉光电平会冻结，之后只被那些下降的量缩放。
- **改动弹簧时要复查相邻项。** 压力弹簧一旦改为临界阻尼，预燃室舌状火焰几乎消失了。那一条支腿需要它自己更硬的临界弹簧（刚度 64）。
- **一次性标志属于事件本身。** 在关机后 2 秒内重新点火，会丢失下一次的关机突跳，因为突跳的时钟只在一段安静期之后才重置。现在由每次燃烧的 `popped` 标志来决定。在 `ignite()` 中重置时钟会把仍在淡出的突跳切断。
- **变化会穿过介质传播。** 当波纹水槽的频率改变时，新的波长不会一次性重铺整个场。每一帧，页面记录波源的真实相位、ω、k、每毫米的阻尼以及 1/群速度，保留间隔 50 ms 的 32 个采样，并把它们作为一张 32 × 2 的纹理上传给两个着色器。每个点用自己历史上群速度的一次定点迭代求出它的年龄 `r / groupSpeed`，再从该年龄读取 k 和阻尼，这样新的波长就会像真实情况那样从振子向外扩散。
- **在变化过程中保持相位连续。** 第一版使用 `θ = k(age)·r − φ(t)`。在扫频过程中，`r·dk/dt` 这一项让远处的波峰飞速奔跑并产生混叠，而在频率移动时（`calm`）抑制振幅会把图案抹平：纸面平均亮度下降了 17%。现在用 `θ = kE·r − uPhase + Ψ(age)`，其中 `Ψ` 是自该采样以来波源获得的、超出其 ω 所预测部分的相位（`packHistory` 中的 `lag`）。这样在固定点上，波峰的移动速度只与 ω 的变化一样快，因此不需要振幅抑制；一个小小的运动模糊项（`gMove`，每帧波峰移动的距离）会在快速变化时柔化焦散。
- **初次亮灯是淡入的，而且在浅色主题下它只会变亮。** 波纹水槽的灯在首次出现时用 0.9 s 淡入（`smooth(0, 1, (lampClock − 0.15) / 0.9)`）。在深色主题下，SVG 的静水填充通过 CSS 变量（`--rt-lamp`）按同一个值淡出。在浅色主题下，第一版从裸露的纸面开始，因此波谷的墨色让水槽随着灯亮起而变暗，静水填充又让它更暗。现在只要 WebGL 运行就隐藏水填充，纸面从第一帧（灯为 0）起就以其未受光的灰色（`off`）绘制，并通过 `uLight` 向受光的墨色混合，所以初次亮灯只会变亮。对于纸面上的发光体，同样的规则反过来读：它的墨色只在光到来时增长，场景绝不会先发白再变暗（第 8.2 节）。

### 没有生硬的空间截断
每一项都在任何边界之前归零：`if`、包围形状、平面，或者画布边缘。只有在能够证明该项约为零的地方，才把 `if` 用作优化。
- 有一个珠状项被 `if` 在其范围的两端生硬切断。现在它用 smoothstep 淡入淡出。
- 羽流曾有一个 `if` 盒子、一个 `s < .01 continue` 和一个 `step(ax, R0)` 辉光遮罩。这三者都表现为接缝。
- 一根屏幕空间的辉光柱从喷管一直延伸到画布底部。画布最后几行的 alpha 仍有 11–19/255，因此它在甲板下方以一条笔直的水平线收尾。现在它是一个以地面为界的 世界空间 辉光，最后 10 行和 10 列读出的值恰好为 0。
- 一个很宽的 `exp()` 闪光和以地面坐标表示的蒸汽在画布边缘仍然可见。现在两者都在画布内部归零。
- 单元格噪声只在自己的单元格内取样，因此某个特征的偏移加上半径再加上柔和尾部如果超过单元格的半宽，就会在单元格边缘被削平。让 `offset + wobble + radius + tail` 保持在半个单元格以内，或者测试 3 × 3 的相邻单元格。一次盲测的气泡场中，气泡中心偏离单元格中心 0.31 个单元格，触及范围达到 0.86，而半格只有 0.85。
- 使用 `atan` 的径向噪声会沿某个角度出现接缝。改用方向向量的 `noise3(vec3(dir, r·k − t))`。
- 带百分比色标的 CSS `radial-gradient` 会在元素之外结束。使用 `circle closest-side`，让渐变在元素内部结束。

### 相机中的世界空间
- 点火激波曾是围绕投影出口的一个二维圆。它的下半弧穿过甲板的上方和下方，并覆盖了两根立柱。现在它是一个真正的球体：每条像素光线与它相交于两个根，地面以下的根被柔和隐藏，每个根都按边缘加权，并由发动机代理把每个根送往后层或前层画布。
- 地面飞溅被平铺在喷淋环上方，导致管体失去了体积感。现在这个环是一个圆环（torus）遮挡体，用 `max(dot(n, toPlume), 0.)` 照亮。
- 近侧立柱后面的雾气涂到了它的正面上。现在立柱在着色器中是不透明盒体。

### 图层与混合
- 在深色主题中，只发光的画布使用 `mix-blend-mode: screen`，并以 alpha 等于最大通道的方式写入预乘颜色。会压暗其所覆盖内容的画布则保持普通混合：波纹水槽的水会给透过它看到的纸面染色，而滤色混合会悄无声息地丢掉这一点。在浅色主题中，每个画布都是普通混合的，其墨色由纸面应该呈现的颜色反解出来（第 8 节），而不是从深色主题的颜色压暗得到。
- 一条模糊的橙色边缘以普通混合画在白热核心之上，读起来像喷管唇口下方一圈暗褐色的领圈；稍微偏离唇口画，又形成了双弧。现在着色器之上的辉光轮廓放在单独的叠加 SVG 中（`.rp-glow`），在深色主题下做滤色混合，并且正好落在唇口上。在浅色主题下没有什么能增加光，所以边缘就是墨色本身的一部分：在主体边缘、围绕苍白核心的一条饱和色带（第 8.1 节）。
- 本应从喷管前方经过的蒸汽总是落在它后面。现在用发动机代理把它拆到两个画布上（第 2 节）。

### 色调映射与抖动
- 使用 `tonemap()`，绝不要用 `clamp`，这样明亮的核心会滚降而不是被压平。
- 没有输出抖动时，大块的柔和项会变成 8 位阶梯（每一级有 18–34 px 的连续段），而滤色混合让情况更糟。在色调映射之后加入约 ±1 LSB 的动画三角噪声进行抖动，并加门控使空白像素保持精确的 0（Raptor 的 `inkOf`）：
  ```glsl
  col=tonemap(col,1.15);
  float m=max(col.r,max(col.g,col.b));
  float n=(hash12(gl_FragCoord.xy+fract(uTime*.61)*91.)+hash12(gl_FragCoord.yx*1.37+fract(uTime*.37)*57.)-1.)/255.;
  col=max(col+n*smoothstep(0.,1.5/255.,m),0.);
  ```
- 对精细细节做带宽限制。波纹水槽会把投影波长低于 2.5–5 设备像素的每个波淡出（它的 `fine` 项）。否则 28 Hz 的图案会变成摩尔纹。

### 只在有意义时渲染
- 把设备比率上限设为 1.5（`maxRatio` 的默认值）。只在效果活动时绘制：一旦所有包络都低于 1e-3，Raptor 就清空两个画布并让循环停止。用与图形其余部分相同的 `IntersectionObserver` 在屏幕外停止，并在 `resize` 时重绘。
- 一个永不静止的效果（回流中的气泡、引燃火焰）会让着色器在空闲时继续绘制，但图形的其余部分不必如此：把循环拆开，让 SVG 的工作（深度排序、仪表、读数）只在其中某物变化时运行，而效果单独运行，如果它很慢就降低帧率。一次盲测的工作台把整个 tick 永远保持在 60 fps，因为有一个包络稳定在 0.54 而不是 0。
- 用 uniform 检查给昂贵的项加门控（`if(uSmoke<.0004&&uVent<.0004)return vec3(0.);`）。这些检查对整个绘制来说是一样的，所以关闭时不花任何代价。

### 减少动态效果
直接跳到一个有代表性的稳态（Raptor 跳到主阶段，波纹水槽跳到它当前的 f 和 d），冻结 `uTime`（Raptor 使用 0.8），把所有事件包络置零（没有闪光、激波或抖动），并且只在 uniform 的 JSON 发生变化时重绘。图形仍必须响应输入。

### 回退
`glLayer` 会返回 `null`，所以每次调用都要做保护。当 WebGL 运行时标记舞台（`data-gl`），这样 CSS 就能在 SVG 回退和着色器之间切换。用打桩 WebGL 来测试（第 9 节）。

## 8. 浅色主题

浅色是发布时使用的主题。浅色页面得到的是为纸面设计的着色器，而不是最后才转换的深色底板辉光。等轴测网站上有七个图形原本建在深色底板上，后来才做了转换：游泳池反应堆、铸造浇注、加力燃烧室、观察炉（glory hole）、托卡马克、等离子切割机和锻炉。每次转换都经历了三轮评审，本节中的每一条规则都是其中一次评审的发现。

Raptor 的浅色羽流（`examples/raptor-engine/live.js` 中的 `inkOf`）展示了不该怎么做。它把每种色相都乘上一个固定的暗红色 `vec3(.62,.34,.3)`，并把 alpha 设为亮度，于是最热的气体反而最暗、最不透明。评审者称它为"红墨水烟"。不要照搬。波纹水槽的灰色墨色（`uPale`）对于不是辉光的光仍然是个好范本：一条色调曲线 `1 − uExpo.x/(1 + (e/uExpo.y)^uExpo.z)` 把波峰带到接近纸白、把波谷带到 kit 的灰色，而且它的水只写入相对于静水的变化。

### 8.1 纸上的墨色
在白色之上，画布是普通混合、预乘的，绝不用 `screen`，因为 screen 叠在白色上还是白色。没有任何像素能比纸更亮，所以光必须通过**饱和度和局部对比度**来表现：
- **辉光是饱和的主体、苍白的近白核心和带颜色的边缘。** 苍白核心之所以读作热，只是因为它周围的主体是饱和的，而再外围的底色更暗。
- **光所照到的东西会带上色调**（类似正片叠底，并限制 alpha 上限）。它不会变亮。
- **容纳光的体积更暗，这是有物理原因的：** 烟灰、耐火材料、深水或阴影（第 8.3 节）。它绝不是一个黑盒子。

**先设计纸面应该呈现的颜色，再反解出墨色。** 写一条从光能量到读者应在白色上看到的颜色的色阶。然后反转白色之上的普通合成，它呈现的是 `rgb + (1 − a)`：
```glsl
vec4 inkFor(vec3 seen,float cover){
  vec3 absorbed=1.-seen;
  float a=max(max(absorbed.r,max(absorbed.g,absorbed.b)),cover);
  return vec4(vec3(a)-absorbed,a);
}
```
在白色之上，这会精确合成为 `seen`。
- **反应堆。** `inkOf` 用它的 `paperOf(e)` 色阶做到这一点，其中 `e = 1 − exp(−2.3·max(lin))`。色阶从白色 → `TINT (.85,.93,1)` → `BODY (.2,.46,.94)`（在 e 为 .12–.5 时）→ `RIM (.2,.68,1)`（.4–.65）→ `ICE (.9,.98,1)`（.6–.9）。
- **加力燃烧室。** 它的 `paperOf` 把白色 → 主体 → 苍白核心混合，然后以同样方式反转。
- **`cover` 是热端的 alpha 下限：** 反应堆中为 `WASH·smoothstep(.6,.9,e)`，WASH 取 .52；加力燃烧室中为 `COVER·smoothstep(.45,.92,m)`，COVER 取 .94。没有它，接近白色的核心 alpha 接近 0，于是它后面的 SVG 线条会直接透出来，读起来像一个洞，而不是光。

其他图形使用 `vec4(colour·a, a)` 的形式：`colour` 来自色阶，`a` 来自能量的饱和曲线。托卡马克的 `glowInk` 就是一个例子。两种形式都可行；`inkFor` 还能保证读者看到的颜色。

**每类光使用一种墨色，并在着色器中合成。** 保留独立的累加器，各配一种墨色，并用 `vec4 over(vec4 top,vec4 under){return top+under*(1.-top.a);}` 从后往前叠加：

| 项 | 墨色 | 出现在 |
|---|---|---|
| 发射，即炽热物体本身 | 色阶主体加苍白核心，alpha 最高 .96–.97 | 等离子切割机 `bodyInk`、锻炉 `barInk`、托卡马克 `glowInk` |
| 落在表面上的光 | 色相偏暖或偏冷，alpha 上限 .5–.8 | 铸造 `castInk` 与 `tintInk`、托卡马克 `tintInk`（.5）、等离子切割机 `tintInk`（.75–.8） |
| 雾霭：蒸汽、烟、烟气、击穿气体 | 灰色或轻微着色，alpha `1 − exp(−density·k)` | 等离子切割机 `hazeInk`、托卡马克 `gasInk`、锻炉蒸汽 |
| 火花与条纹 | 位于一切之上 | 铸造和锻炉的 `sparks` |

等离子切割机的 `lightInkOf` 是最清楚的例子：`over(arcCore, over(bodyInk(body), over(arc, over(fumeInk, over(steamInk, tintInk(tint))))))`。如果先把能量相加再给和加上墨色，所有东西都会变成同一个色相，苍白核心就丢了。

**收尾。**
- 每次求和之后都把 `rgb ≤ a` 钳制住：加力燃烧室曾出现 1 LSB 的预乘溢出。
- 对最终的预乘值做抖动，rgb 和 alpha 都要，并用 `smoothstep(0.,1.5/255.,a)` 加门控（玻璃熔炉的 `paperOut`、铸造的 `dithered`）。
- 让画布边缘保持精确的 0。
- 在能量进入色阶之前先做色调映射（`tonemap`，或 `1 − exp(−k·e)`），绝不要用 `clamp`。

### 8.2 墨色随光增长
在深色中，光越多只是越亮。在纸面上，光越多意味着墨越多，一个不小心写出的公式可能在光下降时增加墨色，或在光上升时减少墨色。这些是评审者最常发现的错误：
- **只对完成的墨色淡化一次。** 把预乘墨色乘以 `u`，就是从裸露纸面到完整图像的精确线性交叉淡化，在每个像素上都是单调的：反应堆的 `ink*=uFirst`、玻璃熔炉的 `paperOut(overInk(gas, ink)*uLit)`。观察炉（glory hole）则先把每一项淡化再上墨（`holeOf`、炉口内孔和球体中的 `*uLit`）。苍白核心先于饱和主体到达，然后底色变暗，于是初次亮灯先发白再变暗。要用未淡化的色调构建每一种光的墨色（其 `litOf()` 在浅色主题下返回 1），并且只淡化最终结果。
- **同时按能量和 alpha 淡化辉光。** 如果只淡化 alpha，苍白核心仍然是苍白的，而变薄的辉光会变成乳灰色：托卡马克的接触带就是这样。如果只淡化能量，辉光会沿着色阶倒退。现在托卡马克把能量降到某个下限，其余部分用 alpha 处理：`hot+=glowInk(c*level*(.3+.7*hold))*hold*(1.-hot.a)`。这样接触带在整个过程中保持粉紫色。
- **在稳定亮度下取色相。** 随着能量下降，色调映射会让色相偏红、变暗，而 alpha 接近上限时墨色反而上升：加力燃烧室的腔体在火焰熄灭时变重了 55%。修正方法：
  - 在取色相之前，把燃烧量除以局部受光强度（`burn/lit`，`lit = la.x·glowOf(la.y)/LIT_GLOW`）。
  - 按各部分所占的能量比例混合色相。
  - 把 alpha 绑定到能量：`cap·(1 − exp(−1.6·e/cap))`。
  - 在低覆盖度下，把色相往 `EMBER` 偏暖，并按 `inkOf(hue)/inkOf(ember)` 缩放 alpha，使墨色保持不变。
  
  这样一来，在切断过程中，窗口的墨色从 1894 单调下降到 155。
- **交接就是普通的预乘混合。** 加力燃烧室的射流有两份副本，干态蓝色和受光暖色，用 `mix(blue, warm, lift)` 交叉淡化。在那里用 `max(alpha)` 求覆盖度，使干态射流的墨色翻了一倍。还要给每份副本加门控，使它不会拾取另一份的项：干态激波圆盘作为一块奶油色斑块泄漏进了暖色副本。
- **相乘的包络可能在淡出期间上升。** 如果初次亮灯包络仍在上升，而效果自身的边缘在下降，淡出就会变亮：托卡马克在按下 Home 键后的前半秒就发生过这种情况。在效果下降期间冻结初次亮灯的增长。
- **从 SVG 回退的交接是精确的，** 否则着色器进场时场景会下陷（第 8.5 节）。

### 8.3 光的底色
白色背景上一圈周围空无一物的辉光读起来像一块污渍。给它真正拥有的底色：
- **SVG 中的腔体使用更暗的一套 token。** 一个组 class 为其中的所有东西重新定义 kit 的 token：
  - 加力燃烧室的 `.ab-inside`：纸面 `#4a453f`，阴影色 `#3c3833` 至 `#544e47`，线条色 `#5e5952` 至 `#9b958b`；
  - 托卡马克的 `.tk-cavity`：`#66646e` 至 `#8b8992`；
  - 铸造的积烟内孔色调（`--fd-bore-*-sooted`，由 `--iso-figure-forge-shade-0` 与 `--fd-soot-ink: #2f2a25` 做 `color-mix`）；
  - 观察炉（glory hole）的 `--gf-void` 和 `--gf-bore`；
  - 反应堆的水柱渐变（`--rx-water-top`、`-mid`、`-deep`，从 `#edf2f4` 到 `#c9d7e0`）。
  
  在深色主题下，同样的 token 被设为 `inherit`。四种阴影色都保留，因此内部仍然有形体，读作耐火材料、烟灰或深水，而不是一个洞。
- **底色实时带上光的色调。** 同样的 token 通过循环写入的变量向光的色相做 `color-mix`：面上 `--ab-flame` 取 30%，线条和背板上取 55%，击穿的紫色用 `--tk-cold-mix`。这样即使没有 WebGL，SVG 的底色也会随火焰变暖。
- **着色器的底色等于 SVG 的底色。** 着色器绘制不透明腔体的地方（观察炉的 `holeOf = overInk(emberInk(t,1.), vec4(SOOT,1.))`），应读取 token，而不是重新敲一遍数值。铸造添加了一条探针路径，把它的 fill 设为各个 `var(--fd-…)`，读取 `getComputedStyle(probe).fill`，并把结果作为 `fixed` uniform 传入（其 `mount.ts` 中的 `paintOf`）。
- **光源周围的光是带有长尾的色调。** 托卡马克的容器在平顶阶段读起来是灰色的，直到一个远距离的晕染项（`skin*(.14*exp(-gap/(.22*U))+.17*exp(-gap/(.9*U)))`）把它的壁染成品红。在立柱上测得：等离子体关闭时为 `#6e6c76`，晕染为 .17 时为 `#786778`，这读起来就是受光的。在 .1 时仍然读作灰色。
- **不在空空气中加泛光。** 在浅色主题下，悬在空气中的流股或薄片周围的辉光是纸上的一块污迹（铸造的流股和缺口辉光就是这样）。浅色主题中去掉空气中的辉光。把边缘轮廓留在主体之内，把色调留在光照到的表面上。
- **光只落在光源能看见的地方。** 反应堆的表面光曾泄漏到屏蔽体的切面和压顶上，直到密封测试改用槽沿的真实顶部（`RIMZ`）而不是甲板。等离子切割机曾照亮射流下端下方的板条舱，而射流明显位于下一个舱；现在它的 `bayLight` 按每个舱所占的射流柱比例来照亮，因此随着射流移动，光会在舱与舱之间交叉淡化。

### 8.4 按现象分类的配方
炽热物体按暗红 → 橙 → 黄 → 近白的顺序变化，只能是这个顺序，没有别的。在模型里保留一张色标表，把它编译成 GLSL，并让回退使用同一张表：铸造的 `INK_STOPS`（`inkRampGlsl`，以及给 SVG 用的 `glowInk`）、锻炉的 `STEEL_INK`（`steelInk`、`steelInkOf`）。
- **熔融金属、锻钢、钢坯、切缝。**
  - 用亮度温度给这张表建立索引，这样暗的远墙和明亮的浇注都能从同一张表读取。铸造的 `brightOf` 从绿色通道反解维恩定律。
  - 锻炉的色标：560 °C `(.45,.09,.05)`、680 `(.56,.07,.04)`、780 `(.78,.10,.03)`、950 `(.95,.38,.06)`、1150 `(1,.78,.12)`、1260 `(1,.93,.78)`。
  - alpha 在可见辉光时开启：`steelGlows` 在 560–820 °C 之间，或者铸造的 `INK_FROM`/`INK_FULL` 在 470–590 °C 之间，从金属自身的底色交叉淡化过来。
  - 边缘更冷、更暗（`steelInk(t − 140)`，铸造中边缘下降 150 K）。奶油色核心只出现在最热的中心（`steelPale` 在 1050–1280 °C 之间，取 .8）。
  - 辉光下面有一层暗的表皮，随着金属冷却而增长：锻炉的 `barInk` 从氧化物色 `(.28,.29,.32)` 变化到表皮色 `(.24,.22,.23)`，覆盖度最高 .86。
  - 评审者对铸造流股的评价："奶油色的核心配橙色的表皮"。
- **玻璃料滴。**
  - alpha 是一个亮度门控：`GLOW_SEEN` .008–.028，约 600–710 °C。
  - 颜色是 `pow(hue, mix(1.6,.8,warm))*mix(.62,1.,warm)`，依次呈现深樱桃红 → 红 → 橙。
  - 苍白核心（`CORE_PALE (1,.88,.62)`）位于像素自身发射最亮处（`cored`，亮度 .14–.24），而不是固定半径处。
  - 冷色表皮（`SKIN_COOL (.3,.11,.07)`）只会后退。
  - 第一版有一个鲑鱼粉色阶段。红色混向白色会变成鲑鱼粉，而任何温度都不是这个颜色：在变苍白之前必须先经过橙色和黄色。
- **火花。**
  - 饱和的头部和更暗、更冷的尾部。等离子切割机的 `tailCooling` 把尾部设为头部温度的 0.62；锻炉的尾部墨色是 `(.42,.07,.02)`，alpha .75、上限 .8。只有火花最年轻的前三分之一才有苍白核心（`u < .35`）。
  - 让条纹宽度至少约 1.25 设备像素（`max(.35+.6px, 1.25px)`），否则斜向条纹在 10–24× 下会珠化。
  - 在白色上火花是墨色，所以在更热的发光体之上它必须消失。铸造把火花墨色乘以 `1 − cover·smoothstep(sparkT−60, sparkT+60, tb)`，对金属和发光的内孔都这样做。
  - 从射流后面经过的火花按深度淡出：`cover*smoothstep(-.4,.4,tJet-tS)`。
- **火焰与尾气。**
  - 饱和的橙黄色主体，边缘半透明，在浅色主题下向轴线加权：`mix(1.,1.3-.6*smoothstep(0.,rf,r),uLight)`。
  - 去掉边缘披覆层（`mix(.8,.3,uLight)`）。给深色羽流带来边缘的边缘壳层（第 4 节）会在纸上画出一条轮廓，并让火焰变得空心。
  - 把参差不齐限制在外侧部分，加宽热轴，把苍白核心放在喷管口，并在长度的 .4–.9 范围内淡出。
  - 检查横截面。加力燃烧室最终火焰从一边到另一边的墨色读数为 `0 2 13 33 31 49 78 72 78 52 40 32 8`。
  - 干态射流是一根淡淡的蓝色柱体。激波菱形是苍白的奶油色圆盘（`CREAM (1,.95,.86)`），带暖色边缘和柔和边界（约为圆盘半径的 .65）。加大强度后，第二个菱形读起来像一个旋钮或垫圈，所以它保持为一个淡淡的透镜。
- **烟与蒸汽。**
  - 浅灰色，绝不要在上面叠加暗色辉光墨。边缘 `(.84,.87,.90)`、顶部 `(.97,.975,.98)`、底面 `(.72,.76,.81)`（由云团自身的自阴影产生）；alpha `1 − exp(−density·k)`。
  - 在热源附近，把云团往淡琥珀色偏暖（`mix(steelInk(T), CREAM, .5)`）。锻炉最初把辉光墨叠在云团上，评审者看到了一团鲑鱼粉色。
  - 淬火蒸汽团是一个离开水槽的 `burst`：它从水面上方 4 个单位升到约 40 个单位，并且越升越慢（锻炉 `shader.ts` 中的 `PUFF`），在约 0.15 s 内越过槽沿，从 7 变宽到 13，随增长而变薄，并与柱体共用高度窗口，因此绝不会被切断。
- **等离子体（托卡马克）。**
  - 饱和的品红-紫色：`inkBody(chroma)=pow(chroma,vec3(1.8))*vec3(.93,.86,.97)`。
  - m 超过 .55 时核心变苍白，趋近白色，保留 8% 的色度。
  - alpha：`.97*smoothstep(.02,.42,m)*(1.-exp(-2.6*(m+2.*m*m)))`。
  - 击穿气体是紫色雾霭，从 `(.52,.44,1)` 到 `(.74,.68,1)`，alpha 最高 .64。透过剖视图看到时，容器内部使用腔体 token 组。
- **切伦科夫（反应堆）。**
  - 蓝色水柱中鲜艳的青蓝色：使用 8.1 中的纸面色阶，叠在 SVG 水渐变之上，热端由 `WASH` 设定下限，使核心能遮住其后面的燃料棒线条。
  - 压缩临界以上的脉冲（`1.+.75*log(level)`），这样 1.5 GW 的脉冲会照亮水池，而不会把整张卡片刷白。
  - 大厅墙壁上的辉光使用一种单独的、更弱的墨色（`HALL_INK` .35）。
- **等离子弧（等离子切割机）。**
  - 紫色电弧 `vec3(.6,.34,1.)`，带苍白核心 `vec3(.96,.95,1.)`。
  - 板子和水上的暖色调墨：`mix(vec3(1.,.5,.08),vec3(1.,.68,.3),…)`，alpha `.75*(1.-exp(-3.2*sqrt(m)))`。

### 8.5 浅色主题下的 SVG 与回退
- **只读一次主题。** 在构建时选定主题（`pageHtml({ theme })`，或者 React 包装器上的 `data-theme`；在等轴测网站上，图形的构建返回 `theme`，而 `LivePlate` 把深色底板包在它自己的 `.iso[data-theme="dark"]` 中）。实时代码从最近的 `[data-theme]` 读取它（`root.closest("[data-theme]")?.getAttribute("data-theme") !== "dark"`），并把 `uLight` 作为 `fixed` 传入。把每一个仅限浅色的变化都用 `uLight` 加门控（`mix(dark, light, uLight)`，或者基于该 uniform 的分支），这样深色输出保持原样。如果代价不高，就让深色继续正常工作。
- **不要写颜色字面量。** 如果某个图形在 CSS 里硬编码了深色颜色，就把它们转成带深色覆盖的 token：`.x { --x: light }`，然后 `.iso[data-theme="dark"] .x { --x: dark }`。必须与 token 匹配的着色器常量来自探针（8.3）。
- **嵌套主题。** `.iso:not([data-theme="dark"]) .x` 也会透过包围深色底板的浅色页面匹配成功。反应堆的深色回退就是这样被乘成了黑色。把深色规则放在浅色规则之后、特异性相同，或者以底板自身的主题为键：锻炉使用 `.iso-plate[data-plate="light"]`。
- **回退如何混合。** 对饱和色调使用正片叠底（multiply），它会压暗并让下面的线条仍然可见。对苍白核心使用普通混合，因为正片叠底无法提亮：反应堆无 WebGL 时的核心是从 .85 处的 `#fff` 到 .3 处的 `#dcefff` 的径向渐变，采用普通混合。
  - 回退颜色来自与着色器相同的色阶：铸造的 `glowLightCss`，以及玻璃熔炉的 `gatherInk`，后者精确镜像了着色器的料滴墨色。
  - 在苍白 token 上使用不透明度会淡成灰色，所以给回退提供饱和的色相：托卡马克的回退圆环设置了 `--iso-figure-forge-lit: #e0409c` 和 `--iso-figure-forge-hi: #f27ec0`。
- **回退的形状变化采用交叉淡化。** 托卡马克无 WebGL 时的等离子环是 11 个预先计算好的圆环（`LIMITED_RINGS`）。相邻圆环用总和为 1 的线性权重进行交叉淡化，并采用着色器绘制的同一条缓动半径。只有 6 个圆环时，淡化中途会出现双轮廓。
- **任何有缝隙的东西都不能放在半透明墨色之下。** SVG 画出的任何东西都会透过不完全不透明的墨色显现出来。锻炉的热带曾是一组描边，描边之间是纸面，于是透过棒材 14% 的透明度印出了灰色的条纹。现在它是一个填满热渐变的面。
- **从回退到着色器的交接是精确的。** 初次亮灯时，画布墨色按 `u` 上升，而其下的回退淡出。对回退使用线性的 `1 − u`，会使淡化的中间阶段比两端都更苍白。要实现精确的线性交叉淡化，把回退的不透明度设为 `(1 − u)/(1 − u·α)`，其中 α 是在关键处画布墨色的 alpha：玻璃熔炉的 `--gf-gather-fade`，α 取料滴的中心色标。它的其他回退在着色器几乎完全进场之前都保持满强度：`clamp(0, calc(var(--gf-fallback, 1) * 12), 1)`。
- **着色器绘制的每一个主体都有回退。** 铸造的出钢流没有回退，所以在没有 WebGL 时它就消失了。现在它是一条 SVG 轮廓，每帧由着色器读取的同一份历史数据重建。

### 8.6 墨色与线条相接之处
画布盖在后层 SVG 的 0.6 px 描边之上。在浅色主题下，未对齐的边缘表现为一道苍白的缝隙，或者描边之上一条带颜色的线，而不是深色的接缝。
- **停在描边的内缘。** 把一个面的墨色在描边之下渐升到满值，并在描边的内缘结束它，即向内量取线宽的一半：kit 的 0.6 px 线对应 0.3 vb。要测量计算出的描边宽度；锻炉的评审者猜成了 1.1。例子：反应堆的 `cutFade=smoothstep(-SEAM-.5*px,-SEAM+.5*px,gap)`，其中 `SEAM=.3`；以及锻炉的 `strokeMeet`。给色调加上同样半个描边的内边距（铸造的 `ringLight`），这样它绝不会画到线上面，也不会在线内留下苍白的带。
- **没有描边的地方不要清除墨色。** 锻炉的遮罩在两个面共用的折痕处清除了墨色，而 SVG 并没有在那里描边，于是棒材上出现了白色的接缝。要在墨色里画出这样的折痕：×0.72，宽度至少 0.8 画布像素（再细就会变成点状）。
- **在相邻光线不一致的地方做超采样。** 反应追踪四条亚像素光线，当它们的命中点、深度、种类、法线或切面共享值不同时（`apart`）就取 16 个采样，这样切面的边缘不会出现阶梯。在 dpr 1 时，一个画布像素的宽度大约等于描边宽度，所以仍保留一个像素的柔和度。
- **从画面外进入的主体**可以在屏幕空间中从画布边缘淡入。铸造的出钢流在 11 vb 上淡入，从画布顶部下方 10.5 设备像素处开始，因此边缘仍然读作 0，而流股读作从上方流下。

### 8.7 评审者看到了什么，以及修正方法

| 浅色主题下你看到 | 原因 | 修正 |
|---|---|---|
| 红棕色的"墨水烟"羽流 | 色相 × 一个暗色乘数，alpha 设为亮度 | 纸面色阶：饱和主体、苍白核心、alpha 下限（8.1） |
| 火焰被画成轮廓，内部空心 | 暗色边缘披覆层 | 主体向轴线加权，去掉披覆层（8.4） |
| 初次亮灯先发白，再变暗 | 各项在上墨前逐一淡化 | 只对完成的预乘墨色淡化一次（8.2） |
| 辉光淡出时经过乳灰色 | 只对苍白墨色淡化 alpha | 同时降低能量和 alpha（8.2） |
| 火焰熄灭时腔体反而变暗 | 色调映射让色相偏红，而 alpha 保持不变 | 在稳定亮度下取色相，alpha 来自能量，余烬匹配（8.2） |
| 玻璃或钢冷却时出现鲑鱼粉阶段 | 红色混向白色 | 按黑体顺序排列的色阶，只在黄色之后才变苍白，核心位于发射峰值处（8.4） |
| 火花看起来像金属上的污点 | 暗色墨色叠在更热的发光体上 | 在更热的主体上淹没火花；饱和头部、更暗尾部（8.4） |
| 放大时火花条纹呈珠状 | 尾部太细 | 宽度至少约 1.25 px；尾部少变细一些（8.4） |
| 火花透过射流显现 | 没有针对射流做深度测试 | 按其在射流后的深度淡出（8.4） |
| 流股周围的辉光弄脏了纸面 | 深色主题的泛光出现在空空气中 | 浅色主题中不在空气里加辉光（8.3） |
| 蒸汽中出现鲑鱼粉色团块 | 辉光墨叠在云团上 | 把云团往淡琥珀色调（8.4） |
| 等离子体开启时容器读起来仍是灰色 | 色调衰减太快 | 加一个远距离晕染项（8.3） |
| 边缘出现苍白镶边或白色接缝 | 墨色没到描边就停了，或者清除了未描边的折痕 | 让墨色停在描边内缘；用墨色画折痕（8.6） |
| 射流中出现奶油色斑块 | 一份副本拾取了另一份的项 | 给每份副本加门控（8.2） |
| 深色底板的回退不可见 | `:not([data-theme="dark"])` 规则透过浅色页面匹配成功 | 把深色规则排在最后，或以底板为键（8.5） |
| 灰白、洗淡的回退辉光 | 在苍白 token 上使用不透明度 | 饱和 token；色调用正片叠底，苍白核心用普通混合（8.5） |
| 炽热面上透出灰色条纹 | 半透明墨色下有带缝隙的 SVG 描边 | 把面填满（8.5） |
| 光照到了光源看不见的面 | 表面光没有使用真正的遮挡体 | 使用与 SVG 绘制相同的几何（8.3） |

## 8b. 旋转组上的着色器
在 3D 图形（`references/3d.md`）中，零件作为刚体组运动，因此着色器必须跟随它们。
- **锚定到一个零件**：`controller.anchor(group, restPoint, restDir)` 每帧给出 `{ world, screen, direction }`。把它们作为 uniform 传入。LED 就是这样随弯曲的指尖移动，火焰就是这样留在断裂管线的末端，火花源就是这样落在关节上。
- **锚定到一个表面**：前置 `glslPose("Dial")`（单个组用 `GLSL_TURN`），并传入 `TURN.poseUniforms(controller, "dial", "uDial")`。于是 `vec3 q = toDial(onFloor(vb, z))` 就是该组静止世界坐标下的表面点。转盘上积聚的油、被光揭示的纹理以及焦痕都会随之旋转。
- **世界空间保持为世界空间。** 烟、离开源头之后的火花，以及工作台上的油绝不接触组变换。在锚点的世界位置发射，然后在世界中进行积分。
- **被实时零件遮挡。** 前层画布位于某个实时图层之上。用在效果自身零件之后绘制的零件来遮罩它的墨色：`TURN.cover(controller, [partName])` → `uCoverEdge`、`uCoverCount`，然后 `ink *= 1. - coverOf(vb, .7 * px)`。遮罩是精确的凸轮廓向外扩展 0.3 vb，因此墨色停在遮挡体的描边处。六个多边形，每个十条边。读取 `MAX_FRAGMENT_UNIFORM_VECTORS`，并让 SVG 回退保持在 128 以下。
- **位于实时图层之间的后层画布**不需要遮罩：把接受光的表面放在它自己的实时图层中，位于覆盖它的零件之下（旋转刻度盘的面在手之下）。
- 向量 uniform 数组（`uniform vec3 uSpark[24]`）通过 `draw` 接收一个 `Float32Array`。
- **运动零件上的 SVG 回退**是一个 `T.billboard({ part, at, normal, svg })`。它的标记以投影点为中心、以 viewBox 像素为单位，而不是世界单位，所以要把世界尺寸乘以 `G.scaleOf(P)`：为一个半径 1.1 的透镜设定尺寸的辉光写作 `<circle r="${(1.1 * G.scaleOf(P)).toFixed(2)}"/>`。写成 `r="1.1"` 会画出一个只有透镜尺寸三分之一左右的小点。用 `--no-webgl` 和 4× 缩放来检查它。

## 9. 验证

任何会动的东西都用 `scripts/drive.mjs`；`capture.mjs` 现在也支持 WebGL，所以可以用来给着色器页面拍静态截图。用法见 `references/verify.md`。在常规检查清单之外：

- **覆盖每一次过渡的接触表：** 启动、每次阶段变化、稳态和停止。在较重的 WebGL 页面上，实时接触表太稀疏，因为一次无头截图要花 60–200 ms，并且会阻塞动画帧。先用 `["slow", 0.05]` 放慢页面的时钟（对 `requestAnimationFrame` 和 `performance.now` 做 20× 慢动作），拍下接触表，然后再 `["slow", 1]`。要捕捉从第一帧就开始的东西（比如初次亮灯淡入），给 `--preload` 传一个包含 `window.__driveSpeed=0.04` 的文件，让页面从第一帧起就慢速运行。用 `["until", "document.querySelector('[data-readout]').textContent.includes('main stage')", 8000]` 来等待某个阶段，而不要猜一个 `wait`。每次拍表之前先让任何空闲巡览保持关闭：它的恢复计时器走的是墙上时钟，而不是放慢后的时钟，因此可能在拍表途中把目标带回去。按一次键会让它保持几秒真实时间；对于长时间的慢速拍表，用 `--preload` 把计时器打桩，并先等待静止（`verify.md`，"慢动作不会减慢计时器"）。
- **要看数字，而不只是图片。** `canvas.getContext("webgl")` 返回页面自己的上下文。在 `requestAnimationFrame` 回调中，用 `gl.getUniform(gl.getParameter(gl.CURRENT_PROGRAM), location)` 读取 uniform，并用 `gl.readPixels` 读取画布的平均 RGB。回读只能在绘制所在的同一个任务中进行，因为 `preserveDrawingBuffer` 是关闭的：来自另一个任务的全零帧是测试假象。整段运行过程中每帧记录一行。除了刻意设计的爆发（burst）之外，色相和平均亮度在阶段变化中都应当单调变化。
- **边缘读数为 0。** 在每个阶段回读画布最后 10 行和 10 列。任何大于 0 的值都是一处切断，在滤色混合下会显现出来。
- **在浅色主题下，记录墨色，而不是亮度。** 每帧记录某个区域在白色上留下的墨色，即 `1 − lum(rgb + 1 − a)`，使用 `verify.md` 中的钩子（"浅色主题着色器"）。对每一个重要区域（腔体、核心、仅有回退的区域）在初次亮灯、每次阶段变化和淡出过程中都这样做。墨色必须跟随物理量：光进来时上升，光离开时下降，没有凸起也没有凹陷。用数字来说，加力燃烧室的切断窗口从 1894 降到 155，熄灯时从 154 升到 1959，并稳定在 1914。
- **在浅色主题下，沿物理色阶探测颜色。** 对于会升温或降温的物体，在几个温度下读取中心和边缘像素。它们必须按暗红 → 橙 → 黄 → 近白变化，边缘比中心更冷，并且没有鲑鱼粉或灰色阶段。观察炉（glory hole）的表从 930 °C 时中心 255/179/99、边缘 252/114/25，经过约 620 °C 时的 211/63/6 和 165/28/1，到 465 °C 时变为透明玻璃。对于体积，读取从一边到另一边的墨色横截面：它应在轴线上达到峰值。
- **在浅色主题下，也要检查深色路径。** 每一处浅色变化都在 `uLight` 之后，所以深色构建的帧应当与其基线一致。还要在浅色页面内渲染一块深色底板，分别在开启和关闭 WebGL 的情况下（嵌套主题陷阱，第 8.5 节）。
- **对效果与 SVG 相接的每一处做 2× 和 4× 裁切：** 边缘、唇口、甲板边缘、墙面带、纸面角落、遮挡体，以及每一个透过它看到效果的开口（它是否在四个边都停在边缘处，下面露出凹槽壁？）。寻找接缝、硬边、条带、暗色领圈、双线或突然的颜色切换。在浅色主题下，还要在墨色与描边相接的每一处（切面、边缘、口部、折痕）拍 8–16× 裁切，寻找墨色与线之间的苍白缝隙、画到线上的墨色，或者被墨色清除的描边。把同一处裁切在前层 SVG 隐藏和画布隐藏两种情况下对比（用 `eval` 设置 `style.display="none"`）。
- **回退。** 用 `--no-webgl` 运行 `drive.mjs`（每个 `getContext("webgl")` 都返回 `null`），检查两种主题下 `data-gl` 都不存在，而且单独靠 SVG 仍然读得通。在浅色主题下，回退应显示与着色器相同的墨色和相同的暗底色，着色器绘制的每一个主体都应该在那里。用 `--preload` 让页面从第一帧就慢速运行，把初次亮灯拍成接触表：从回退到着色器的交接不得下陷（第 8.5 节）。
- **减少动态效果**（`--reduced`）：一帧有代表性的静止画面。
- **控制台干净。** 着色器编译错误会作为 `console.error` 从 `onError` 传来。

## 10. 性能

- 开销大致是像素数 × 采样数。Raptor 运行 28 个体积采样，每个采样带四个激波胞格项，外加一次 28 步的地面搜索和 7 次二分、一个 8 采样的辉光、一个 10 采样的飞溅帘幕，以及每个画布 6 个蒸汽采样，设备比率最高 1.5×。它能在 SwiftShader 上运行，但其帧时间尚未在真实 GPU 上测量过。在发布更重的东西之前，先在真实浏览器的 Performance 面板中测量；如果太慢，先砍采样数，再砍 `maxRatio`。
- 波纹水槽的纸面着色器每像素对双波源场求值四次（一次用于折射位移，三次用于焦散的定点反解），每个波源花六次纹理读取来获取其历史，而不是 24 步的 uniform 循环。在笔记本 GPU 上测得每次绘制约 1 ms；手机上的开销尚未测量。
- 要清楚你测的是哪块 GPU。`drive.mjs` 和 `capture.mjs` 中的无头 Chrome 在条件允许时使用真实 GPU，否则使用 SwiftShader；在相信某个帧时间之前，先记录 `gl.getParameter(gl.RENDERER)`。
- 把采样花在真正重要的地方。给步进设定边界（圆柱或盒体），从地面命中点开始，并用 uniform 给整个项加门控。
- 两个画布意味着两次全屏绘制。把没有内容要显示的那一个清空（Raptor 的遮罩只在有蒸汽、水汽或激波时才绘制）。
- 如果场中没有任何东西需要 `uTime`，就不要给它加动画。波纹水槽传入 `draw(values, 0)`，只移动波相位，因此减少动态效果时的帧是真正静止的。
- 空闲时停止循环。一个什么都没发生却一直保持 60 fps 的着色器页面是个 bug。
