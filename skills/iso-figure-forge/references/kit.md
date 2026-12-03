# Kit API

所有内容都在 `kit/iso-kit.ts` 中，`kit/iso-kit.mjs` 提供相同的 API。世界坐标为 `[x, y, z]`，x 和 y 位于地面，z 朝上，单位约为 1 px。屏幕坐标是 SVG viewBox 中的 `[sx, sy]`。路径以 SVG `d` 字符串返回，四舍五入到 0.1。

## 目录
1. 类型
2. 相机
3. 实体
4. 面上的线条
5. 零件库
6. 运动部件
7. SVG 字符串（不依赖框架）
8. 卡片与页面
9. React 组件
10. 任意轴上的回转零件（`kit/lathe.mjs`）
11. 管道、管筒与线缆（`kit/tube.mjs`）
12. 审计（`kit/audit.mjs`）
13. WebGL 层（`kit/gl.mjs`）
14. 工具
15. 旋转组（`kit/turn.mjs`、`turn-build.mjs`、`turn-audit.mjs`）

## 1. 类型
```ts
type Flat = [number, number];            // screen point
type Point3 = [number, number, number];  // world point
type Plane = [number, number];           // floor point (x, y)
interface Plan { x: number; y: number; w: number; d: number; r: number }   // rounded rectangle on the floor
interface Projection { origin: Flat; scale: number; azimuth?: number; elevation?: number }
interface SolidPaths { fill; outline; crease; top; shades: string[4]; bevel?; seamless? }
type Tone = "hi" | "mid" | "lo" | "faint";
type LineTone = Tone | "lit" | "red" | "green" | "blue";
```

## 2. 相机
| 函数 | 作用 |
|---|---|
| `fitProjection(points: Point3[], width, height, { pad = 24, headroom = 0, azimuth = 45, elevation = 30 })` | 一个投影，使这些点在 viewBox 中居中并适配。传入所有极值点，例如 `boxCorners(plan, z0, z1)` 和最高的尖端。 |
| `iso(point, P)` | 世界坐标转屏幕坐标。 |
| `depthOf(point, P)` | 值越大表示离观察者越近。按升序排列即可从后往前绘制。 |
| `towardViewer(P)` | 指向观察者的地面方向，`[cos a, sin a]`。法线指向该方向的面可见。 |
| `screenRise(h, P)` | 高度 `h` 在屏幕上占据多少 px。 |
| `cameraOf(P)` | 原始的正弦和余弦值。 |

## 3. 实体
所有实体都是棱柱：将地面轮廓竖直向上拉伸而成。

| 函数 | 作用 |
|---|---|
| `slabOf(plan, z, h, P, steps = 8, bevel = 0)` | 一个圆角盒体。`steps` 是每个圆角的取点数（小零件用 2–4，大圆角件用 8–10）。`bevel`（0.3–1.6）在顶面沿可见边缘添加一条内缩的高光线，并延伸并入轮廓角点。 |
| `cylinder(cx, cy, r, z, h, P, steps = 32, bevel = 0)` | 圆形立柱、圆盘、底脚、旋钮或垫片。小件用 16–20 个分段，大圆盘用 56–72 个。 |
| `extrude(ring: Plane[], z, h, P, { convex = true, bevel })` | 任意地面轮廓。对于凹轮廓，传入 `convex: false`（填充将变为各个面，而非凸包）。 |
| `ringOf(plan, steps)` | 以点列表示的圆角矩形轮廓。 |
| `roundedPlan(plan, steps)` | 同上。 |
| `circleRing(cx, cy, r, steps)` | 以点列表示的圆形轮廓。 |
| `insetPlan(plan, by)` | 缩小一个 plan（`by` 取负值则放大）。保持圆角半径合理。 |
| `corners(plan, inset)` | 从四角内缩得到的四个地面点，用于底脚和螺钉。 |
| `boxCorners(plan, z0, z1)` | 八个角点，供 `fitProjection` 使用。 |
| `haloOf(plan, z, h, P)` | 用于柔和阴影的填充路径：`<path class="iso-halo" d=…>`。 |

`SolidPaths` 包含的内容：
- `fill`：纸色，用于遮挡其后的所有内容。
- `shades[0..3]`：可见侧面，按朝向光线的程度分档。
- `top`：顶面，颜色更浅。
- `crease`：顶面与可见侧面相交的折线。
- `bevel`：可选。
- `outline`：轮廓线。

`solidSvg` 和 `<Solid>` 按此顺序绘制它们。

## 4. 面上的线条
| 函数 | 绘制内容 |
|---|---|
| `onTop(points: Plane[], z, P, closed?)` | 水平面上的折线。 |
| `lineOnTop(a, b, z, P)` | 水平面上的一条线段。 |
| `planOutline(plan, z, P, steps)` | 面上的圆角矩形轮廓，用于凹槽和嵌件（`insetPlan`）。 |
| `ring(cx, cy, r, z, P, steps)` | 面上的圆，用于螺钉环、装饰圈和座圈。 |
| `segment(a, b, P)` | 任意 3D 线段。 |
| `rise(at, z0, z1, P)` | 竖直线段。 |
| `pointsAt(points, P)` | 投影一组点，用于螺钉和铆钉的点。 |
| `dotGrid(x, y, cols, rows, gap, z, P)` | 投影得到的穿孔点阵。 |
| `topMatrix(at, z, P, along = "x")` | 一种变换，将文字平铺在顶面上，供 `faceTextSvg`/`FaceText` 使用。 |
| `sideMatrix(at, z, P, "left" \| "right")` | 同上，但位于竖直面上。 |

## 5. 零件库
| 函数 | 返回值 |
|---|---|
| `knurl(cx, cy, r, z0, z1, count, P, inset = 0.4)` | 圆柱可见半面上的竖线。 |
| `sideArc(cx, cy, r, z, P, steps)` | 圆柱侧面上水平圆的可见前半部分：接缝和环带。 |
| `sideSeam(plan, z, P, steps = 8)` | 盒体的对应版本：高度 `z` 处圆角 plan 的可见近侧半圈，绕过各个圆角，并恰好终止于盒体的竖直轮廓边。传入盒体自身的 `steps`，并将其作为盒体的 `inner` 绘制。这是在盒体上绘制焊缝、环带、盖缝或装饰线的方式：绝不要用从角点内缩的 `segment`。 |
| `ringSeam(ring, z, P)` | 适用于任意地面轮廓的 `sideSeam`（即你传给 `extrude` 的 ring）。 |
| `sideRing(center: Point3, r, "x" \| "y", P)` | 竖直面上的圆：孔、杆端、镜片。 |
| `coil(from, to, [cy, cz], r, turns, "x" \| "y", P)` | `{ back, front }` 两半弹簧，便于按 后 → 杆 → 前 的顺序绘制。 |
| `topTicks(from, to, step, every, edge, z, [minor, major], P, axis)` | 顶面上的 `{ minor, major }` 刻度线，从 `edge` 这条线沿 +y（或 +x）方向生长。 |
| `sideTicks(from, to, step, every, face, top, [minor, major], P, axis)` | 沿竖直面向下悬挂的刻度线。 |
| `radialTicks(cx, cy, r, count, every, z, [minor, major], P, from = 0, span = 2π)` | 表盘和转台刻度。角度 0 指向 −y，从上往下看按顺时针递增。 |

## 6. 运动部件
| 函数 | 作用 |
|---|---|
| `translateAlong(P, [dx, dy, dz])` | 一个 `"translate(x y)"` 字符串，按世界坐标偏移量移动一个预先构建好的组。用于滑架、抽屉、柱塞和升降机构。 |
| `holdStill(element, [dx, dy])` | 为 `element` 内每个 `[data-hold]` 元素施加反向平移，使裁剪区域保持原位，而其所在的组按 `[dx, dy]` 屏幕单位移动。每当移动含有 `G.rodOut` 裁剪的条目时，都用相同的偏移量调用它。 |
| `axisVector(P, [1, 0, 0])` | 一个世界单位对应的屏幕向量。用它把指针移动转换为世界坐标移动。 |

绕 z 轴的旋转无法通过屏幕变换完成：需要为每一帧或每一步重建旋转路径。对于表针、指针或小零件，这样做开销很小。

