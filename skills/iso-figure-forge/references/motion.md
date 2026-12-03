# 运动与交互

当一幅图形（figure）的机构能像真实物体那样运动时，它就活了起来：滑架滑动并停稳，弹簧过冲一次，指针摆向新的读数。运动应当平缓到足以看清，并且忠实于模型。

## 原则
- **基于时间（Time-based）。** 从 `requestAnimationFrame` 的时间戳中取 `dt`，并将其钳制到 1/30 s，以免后台标签页发生跳变。绝不要按每帧固定步长推进。
- **向目标缓动（Ease toward targets）。** 指针和键盘设置一个*目标*（target），部件通过指数缓动（`x += (target − x)·(1 − e^(−dt/τ))`，τ = 0.1–0.3 s）或弹簧来跟随。部件绝不会瞬间吸附到光标上。
- **主体有弹性时使用真实弹簧（Real springs）。** 采用真实模型中的刚度和阻尼，为保证稳定性，每秒细分约 240 次。当误差和速度都降到 5e-4 以下时，吸附到目标。
- **每个图形一个循环（One loop per figure）。** 用一个 `tick(dt)` 更新模型，然后通过 refs 写入 DOM：`setAttribute("transform" | "d")`、`textContent`、`dataset`。不要每帧都重新渲染 React。
- **稳定后或离开屏幕时停止（Stop when settled or offscreen）。** 使用 rootMargin 为 `120px 0px` 的 `IntersectionObserver`，并读取最新的一条记录（`entries[entries.length - 1]`）：当舞台在两次回调之间离开又返回时，一次回调会按从旧到新的顺序递送两条记录，而读取第一条会让图形在屏幕上冻结。一旦所有部件都到达目标，就停止循环。
- **减少动画（Reduced motion）。** 当设置了 `prefers-reduced-motion: reduce` 时，直接跳到目标，不播放巡览、流动或脉冲。图形仍须响应输入。
- **空闲巡览（Idle tour）。** 当无人交互时，在约 1.4 s 后播放一段脚本循环，展示图形的要点。在悬停、聚焦或按下时暂停它，并在最后一次交互后约 3.6 s 恢复。巡览驱动的是与用户操作相同的目标。
- **读数实时更新（Readout updates live）**，来自同一个模型，使用真实单位且简短：`block 2 · reads 14.0 px`、`120.0 × 32.0 · lean 10.6 px`。要从部件的实际位置读取，而不是从目标读取：当任一弹簧仍在运动或有待处理的目标时，Raptor 会显示 `taking apart` 或 `closing up`，只有之后才显示 `apart · 11 assemblies` 或 `1,630 kg · cold`。阶段词和它旁边的数字必须取自同一时刻、同一来源：一台盲测台架曾打印出 `end of stroke · relief 85 bar`（词来自模型，数字来自滞后 0.25 s 的仪表指针），尽管它的泄压阀在 92 时才开启；回缩刚结束则显示 `idle · 44 bar`。

## 指针
- 用某根轴的屏幕向量将指针映射到世界空间。沿 x 方向运动时使用 `axisVector(P, [1, 0, 0])`，或者把图形的宽度比例映射到部件的行程范围。行程较短时，范围映射更简单，手感也更好。
- 悬停预览，按下确认。触摸设备上没有悬停，因此要让轻触生效，并保留 `touch-action: pan-y`，使页面仍可滚动。
- 拖动时使用指针捕获（pointer capture），并在 `pointerup` 或 `pointercancel` 时释放。

## 键盘与无障碍访问
- 图形的根元素可聚焦（`tabIndex=0`），带有 `role="slider"`（当存在离散选项时为 `"group"` 加按钮）、解释控件的 `aria-label`，以及用文字表述的 `aria-valuenow`/`aria-valuetext`，例如 "按下：129.6 × 34.6 像素，倾斜 10.6 px"。当读者的选择发生变化时（选中某个部件、拆解或装配、点火或冷机）才写入值文本，而不是在循环里写入：屏幕阅读器会播报聚焦滑块值文本的每一次变化，因此一个逐帧跳动的读数（"Pc 290 bar · 222 tf"）变成了一串数字流。让视觉读数与无障碍值彼此分开（Raptor 的 `say()` 只写读数，`describe()` 写值文本）；live region 承载阶段信息。
- 按键：方向键按合理的单位步进（Shift 加大步长），Home 和 End 跳到两端，Space 或 Enter 执行按下或切换，Escape 释放。
- 显示焦点环：`outline: 1px solid var(--iso-figure-forge-muted); outline-offset: 6px`。
- `<svg>` 带有 `role="img"` 和一个描述该物体及其所示内容的 `aria-label`。