## 7. SVG 字符串（不依赖框架）
| 函数 | 说明 |
|---|---|
| `solidSvg(paths, { tone = "hi", crease = "faint", halo, lit, flat, className, inner })` | 当设置了 `paths.seamless`（平滑的车削着色、`sphereOf`）时，该组会带上 `data-seamless`，`ISO_CSS` 会为每个色调区域以其自身的颜色描边，宽度为 0.4，使众多相邻的色调片之间不出现细线接缝。`inner` 是额外的线条标记，放在轮廓线（`iso-edge`）之前，用于必须位于轮廓描边之下的接缝、焊缝和环带线；React 的 `Solid` 通过 prop 接收它。 |
| `lineSvg(d, { tone = "lo", dotted, dashed, flow, className, free })` | `flow` 让虚线动起来；用于沿路径移动的对象。`free: true`（或 `"start"`、`"end"`）会写入 `data-free`，告诉 `scripts/lines.mjs` 某个端点意在停在空白面上：例如代表印刷文字的细线、表针的尾部、指针的尖端。其他所有线端都必须落在某个对象上。 |
| `dotsSvg(points, { size = 0.5, tone = "mid", pulse })` | 一个点可以携带第三个值，即其不透明度（`[x, y, 0.4]`）；`dotsOf(..., { fade })` 正是借此让一圈螺栓点渐隐，而不是骤然中断。 |
| `fadedSvg(list, style)` | 绘制一组各自带有不透明度的线，`[{ d, alpha }]` 或 `[d, alpha]`，由 `ribsOf(..., { fade })` 返回。线条按不透明度以 0.05 为步长分组，每组放入一个 `<g opacity>`，不透明度低于 0.02 的线被丢弃。适用于任何成员朝轮廓边缘逐条渐隐的纹理：肋条、散热片、滚花、刻度细线。 |
| `fadeLineSvg(points, { fade = [start, end], tone = "lo", className, stops = 6 })` | 一条线（屏幕点），在其开头的 `start` px 和结尾的 `end` px 上渐隐，而非骤然中断（每个渐变段在其渐隐端带有 `data-free`，因此线条检查会通过）。每个渐变段沿自身弦线用 `userSpaceOnUse` 线性渐变描边（以 `stops` 步的 smoothstep，颜色取自 `var(--iso-figure-forge-<tone>)`，因此两种主题都适用），中间部分则是普通的 `lineSvg`，因此不会出现重叠的端帽、结点或接缝。适用于终止于面中间的纹理线：逐渐变浅的凹槽、未延伸到角点的焊缝、曲面上的细线。渐变段长度应短于该线的四分之一转折，因为线性渐变沿弦线变化。渐变 id 是路径的哈希值，因此同一条线绘制两次会共用一个 id。 |
| `wireSvg(from, to, { via = [], tone = "lo", dotted, dashed, flow, ends: "both" \| "from" \| "to" \| "none", size = 1.2 })` | 带端点圆点的连接线。 |
| `faceTextSvg(transform, text, { size = 3, tone = "mid", anchor })` | |
| `groupSvg(children, { class, transform, "data-part": … })` | |
| `figureSvg({ width, height, label, body, standalone: false \| "dark" \| "light", className })` | 即 `<svg>`。`label` 是无障碍描述：说明对象是什么、展示了什么。`className` 会添加到其 class 上，这在把它叠放在 canvas 之下时很有用（`rt-back`、`rp-back`）。 |

## 8. 卡片与页面
| 函数 | 说明 |
|---|---|
| `plateHtml({ fig, title, hint, readout, keys: [{ mark, label }], caption, body })` | 卡片。`mark` 可取 `raised`、`flat`、`lit`、`edge`、`dim`、`dotted`、`dashed`、`red`、`green`、`blue` 之一。readout 元素带有 `data-readout`，因此实时代码可以写入它。 |
| `pageHtml({ title, theme = "dark", body, script, width = 650 })` | 一个内联了 `ISO_CSS` 的独立文档。 |
| `kitScript()` | 来自 `scripts/inline-kit.mjs`。把它前置到 `script`，使页面在动画时可以调用 `lineOnTop`、`translateAlong` 等 kit 函数。 |
| `glScript()` | 来自 `scripts/inline-kit.mjs`。即 `kit/gl.mjs` 的源码（`GLSL_ISO`、`glCamera`、`glLayer`、`smooth`、`burst`、`settle`），在带着色器的页面上应内联在 `kitScript()` 之后：`script: kitScript() + glScript() + live`。它不依赖 kit，因此若页面的实时代码不调用任何 kit 函数，可以单独内联它（Raptor 使用 `glScript() + LIVE`）。所有内容都在同一个 module script 中，所以实时代码不得重复声明 `smooth`、`burst` 或 `settle`：第二个 `const smooth` 会导致 SyntaxError，使页面失效。 |
| `turnScript()` | 来自 `scripts/inline-kit.mjs`。去掉 `export` 的 3D 运行时（`TURN`、`TURN_CSS`），用于带实时零件的页面：`script: turnScript() + glScript() + live`。其内部标识符以 `t3`/`T3_` 为前缀，因此可以与 kit 和 WebGL 层一起内联。 |
| `ISO_CSS` | 全部样式。`kit/iso.css` 是同样的文本。 |

## 9. React 组件
来自 `kit/react/draw.tsx`，它是服务端安全的：

- `<Solid paths tone crease halo lit flat className inner />`（`inner` 是置于轮廓线之下的线条标记，与 `solidSvg` 相同）
- `<Line d tone dotted dashed flow free />`
- `<Wire from to via tone dotted dashed flow ends size />`
- `<Dots points size tone pulse />`（一个点可以带有不透明度 `[x, y, alpha]`，与 `dotsSvg` 相同）
- `<FaceText transform size tone anchor>text</FaceText>`
- `<IsoFigure width height label>` …svg 子元素… `</IsoFigure>`
- `<Plate fig title hint readout keys caption>` …图形… `</Plate>`

来自 `kit/react/live.tsx`，它标记为 `"use client"`：

- `useReadout()` 返回 `{ anchor, say }`。把 `anchor` 放在根元素上；`say(text)` 会写入卡片的 readout。
- `useLoop(tick: (dt, calm) => keepGoing, running)` 在 `running` 为真且 `tick` 返回 true 时运行帧循环。它返回 `kick()` 用于重新开始。
- `follow(current, target, dt, seconds, calm)` 是指数缓动。
- `spring(state, target, dt, stiffness, damping, calm)` 是分步积分的弹簧。稳定后返回 true。
- `useEased(target, seconds)` 以 React state 的形式返回一个缓动后的数值。适合小图形。
- `useInView(ref)`、`useStillness()`、`asksForStillness()`。
- `Stage` 是 `IsoFigure` 使用的包装组件。它添加 `data-inview` 以支持 CSS 动画。

## 10. 任意轴上的回转零件（`kit/lathe.mjs`）
`kit/iso-kit.mjs` 构建立于地面的棱柱。`kit/lathe.mjs` 则围绕**任意**轴车削一个轮廓，用于钟形罩、腔体、法兰、阀体、泵蜗壳、管件、倾斜放置的执行器以及竖直面上的连接件。它返回与 `slabOf` 相同的 `SolidPaths`，因此可由 `solidSvg` 绘制。用 `import * as G from "../../kit/lathe.mjs"` 导入。

**坐标系（frame）。** 一个 frame 是 `{ o, a, u, v }`：原点、单位轴向量，以及两个单位径向方向。零件上的点为 `(s, r, angle)`：`s` 是沿轴从 `o` 起的距离，`r` 是到轴的距离，`angle` 是从 `u` 转向 `v` 的角度。

| 函数 | 作用 |
|---|---|
| `frameAlong(o, a)` | 过 `o` 且以 `a` 为轴的坐标系，`u` 和 `v` 由函数自动选取。用于任意角度的管道、凸台和法兰。 |
| `frameOf(o, a, u, v)` | 径向方向显式指定的坐标系，因此角度具有明确含义：`G.frameOf([0, 0, z], [0, 0, 1], [1, 0, 0], [0, 1, 0])` 使角度 0 指向 +x。 |
| `pointOf(F, s, r, angle)` | 对应的世界坐标点。 |
| `radialOf(F, angle)`, `tangentOf(F, angle)`, `angleToward(F, direction)` | 坐标系中的方向，以及朝向某个方向的角度。 |

**实体（solids）。** 子午线（meridian）是沿轴排列的 `[s, r]` 点列表。添加第三个元素（`[s, r, 1]`）可标记一个平滑环，此处不会绘制折线。将其用于钟形或圆顶等曲面轮廓。只要子午线含有任一平滑顶点，就会自动采用平滑着色（`smooth` 默认为 `"auto"`，即 `softOf(meridian)`）；传入 `smooth: false` 可关闭，传入 `true` 或 `{ rows }` 可在没有平滑顶点的轮廓上强制开启，传入 `{ slope }` 或 `{ slope, radius }` 则用于解析曲线。

**平滑着色。** 不使用它时，每一排小面都只有一种平板色调，曲面轮廓会呈现阶梯状的色块（Raptor 的第一版钟形罩和喉部就是这样，审查者一眼就看出来了）。启用 `smooth` 后，每段子午线的侧面都根据插值法线着色：色调边界变成真正的等光（iso-light）曲线，在 `rows` 个层级上采样，每个色调区域输出为一个多边形，从而在整个零件上形成平滑连续的曲线。
- `smooth: true` 用单调三次 Hermite 曲线对每段连续平滑顶点（`[s, r, 1]`）进行插值（Fritsch–Carlson 斜率：轮廓转向处为零，其余位置取加权调和平均），并将该曲线同时用于法线、色调片、轮廓线和凸包，不断重采样直到与弦线的偏差小于 0.2 px。这样着色与轮廓描述的是同一形状，法线只会在轮廓转向处变号。适用于任何含平滑顶点的轮廓：圆顶、喉部、锥体、阀体鼓包、火焰锥。（自然样条在峰值附近会过冲；在阀体鼓包上，它让色调带在零件上呈锯齿状。）
- `smooth: { slope }` 从解析式 `dr/ds` 取得法线，因此被切成多个环带的零件共享同一法线场，色调曲线在环带接缝处不会出现台阶。仅提供 `slope` 时，轮廓点之间以直线相连，因此需要密集采样解析式 `r(s)`（喉部取 20–30 个节点），并且束腰形零件的轮廓线使用相同的 `slope`，这样外形也遵循真实曲线。
- `smooth: { slope, radius }` 还从解析式 `r(s)` 取得曲面本身：色调片、凸包和轮廓线在节点之间都遵循 `radius`，因此一个环带只需两个节点。`bandsOf` 正是把这一配置传给每个环带。
- **手工输入的节点不是曲线。** 单调 Hermite 仅是 C1 连续：其 `dr/ds` 是分段二次函数，在每个节点处趋于平台、在节点之间又会过冲，因此色调带会先停滞再突进，形成扇贝状的阶梯。Raptor 的喉部（`[128, 31, 1], [134, 27.6, 1], …`）在 5× 放大下就暴露了这一点。任何大于管件的曲面零件都应使用解析轮廓和 `smooth: { slope }`：喉部为 `r = √(24.2² + (c·(s − 146))²)`，火焰锥为 `r = 48·(1 − x)^0.8` 并在尖端收拢到 `r = 0`，阀体鼓包为椭圆，万向节圆盘为 `18.4 − a·|s − 297.5|⁴`。审计中的 `wobble` 会列出所有未使用 `slope` 平滑、且 `dr/ds` 在两端之间发生转向的轮廓。
- `rows`（默认 6）是沿每个线段的起始采样数。随后不断细分排数，直到每个色调边界与直弦的偏差都在 `error`（0.35 px）以内，并且 band 数量发生变化的位置细分到 `depth`（8）级或屏幕上的 `fineness`（0.1 px），以先到者为准；这样出现或消失的色带会以零宽度的细条形式产生，而不是以直线切口结束。然后，每个色调在其自身区域数量保持不变的范围内输出为一个多边形，贯穿零件的所有子午线段和平滑节点，只有数量变化处的那个色调才做桥接；时隐时现的色带不再把其他色调切成一排排。这让一个小车削球体的体积大约减半，并消除了排间接缝。可见性使用所绘制小面的法线，因此色调总能延伸到轮廓线；每个色调多边形都按相同方向绕序，所以同一色调的重叠部分不会相互抵消形成空洞。
- 结果被标记为 `seamless`（见 `solidSvg`）。平端面（`s` 不变的环）保留其小面着色。

| 函数 | 作用 |
|---|---|
| `lathe(meridian, F, P, { steps = stepsFor(rMax, 32, 160, scaleOf(P)), fill = "auto", hole = null, bevel = 0, rims = "all", smooth = "auto", waist = 0.5 })` | 通用的旋转体。小面按 kit 的光照以四种色调着色，并像 `extrude` 一样分档。`fill: "auto"` 使用各环的凸包，除非真实轮廓线位于凸包内侧超过 `waist` px（如喉部、线轴形零件）；此时用两侧的 `silhouettePoints` 并以可见的端面圆弧连接，来填充和勾勒零件（仅在轮廓线沿整个侧面连续不断时如此：若零件表面某处正对观察者，例如阀体鼓包以直角离开颈部，则回退到凸包，因为把断开的片段连起来会画出杂散的三角形）；`"surface"` 强制采用前者，`"hull"` 强制采用凸包；`fill: "facets"` 只填充可见小面且不绘制轮廓线，适用于从内部观察的凹形或开放形状。`hole: [s, r]` 在填充和轮廓线上挖出一个圆孔，用于管子端部。`bevel` 从封闭端面（位于 `r = 0` 的子午线端点）向内添加一条高光。`rims` 决定是否在端环上保留轮廓线：`"all"`、`"none"`、`"first"`、`"last"` 或 `"ends"`。只有沿首环或末环的凸包边会被去掉；沿内部环的边始终保留，因此侧面轮廓保持完整。 |
| `solidOf(profile, F, P, options)` | 在两端将轮廓封闭到轴线，并根据最大半径选取 `steps`。这是制作车削零件的常用方式：`G.solidOf([[0, 12], [6, 12], [8, 9, 1], [20, 9]], F, P)`。 |
| `bandOfProfile(profile, F, P, options)` | 无端盖的开放环带，用于把长零件拆成可进行深度排序的一段。更推荐 `bandsOf`，它可一次性切开整个零件。 |
| `bandsOf(profile, cuts, F, P, { slope, radius, steps, rows = 6, rims = "none", fill = "auto", samples = 72 })` | 一个曲面零件（`s` 沿 `profile` 递增）在 `cuts` 指定的 `s` 值处被切成可进行深度排序的环带，各环带共享同一法线场、同一曲面和同一小面数量。传入解析的 `slope` 和 `radius`，或两者都不传：此时 `profileCurve(profile)` 会根据轮廓生成它们（在每个连续平滑节点段上采用单调 Hermite，其余部分为直线），因此任何环带都不会有自己独立的端面斜率。返回 `{ bands, sidesOf, radius, slope, steps, s0, s1 }`。每个环带是 `{ s0, s1, profile, paths, outline, seam }`：`paths` 已可直接交给 `solidSvg`，其轮廓线已被清除；`outline` 是该环带自身的弦线轮廓（需要时可用，Raptor 裙边的最后一段保留了它）；`seam` 是与下一个环带相接处的可见圆弧（放入 `inner`）；`profile` 则是供审计记录的内容（`A.solid(F, band.profile, { radius })`）。`sidesOf(from = s0, to = s1, { ends = false \| true \| "first" \| "last", count = samples })` 返回 `{ d, points }`：该区间内零件的两条解析侧边合并为一条路径，可选地在其两端附上可见的端面圆弧，此外还有供记录的 3D 点（`points.map((list) => A.tube(list, 0.4 / scale))`）。把 `d` 作为一个条目绘制，并相对环带施加很小的深度偏置，这样轮廓线就是一条连续的曲线。 |
| `profileCurve(profile, { slope, radius })` | 对于 `s` 递增的轮廓，返回 `{ s0, s1, radius(s), slope(s) }`：即 `smooth` 所绘制穿过的曲线。若 `s` 不递增则抛出异常，因为轮廓中的台阶属于折线，应归入另一个实体。 |
| `outlineOf(meridian, F, P, { steps, fill, hole, rims, smooth, waist })` | 只返回 `lathe` 的 `fill` 和 `outline`，不含着色，适用于轮廓线另行绘制的零件。 |
| `softOf(meridian)` | 只要任一顶点标记为平滑，就返回 true。 |
| `disc(s0, s1, r, F, P, options)` | 轴上的短圆柱：圆盘、法兰、凸台、销、堵头。 |
| `ringBand(s0, s1, rIn, rOut, F, P, options)` | 有厚度的圆环：围绕某物的法兰或套环。 |
| `stepsFor(radius, least = 16, most = 112, scale = 0)` | 小面数量。给定 `scale`（每单位对应的屏幕 px，即 `scaleOf(P)`）时，它会让每个小面在屏幕上约为 3 px 长；当不传入 `steps` 时，`disc`、`ringBand`、`solidOf`、`bandOfProfile` 和 `lathe` 会使用这一数值（32–160）。小面只决定色调填充：轮廓线、端面环、折线和高光都按约 1.5 px 从真实圆上采样，并恰好终止于面背向观察者的位置。 |
| `saddleOf(F, a, start, s1, P, { steps })` | 鞍形垫块：沿 `F.a` 方向、半径为 `a` 的圆柱，从曲面宿主表面延伸到 `s1` 处的平面。`start(angle)` 给出每条母线离开宿主的位置（可通过对宿主的 `sdf` 二分求得），当宿主是垂直于 `F.a` 的圆柱时也可以是一个数值 `R`（此时 `saddleStart(R, a, angle)` 给出每条母线的起点）。填充部分是其可见小面与端面的并集，轮廓线由两条侧母线、鞍形曲线的可见部分和端面边缘组成，因此它沿真实交线与宿主相接。凡是在曲面上使用平法兰会留下边缘缝隙的地方，都应把法兰安放在它上面。 |
| `prismOf(F, polygon, s0, s1, P)` 和 `stadium(r0, r1, offset)` | 在坐标系的 `u`、`v` 平面内，将任意凸 `[x, y]` 多边形沿 `F.a` 拉伸而成的棱柱，带小面色调，以凸包作为填充和轮廓线，仅在尖角处绘制折线。`stadium` 是两个圆的凸包，用于连接电机与执行器的齿轮箱板。 |
| `sphereOf(centre, r, P, { steps = 48 })` | 具有精确平滑色调的球体：每个色调区域都是球冠的投影凸包，因此只需四个小多边形，而无需车削轮廓。用于杆端轴承、三通接头和旋钮。它是 `seamless` 的。 |
| `silhouettePoints(profile, F, P, { samples = 72, slope, radius })` | 以 3D 点列形式返回 `silhouetteOf` 的两条侧边，供审计记录轮廓形状。 |
| `silhouetteOf(profile, F, P, { samples = 72, slope, radius })` | 穿过 `profile`（`[s, r]` 点，线性插值）的旋转曲面的两条解析侧边，以两条折线组成的一条路径返回：即曲面背向观察者的那些点（`cos(θ − φ) = r′·aV/|V⊥|`）。用它可在由环带构成的零件上绘制一条连续的轮廓线。曲面正对观察者处（`|c| > 1`）会跳过采样。传入解析的 `slope`（与环带着色所用的相同），这样边缘就不会在每个轮廓点处出现折角。 |

**曲面上的线条与点。** 这些只绘制朝向观察者的部分。`slope` 是该环处曲面的 `dr/ds`，因此圆锥或钟形面上的线条会在真实曲面背向观察者处隐藏。