## 原生循环（无框架）
```js
let frame = 0, last = 0, visible = false, touring = !still.matches, clock = 0;
function tick(now) {
  const dt = last ? Math.min((now - last) / 1000, 1 / 30) : 1 / 60;
  last = now;
  const calm = still.matches;
  if (touring) { clock += dt; target = tourAt(clock); }
  x = calm ? target : x + (target - x) * (1 - Math.exp(-dt / 0.28));
  springTo(tip, heightUnder(x), dt, 420, 26, calm);
  draw();                                   // setAttribute on refs, readout.textContent = …
  const settled = !touring && x === target && tip.rate === 0;
  frame = visible && !settled ? requestAnimationFrame(tick) : 0;
}
const run = () => { if (!frame && visible) { last = 0; frame = requestAnimationFrame(tick); } };
new IntersectionObserver((entries) => { visible = entries[entries.length - 1].isIntersecting; if (visible) run(); }, { rootMargin: "120px 0px" }).observe(stage);
```
`examples/dial-indicator/build.mjs` 包含一个完整版本，带有巡览、指针映射和键盘停靠点。

## React 循环
将静态图稿放在服务端构建的 props 中，只移动 `<g>` 包裹元素和形状会变化的路径：

```tsx
"use client";
export function RigLive(props: { base: React.ReactNode; carriage: React.ReactNode; dial: React.ReactNode }) {
  const { anchor, say } = useReadout<HTMLDivElement>();
  const car = React.useRef<SVGGElement>(null);
  const needle = React.useRef<SVGPathElement>(null);
  const state = React.useRef({ x: REST, target: REST, tip: { at: 0, rate: 0 } });
  const visible = useInView(anchor);
  const kick = useLoop((dt, calm) => {
    const s = state.current;
    s.x = follow(s.x, s.target, dt, 0.28, calm);
    const settled = spring(s.tip, heightUnder(s.x), dt, 420, 26, calm);
    car.current?.setAttribute("transform", translateAlong(P, [s.x, 0, 0]));
    needle.current?.setAttribute("d", needleAt(s.tip.at));
    say(readoutOf(s));
    return !(settled && s.x === s.target);
  }, visible);
  return (
    <div ref={anchor} tabIndex={0} role="slider" onPointerMove={(e) => { state.current.target = toWorld(e); kick(); }}>
      <IsoFigure width={W} height={H} label={LABEL}>
        {props.base}
        <g ref={car}>{props.carriage}</g>
        {props.dial}
        <path ref={needle} className="iso-line" data-tone="lit" d={NEEDLE_REST} />
      </IsoFigure>
    </div>
  );
}
```
`examples/test-rig/live.tsx` 是完整的生产版本，带有弹簧、巡览、按下与拉动、键盘处理和 aria。

## 会变化的形状
当某个部件改变的是形状而非位置（膨胀的胶囊、压缩的弹簧、转动的指针）时，每帧只用 kit 重建它的路径，使用 `slabOf`、`coil` 或 `lineOnTop`，并写入它的各条路径：`fill`、`shades[0..3]`、`top`、`crease`、`bevel`、`outline`。一个实体（solid）的开销远低于 0.1 ms。要测量它：每帧的脚本耗时应保持在约 1 ms 以下。
- **预计算帧的步进（Precomputed frames step）。** 一根用 41 张预构建帧在 ±15° 范围内绘制的杠杆，其旋钮每帧移动约 0.8 px，在慢动作下可见。要么每帧重建旋转部件，要么预计算足够多的帧，使一步的移动不超过 0.25 px。
- **从压盖中滑出的杆（rod）**并不改变形状：它是一根全长杆在移动，在压盖面处被一个保持不动的 clip 裁剪（`G.rodOut`、`holdStill`、`craft.md` 第 3 节）。绝不要把它画成多个重叠的副本。