| 函数 | 作用 |
|---|---|
| `arcOf(F, s, r, P, { slope = 0, steps, least = 0.02, inward = false, from = 0, to = 2π, trim = 0.3 })` | 曲面上某一环的可见圆弧：接缝、环带、焊缝、唇边。轮廓边缘（limb）的角度可精确求解（`t = φ ± acos(c)`），每个终止于轮廓边缘的端点都会缩短 `trim` px，使其圆端帽留在轮廓描边之内。`inward: true` 绘制在内表面上看到的圆弧，例如喷嘴内壁。`least: -1` 给出整个环。接缝应绘制在轮廓线*之下*：`solidSvg(paths, { inner: lineSvg(arcOf(…), { tone: "faint" }) })`。若把淡色接缝附加在实体之后，其端帽会盖住边缘描边，并在每条接缝处给轮廓刻出缺口。 |
| `circleOf(F, s, r, P, steps)` | 完整的闭合圆，例如端面环、孔或要填充的空洞。 |
| `ribsOf(F, s0, s1, r, count, P, { phase, twist, least = 0.12, r1 = r, fade, seams })` | 可见的轴向线条：沿任意轴的滚花、肋条或散热片。`twist` 使它们呈螺旋状，`r1` 让它们沿锥面延伸。使用 `fade: [lo, hi]` 时返回 `[{ d, alpha }]`，每条肋的不透明度是其朝向观察者程度的 smoothstep，因此整组肋条朝转折处渐隐，而不是在 `least` 处骤停。用 `fadedSvg` 绘制它们。`seams: true`（或 `"first"`、`"last"`）会把 `s0` 和 `s1` 处的接缝圆弧加入结果（不透明度为满），这样一排肋条与其终止处的接缝始终共享同一个 `s`；仅在肋条终止于台阶或已绘制的环带端时才关闭它。 |
| `rodOut(F, from, to, r, P, { stroke, ...latheOptions })` | 一根从 `s = from` 处密封套中滑出的杆（`F.a` 指向外侧），静止时其顶端在 `to`，最多可再向外伸出 `stroke`；同一根杆也可缩回套内。返回 `{ paths, clip, from, to, stroke, reach }`：`paths` 是从 `from − stroke` 到 `to` 的一根杆，`clip` 是覆盖从密封套端面到 `to + stroke` 的杆的路径。绘制 `<clipPath id><path data-hold d=clip/></clipPath><g clip-path=url(#id)>solidSvg(paths)</g>`，移动条目，调用 `holdStill`，并记录 `A.slide(F, from, to, r)`（`craft.md` 第 3 节）。 |
| `spokesOf(F, s, r0, r1, count, P, { phase, sweep, from, to })` | 面上的径向线，用于叶片和涡轮叶片。 |
| `dotsOf(F, s, r, count, P, { phase, slope, least = 0.08, all = false, fade })` | 可见侧一圈螺栓的屏幕点。把它们传给 `dotsSvg`。正对着看的端面使用 `all: true`。`least` 远大于 0 时会让点圈停在曲面中间；改为传入 `fade: [0.04, 0.42]`，各点就会带有递减的不透明度。 |
| `fadeOf(value, [lo, hi])` | 两种渐隐效果共用的 smoothstep。 |
| `facingOf(F, angle, P, slope)` | 该角度处的曲面对着观察者的程度。正值表示可见。 |

**3D 路径**，用于管道和线缆。

| 函数 | 作用 |
|---|---|
| `fillet(points, radius, perArc = 7, { P, tube, margin = 1.3 })` | 用大小为 `radius` 的弯曲对折线的每个转角做圆角处理，并限制在可用空间内（较短一段的 0.48）。先把管道布成几段直线，再做圆角。给定 `P` 和 `tube`（管道半径）后，每个转角的弯曲量增长为 `margin · tube / (0.7 · f²)`，其中 `f = |n · V|` 表示弯曲平面正对观察者的程度：侧视的弯曲投影半径为 `R·f²`，一旦小于管道自身半径，轮廓就会自相交折返。各直线段仍会对弯曲做截断，因此朝向观察者的接口旁的转弯需要较长的直线段或弯头管件。 |
| `resample(points, spacing)`, `pathLength(points)`, `cut(points, from, to)` | 等距重采样、总长度，以及按弧长切出的子路径。 |
| `pointAlong(points, at)`, `tangentAlong(points, at)` | 给定弧长处的点与方向。用于在路径上放置法兰、环带、阀门和卡箍。 |
| `spiral(F, s, r0, r1, a0, a1, steps = 28)` | 逐渐扩大的螺旋线的 3D 点，例如泵蜗壳。把它们连同半径函数一起传给 `tubePieces`。 |
| `arcPoints(F, s, r, a0, a1, steps = 24)` | 围绕一个环的 3D 点，例如歧管、喷淋环或线束走线。 |

**相机与向量。**
- `viewOf(P)` 是指向观察者的单位方向，因此 `dot3(p, viewOf(P))` 等于 `depthOf(p, P)`。
- `lightOf(P)` 是 kit 的光照方向。
- `scaleOf(P)` 是每世界单位对应的屏幕单位数。
- `toneOf(normal, P)` 和 `bandOf(score)` 给出四色调的分档。
- `hullOf(points)` 和 `runsOf(flags)` 是该模块自身使用的凸包与区间辅助函数。
- 向量辅助函数有 `dot3`、`add3`、`sub3`、`mul3`、`len3`、`unit3`、`cross3` 和 `lerp3`。

**用环带表示长曲面零件。** 用 `bandsOf` 切割它，使每个环带都能与缠绕其上的管道进行深度排序。每个环带共享零件的 `steps`、法线场和曲面，因此色调曲线在每处接缝都不会出现台阶；轮廓线来自 `sidesOf`，是一整条曲线，而不是每带一条、在每个接缝处折角的弦线。Raptor 的钟形罩：
```js
const BELL = G.bandsOf([[3.2, bell(3.2)], [116, bell(116)]], [14, 28, 44, 60, 76, 92, 106], ENGINE, P, { radius: bell, slope: bellSlope, steps: 96, rows: 8 });
BELL.bands.forEach((band, index) => put("nozzle", ex(ENGINE, (band.s0 + band.s1) / 2), S(band.paths, { tone: "hi", inner: index === 2 ? Ln(band.seam, { tone: "faint" }) : "" }), { shapes: [record(A.solid(ENGINE, band.profile, { radius: bell }))] }));
const SIDES = BELL.sidesOf(3.2, 106, { ends: "first" });
put("nozzle", ex(ENGINE, 105), Ln(SIDES.d, { tone: "hi" }), { bias: 0.2, shapes: SIDES.points.map((points) => A.tube(points, 0.4 / KS)) });
```
不要用手写的 `bandOfProfile` 分别调用、基于两节点弦线并各自做 Hermite 拟合来构建环带：那样每个环带都有自己的端面斜率，色调在每处接缝出现台阶，弦线轮廓也会在接缝处折角。

**常见陷阱。**
- 当零件未做平滑处理时，**四色调量化会跟随每一排小面的斜率**。把每个曲线节点都标记为平滑（`[s, r, 1]`），着色就会自然跟随；若轮廓由硬节点组成却仍描述一条曲线，则需要 `smooth: true`。对切成环带的零件使用 `bandsOf`。
- **平滑着色开销更大。** 一个使用 `smooth` 的小车削球约需 9 KB；`sphereOf` 不到 3 KB。球体使用 `sphereOf`，小零件上保持较小的 `rows`。

## 11. 管道、管筒与线缆（`kit/tube.mjs`）
```js
import { tubePieces, tubeSvg, runsOf, crossingsOf } from "../../kit/tube.mjs";
```
| 函数 | 作用 |
|---|---|
| `tubePieces(points3, radius, P, { maxLength = 30, spacing = 2.2, closed = false, breaks = [], gaps = [], caps = true, stripes = "auto" })` | 将一条 3D 路径切分为长度不超过 `maxLength` 世界单位的多个块。每一块都绘制为一条 2D 带状图形：纸色的主体、朝向光源的高光带、背光侧的阴影带，以及两条边缘线。相邻块重叠 0.5 单位，边缘线与主体取自同一段重叠区间，因此接缝处既不会出现缝隙，也不会在轮廓上出现缺口。在每个开放端，高光和阴影比主体多延伸 0.5，使条带覆盖其下主体经抗锯齿处理的切口，而自身的切口恰好落在相邻块相同的条带上；每一帧的法线都是沿整条路径的中心差分，因此两个块的重叠处条带完全重合（若两者在同一条线上截断，蜗壳的阴影带就会在每个接缝处出现一条细线）。`radius` 可以是数值，也可以是 `t` 的函数（`t` 从 0 到 1 沿路径变化），用于锥度和蜗壳。`breaks` 是某块必须终止的弧长位置（在交叉处，或管道绕过零件折返处）。`gaps` 是不绘制的 `[from, to]` 弧长区间，因为那里被套环、卡箍、阀门或管件覆盖；管道在间隙两侧平口终止。紧邻间隙的每个端面都会获得一个椭圆端帽（即投影横截面，其外侧半圆作为一条边），路径自身的两个端点也是如此，除非你传入 `caps: false`（或 `[start, end]`，例如 `[false, true]` 用于起点隐藏在三通套环内的支管），这样管道就能沿正确的曲线与法兰面相接，而不是平直切口。高光和阴影条带随端帽变化：端面背向观察者时延伸到椭圆的外半侧，端面朝向观察者时延伸到其内缘（作为一条边绘制），因此没有条带会在端点前戛然而止。没有间隙的闭合路径会把首块和末块相互环绕。返回 `[{ mid, body, shine, shade, edges, wide, points, radii, ends, from, to }]`：`mid` 是该块在世界空间中的中心点，用于深度排序；当路径在屏幕上足够宽、能显示高光与阴影带时 `wide` 为 true（这是根据整条路径最宽处一次性判定的，因此锥形管不会在某个块接缝处突然失去条带；`stripes: true` 或 `false` 可覆盖该判定）；`points` 和 `radii` 是该块的 3D 中心线和半径（记录下来供审计使用）；`ends` 标明哪些端是真正的端点，而非与相邻块的接缝。 |
| `tubeSvg(piece, { tone = "hi" })` | 将一块绘制为 `<g class="tb">`。高光和阴影只出现在 `wide` 块上，随后是该块的环纹（`.tb-ring`），最后是边缘线。 |
| `tubePieces(…, { rings: { pitch = 3, twist = 0, cross = false, fade = [0.1, 0.55], phase = 0, steps = 16, tone = "lo" } })` | 沿管道截面分布的纹理：编织层、波纹、胶带缠绕或铠装。站点从路径起点起每隔 `pitch` 个 3D 弧长单位设置一个（`phase` 使其偏移），因此图案在每个块接缝处都连续；每个站点绘制为该处截面的可见前弧，并拆成若干短段，其不透明度为 `fadeOf(facing, fade)`，使纹理朝两侧轮廓边缘渐隐，而不是以硬边结束。`twist`（以半径为单位）把每个环变成螺旋线，从一侧边缘推进到另一侧边缘的跨度即为该值；`cross: true` 添加反向螺旋，形成编织效果。环纹会覆盖每个块的条带伸出部分，因此接缝处后绘制的块会在自身主体切口上画出相同的图形；环纹终止于真实端面和间隙面（环纹距端面保留三分之一螺距，螺旋线则终止于端面）。每一块都带有 `rings: [{ d, alpha }]`；`ringsSvg(rings, tone)` 可单独绘制它们。 |
| `runsOf(total, gaps)` | 长度为 `total` 的路径扣除 `gaps` 后实际绘制的 `[from, to]` 区间。把每个区间作为独立管道记录下来供审计使用。 |
| `crossingsOf(points, centre, axis, radius)` | 路径穿过卡箍或套环圆盘时的弧长（即过 `centre` 且垂直于 `axis` 的平面、位于 `radius` 范围内的位置）。把每处转换为一个等于卡箍厚度的间隙。 |

`.tb-body`、`.tb-shine` 和 `.tb-shade` 的填充是 `ISO_CSS`（以及 `kit/iso.css`）的一部分，因此 `tubeSvg` 在任意 kit 页面上无需额外 CSS 即可工作。只有在需要重新设置管道样式时才在页面 CSS 中覆盖它们，Raptor 对特定零件正是这样做的（`.it[data-on] .tb-body`）。

**管道的深度排序。** 管道在零件之间穿行时会经过多个深度，因此每块都应按其自身深度绘制：把它放入条目列表，使用键 `G.dot3(piece.mid, G.viewOf(P))`，放在它所经过的实体附近。管道在相邻零件间穿插时使用较短的块（`maxLength` 6–18），平放在地面上的环则使用长块（400）。要把管道分配到不同 SVG 层，可检测 `piece.mid`。波纹水槽的电机线缆分三路：跨过桥架的块（`piece.mid[2] > Z.top - 1 && piece.mid[1] < IN.y + IN.d - 10`）放到横杆之前的前层 SVG，其余位于边框之上的部分放到近端端帽之后的前层 SVG，沿支腿下行到控制盒的那段放到中层 SVG。它的灯具线缆把悬在底座边缘之外的块（`piece.mid[1] < BASE.y - 0.2`）送到后层 SVG。在像 Raptor 这样密集的图形中，不要靠肉眼调整这些键：记录各块，让 `orderKeys`（第 12 节）来判定。

**任何包裹管道的东西都会把它切断。** 套环、环带、波纹盘、卡箍或阀体都比其所在的管道更宽。如果管道作为一个整块穿过它，那么该块既在套环之后又在其之前，没有任何键能对二者排序：要么套环遮住管道的近侧，要么管道画在套环的端面上。应在套环处给管道留出间隙（`gaps: [[at - t/2, at + t/2]]`）：远侧块终止于套环背面，近侧块起始于其正面，两者都能干净地排序。Raptor 的 `pipe()` 对自己的端法兰、环带、波纹管和阀门这样做，`cable()` 则通过 `crossingsOf` 对线束卡箍这样做。

Raptor 的 `pipe()` 辅助函数是一个很好的范式：
1. 用 2.6 × r（至少 3）的弯曲量对控制点执行 `fillet`。阀门或波纹管需要一段直管，其长度至少等于阀体长度加上两处圆角切除量（各为 `r_bend · tan(turn / 2)`）；把它放在弯曲处，两端就会切入管道。
2. 先算出各套环的位置（端法兰、环带、波纹盘、阀体），并把它们的区间作为 `gaps` 传入。
3. 对路径执行 `tubePieces`，记录每一块的 `points` 和 `radii`，并把每段绘制区间作为管道记录供审计使用。
4. 绘制这些套环，并将其归属（`owner`）设为该管道，这样审计就不会把管道自身的法兰算作碰撞。

`cable()` 会在留在自身组件的一端添加端点圆点，在落到另一组件的一端添加连接器外壳（`shells: [start, end]`），这样图形拆开后每根线缆仍终止于某个对象。两个辅助函数都接受 `free: [start, end]`，用于图形拆开时会脱离安装座的一端，并使用 `{ P, tube: r }` 做圆角（见 `fillet`）。必须从正对观察者的接口引出的线以 `elbow` 起始（凸台上的一个球体，两个接头处均为球面边缘，线条从球体通向下一个点），这样转弯就发生在管件内部。`pipe()` 把每个端法兰的背面放在路径端点上，并可以用 `coupling`（快插接头处的活接头螺母）代替法兰来结束一条线。

## 12. 审计（`kit/audit.mjs`）
```js
import * as A from "../../kit/audit.mjs";
```
**一行式接入。** 创建一个记录器（recorder），让每个绘制辅助函数把条目和形状记录进去，确定各键，最后用 `auditOrExit` 结束构建：
```js
const R = A.recorder(P, { order: STAGGER, spring: SPRING });
R.put({ piece: "base", at: centre, bias: 0.1, svg, shapes: [R.solid(A.slab(plan, 0, 6, { name: "base.plate" }))] });
R.route("base.cable", route, 0.6, { piece: "base", gaps, limp: true });
A.settle(R, P);
R.items.sort((a, b) => a.key - b.key);
A.auditOrExit(R, P, { crowd: [] });
```
随后 `node build.mjs --audit` 会打印报告，并在任一项失败时以非零状态退出；不带该标志时 `auditOrExit` 立即返回。不会拆解的图形不传入 `order`，所有拆解检查都退化为静止姿态。

| 函数 | 作用 |
|---|---|
| `recorder(P, { order = [], spring = {}, ground = grounded })` | 返回 `{ items, solids, tubes, routes, put, solid, route, nameFor }`。`put({ at, bias, key, name, piece, move, ride, shapes, ...rest })` 添加一个已绘制的条目（除非你传入 `key`，否则其键为 `dot3(at, V) + bias`；其余字段如 `svg`、`route` 和 `chunk` 会保留在条目上），并用该条目的 `move`、`ride` 和 `piece` 标记其形状。`solid(shape)` 记录一个形状并将其返回，供条目的 `shapes` 使用，或用于绘制在排序层之外的静态零件。`route(name, points, radius, { owner, touch, bundle, limp, gaps, closed, ends, rims, free, piece, move, ride })` 记录一根管道或线缆：在 `gaps` 之间的每段绘制区间记录一条管道，带上其 `tips`、`tipAxes`、`tipRims` 和 `free` 端，此外还记录路径本身供 `folds` 和 `crowding` 使用。`nameFor(base)` 为重复名称编号（`base`、`base#2`……）。`order` 和 `spring` 是实时页面的错位时序（stagger）与弹簧参数。 |
| `explodeStates(order, spring, { uniform = 10, stride = 4 })` | 返回 `{ depth, frames, apart }`：深度求解器的状态（均匀份额、每隔 `stride` 帧取一帧的重放帧，并在每个错位边界处加入反向过程，以及前缀状态）与间隙检查帧（所有重放帧加上前缀状态）。没有零件拆解时返回 `{ depth: [0], frames: [] }`。 |
| `settle(R, P, { states, skip = sameRun, ...overlapOptions })` | 运行 `overlapsOf` 和 `orderKeys`，并把键写回各条目。它保持条目原有顺序，因此你可以在之后对 `R.items` 排序。每次构建都要运行它。 |
| `audit(R, P, { allow, crowd, cover, ground, frames, apart })` | 对记录的形状执行下面所有检查，汇总为一个结果供 `report` 和 `failures` 使用：静止、拆解及每一帧的间隙，实体间隙，静止和拆解时的拥挤情况（也会与细长实体比较），替代形状（stand-in shapes），端点，松脱端，折返，自相交，摆动，安放，支撑和深度顺序。`allow` 豁免深度对，`crowd` 豁免拥挤对，`cover` 豁免替代形状条目。它看不到线条标记：为此需在页面上运行 `scripts/lines.mjs`。 |
| `auditOrExit(R, P, { flag = "--audit", argv, ...auditOptions })` | 带该标志时：执行 `audit`，打印报告和一行摘要，并在任一失败时设置 `process.exitCode = 1`。 |
| `sameRun(a, b)`, `grounded(shape)` | 同一路径中相邻的块（在重叠检查中跳过），以及默认的地面（meta 中带有 `ground: true` 的形状，或名称以 `stand.` 开头的形状）。 |
| `keyAt(item, state, V)`, `labelOf(state)`, `cameraBasis(P)` | 条目在某个拆解状态下的排序键（`key + lift · share`）、状态的可打印标签，以及相机的屏幕向右、屏幕向下和朝向观察者的单位向量 `{ R, D, V }`，供你自己编写探针使用。 |

一张细节丰富的图形会以肉眼难以察觉、直到审查者放大才暴露的方式出错：管道或线缆在静止状态或拆解的任意一帧中穿过某个物体，法兰悬空脱离安装座，零件悬在空中或陷入相邻零件，路径在屏幕上折返或收缩成一点，折弯或端点落在另一条线的轮廓上，图形拆开时线缆端头悬空，以及两个重叠对象绘制顺序颠倒。审计会从真实几何出发逐一度量这些问题。在 Raptor 上（478 个条目、1,119 个深度状态、约 4,400 个用于间隙检查的重放帧与前缀帧），每次构建计算键约需一分钟，完整的 `--audit` 总共约三分钟，其中大部分耗时在逐帧间隙检查上。

**形状。** 在构建时为你绘制的每个对象记录一个形状，以世界单位表示：