## 一次性事件的包络
闪光、咔哒声、弹出、抖动或震动都是带有存在时长（age）的事件，而不是你设定的某个值。用一个包含起音（attack）和衰减（decay）的包络来驱动它。`kit/gl.mjs` 导出了 `smooth(a, b, x)`（smoothstep）和 `burst(age, rise, fall)`，后者在峰值之后是 `smooth(0, rise, age)` 乘以 `exp(−(age − rise)/fall)`，在事件发生之前为 0：
```js
import { smooth, burst, settle } from "../../kit/gl.mjs";
const flash = calm ? 0 : burst(clock - mainAt, 0.08, 0.13);
```
在独立页面中，`glScript()` 已经内联了这三者，因此直接使用它们，不要自己声明：在同一个 module script 中再次声明 `const smooth` 会导致 SyntaxError。
- 起音为 40–120 ms，smoothstep 使其在开始时斜率为零。在一帧内把值设为 1 就是一次突跳（pop）。
- 记录事件的起始时间（`mainAt = clock`），并每帧根据其时长计算每个包络。这样两个重叠的事件只需相加。
- 给每个事件自己的标志位（`popped`），这样快速重启不会吞掉下一个事件，也不会截断仍在淡出的事件。
- 在减少动画模式下，每个事件包络都为 0。

## 临界阻尼稳定
对于一个应当无过冲到达的值（色相、亮度、灯、伸出量、频率），使用 kit 的 `settle(state, target, dt, seconds, calm)`：这是一个作用在 `state = { x, v }` 上的临界阻尼弹簧，时间常数为 `seconds`，`v += (w²·(target − x) − 2w·v)·dt`，其中 `w = 1/seconds`，分四个子步进行。它比指数跟随更平滑，因为速度也是连续的。当误差和速度都低于 1e-4 时，它会吸附到目标；在 `calm` 下直接跳到目标；在仍在运动时返回 true，从而让循环保持存活：
```js
const moving = settle(freq, state.tf, dt, 0.625, calm);
```
波纹水槽（ripple tank）把其频率（0.625 s）和波源间距（0.4 s）都通过 `settle` 处理，因此按键或指针移动绝不会让波长跳变。
- **把每个阶段变化的东西分开（Separate what a phase changes）。** 当一个物理量（比如燃烧室压力）同时驱动颜色、形状和亮度时，对这个量使用快速弹簧会让三者一起跳变。给颜色单独的、更慢的 `settle`（0.3–1 s），并计算亮度，使其在变化过程中朝一个方向移动。
- **淡出只会变暗（A fade-out only gets darker）。** 当停止开始时，把亮度冻结在当前水平，只用那些下降的量来缩放它。
- **改变一个弹簧会影响它的邻居（Changing a spring changes its neighbours）。** 对一个弹簧做临界阻尼，会拖慢所有依赖其原有过冲的阶段，因此要逐一复查。