| 构造函数 | 形状 |
|---|---|
| `solid(F, profile, { radius, ...meta })` | 车削零件：轮廓在两端封闭到轴线，即你传给 `solidOf` 的同一个 `[s, r]` 列表。连续平滑节点段沿着绘制时使用的同一条 Hermite 曲线追踪（或像 `bandsOf` 的环带那样沿 `radius(s)` 追踪），因此记录的是绘制出的曲面，而不是其弦线。 |
| `lathe(F, meridian, { radius, ...meta })` | `G.lathe(meridian, F, P)` 的形状，采用相同的追踪方式：适用于任意闭合子午线（环、阀体、罐体）。 |
| `body(F, polygon, meta)` | 绕 `F` 旋转的任意闭合 `[s, r]` 多边形，按原样采纳。位于轴线上的边不算曲面，因此圆盘深处的一点也能测得其真实深度。 |
| `disc(F, s0, s1, r, meta)`, `ring(F, s0, s1, rIn, rOut, meta)` | 法兰、凸台、销、套环。 |
| `box(min, max, meta)`, `orientedBox(centre, axes, half, meta)` | 方形块；45° 放置的梁。 |
| `slab(plan, z, height, meta, steps = 8)`, `extruded(ring, z, height, meta)`, `cylinder(cx, cy, r, z, height, meta)` | `slabOf`、`extrude` 和 `cylinder` 的形状：同样的圆角 plan 或任意多边形环（无论是否凸）立于地面，因此圆角甲板角或 L 形支架都能按绘制原样接受检查。 |
| `prism(F, polygon, s0, s1, meta)` | `G.prismOf` 的形状：坐标系 `u`、`v` 平面内的任意多边形沿 `F.a` 拉伸而成。 |
| `traced(meridian, { radius, error = 0.02, depth = 6 })` | `solid` 和 `lathe` 所记录的多边形。 |
| `ball(at, r, meta)` | 球体与端点圆点（世界单位 `size / scale`）。`meta.flats: [[nx, ny, nz, d]]` 用于切出平面（保留半空间 n·(p − c) ≤ d）：`sdf` 为 `max(\|p − c\| − r, n·(p − c) − d …)`，曲面采样包含各平面的边缘，`boundsOf` 不变（保守估计）。3D 模式的关节球按此记录。 |
| `tube(points, radius, meta)` | 带半径的管道或线缆中心线（半径可以是数值、0..1 的函数，或逐点列表）。 |
| `slide(F, from, to, r, meta)` | 从 `from` 处密封套中滑出的杆（一个从 `from` 到 `to` 的 `disc`）。在拆解或行程状态下摆放时，它不是平移，而是从密封套端面拉伸到 `to + offset · F.a`，这样每项检查看到的都是实际绘制出的杆。把它放在运动条目上（即带有行程 `move` 的那个）。 |
| `moved(shape, offset)`, `sdf(shape, p)`, `boundsOf(shape)` | 辅助函数：平移、有向距离（内部为负）、世界包围盒。 |

`meta` 携带 `name`（用于报告，并按前缀匹配：`"nozzle.bell*"`）、`owner`（管道自身的法兰、环带和阀门）、`touch`（管道可以有意接触的对象名称，例如线束周围的卡箍）、`bundle`（同一线束内的线缆可以并排放置，卡箍携带其线束的 bundle）、`joined`（同一根被切断管道的多个区间）、`limp`（线缆：它不支撑任何东西）、`anchor: false`（卡箍：端点不得把它算作安装座）、`fitting`（卡箍或套环，其中心会被 `crowding` 与其他线条比对）、`seated`（按设计嵌入宿主的垫块或球面边缘接头）、`cut`（从此形状中减去的一个形状或形状列表：鞍形垫块是被宿主切过的圆盘）以及 `curve`（没有解析斜率的车削零件的平滑轮廓，供 `wobble` 使用）。管道区间还携带 `tips`（路径真正的端点；若端点融入某个实体，如蜗壳起点，则为 `null`）、`tipAxes`、`tipRims`（各端的法兰或连接器半径）、`free`（拆开时有意脱离安装座的端点）、`offset` 和 `total`（该区间在路径上的位置）。每个形状都带有绘制它的条目的 `move`、`ride` 和 `piece`，因此可以在任意拆解状态下摆放。

**状态。** 拆解状态可以是一个数值（所有组件都处于该份额）或 `{ label, shares }`（每个组件一个份额）。`uniformStates(10)` 给出 0、0.1 …… 1；它们不是任何人实际看到的帧，因此只用于供键求解器使用。`springStates(order, { stagger, stiffness, damping, substeps, fps = 60, settle = 1e-3, stride = 1, reversals = [] })` 按实时页面自身的弹簧参数和错位时序重放：从静止状态打开、从拆解状态关闭，在 `fps` 下每帧一个状态，直到每个弹簧与目标之差都在 `settle` 以内（在 Raptor 上每个方向约 1.2 s，因此每次合拢的缓慢尾段也会被检查）。`stride: 4` 只保留每隔四帧的一帧，供深度栅格使用。`reversals` 加入快速悬停产生的路径：打开，经过指定秒数后再次关闭（以及反向过程），并采用页面自身的调度：在反转时只有目标发生变化的组件才会被重新调度，并在它们之间错开，因此刚离开的组件会立刻返回，仍在等待的组件则原地不动。**`reversalsOf(order, stagger)`** 在每个错位边界前后各 8 ms 处给出一次反转：问题窗口正在这里（有一次在下一个启动前 15 ms 反转，导致热气管道飞出，撞进仍停在原位的甲烷泵），而手工挑选的三个时刻全都错过了。**`prefixStates(order, { shares = [0.25, 0.5, 0.75, 1] })`** 加入前缀规则背后的静态状态：前 `k − 1` 个组件完全移出，第 `k` 个处于各份额，其余留在原位。沿错位方向的份额始终非递增（较早的组件在打开、关闭和反转中都领先），因此每个可达帧都位于这些状态之间。40 ms 的采样会漏掉整个过程：两次采样之间喷口移动了 15 个单位，超过最粗管道的两倍。`shareOf(item, state)` 从条目的 `ride`（或 `piece`）读取其份额，`offsetOf(item, state)` 是其移动量乘以该份额。

**`overlapsOf(items, P, { step = 0.25, tolerance = 0.3, least = 0.25, states = [0], skip })`** 找出在每个状态下屏幕投影范围重叠的所有已绘制条目对，并在重叠区域上以 `step` 个 viewBox 单位为网格，沿相机射线对两个形状做光线投射。当其中一个表面近了超过 `tolerance` 时，该网格单元计入。每一侧被标记的单元先做闭运算（一次膨胀、一次腐蚀，使带锯齿的细条变成实心），再做一次腐蚀（使真实接触处的细线消失），然后测量最大连通块的面积（px²）；当该面积至少为 `least` 时，判定这一侧“在前”。过去使用 0.5 的步长和 4 邻域核心计数时，整个埋入泵壳的法兰以及每一处线缆交叉（0.5 的线缆宽度不足三个单元）都被当作噪声。每个条目只在原位做一次光线投射；在任意状态下，其栅格就是将该结果在屏幕上按偏移量平移（取整到网格）、在深度上按 `offset · V` 平移，这对纯平移是精确的。成对结果按两对象的相对位移缓存，因此一起移动的成对对象只需测量一次。在 Raptor 上，1,119 个状态（均匀状态、每条重放路径每隔四帧、前缀状态）的开销低于过去的 61 个。`skip(a, b)` 用于排除某些对，例如同一根管道相邻的块。

**`orderKeys(items, overlaps, { gap = 0.02 })`** 把每个单向对转换为该对所在状态下的一条规则：`keyFront − keyBack ≥ gap + shareBack · liftBack − shareFront · liftFront`。它对键是线性的，因此一次最长路径松弛就能同时确定所有状态，并且只会把条目往后移。无法满足的环路会丢弃其中最弱的规则（`dropped`）。在不同位置互相处于前方的成对对象记为 `cycles`。

**`depthOrder(items, P, { overlaps, solved, rest, allow })`** 检查每个状态下的最终顺序。在静止状态（`rest`，默认是状态 0 和 1）以及每个重放的弹簧帧中，任何错误的成对关系都是问题：纯粹的顺序错误、互锁，以及任何形如 `k + lift · share` 的键都无法同时满足的成对关系，都会在屏幕上显现。在均匀状态中只计算纯粹的顺序错误；那里的互锁被列为通过。`allow` 接受 `[patternA, patternB]` 成对项以显式豁免。

**`clearances(tubes, solids, { ratio = 0.5, least = 0.2, state, only, mounts })`** 对每根管道采样，列出它与某个实体或另一根管道距离小于 `max(least, ratio · r)` 的所有位置。在区间的平口端附近，测量的是端面环，而不是会超出切口的球体。只有端点自身的安装座（其边缘所坐落的形状，见 `mountsOf`）、该安装座所在的管道，以及共享同一安装座或落到这根管道上的线路的管件会被豁免，且仅限端点附近 `r + gap + 1` 范围内；在端点附近，其他对象仍不得侵入超过 0.1。传入 `state` 可摆放所有对象（豁免仅在管道与安装座处于其共用位置的 0.05 范围内时成立），传入 `only: "through"` 则只列出穿透情况。管道与另一根管道的距离是真实的封口圆柱距离，因此平口终止于法兰下方的区间不会长出一个幽灵圆帽，使下一段看起来像是穿入了它。

**`mountsOf(tubes, solids)`**、**`terminals(tubes, solids)`** 为每个管道端点找到距离其端面边缘最近的锚定形状（在法兰或连接器半径上取 12 个点），并列出边缘距离该形状超过 0.15 的每个端点：悬空于接口之外的法兰、曲面上的平法兰（边缘缝隙）、停在线束旁或卡箍内部的线缆。

**`looseEnds(tubes, solids, { state = 1 })`** 列出在该拆解状态下未接触任何与之同步移动的、归属其他者的实体的每个管道端点。其自身的法兰、活接头或连接器外壳不算（若算上它们，这项检查永远不会失败：Raptor 有 25 个端点只靠自身管件支撑）。标记为 `free` 的端点会作为有意留空的列表单独报告；其余都判为失败。

**`supports(solids, tubes, { ground, touch = 0.15, sunk = 0.5 })`** 构建实体与刚性管道的接触图，列出每个未连接到 `ground` 的实体（默认：名称以 `stand.` 开头），以及每对相互嵌入超过 `sunk` 的实体，除非它们共享同一 owner，或其中一个 `seated` 于另一个之上（在其 `cut` 中命名）。安放垫块仅对其宿主豁免：Raptor 的点火器法兰陷入另一组件的热气垫块 0.5，却被一个笼统的 `seated` 标志掩盖。`hanging` 列出未连接到任何被支撑对象的刚性管道，同样判为失败。

**`solidClearances(solids, { state, sunk = 0.5 })`** 摆放各实体，对于在该状态下偏移不同的每一对，用其中一方的曲面点测试另一方的 `sdf`；嵌入超过 `sunk` 即判为失败（安放垫块及其宿主除外）。要在状态 1 以及每个重放和前缀状态下运行它：某个组件的壳体、垫块或法兰扫过另一个组件主体的情况，管道检查是看不见的。

**`seats(solids)`** 列出每个被切配给随另一组件移动的宿主的 `seated` 形状。拆开后，其切配底面会暴露出来：热气管道的鞍形垫块是按甲烷泵的涡轮和环切配的，结果带着尖尾像锯齿状碎片一样飞了出去。鞍形垫块应属于其宿主所在的组件；运动管路在其平面上与之对接。

**`selfOverlaps(items, P, { fold = 0.25, least = 0.5 })`** 对每个已绘制的管道块做自检查：当屏幕中心线以小于该管道屏幕半宽的半径转弯时，带状图形的内边缘会反向折回，单个块的轮廓发生自交（形成一个结，隐藏那一侧的边缘透了出来）。当折返区域至少为 `least` px 且该处未被其他条目覆盖时判为失败。常见原因是一段朝向观察者的管线在距接口一两个半径内转弯。

**`wobble(solids, { samples = 20 })`** 以每段 20 个采样点对每条记录的 `curve` 的 `dr/ds` 采样，列出该区间两端之间发生转向的 `s` 值。

**`folds(routes, P, { fold = 140, turn = 110, pinch = 2, items })`** 列出屏幕方向在四个半径内转过超过 `fold` 度、而真实转角小于 `turn` 的每条路径（`{ name, points, r }`）（例如管道先远离观察者再向下垂落的尖点），以及屏幕上转过超过 90°、弯曲半径小于管径屏幕半径的 `pinch` 倍的每个折弯；测量跨度为 1.5、3 和 6 个半径（侧视的圆角：一段朝向观察者的管线随后向上爬升形成的 V 形）。距端点三个管宽以内的收缩是正对观察者看到的短桩，不计入。给定 `items` 时，只计算实际可见的折弯：每个折弯都会对所有已绘制形状做光线投射。

**`crowding(routes, P, { gap = 1, bend = 30, links, items, allow, state, clear = 2 })`** 列出路径的折弯（在 ±2 个半径内转过超过 `bend` 度的 3D 转弯）或端点在屏幕上落到另一条路径轮廓上的所有位置：两条轮廓距离小于 `gap` px 或相互重叠，且该处两条线都可见（对 `items` 做光线投射；路径自身的法兰、外壳和卡箍算作该路径）。无论真实深度如何，这些都会被读作一个接头或一条线穿过另一条线。折弯绝不会因深度重叠较大而豁免；端点仅在另一条线在该处为直线且端点本身未与其重叠时才豁免。每个 `fitting`（线束卡箍）也会被检查：若卡箍轮廓落在另一条线 `clear` px 以内，就会被读作那条线从卡箍中长出，Raptor 的线束卡箍在拆解姿态下对氧-预燃器管路正是如此。`links`（来自 **`linksOf(tubes, mounts)`**）豁免真正相接的线条：一条安装在另一条上，或两者都安装在同一个座上。`state` 把路径和条目摆放到某个拆解状态，因此拆解姿态也会被检查（路径携带 `move`、`ride`、`piece`）。`allow` 接受你已查看并判定无问题的 `[patternA, patternB]` 成对项。

**`slenderOf(solids, { ratio = 4, least = 0.3 })`** 把每个细长的已记录实体（长度超过其半径或半宽 `ratio` 倍的车削件、棱柱或盒体：拉杆、活塞杆、立柱、导轨、手柄）转换为一条虚拟路径，`audit` 会把它作为 `rods` 传给 `crowding`。管道的折弯或端点落到它上面时，与落到另一根管道上一样判为失败（`crowding: hose.B end × cyl.tie-rod (rod)`），除非该管道安装在它上面或安装在与之相连的对象上。杆件只作为被落上的那条线：其自身的端点不参与检查。

**`coverage(items, P, { least = 0.6, pad = 1, allow })`** 对每个带有 `svg` 字符串的条目，比较其所绘内容的屏幕包围盒（`markupBox(svg)`：每个 path、circle、line、rect 和 polyline，考虑 `transform` 和 `clip-path`，不含光晕、文字和 defs）与其已记录形状的屏幕包围盒（`footprintOf(shape, cameraBasis(P))`），列出形状覆盖不足其绘制内容 `least` 的条目：`stand-in shapes: rod.rod  its shapes cover 4% of its drawing`。为一根长杆只记录细窄的一条，或为绘制三个零件的条目只记录一个形状，都会让其他检查对其余部分视而不见。`audit` 接受 `cover: [names]` 来豁免那些绘制内容确实超出其实体的条目；但应先逐一查看。

**`report(result)`** 负责格式化所有内容；**`failures(result)`** 统计应导致构建失败的项目。

Raptor 的接线方式如下（`examples/raptor-engine/build.mjs`）：它的 `put`、`tubeItems` 和 `record` 是对 `R.put`、`R.route` 和 `R.solid` 的薄封装，构建末尾是
```js
A.settle(R, P);
items.sort((a, b) => a.key - b.key);
A.auditOrExit(R, P, { crowd: CROWD_OK });
```
实时页面从自身数据读取相同的 `STAGGER` 和 `SPRING`，因此审计与页面不会脱节。每个辅助函数（`turned`、`band`、`flangeAt`、`boss`、`padOn`、`boxAt`、`valveOn`、`pipe`、`cable`、`clampAt`、`strut` 以及各执行器）都会在放置条目的同时记录其形状，而绘制在后层的静态支架（甲板、火焰锥、喷淋环及供水、立柱、接头）则记录为归属 `stand.frame` 的固定形状，因此任何把零件推入支架的拆解向量也会判为失败。没有任何东西能逃过检查。

## 13. WebGL 层（`kit/gl.mjs`）
| 导出项 | 说明 |
|---|---|
| `GLSL_ISO` | `glLayer` 前置的 GLSL 序言。它包含相机 uniform（`uCanvas`、`uView`、`uOrigin`、`uK`、`uCam`、`uTime`）以及函数 `viewOf`、`project`、`towardViewer`、`rayOf`、`pixelOf`、`lightDir`、`onFloor`、`onWallX`、`onWallY`、`hash12`、`hash13`、`noise2`、`noise3`、`fbm2`、`fbm3`、`window` 和 `tonemap`。不要在你的片元着色器中重新定义其中任何一个：GLSL 会拒绝第二个 `rayOf`。 |
| `rayOf(vb)` (GLSL) | 在过原点且正对相机的竖直平面上，viewBox 点 `vb` 对应的世界坐标点。`rayOf(vb) + t·towardViewer()` 是该像素的完整射线；`t` 越大离观察者越近。 |
| `pixelOf()` (GLSL) | 每个 canvas 像素对应的世界单位，`(uView.x / uCanvas.x) / uK`。地面的深度方向需除以 `uCam.z`，沿墙面向上则除以 `uCam.w`。 |
| `glCamera(P)` | 某个投影的 `{ origin, k, cam }`。可在 Node 中运行，因此可把它放进页面的 `DATA`。 |
| `glLayer({ canvas, fragment, view, camera, uniforms = [], fixed = {}, extensions = [], maxRatio = 1.5, onError })` | 返回 `{ gl, extensions, set(values), draw(values, time), clear() }`；若没有 WebGL 或发生编译错误，则返回 `null`。`uniforms` 列出你每帧要发送的 uniform 名称。`fixed` 是 `{ name: value }`，在创建时设置一次，用于所有永不变化的内容（plan、高度、主题常量）。`extensions` 列出 GLSL 扩展，例如 `"GL_OES_standard_derivatives"`；上下文支持的每一项都会被启用并前置为 `#extension … : enable`，返回的 `extensions` 会列出实际启用的那些。 |
| `set(values)` | 只设置 uniform 而不绘制，用于很少变化的值。 |
| `draw(values, time)` | 调整 canvas 尺寸，设置相机 uniform 和 `uTime`，再设置 `values`，然后绘制。 |
| `clear()` | 仅在有内容绘制过时清空为透明。 |
| `smooth(a, b, x)` | JS 中的 smoothstep。 |
| `burst(age, rise, fall)` | 事件包络：在 `rise` 秒内以 smoothstep 起振，随后以时间常数 `fall` 指数衰减。当 `age ≤ 0` 时为 0。 |
| `settle(state, target, dt, seconds, calm = false)` | 作用在 `state = { x, v }` 上的临界阻尼弹簧，时间常数为 `seconds`，分四个子步。当误差和速度都低于 1e-4 时直接吸附到目标。仍在运动时返回 true。`calm` 会直接跳到目标。 |