## 爆炸视图
在悬停时把机器拆开，是展示其部件的有力方式（`examples/raptor-engine/`）：
- **在装配位置构建每一个零件**，标注所属组件名称，并给每个组件一个世界空间移动向量（`PIECES.nozzle.move = [0, 0, -120]`）。移动遵循真实装配关系：喷嘴下降得最远，侧面的单元沿径向滑出（`out(deg, r, z)`），而支架不动。
- **每个组件一个弹簧**，值为 0 表示已装配，1 表示已拆开。Raptor 使用刚度 64 和阻尼 14.2，略低于临界，使部件停稳时带一点重量感，并且每帧细分 4 次。
- **让弹簧错峰（Stagger the springs）。** 展开时，每个组件的目标在前一个之后 35 ms 改变，顺序要保证没有任何东西穿过其他东西（Raptor 的顺序：`nozzle, downcomer, controller, plumbing, lox, ftp, hotgas, chamber, orpb, otp, gimbal, stand`，见下文“Order the stagger”）。闭合时使用相反的顺序，使机器由内向外重新合拢。把待处理的目标保存为 `{ value, at }`，并在 `clock >= at` 时应用。
- **反向时只重排变化的部分（On a reversal, reschedule only what changes）。** 当读者中途反向（快速悬停、Space、轻触）时，取消每个尚未离开组件的待处理目标，只对那些目标发生变化的组件重新错峰，按它们在这个较短列表中的索引排布。于是最后一个离开的组件会立刻成为第一个返回的。重新排布整个列表会让靠前的组件朝拆开方向飞出 0.3 s，而靠后的组件仍停在原位；爆炸之所以能生效，只是因为下一个组件在 35 ms 后让开了通路：在那个窗口内反向，会把热气管道推进一台尚未离开的甲烷泵。有了这条规则，沿错峰序列的份额在每一帧都保持有序（靠前的组件始终领先），这正是下面的前缀规则所依赖的。
- **用 transform 移动（Move with transforms）。** 每一项的屏幕偏移是其移动向量经投影后乘以弹簧值：`translate(tx ty)`。当值为 0 时移除该属性，这样装配好的图形就与静态图稿完全一致。
- **让线保持落点（Keep the lines landing）。** 连接两个组件的部件（机架与泵耳之间的执行器，或盒子与插头之间的电缆）归属于它们在物理上始终伴随的那个组件，并且在拆开状态下仍要落在某个东西上。电缆两端都要加端点圆点。
- **选择（Selection）。** 悬停、键盘方向键和零件列表都会选中一个组件。被选中的部件成为唯一的 `lit` 强调色：`.it[data-on]` 上的 CSS 把 `hi` 变为 `lit`、`mid` 变为 `hi`，并把顶面和侧面切换为 lit 填充。其他每个部件则通过 `[data-focus]` 上的 CSS 降低一个色调（`hi` 变 `mid`，`mid` 变 `lo`），读数会说明所选部件的作用。

## 运动部件的深度重排序
朝向或远离观察者移动的部件，会在移动中改变绘制顺序（painter's order）。当出现这种情况时，每帧都排序：
- 给每一项一个静态键 `k = dot3(ref, viewOf(P)) + bias`，其中 `ref` 是其中心，`bias` 用于消除相邻部件并列时的歧义。再给它一个抬升量：`lift = dot3(move, viewOf(P))`。
- 每帧的键为 `k + lift × spring`。按该键对索引排序，并且**只有顺序真正改变时才重新追加 DOM 节点**（用一个 `DocumentFragment`）。大多数帧没有任何变化。
- 把键和移动向量存到元素上（`data-k`、`data-m`），这样实时脚本就不需要几何计算。
- 管路按每段排序（`tubePieces` → `piece.mid`），这样一根管子可以从一个部件前面、另一个部件后面穿过。
- **根据运动而非仅根据静止姿态来确定静态键（Settle the static keys from the motion）。** 每一项的键是 `k + lift × spring`，但由于弹簧错峰，在任意一帧每个组件都有自己的份额，因此两个在装配状态和拆开状态下顺序都正确的部件，在中间过程中仍可能被画反：在第一版 Raptor 中，一根增压管路在每次爆炸的 40% 时间里都藏在了本应位于其前方的执行器柱后面。Raptor 在 0、0.1 … 1 处为每一对重叠部件测量真实深度，对其自身弹簧按实时错峰重放直到稳定，每隔四帧取样一次，涵盖展开、闭合以及在每一个错峰边界两侧反向的情况，还包括前缀状态（`A.explodeStates(STAGGER, SPRING).depth`，即 `[...A.uniformStates(10), ...A.springStates(STAGGER, { ...SPRING, stride: 4, reversals: A.reversalsOf(STAGGER, SPRING.stagger) }), ...A.prefixStates(STAGGER)]`，共 1,119 个状态；对于用 `{ order: STAGGER, spring: SPRING }` 创建的记录器，`A.settle(R, P)` 为其默认值），而 `orderKeys` 一次性解决所有这些问题（每条规则都使用该帧的份额）。仅检查展开和闭合，会在快速悬停产生的那些帧里留下错误的配对：一个本应位于燃烧室箍带前方的吹扫法兰，在 0.20 s 的反向中消失到了它后面。审计在任何静止状态下的错误配对以及任何重放帧中都会判失败；只有无人看到的均匀状态才允许存在互锁。
- **弹簧只有一个来源（One source for the springs）。** 把错峰顺序和弹簧常量（`SPRING = { stagger, stiffness, damping, substeps }`）保存在构建脚本中，并通过数据传给页面，这样审计重放的内容就与观察者看到的完全一致。
- **让部件随其安装对象一起移动（`ride`）。** 一个用螺栓固定在燃烧室上的传感器会随管路一起高亮，但随燃烧室的弹簧移动。每一项在 `piece`（它随之高亮的组件）旁边记录 `ride`（由哪个组件的弹簧带动它，从其移动向量推算得出），页面读取 `data-ride`，`place()` 用 `piece[node.ride].x` 同时做平移和排序。一个借用其他组件向量却保留自身弹簧的部件，会沿着其安装座滑动，并在飞行途中陷入其中。
- **前缀规则（The prefix rule）。** 每个组件的通路都必须避开停在原位的、更晚离开的组件，而较早的组件已经移出：这正是错峰边界处反向所冻结的那一帧。`A.prefixStates(STAGGER)` 恰好摆出这些状态（前 `k − 1` 个移出，第 `k` 个处于 0.25 … 1，其余在原位），审计会用重放帧检查它们。在 Raptor 上，它把热气歧管排到了其所连接的甲烷泵之后（其向量指向泵内部），把控制器排到了管路之前（氧到预燃室的管路被控制器的传感线包围，因此只能在其之后离开）。
- **安排错峰顺序，让任何东西都不必穿过（Order the stagger）。** 弹簧相互重叠：起始间隔 35 ms、约一秒才能稳定，因此每个组件都在同时运动，相对运动是所有向量的混合。第一版 Raptor 的展开中有 66 对部件在飞行途中互相穿过。以下规则把它降到了零，并由审计逐帧以及在反向时检查：
  - **外侧的先离开（Whoever is outside leaves first）。** 在每一侧，其他所有部件都藏在其后或其下的那个部件先动：Raptor 的喷嘴最先下降（一切都坐在它上面），下降管（downcomer）走第二，它位于所有通往甲烷泵的传感线和线束的外侧。闭合时顺序相反，因此外侧部件也是最后一个回到原位。
  - **当一个部件的爆炸向量指向另一个组件的某个面时，那个组件在顺序中更靠前（When a part's explode vector points into a face）。** 下降管下降 84，落到喷嘴的 port tee（接口三通）上；喷嘴下降 120 并早 35 ms 离开，因此无论在展开还是闭合时，接口始终位于法兰下方。
  - **当另一侧仍在原位时，让每个向量都背离部件所接触的每一个面**，而不仅是它用螺栓连接的两个面：穿过燃烧室与泵之间的管路，必须在两个安装面法线都允许的扇区内移动（Raptor 的夹套管路转到 −120° 且不下降，从两个垫块上滑脱），缠绕在核心部件上的电缆只能在整段缠绕都朝外的扇区内移动（90° 的缠绕允许 90°；超过 180° 的缠绕则完全不允许，因此要缩短它或让它终止在近侧），而会向下扫过其下方螺栓连接部件的管路绝不能下降。
  - **相互穿过的东西共用一个弹簧（Things threaded through each other share a spring）。** 穿过线束环上升进入接线块的传感线，以及该接线块下方的线束，不能有各自的弹簧：因为相隔 35 ms，它们会相互剪切穿过。Raptor 的传感线和接线块随控制器一起移动（`BLOCK_MOVE = PIECES.controller.move`，因此 `ride` 解析为 `controller`），同时仍按管路高亮。
  - **只给每条安装在一个部件上的线赋予该部件的移动。**
  - **检查观察者可能走出的路径（Check the paths a viewer can make）**，而不只是从静止状态出发的两条：快速悬停会让弹簧中途反向（`reversals`），而一个回程滞后的组件会扫过已经归位的电缆。要在每一个错峰边界处反向（`A.reversalsOf`），而不是只在几个整数时刻：问题窗口只有约 15 ms 宽，0.15、0.3 和 0.5 s 全都错过了。把这些帧同时送入深度状态和间隙检查，并且也做实体对实体的测试（`A.solidClearances`）：一个藏在其宿主悬挑下方的法兰，在回程中撞上了宿主的弹簧尾部，深度达 0.67，而所有管路检查都显示为零。