| `GLSL_TURN` | 3D 图形可选启用的 GLSL，由图形前置到其片元着色器中：`uGroupX/Y/Z/T`、`toGroup(p)`（世界坐标 → 组在静止时的世界坐标）、`toWorld(g)`、`dirToGroup(d)`、`dirToWorld(d)`，以及遮罩 `uCoverEdge[60]`、`uCoverCount[6]`、`coverOf(vb, soft)`（在效果之后绘制的零件内部返回 1）。它定义了 `toWorld`：不要把它前置到已自行声明该函数的片元着色器中。这段代码块使用 70 个 uniform 向量。 |
| `glslPose(Name, prefix = "uName")` | 为任意组提供同样的四个函数：基于 `prefixX/Y/Z/T` 的 `toName`、`fromName`、`dirToName`、`dirFromName`，因此一个着色器可以跟随多个组。传入 `TURN.poseUniforms(controller, group, prefix)` 即可。 |

`fixed`、`set` 或 `draw` 的值可以是数字（float）、长度为 2–4 的数组（`vec2`–`vec4`），或长度大于 4 的数组或 `Float32Array`，后者会传给所声明类型的 uniform 数组：`uniform vec3 name[N]` 用 `uniform3fv`（遮罩边缘、火花位置），`uniform2fv`/`uniform4fv` 同理，`uniform float name[N]` 用 `uniform1fv`。这些调用不支持 int、矩阵或采样器；`sampler2D` 默认使用纹理单元 0，因此需用 `layer.gl` 绑定纹理（波纹水槽的历史纹理）。不在 `uniforms` 或 `fixed` 中的名称，以及被编译器优化掉的 uniform，都会被跳过。

`smooth`、`burst` 和 `settle` 都是普通 JS：可在 module 中从 `kit/gl.mjs` 导入，或在内联了 `glScript()` 的页面上直接使用。`references/webgl.md` 包含完整的契约、一个最小页面和制作规则。

## 14. 工具
| 脚本 | 用途 |
|---|---|
| `scripts/capture.mjs` | 一次性截图：桌面、手机、悬停、按键、定时截图、4× 放大、减少动态效果、控制台检查。Chrome 启动时开启 WebGL（允许 SwiftShader），因此着色器会显示。`--times` 的延迟从第一次截图开始计算；`--key` 发送与 `drive.mjs` 相同的键码（`7` 即 `Digit7`，`Comma` 发送 `,`）。 |
| `scripts/drive.mjs` | 在无头 Chrome 中开启 WebGL 的脚本化会话：滚动、移动、点击、按键、慢放、until、eval、截图和拼图。`--no-webgl` 检查 SVG 回退，`--preload file.js` 在页面自身脚本之前运行一个脚本。用于着色器过渡和任何有先后顺序的场景。见 `references/verify.md`。 |
| `scripts/lines.mjs` | 线端检查：卡片中每条纹理线都必须终止于一条描边、一个圆点或一条轮廓线，或被后续的填充覆盖。`--out` 会圈出失败处；任一失败即退出码 1。同样的检查也是 `drive.mjs` 的 `["lines"]` 动作。见 `references/verify.md` 中的 "Line ends"。 |
| `scripts/inline-kit.mjs` | `kitScript()`、`glScript()` 和 `turnScript()` 分别以普通脚本形式返回 kit、WebGL 层和 3D 运行时，用于内联到独立页面中。 |
| `scripts/drive.mjs` `["turn", value, group?]` | 3D 图形：通过 `window.__isoTurn` 设置第一个旋转组（或 `group`，或一个 values 对象），并等待两帧。 |
| `scripts/drive.mjs` `["orbit", out.png, from, to, step, sel?, scale?, [x,y,w,h]?, columns?]` | 3D 图形：跨多个角度的拼图，每帧标注 θ°。整圈旋转用 15°；跨越顺序变化处用 0.1°；跨越易折返的弯曲处用 1°。 |
| `scripts/turn-check.mjs` | 3D 图形。`build.mjs --fidelity`（在 Node 中将棱柱、回转体、车削件和管道与 P′(θ) 处的 kit 构建器比对）；`page.html --order`（需要 `--verify` 构建）、`--pops`、`--lines`、`--perf`、`--states file.json`、`--part name`、`--out dir`。每项检查都会先运行其预埋的对照项。`references/3d.md` 第 14 节。 |
| `scripts/turn-bench.mjs` | 3D 图形：在 Node 中统计 360 个角度上 `emit` 和 `order` 的 CPU 时间，按零件种类划分（取 7 次中位数）。 |

## 15. 旋转组（`kit/turn.mjs`、`turn-build.mjs`、`turn-audit.mjs`）
可选的 3D 模式。`references/3d.md` 是指南；本文是参考手册。
```js
import { turning, separate, gjk } from "../../kit/turn-build.mjs";
import { TURN, TURN_CSS } from "../../kit/turn.mjs";
import * as TA from "../../kit/turn-audit.mjs";
```

### `turning(P, { recorder, scale = 1 })` → `T`
| 成员 | 作用 |
|---|---|
| `T.group(name, { parent?, turn: { pivot } \| slide: { direction, travel } \| hinge: { point, axis, range } \| free: { origin } })` | 一个刚性组。取值：度（turn、hinge）、世界单位（slide）、`{ R \| q \| axis+angle, t, world? }` 或 `null`（free）。 |
| `T.layer(name)`, `T.stack(names)` | 实时图层，以及由实时和静态图层名称组成的完整从后到前堆栈。 |
| `T.prism`, `T.round`, `T.lathe`, `T.ball`, `T.tube`, `T.fixed`, `T.plane`, `T.billboard`, `T.split` | 零件，以静止状态的世界坐标表示。通用选项 `{ name, group, layer, tone, crease, lit, material, owner, details }`。签名见 `3d.md` 第 4 节。 |
| `T.build({ statics, poses, verify, strict })` | `{ svg, data, css, report, layerSvg(name, { width, height }), verify, planesByName }`。 |
| `T.parts`, `T.groups`, `T.layers`, `T.routes`, `T.data`, `T.built` | 场景内容，供审计和检查使用。 |

`details`：`seams`、`ribs: { s0, s1, count, phase, twist, fade, seams, tone }`、`bolts: [{ s, r, count, phase, size, tone, fade }]`、`dots: [{ at, normal, size, tone }]`、`rings: [{ at, normal, r, tone }]`、`rules: [{ points, tone, free }]`、`bevel`。每个构造函数在自己的坐标系中只接受其中的一部分（球体的 `s` 沿其第一个平面的法线方向；棱柱只接受 dots、seams 和 bevel）：见 `3d.md` 第 4 节的表格。材质：`gold`、`chrome`、`steel`、`gunmetal`、`rubber`、`brass`、`copper`。

`separate(A, B, hints)` 和 `gjk(A, B, warm)` 为两个点集返回 `{ n, d, margin }`（构建时的平面求解器）。

### TURN（运行时）
| 成员 | 作用 |
|---|---|
| `TURN.mount(stage, data, { onHold, onFrame, follow })` | 控制器：`set(values \| θ, { detail })`、`render()`、`angleAt(x, y, z, group)`、`values`、`pose(name)`、`detach(name)`、`anchor(group, restPoint, restDir?)`、`cover(names, options)`、`order(layer)`、`orderIndex(layer)`、`events()`、`stats()`、`frames()`、`cams()`、`scene()`、`destroy()`。会安装 `window.__isoTurn`。 |
| `TURN.cover(controller, names \| [names…], { polygons = 6, edges = 10, pad = 0.3, layers })` | 为 `coverOf` 提供 `{ uCoverEdge, uCoverCount, dropped, parts }`。 |
| `TURN.poseUniforms(controller, group, prefix = "uGroup")` | 供 `GLSL_TURN` 或 `glslPose` 使用的四个 `vec3`。 |
| `TURN.anchor(scene, cams, group, point, dir)`, `TURN.floorOf(scene, group, R)` | 在控制器之外设置锚点；以及某个组在旋转下的最低 z 值。 |
| `TURN.rotation(axis, deg)`, `TURN.quat(q)`, `TURN.compose(A, B)` | 以 `[9]` 形式表示的旋转，用于自由姿态。 |
| `TURN.materials`, `TURN.materialCss()`, `TURN.css()`, `TURN_CSS` | 材质名称；以及 CSS。 |
| `TURN.camera`, `TURN.poses`, `TURN.cams`, `TURN.prepare`, `TURN.emit`, `TURN.order`, `TURN.frame`, `TURN.gjk`, `TURN.disjoint`, `TURN.q`, `TURN.levels` | 供工具使用的流水线：每个组的相机、准备好的场景、单个零件的坐标系、某个图层的顺序。 |

### 轨道审计（`kit/turn-audit.mjs`）
| 导出项 | 作用 |
|---|---|
| `orbitOrExit(T, R, P, { flag = "--audit", argv, sweep, clips, poses, crowd, cover, fittings, quick, only, log })` | 带该标志时运行 `orbit`，打印报告，任一失败即设置退出码 1。只有完整运行才以 `turn audit passed` 结束；使用 `only` 时以 `turn audit partial` 结束，使用 `quick` 时以 `turn audit quick` 结束（`3d.md` 第 13 节）。 |
| `orbit(T, R, P, options)`, `orbitReport(result)`, `orbitFailures(result)` | 检查项、文本和计数。`result.skipped` 列出被 `only` 排除的行（打印为 `skipped`）；快速运行时会设置 `result.quick`。 |
| `posed(shape, pose)`, `eventsOf(T, layer)` | 被某个组姿态移动过的已记录形状；以及某层的侧视角度（edge-on angles）。 |