## 手动旋转
对于一个 3D 图形（`references/3d.md`）：
- **拖动（Drag）。** `controller.angleAt(clientX, clientY, zFace, "dial")` 是指针在该面所在平面上的角度，跨圈连续展开。按下指针时，记录它和当前目标。移动时，设 target = start + Δ，并在移动超过约 1.5° 后捕获指针。该组以指数跟随（τ = 0.12 s）跟进。舞台保留 `touch-action: pan-y`。
- **按键（Keys）。** 方向键按一格步进，Shift 按十格步进，Home 返回索引位置。
- **联动组（Coupled groups）。** 通过 `follow(values)` 用同一个值驱动它们（表盘四分之一处的齿轮、由一个 `lift` 带动的一串指针），使工具、拖动和巡览三者保持一致。
- **手势与片段是时间的纯函数（Gestures and clips are pure functions of time）**（`tapAt(t)`、`breakAt(t)`）：构建脚本对它们采样，审计逐帧遍历它们，页面可以反向播放以无跳变地复位。
- **钩子接管（Hook takeover）。** 任何 `window.__isoTurn` 调用都会运行 `onHold`：停止巡览，并保留工具设定的值，直到读者再次操作。
- **半帧率（Half rate）。** 一个密集图形会统计 `controller.set` 耗时的平均值，在超过 14 ms 时隔帧渲染，低于 9 ms 时每帧渲染，而基于时间的运动保持不变。
- 减少动画模式下只显示一帧静止画面。离开屏幕时，循环停止（IntersectionObserver）。

## 进入待发状态
如果某个动作要求机器处于特定状态（点火前先装配好，旋转前先关门），先进入待发状态：
1. 设置使其进入该状态的目标（`setApart(false)`、`select(null)`）。
2. 标记为待发：按钮显示 `data-state="armed"`，读数显示 `closing up · arming`。
3. 只有当每个弹簧都已到位且没有待处理目标时，才启动该动作的计时。

绝不要在半拆解的机器上运行该动作，也绝不要为了省时间而把部件瞬间吸附归位。

## 从巡览接管
当用户在空闲巡览期间操作时，停止巡览并让状态停留在原处。如果你的接管辅助函数会重置某个东西（例如强制打开电源），而用户的操作本身正是对那个东西的切换，两者会在同一帧内相互抵消并重播一段动画。给辅助函数传一个标志（`takeOver(switching)`），并在巡览的每一个阶段测试每一个切换，而不只是默认阶段。

巡览期间按下的步进键，必须从读者看到的值开始步进，而不是从巡览的目标开始——后者可能已经遥遥领先。波纹水槽的按键在巡览时从 `freq.x` 和 `gap.x` 起步（否则从 `state.tf` 和 `state.td`），而 `steer()` 在接管时会把两个弹簧的速度都归零，使值只朝按键方向移动。

## 播报阶段
对于有阶段的机器，添加一个视觉上隐藏的 `aria-live="polite"` 元素，并且只向其中写入阶段变化：`arming`、`chill-down, venting`、`preburners lit`、`main stage`、`shutdown`、`cold`。绝不要向它写入逐帧数字。对于连续控制，要等到输入静默约 700 ms 后再播报（波纹水槽的 `announce`）。加载时让 live region 保持为空，并在 `focus` 时填入当前状态，这样屏幕阅读器在读者到达时听到的是状态，而不是一条过期的信息。一个标签会变化的按钮（从“点火”变为“关机”）不需要再加上 `aria-pressed`。

## CSS 动画
- `.iso-line[data-flow]` 让虚线动起来，用于沿路径行进的东西。
- `.iso-dots circle[data-pulse]` 让点阵缓慢闪烁，表示一个“活动”表面。
- 对于悬停抬升，用一个带有 `transition: transform 700ms var(--iso-figure-forge-ease)` 的包裹组，并在悬停时将其向上平移。

在减少动画模式下，这些效果都会在 `ISO_CSS` 中关闭。
