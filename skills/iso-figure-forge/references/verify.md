# 验证

用挑剔的审阅者的眼光去审视这幅图，赶在别人之前发现问题。渲染它的成本很低，而靠猜测的代价很高。

## 截图
`scripts/capture.mjs` 会启动自己的无头 Chrome（如果找不到浏览器，请设置 `CHROME_PATH`），加载一个文件或 URL，并默认裁剪到 `.iso-plate`。它还会打印读数（readout）、任何控制台错误或异常，以及页面是否出现横向滚动。

```sh
node scripts/capture.mjs page.html --out shots/desk.png                         # desktop 1440, dpr 2
node scripts/capture.mjs page.html --out shots/phone.png --width 390            # phone
node scripts/capture.mjs page.html --out shots/hover.png --hover 0.7,0.5        # pointer at 70% across
node scripts/capture.mjs page.html --out shots/tour.png --times 1200,2400,3600  # motion: extra shots over time
node scripts/capture.mjs page.html --out shots/keys.png --key ArrowRight,ArrowRight
node scripts/capture.mjs page.html --out shots/joint.png --zoom 200,80,220,170  # close-up at 4x, in card px
node scripts/capture.mjs page.html --out shots/still.png --reduced              # reduced motion
node scripts/capture.mjs http://localhost:3000/docs --select "figure:nth-of-type(3) .iso-plate"   # one figure on a dev-server page
```
`--select` 接受任意 CSS 选择器；默认裁剪到第一个 `.iso-plate`。每个 `--times` 延迟都从第一张截图开始计时，因此 `1200,2400,3600` 会在截图后约 1.2、2.4 和 3.6 秒拍摄（一次截图耗时 60–200 ms，所以间隔比这更短的延迟会延后执行），保存为 `name-<ms>.png`。`--key` 发送的键码与 `drive.mjs` 相同（`7` 写作 `Digit7`，`.` 写作 `Period`；逗号要写成 `Comma`，因为列表本身以逗号分隔）。其余选项有 `--height`（1000）、`--scale`（2）、`--wait`（第一次截图前等待 2500 ms）、`--zoom-scale`（4）和 `--theme dark|light`。你生成的每张 PNG 都要看一遍：打开它，仔细看。

两个脚本启动时都会开启 WebGL（`--enable-unsafe-swiftshader --ignore-gpu-blocklist`），所以着色器效果也会出现在 `capture.mjs` 的静态截图中。任何需要定时或放慢的操作，都用 `drive.mjs`。

## 驱动
`scripts/drive.mjs` 在无头 Chrome 中运行一段脚本化会话，并开启 WebGL。用它来执行一连串操作：先悬停、再点击、再输入、再等待某个阶段。也用它来生成放慢的接触印相（contact sheet），以捕捉突然弹出的画面，以及检查无 WebGL 的回退效果。它会在每次截图后打印读数，然后是任何控制台错误和异常。

```sh
node scripts/drive.mjs page.html '[["wait",1500],["move",".rt-stage",0.7,0.4],["wait",600],["shot","shots/hover.png"]]'
node scripts/drive.mjs page.html --actions steps.json --height 1300
node scripts/drive.mjs page.html --actions steps.json --width 390
node scripts/drive.mjs page-light.html --actions steps.json --reduced
node scripts/drive.mjs page.html --actions steps.json --no-webgl
node scripts/drive.mjs page-light.html --actions steps.json --preload slow.js
```
选项有 `--width`（1440）、`--height`（1100）、`--scale`（1）、`--reduced`、`--theme dark|light`、`--no-webgl`（让每次 `getContext("webgl")` 或 `"webgl2")` 都返回 `null`，以检查 SVG 回退）、`--preload file.js`（一个在页面自身脚本之前运行的脚本：可用于计数器、桩函数、钩子，或用 `window.__driveSpeed=0.04` 让页面从第一帧起就慢速运行）和 `--actions file.json`。选择器默认是第一个 `.iso-plate`，小数取值 0..1 表示在元素上的相对位置。

`--theme`（两个脚本都有）只模拟 `prefers-color-scheme`。kit 页面在构建时就选好了主题（`<body>` 上的 `data-theme`），会忽略该媒体查询，所以要检查浅色主题，请用 `--light` 构建，并驱动 `-light.html` 文件。

| 动作 | 作用 |
|---|---|
| `["scroll", sel]` | 将元素滚动到视口中央。 |
| `["wait", ms]` | 等待。 |
| `["move", sel, fx, fy]` | 用 10 个步骤将鼠标平滑移动到该处，触发 `pointermove`。 |
| `["click", sel, fx?, fy?]` | 点击，默认在中心位置。 |
| `["drag", sel, fx0, fy0, fx1, fy1, steps?]` | 在一点按下，用 `steps`（20）次移动、每帧一次，平滑滑到另一点，然后释放。这些是真实的输入事件（pointer id 1），所以调用了 `setPointerCapture` 的处理函数可以正常工作。用它来测试拖拽旋转：从 `eval` 派发的 `PointerEvent` 没有活动指针，`setPointerCapture` 会抛出 `NotFoundError` 并中断处理函数。 |
| `["key", key, sel?, code?]` | 聚焦 `sel`（默认 `[tabindex="0"]`）并按键：`"i"`、`"Escape"`、`"ArrowRight"`、`" "`、`"7"`。数字发送 `DigitN`，字母发送 `KeyX`，标点发送其正确的键码（`Space`、`Minus`、`Comma`…）。对于同名的键，传入 `code`：`["key", "Shift", null, "ShiftRight"]`、`["key", "Enter", null, "NumpadEnter"]`。 |
| `["slow", factor]` | 让页面的 `requestAnimationFrame` 时间戳和 `performance.now` 以实际时间的 `factor` 倍运行：`["slow", 0.05]` 是 20 倍慢动作，这样一张接触印相就能在许多帧中捕捉到 100 ms 的事件。`["slow", 1]` 恢复正常时间。 |
| `["until", js, timeoutMs?]` | 每 25 ms 轮询一个 JS 表达式，直到其为真（默认 10 s），超时则打印一行提示。 |
| `["eval", js]` | 在页面里运行 JS 并打印结果。Promise 会被等待。 |
| `["shot", out, sel?, scale?, [x,y,w,h]?]` | 对某个元素截图，或对其中某个区域按 CSS px 截图。 |
| `["sheet", out, every, count, sel?, scale?, [x,y,w,h]?, columns?]` | 每隔 `every` ms 拍摄 `count` 帧，并拼成一张带编号的 PNG。 |
| `["turn", value, group?]` | 3D 图形：设置 `window.__isoTurn`（数字表示设置第一个旋转组，`group` 指定另一组，对象可设置多组），并等待两帧。 |
| `["orbit", out, from, to, step, sel?, scale?, [x,y,w,h]?, columns?]` | 3D 图形：生成一张跨越第一个旋转组各角度的接触印相，每帧都有标注。`["orbit", "swap.png", 129.7, 130.2, 0.1, null, 6, [x, y, w, h]]` 是对一次顺序变化做 6 倍特写。 |
| `["lines", out?, sel?, { tolerance }?]` | 下面的线条端点检查，在前面的动作把图形停在的任意姿态下运行（分离状态、笔触进行到一半）。`out` 会写出一张卡片截图，把所有悬空的端点圈出来。检查失败会让本次运行以退出码 1 结束。 |

陷阱：
- **截图在 `scroll` 之后是正确的**，所以你可以滚动到页面下方某幅图。不过，用一个足以容纳整张卡片的高视口（`--height 1300`）仍然是最简单的办法：图形在滚动位置 0 时可见，其 `IntersectionObserver` 会启动它。
- **接触印相的帧间隔是 `every` 加上截图耗时**（60–200 ms，WebGL 负载重的页面会更久，而且截图还会卡住动画帧）。对于快过这个时间的过渡，在印相前放 `["slow", 0.05]`，印相后放 `["slow", 1]`。`wait`、`every` 和页面的 `setTimeout` 计时器仍按真实时间运行，所以在 0.05 下，一张每 100 ms 的印相在页面时间里相隔 5 ms，而空闲巡游的恢复计时器仍按挂钟时间触发：一次按键只能把它推迟约 3.6 s 的真实时间，所以在每次放慢的印相之前，再按一次无害的键。在加载时就开始的事件需要页面从第一帧起就慢下来：`--preload` 一个含 `window.__driveSpeed=0.04` 的文件。
- **慢动作不会放慢计时器。** `setTimeout` 按挂钟时间运行，所以在一次长时间的放慢截图中，空闲巡游的恢复计时器（Raptor 的 3.6 s `quietTour`）可能重启巡游，并在印相中途关闭引擎。在每次放慢的印相之前，先停掉巡游并等待静止：为该计时器预加载一个桩函数（`const st = window.setTimeout; window.setTimeout = (f, d, ...a) => (d === 3600 ? 0 : st(f, d, ...a));`），按 `Escape`，执行 `["until", "document.querySelector('[data-readout]').textContent.includes('cold')"]`，然后才按启动过渡的键。一张标着 "opening" 的印相如果从一个已经打开的巡游开始，拍到的其实是闭合过程。
- **等待某个阶段，不要猜。** `["until", "document.querySelector('[data-readout]').textContent.includes('main stage')", 8000]` 会在读数到达该阶段时立即返回。
- **`null` 选择器即默认值。** 在每个动作中，缺失或为 `null` 的选择器都表示第一个 `.iso-plate`（对 `key` 而言是可聚焦的 `[tabindex="0"]`），所以 `["sheet", "s.png", 200, 16, null, 0.5]` 拍摄的是卡片。
- **过长的 eval 字符串会破坏行内 JSON 的引号。** 任何带 `eval` 或 `until` 的内容都放进 `--actions steps.json`。
- **页面把实时代码内联为 `<script type="module">`，** 所以顶层变量对 `eval` 不可见。请通过 DOM 读取状态：读数文本、`aria-valuetext`、`data-*` 属性。要统计帧数或逐帧读取某个值，用 `--preload` 安装一个钩子（它在页面之前运行，因此可以包装 `requestAnimationFrame` 或 `HTMLCanvasElement.prototype.getContext`）。

## 线条端点
审查看到的是记录下来的形状，永远看不到线条标记，所以它发现不了停在一个面中间的接缝、装饰线、加强筋或刻度。`scripts/lines.mjs` 在无头 Chrome 中直接检查绘图本身：

```sh
node scripts/lines.mjs page.html --out shots/lines.png
node scripts/lines.mjs page-light.html --out shots/lines-light.png --reduced
node scripts/drive.mjs page.html '[["key"," "],["wait",2000],["lines","shots/lines-apart.png"]]'
```
```
line ends: 3 of 1148 ends on 295 lines float
  iso-line faint in it k -0.080  end  7.25 px from anything   at card 507.4,407.2   length 75.7   d M392.1 381.7L507.4 407.2…
```
卡片中每个 `.iso-line` 的每条开放子路径（接缝、凹槽、来自 `fadedSvg` 的加强筋、装饰线、刻度、指针、指示针、导线）都必须落在另一条笔画、一个圆点或一条轮廓的 1 个 viewBox px 之内，或者落在绘制于其之后的填充之下。较短的直线标记（最长 7 px：刻度）只需有一端锚定在 2 px 之内；两端都悬空则判失败。kit 自身的轮廓、折痕、倒角和管壁边缘不在检查之列，被 `fadeLineSvg` 渐变淡出的端点也不检查。`lineSvg(d, { free: true })`（或 `"start"`、`"end"`）用于标记本就打算中止的端点：代表印刷文字的装饰线、指针的尾部、指示针的尖端。除此之外不要用它。它会以卡片 px 打印每个悬空的端点，可直接用于 `capture.mjs --zoom`，并附上其 `d` 的开头，以便你在构建代码中找到它；`--out` 会在卡片 2 倍截图中把这些端点圈出来。请在两种主题下、图形停留的每种姿态下都运行它，并修复每一条线，直到打印出 0：

| 你看到的现象 | 修复方法 |
|---|---|
| 盒子上的接缝或焊接线从边角向内缩进 | 用 `k.sideSeam(plan, z, P, steps)` 作为板体的 `inner`：它绕过边角并终止于轮廓（`craft.md`，第 3 节）。 |
| 某个面上的加强筋或面板线两端都内缩 | 让它贯通整条边：从面的底边到顶边，或从头到尾。 |
| 加强筋没有延伸到其接缝处 | `ribsOf(…, { seams: true })`，或在筋带的端部设 `s0`、`s1`。 |
| 刻度悬在光板上，或挂在边缘下方 | 把它们放到尺条上，锚定在尺条边缘（`topTicks` 的 `edge`、`sideTicks` 的 `top` 对应面的上边缘）。 |
| 通风口或格栅线 | 用闭合的槽：做一个细的圆角轮廓，而不是一条线。 |
| 一条线穿过某个零件下方，并在刚过零件处停止 | 在零件之前绘制它，画全长，让零件遮住它。 |
| 标签牌上的装饰线 | `free: true`。它们代表文字。 |

## 审查
截图只能发现你想到了要去看的东西。一幅带有管道、线缆和圆形零件的图形还需要检查几何关系，因为穿过导管的线缆，或画在前面物体之上的零件，在 1 倍下看不出来，在 4 倍下一目了然。把 `kit/audit.mjs` 接入构建（`kit.md`，第 12 节）：辅助函数统一放进一个 `A.recorder(P, { order, spring })`，构建过程调用 `A.settle(R, P)` 并以 `A.auditOrExit(R, P)` 结束，然后运行：

```sh
node examples/raptor-engine/build.mjs --audit
```
```
clearance: 0 problems
clearance apart: 0 problems
terminals: 0 ends not on a mount
loose ends: 0
screen folds: 0
support: 0 unsupported solids · 0 hanging tubes · 0 sunk pairs
depth order: 0 problems
through in mid-flight: 0 pairs
self-overlap: 0 chunks whose outline crosses itself on screen
wobble: 0 smoothed profiles whose slope turns between its ends
saddles off their host apart: 0
stand-in shapes: 0 items whose recorded shape covers too little of what it draws
crowding: 0 pairs where a bend or end touches another line on screen
free ends apart (marked free, not failing): 35
audit · 80 tubes · 267 solids · 478 items · 1119 depth states · 1707702 overlaps · 4292 order rules · 151.9 s
audit passed
```
它打印 `audit passed` 或 `audit failed: n problems`，并在任何失败时以非零状态退出。每一行都算数，包括过渡中途发生的情况和 `items with no shape`，但有两个列表是供阅读用的：`in passing` 和 `free ends apart`。深度顺序和穿越（管道对所有物体，以及实体对实体）都在同一批重放帧上检查：弹簧打开和闭合直到稳定的每一帧，每个交错边界前后各 8 ms 的一次反转的每一帧（`reversalsOf`：在 Raptor 35 ms 的交错下为 0.027、0.043、0.062、0.078 … 0.393 s），以及前缀状态（`prefixStates`）。深度检查使用这些帧中每隔四帧取一帧。如何解读和修复每一行：

| 行 | 含义 | 修复方法 |
|---|---|---|
| `through A × B  clearance -2.4` | 管道 A 在该弧长区间上与 B 相交。 | 让 A 绕过 B 重走路线，留出约 1.5 倍半径的余量，或移动 B。只有 A 的端面所栖落的那个形状可以豁免，且仅限在该端部约一个半径的范围内。 |
| `close A × B  clearance 0.2 < 0.6` | A 经过 B 时余量不到其半径的一半。 | 微调路线；加大线束通道的间距。 |
| `clearance apart: through share 1 …` | 在分离状态下有管道穿过某物。 | 更改该装配体的爆炸向量。 |
| `terminals: A end 1.40 from B (rim -1.1…1.3)` | A 的端部或其端法兰的边缘没有落在安装座上：它悬空、倾斜，或法兰比其下的凸台更宽。 | 让路线沿表面法线恰好终止于表面；让凸台至少和法兰一样宽；在曲面上用法兰座（saddle pad）承托法兰。线缆绝不终止在卡箍上。 |
| `loose ends: share 1 A end touches nothing that moves with it` | 在分离状态下端点悬在空中：没有任何属于其他所有者的东西随它一起移动（它自己的法兰或外壳不算）。 | 给它一个随之移动的安装座；或者若它本就该脱开（带法兰的导管、另一个装配体上的连接器），把它标记为 `free`，使其作为可选项列入 "free ends" 之下。 |
| `self-overlap: A:3 its outline folds back on screen` | 某个分块的轮廓自交：线条在小于其自身半宽的屏幕半径上折返（一条指向观察者的腿在靠近接口处转弯）。 | 让管线经过一个弯头球（Raptor 的 `elbow`）离开接口，给转弯留出更长的直段，或者在面向观察者的平面内弯折（Raptor 的 `sideOn`，`craft.md`，第 8 节）。 |
| `wobble: A dr/ds turns at s = …` | 由手输节点平滑而成的轮廓，其斜率出现平台后反转，于是色调带出现阶梯。 | 给它一个解析式的 `r(s)`，并传入 `smooth: { slope }`。 |
| `saddles off their host apart: A (piece) is cut to B (host piece)` | 一个法兰座随另一个装配体飞走，露出被切削的底面。 | 把该座归给宿主所在的装配体；运动中的管子则留下其平面。 |
| `solid  state  A × B  sunk 1.81 deep` | 在该帧中，属于不同装配体的两个实体互相穿透。 | 与管道的处理相同：修正顺序或向量，或者打开悬垂物下方的间隙。 |
| `screen folds: A turns 150° on screen for 78° in 3D` | 路线在屏幕上折返，读起来像个尖点。 | 把转弯前的那段腿在屏幕上 sideways 布置。 |
| `screen folds: A turns 110° on screen round a 0.4 px bend` | 一个可见的弯折收缩成一点：其圆角被侧视，两条腿成 V 形相交。 | 在管件内部转弯（球形三通，线条以 45° 离开），在面向观察者的平面内弯折，或移动接口使其法线横贯屏幕。 |
| `through in mid-flight: apart 0.233 s A × B clearance -1.6` | 在该重放帧中 A 穿过 B。 | 修正顺序或向量（`motion.md`,"Order the stagger"）：外侧的零件先离开，指向另一个装配体表面的向量需要那个装配体更早离开，螺纹相连的零件共用一个弹簧。 |
| `crowding: A bend × B outlines overlap 0.05 px` | A 的弯折或端部在屏幕上落到 B 的轮廓上，读起来像一个接头或一条穿过 B 的线。 | 重新走线，让相遇处成为两条直线的清晰交叉，或者留出可见间隙。只有在 8 倍下看过之后，才用 `allow` 豁免一对。 |
| `crowding: A end × B (rod)` | A 的端部或弯折落在一个细长实体的轮廓上：拉杆、活塞杆、立柱、导轨或手柄（任何长度超过其半径或半宽 4 倍的实体）。它读起来像杆子插进了 A 的管件。 | 从横跨杆子的方向接近接口，或转动弯头使最后一段腿横贯屏幕。 |
| `stand-in shapes: A its shapes cover 4% of its drawing` | 为 A 记录的形状在屏幕上覆盖的面积远小于 A 所绘制的，于是审查只检查了一条细缝，对其余部分不作判断。 | 记录你所画之物的真实形状（对滑出压盖的杆使用 `A.slide`）。只有在某项的绘制确实超出其本体、且看过之后，才用 `cover: [name]` 豁免它。 |
| `crowding: C fitting × B` | 一个卡箍落在距另一条线 2 px 之内，读起来像那条线从它身上长出来。 | 更改爆炸向量或卡箍的角度。 |
| `support: loose A` / `hanging A` / `sunk A × B 1.2 deep` | 某个实体或刚性管没有接触到任何通向底座的东西，或被埋在 B 里。 | 加上固定它的支架、螺柱或板；对于埋入的零件，修正接触关系（边缘落在表面上、被宿主切削的垫块标记 `seated`；`seated` 只在其 `cut` 中豁免宿主）。 |
| `order  A is in front of B but drawn first` | 在两者重叠处 A 的表面更靠近观察者，但 B 画在了它上面（静止状态或某个过渡帧中）。 | `orderKeys` 通常能修复这些；若还剩一个，说明有个规则在循环里被漏掉了，去找那个循环中互相咬合的一对。 |
| `cycle  A … (n the other way)` | A 和 B 各自在某处位于对方前面：它们在屏幕上互相穿插。 | 更改几何：在套环处给管子留缝，在环处把带子断开，让杆终止在球上，让蜗壳相切，把阀放在直段上，让垫块避开宿主的轮廓。 |
| `in passing` | 互相咬合，或无法用任何 `k + lift · share` 排序，仅出现在统一状态下（所有装配体处于同一 share，而页面从不展示该状态）。 | 不是失败。在重放帧中出现同样情况则是 `depth order` 问题。 |
| `items with no shape` | 某物被绘制出来却没有记录形状，于是没有任何东西检查它。 | 在绘制它的辅助函数里记录它。 |

零审查是必要条件，而非充分条件：它看不到接缝、阶梯或中断的纹理，而且只检查你记录下来的东西。一个让审查哑火的替代形状是 bug，所以审查会将其判为失败。先运行线条检查，然后再去看。

**审计覆盖度门槛（实测固化）。** `audit passed` 只证明「已记录的东西没有失败项」，不证明「所有画出来的东西都记录了」。判读审计输出时，先核对统计行：`N solids` / `N items` 应与实际绘制实体数相当（绘制几十个实体却只登记个位数，即审计对绝大多数零件空转）；`depth states` 必须 > 1，否则过渡中途的穿越与深度顺序从未被检查；`items with no shape` 与 `stand-in shapes` 必须为 0；`cover`/`allow` 豁免须为空或有据可查，不得用来掩盖未记录件。`0 tubes` 仅在图形确实没有管道/线缆时合理。任一项不满足，即使 `audit passed` 也判为覆盖不足，退回补齐真实形状登记并重跑，不得用键偏移或豁免蒙混过关。

## 环绕检查（3D 图形）
带有旋转组的图形（`references/3d.md`）会增加环绕审查和浏览器检查。请在浅色页面和深色页面上都运行它们。
```sh
node build.mjs --light --audit > audit.txt 2>&1 &   # the full run, in the background: ends "turn audit passed"
node build.mjs --light --audit --quick    # ≈ 10× fewer states while iterating: ends "turn audit quick"
node build.mjs --light --audit --quick --only=order,continuity   # a subset: the rest print "skipped", ends "turn audit partial"
node build.mjs --light --verify           # a page with window.__isoVerify (recorded shapes) for --order
node ../../scripts/turn-check.mjs build.mjs --fidelity
node ../../scripts/turn-check.mjs page-verify-light.html --order --step 1
node ../../scripts/turn-check.mjs page-verify-light.html --order --states clip.json     # hinges and clips: --step turns the first turn group only
node ../../scripts/turn-check.mjs page-light.html --pops --no-webgl --states tilt-path.json   # one hinge as a continuous path at 0.02°
node ../../scripts/turn-check.mjs page-light.html --pops --no-webgl --step 1 --out shots/pops
node ../../scripts/turn-check.mjs page-light.html --lines
node ../../scripts/turn-check.mjs page-light.html --perf --width 1440
node ../../scripts/turn-check.mjs page-light.html --perf --width 390 --throttle 4
node ../../scripts/drive.mjs page-light.html '[["orbit", "shots/orbit.png", 0, 345, 15]]'
```
**时间。** 一个包含 28 个零件、一个旋转、一个铰链和一个卡扣的图形，快速运行耗时 85 秒，完整运行耗时 17 分钟，超过了 10 分钟的 shell 超时：请在后台运行完整审查。快速运行会欠采样（`continuity` 只检查 100 个减半候选而非 800 个，顺序扫描只检查十分之一的状态），所以它们只起引导作用，只有完整运行的 `turn audit passed` 才算数。带 `--only` 的运行以 `turn audit partial` 结束，绝不会是 `passed`。

**状态。** 审查以 0.3°（顺序）和 0.05°（连续性）扫描每个旋转组，外加 2000 个随机状态以及每个顺序变化事件 ± 0.001°。运动剪辑（`clips: [{ name, at(t), from, to, frame }]`）逐帧走查：一个手势、一次抓取、一次拆开。自由组和铰链组只在所给的状态上得到验证，所以要给出每个剪辑，并在多个旋转角度下给出。

**检查行。** `separation`、`unseparated`、`cycles`、`forced`、`swaps`、`layers`、`rigid`、`swept`、`posed`、`folds`、`self`、`crowding`、`endon`、`coverage`、`depth`、`continuity`。`3d.md` 第 13 节给出了每一行的失败原因和修复方法。埋入的故障会让每行都失败：一个下沉的垫块（`separation`）、三根倾斜棒组成的风车（`cycles`）、在竖直平面内弯折的纤维（`folds`）、一根 30° 的管子（`endon`）、一排中断的加强筋（`continuity`）。

**浏览器检查**（每项都先运行其对照；对照若不失败，说明检查本身坏了）：
- `--order`：将 WebGL z-buffer 中记录的形状与 DOM 的填充对比：在每个角度和剪辑状态下， Interior 像素数 ≥ 4 的活动对为 0。
- `--pops`：每度的一阶差分（θ → θ + 0.02°）和整圈上 0.1° 的二阶差分：存活区域为 0，像素数 ≥ 6 的核心为 0。查看它列出的 1–5 px 核心。
- `--lines`：在 24 个角度下悬空端点为 0。
- `--perf`：`3d.md` 第 15 节中的预算，在 1440 和 390（CPU 4 倍降速）下检查。

**环绕接触印相。** 0–345° 每 15° 一张，然后在三个最大的顺序变化处按 0.1° 步进（审查在 "order changes" 下列出它们），再让每个剪辑放慢（`["slow", 0.05]`）。查看其中是否有蜘蛛角度（一只手从某些侧面看像腿）、消失在其他零件后面的部件，以及终止在另一个零件轮廓上的线条。

### 3D 图形检查清单
- [ ] 用完整状态集（不是 `--quick`，不是 `--only`）得到 `turn audit passed`，包含剪辑。
- [ ] 对每个铰链和剪辑，在 `--states` 上运行 `--order`；对每个铰链，在 0.02° 路径上运行 `--pops`（`3d.md`，第 14 节）。
- [ ] `turn-check` 在 0 处的顺序、弹出和线条检查通过，保真度通过，每个对照都如预期失败。
- [ ] 15° 的环绕印相已阅；在 8 个角度下，浅色和深色中对每个关节、交叉和纹理末端做了 8 倍裁剪查看。
- [ ] 在浅色页面上材质读起来像金属：高光带随旋转移动，色调交叉淡化时没有东西突然弹出。
- [ ] 每个锚定到组的着色器以 0.1° 步进跟随该组；世界效果不旋转；墨迹在遮挡笔画处停止（在遮罩与零件相交处做 8 倍裁剪查看）。
- [ ] 在 1440 和 390 × 4 下测量预算，密集图形按需使用半速率杠杆。

## 特写
所有者在浅色主题的一张特写上发现了 Raptor 的缺陷：线缆压过主管道、钟形件出现台阶、螺栓排戛然而止。在别人之前，你自己到处拍这种特写。

1. **构建两种主题**（`node build.mjs` 和 `node build.mjs --light`），并列出所有连接处：每个法兰、三通、弯头、球铰、卡箍、阀门、波纹管、箍带、法兰座和交叉处，每个曲面体（钟形件、喉部、穹顶、锥体、阀门鼓包、球体），用 `bandsOf` 切削的实体的每一处箍带接缝，以及纹理终止的每一处。平面零件上也要看：盒子面上每条接缝、焊缝、加强筋和装饰线（是否到达两个边角？），板上每排刻度或标记（是否在尺条上？），每排加强筋沿其轴向的两端，纹理软管在每个分块接头和每个套箍处，每根滑动的杆（静止、行程中和全行程时），以及每个含有文字或着色器内容的窗口或屏幕。
2. **在两种主题下、装配状态中，把每个区域以 4 倍拍摄。** `--zoom x,y,w,h` 接受一个以卡片 px 为单位的区域，并按 `--zoom-scale`（4）放大：
   ```sh
   node scripts/capture.mjs page.html --out shots/joint-dark.png --zoom 200,80,220,170
   node scripts/capture.mjs page-light.html --out shots/joint-light.png --zoom 200,80,220,170
   ```
3. **还有分离状态**，如果图形可以拆开。驱动到该状态，等待静止，然后以 4 倍拍摄某个区域。Raptor 用空格键切换分离状态，其读数只有在所有弹簧都到位后才以 `apart ·` 开头，所以 `apart.json` 是
   ```json
   [["key", " "], ["until", "document.querySelector('[data-readout]').textContent.startsWith('apart')"], ["wait", 400],
    ["shot", "shots/apart-joint.png", null, 4, [200, 80, 220, 170]]]
   ```
   用 `node scripts/drive.mjs page.html --actions apart.json` 运行，然后在 `page-light.html` 上再跑一次。
4. **按以下顺序，逐张 PNG 查看这些缺陷：** 一条穿过某物或扎进某物的线；一个交叉处较近的线反而画在后面；一个弯折、端部或卡箍落在另一条线的轮廓上；一个法兰离开其接口或陷入其中；色调块在曲面上、扇贝形台地上或浅色楔形上出现台阶；一条箍带终止在平直切口上；一排加强筋、圆点或装饰线停在面中途；在分块接头处有一条发丝线横穿管子的高光或阴影；在轮廓上刻出缺口的接缝；一条未延伸到应到达边缘的接缝、加强筋或肋；顶面上一处不接触任何东西的短标记；软管纹理带有笔直的硬边，或在分块接头处重新开始/被切断；一根杆在移动时轮廓断裂；文字越过其窗口；着色器内容溢出开口的边缘。与上一轮同一区域的截图对比。
5. **着色器：** 在效果进行中拍摄同样的区域，以及用 `["slow", 0.05]` 放慢的接触印相（`webgl.md`，第 9 节）。

**细节补查。** 最后，以 4 倍按裁剪网格扫一遍（Figure 看主体和机构，Hero 或 Epic 看整幅图；`SKILL.md`，工作流第 1 步），寻找任何没有一个真实事物于其上的面、边角或一段底面。每幅图都高度精细（`SKILL.md`,"Every creation is highly detailed"）：补上本应存在于那里的真实零件（螺钉、接缝、倒角、标签牌、刻度、固定东西的支架），绝不要添加不属于任何零件的装饰。

## 浅色主题着色器
浅色是发布主题，而在纸面上，辉光就是墨迹。到目前为止，每一次浅色转换都在审查中首先栽倒在单帧截图看不出的东西上：光降下去时墨迹反而上升、辉光之前先出现一次苍白闪光、一个三文鱼色的阶段、笔画旁的一道镶边。所以既要测量墨迹，也要看它（`webgl.md`，第 8 节）。

**逐帧墨迹。** 将以下代码存为 `ink.js`，并用 `--preload` 传入。页面绘制的每一帧，它都会记录一个 canvas 区域在白底上的平均墨迹，`255 − lum(rgb + 255 − a)`，在与绘制相同的任务中读回：
```js
const get = HTMLCanvasElement.prototype.getContext;
HTMLCanvasElement.prototype.getContext = function (kind, ...rest) {
  const gl = get.call(this, kind, ...rest);
  if (gl && String(kind).startsWith("webgl") && !this.__gl) {
    this.__gl = gl;
    for (const name of ["drawArrays", "clear"]) {
      const call = gl[name].bind(gl);
      gl[name] = (...args) => { gl.__drew = true; return call(...args); };
    }
  }
  return gl;
};
const raf = window.requestAnimationFrame.bind(window);
window.__ink = [];
window.requestAnimationFrame = (callback) => raf((now) => {
  callback(now);
  const canvas = document.querySelector(window.__inkCanvas || "canvas");
  const gl = canvas && canvas.__gl;
  if (!gl || !gl.__drew) return;
  gl.__drew = false;
  const [x, y, w, h] = window.__inkBox || [0, 0, canvas.width, canvas.height];
  const px = new Uint8Array(w * h * 4);
  gl.readPixels(x, y, w, h, gl.RGBA, gl.UNSIGNED_BYTE, px);
  let ink = 0;
  for (let i = 0; i < px.length; i += 4) {
    const bare = 255 - px[i + 3];
    ink += 255 - (0.2126 * (px[i] + bare) + 0.7152 * (px[i + 1] + bare) + 0.0722 * (px[i + 2] + bare));
  }
  window.__ink.push(Math.round((ink / (w * h)) * 100) / 100);
});
```
- **选择测量对象。** 在过渡之前，用一次 `eval` 设置 `window.__inkCanvas`（一个选择器）和 `window.__inkBox`（以 canvas 设备 px 为单位的 `[x, y, w, h]`，从其左下角量起；把 CSS px 乘以 `canvas.width / canvas.clientWidth`）。之后用 `["eval", "window.__ink.join(' ')"]` 读回这些行。
- **每个重要区域做一次：** 一个空腔、核心、只有回退效果覆盖的区域。放慢运行，跨越初次点亮（`--preload` 第二个含 `window.__driveSpeed=0.04` 的文件）、每个阶段变化和淡出。
- **要看什么。** 墨迹随物理量单调变化：光进来时上升，光退去时下降。交接处没有隆起，初次点亮时没有下陷。
- **它抓到过什么。** 加力燃烧室的空腔在修复前，切入时墨迹峰值达到 3600；修复后从 1894 单调降到 155。那些行的单位是该图形自己的单位，是对其窗口区域的求和，而非本钩子的均值。在涟漪水池的浅色页面上，钩子在静止时读到 14.2，并随灯亮起而下降，因为该页面的光把纸面提亮了。

**渐变过程中的颜色。** 对于任何加热或冷却的东西，在几个温度下（或放慢运行中几个温度对应的时刻）用 `eval` 读取中心和边缘的像素并记下来。顺序必须是暗红 → 橙 → 黄 → 近白，边缘比中心冷，过程中不出现三文鱼色或灰色阶段。

**横截面。** 读取穿过火焰、射流或水流的一行墨迹。它在轴线上达到峰值，向半透明边缘下降。边缘偏重的剖面是空心的、只有轮廓的火焰。

**8–16 倍下的笔画。** 在浅色下以 8–16 倍裁剪每一处墨迹与 SVG 笔画相接的地方（切面、边缘、口部、折痕，以及有物体进入的 canvas 边缘）。寻找墨迹与线条之间的苍白间隙、墨迹压在线上，或被墨迹清掉的笔画。

**两条路径，以及嵌套。** 深色构建应与其基线一致，因为每一处浅色改动都以 `uLight` 为开关。在浅色页面上渲染一块深色板，再单独渲染一块浅色板，各自在有/无 WebGL 下检查：一条 `:not([data-theme="dark"])` 规则可能穿过页面影响到深色板。

## 审查清单
**它是一个实物**
- [ ] 一眼看去，它读作一个真实的、做工精良的东西，你能说出它的名字。
- [ ] 它的机构与概念对应：什么在动、这意味着什么，能用一句话说清。
- [ ] 它不是一堆抽象板片的堆叠，也不是一块光秃秃的平板。

**零件与体积**
- [ ] 内联图形有 30–60 个实体；一个确实零件更多的主体图形可以远超此数（Raptor 约有 270 个）。每个零件都落在另一个零件上，并且有其作用。
- [ ] 侧面有阴影、顶面更亮；主板上要有倒角；底座下方和被抬起的零件下方要有光晕。
- [ ] 小细节属于零件：板角的螺钉、凹槽、尺子、滚花、标签牌。

**线条**
- [ ] 在 4 倍下，每条线都终止于一个面、另一条线或一个端点圆点。没有东西停在半空中。
- [ ] 没有引线、气泡标注、尺寸箭头或浮动标签；最多一个刻印标签。
- [ ] 画家算法顺序处处正确：后面的东西不透出来，弹簧和框架被拆分。
- [ ] **审查为零。** 图形中有管道、线缆或圆形零件时，`node build.mjs --audit` 以 `audit passed` 结束：每个失败行都为零，装配状态、分离状态以及重放爆炸的每一帧（打开、闭合和反转）都是如此。没有用键偏移隐藏任何咬合，每个被豁免的一对（`allow`、`crowd`）都已在 8 倍下看过。
- [ ] 没有管道或线缆穿过另一根管道、线缆或实体，每个交叉都按深度顺序绘制：较近的线在上，在直段上交叉，深度上分得很开。
- [ ] 没有线条横穿主体表面（本可以沿结构旁边走）；没有弯折在屏幕上收缩成 V；没有弯折、端部或卡箍落在另一条线的轮廓上，装配和分离状态都不行。
- [ ] 每个法兰都落在其接口上（接口是曲面则落在法兰座上）；每个套环、卡箍、箍带、波纹管和阀门都在其包裹的管道处留出间隙；每个阀门和波纹管都位于直段上；没有路线在屏幕上折返；每个端点（分离状态亦然）都终止于法兰、联轴器、连接器或端点圆点。
- [ ] **连接处特写。** 每个连接区域在两种主题下、装配和分离状态中都以 4 倍拍摄（见"特写"），每张 PNG 都已查看。
- [ ] **没有阶梯。** 每个曲面在 4 倍下都是平滑着色：没有台阶状色块、扇贝形台地、浅色楔形、终止于平直切口的箍带、箍带接缝处的扭结；收腰的实体遵循其真实轮廓；接缝与轮廓相接而无缺口。
- [ ] **线条端点为零。** `node scripts/lines.mjs` 在两种主题下、每种静止姿态下都打印 `line ends: 0`；每个 `free` 端点都是代表文字的装饰线、指针尾部或指示针尖端。
- [ ] **形状真实。** 没有替代形状：记录下来的就是画出来的，包括滑出的杆。
- [ ] **没有突兀的纹理中断。** 每排加强筋、螺栓点、装饰线或凹槽都终止于真实边缘或淡出；没有在全强度下停在面的中途，平面亦然。盒子上的接缝绕过边角，加强筋排终止于其接缝，刻度位于尺条上，软管上的纹理遵循其横截面并贯穿每个分块接头。管道条纹延伸到端盖，在任何分块接头处都不出现发丝线，强弯曲的锥形管（蜗壳）亦然。

**色调与颜色**
- [ ] 底面为 `lo`，结构为 `mid`，主体为 `hi`，恰好一个 `lit` 强调色。
- [ ] 单色，除非颜色本身就是主体。

**卡片与文字**
- [ ] `Fig n` / 标题 / 提示 / 实时读数位于四角，图例键和说明文字在卡片下方。
- [ ] 每个数字都真实且来自模型。读数随事物运动而变化，其文字和数字来自同一时刻：一个来自模型的阶段词，配上来自滞后仪表的数字，会在阀门尚未开启时读出 `relief 85 bar`。
- [ ] 机器显示的文字在其窗口处于最长字符串下仍能容纳，并被裁剪到窗口内。

**动效与可访问性**
- [ ] 缓动、平静，无突跳；有空闲巡游；交互时暂停。
- [ ] 屏幕外停止；在 `--reduced` 下仍然静止；没有控制台错误（包括 React key 警告）。
- [ ] 键盘可用，焦点环显示，`aria-valuetext` 用文字读出状态。

**着色器（如果图形有；`references/webgl.md`）**
- [ ] 跨越每次过渡（开始、每个阶段变化、稳定、停止）的接触印相，用 `["slow", 0.05]` 放慢（或在加载时开始的效果用 `--preload` 配合 `window.__driveSpeed=0.04`），使每次交叉淡化的每一帧都可见：没有突然的颜色切换、没有单帧闪光、没有被切掉的东西，淡出过程中亮度从不上升。
- [ ] 在效果与 SVG 相接处做 2 倍和 4 倍裁剪：没有接缝、硬边、条带、暗色环或双线；平面上的东西与该平面的线条对齐。
- [ ] canvas 的最外行和最外列在每个阶段都读作 alpha 0。
- [ ] 无 WebGL 时（`--no-webgl`）仅靠 SVG 仍可读；在减少动效下得到一帧有代表性的静态画面；空闲且屏幕外时循环停止。
- [ ] **浅色主题**（`webgl.md`，第 8 节；上文的"浅色主题着色器"）：
  - 辉光通过饱和度来表现，有饱和的主体、苍白的核心和带色的边缘，绝不读作暗色或棕色墨迹。
  - 被光照到的东西带有色调，容纳光的空腔是更暗的实体底色。
  - 热物体按黑体顺序变化，没有三文鱼色阶段。
  - 烟和蒸汽是浅灰色。
  - 空空中没有光晕。
  - 逐帧墨迹随光单调变化，贯穿初次点亮、每次交接和淡出。
  - 墨迹在 8–16 倍下停在每个笔画的内边缘。
  - 回退效果显示同样的墨迹和底色，并无下陷地交接给着色器。
  - 深色保持不变，浅色页面上的深色板仍然有效。

**构图**
- [ ] 居中，占卡片约 55–65%；不碰到角落标签。
- [ ] 在 390 px 下仍可读、无横向滚动，选中某个零件时和燃烧过程中都可读，而不只是静止时：最长的读数不得跑到控件下面。

## 常见缺陷与修复
| 你看到的现象 | 修复方法 |
|---|---|
| 某个零件透过前面的东西显示出来 | 它画得太晚了。把它往前移，或拆分前面的零件。 |
| 一个椭圆横穿立柱与面的相接处显示 | 一个完整的 `ring` 画在仍在延伸的圆柱上，露出了它的后半圈。改用 `sideArc`（仅前半圈），或让圆柱自身的轮廓形成该边缘。 |
| 一根立柱看起来像贴在它穿过的块体上 | 把它画成两段，块体下面一段、上面一段，块体在两段之间绘制。 |
| 一条折痕或倒角没有到达边角 | 在 `slabOf`/`cylinder` 上使用 `bevel`。它已经终止于轮廓。不要手绘边线。 |
| 侧面平淡、死板 | 你传了 `flat`，或者实体高度为 0。给它厚度。 |
| 过于稀疏 | 增加结构，而非纹理：支脚、带尺子和端挡的导轨、标签牌、螺钉、旋钮、第二级机构。 |
| 过于杂乱 | 去掉类似纹理的重复图案，把色调凹槽降到 `faint`；保留一个亮色强调。 |
| 图形在卡片里很小 | 用更小的 `pad` 适配，或收紧传给 `fitProjection` 的点。 |
| 标签页重新获得焦点时它会跳一下 | 把 `dt` 限制在 1/30 s。 |
| 仅在大页面上有 key 警告 | 见 `react.md`：为元素 props 的根设置 key。 |
| 着色器颜色在阶段变化时跳变 | 给颜色一条自己的缓慢包络，并由物理量驱动，而非阶段标志。见 `webgl.md`，第 7 节。 |
| 辉光中出现一条直线，常在 canvas 边界处 | 某项在边界处不为零。在每个 `if`、边界和 canvas 边缘之前把它渐隐到零。 |
| 辉光穿过地板或越过柱子 | 它处于屏幕空间。用射线和地面交点在世界空间重建它，并把简单零件作为遮挡体交给着色器。 |
| 发光边缘下有一道暗环 | 边缘以普通混合叠在着色器之上。把它移到叠加 SVG 上，用 `mix-blend-mode: screen`。 |
| 柔和辉光中出现平坦的色带 | 在 `tonemap` 之后加上带开关的三角形抖动（dither）。 |
| 浅色下辉光读作暗红或棕色烟雾 | 那是把暗色加深并把 alpha 当作亮度。用饱和的主体、苍白的核心和 alpha 下限，从纸面渐变求解墨迹（`webgl.md`，第 8.1 节）。 |
| 浅色下初次点亮先变苍白再变暗，或淡出变灰/变重 | 各项分别淡出、仅 alpha 淡出，或在固定 alpha 下色相变红。将完成的墨迹一次性淡出，能量和 alpha 一起调暗，并在稳定亮度下取色相（`webgl.md`，第 8.2 节）。 |
| 浅色下沿边缘出现苍白镶边或白色接缝 | 墨迹未到达笔画，或清掉了一道无人描绘的折痕。让它终止于笔画的内边缘（0.3 vb），并用墨迹画出折痕（`webgl.md`，第 8.6 节）。 |
| 深色板的回退效果在浅色页面上消失 | 一条 `.iso:not([data-theme="dark"])` 规则穿过页面匹配上了。把深色规则放在最后，或以板自身的主题为键（`webgl.md`，第 8.5 节）。 |
| 管道或线缆看起来像贴上去的或切穿了零件 | 它的各段处于同一层。按 `mid` 对每个 `tubePieces` 分块做深度排序，在交织处用更短的段。如果它真的穿过零件，就重新走线；`--audit` 会列出每一种情况。 |
| 线缆或传感线扇形掠过主体表面和主管道 | 它们被逐点走线。沿结构重新走线：贴着管道向上走，用卡箍固定的通道绕过主体，绕侧面到远处的接口（`craft.md`,"Choosing waypoints"）。 |
| 修好一个交叉的顺序却弄坏了另一个，或弄坏了分离姿态 | 键是手工调出来的。记录形状，让 `A.settle` 设置键，并在几何上修复它报告为咬合的任何东西。 |
| 套环、箍带或卡箍遮住管道的近侧，或管道画在套环面上 | 管道作为一个整体穿过它。在套环处给管道留缝（`gaps`），使一段终止于每个面。 |
| 实体上的环把它的后半圈显示在实体之上 | 实体是环下方一整条长带。在环处把它断开。 |
| 阀门或波纹管在端部切进其管道 | 它位于弯折处。把它移到至少其自身长度加上两处圆角切削量的直段上。 |
| 钟形件、穹顶或锥体上出现台阶状色块 | 分面着色。把曲面节点标记为平滑（`[s, r, 1]`，默认平滑着色）或传 `smooth: true`；用 `G.bandsOf` 把实体切成箍带。 |
| 喉部、锥体或圆片上的色调带停顿并以扇贝形突进 | 由手输节点平滑而成的轮廓：其斜率在每个节点处出现平台。把轮廓写成解析式 `r(s)`，并把其导数作为 `smooth: { slope }` 传入（`wobble` 会列出它们）。 |
| 平滑着色零件内部出现发丝接缝 | 色调片彼此贴合。使用 kit 的带 `seamless` 路径的 `solidSvg`（平滑车削体和 `sphereOf` 会设置它）以及 `ISO_CSS`。 |
| 一排加强筋或螺栓点停在面的中途 | 一个生硬的 `least` 截止。对 `ribsOf` 或 `dotsOf` 使用 `fade: [lo, hi]`。 |
| 平滑着色的锥体或钟形件上出现带直边的浅色楔形 | 色调片之间有裸露填充：同色但绕向相反的分片在非零规则下相互抵消，或某箍带未渐细就终止。kit 会调整每个色调多边形的方向并让箍带渐细；如果你自己构建色调路径，请调整它们的方向。 |
| 一个渐细的实体看起来像带浅色条的直锥 | 它被做了凸包处理。让 `lathe` 选择 `fill: "auto"`（或传 `"surface"`）。 |
| 一条发丝线横穿管子的高光或阴影带 | 在分块接头处，实体和条纹沿同一条线被切断。`tubePieces` 让条纹越过实体；改动时请保留这一点。 |
| 轮廓在与接缝相接处呈虚线 | 接缝画在实体之后。把它们作为 `inner` 传入。 |
| 管道的条纹未到达端部 | 端部没有端盖。`tubePieces` 默认为每个端加盖；对可见的端不要传 `caps: false`。 |
| 图形拆开时零件沿其安装座滑动 | 它们随一个装配体的向量在另一个装配体的弹簧上移动。给该项该装配体的 `ride`。 |
| 一个长的车削体在箍带接缝处轮廓扭结 | 用 `G.bandsOf` 构建它，并用其 `sidesOf` 一次画出侧面（`kit.md`，第 10 节）。 |
| 纹理线停在面中途 | 让它终止于真实边缘，或用 `fadeLineSvg(points, { fade })` 绘制使其渐隐。`scripts/lines.mjs` 会列出每一处。 |
| 盒子上的接缝未到达边角 | `k.sideSeam(plan, z, P, steps)` 作为 `inner`。 |
| 软管编织纹或波纹带笔直硬边，或在分块接头处断裂 | `tubePieces(…, { rings: { pitch, twist, cross: true } })`。 |
| 一根杆滑动时轮廓出现缺口 | 用 `G.rodOut` 生成一根完整的杆，在压盖处裁剪，并用 `A.slide` 记录；绝不要用相互重叠的副本。 |
| LCD 或计数器数字越过窗口 | 让字体适应窗口的高度和最长字符串，并裁剪它。 |
| 阀门或鼓包上出现散乱的轮廓三角形 | 旧版 kit 把断裂的轮廓连接了起来；现在当某侧轮廓有缺口时，kit 会回退到凸包。用当前的 `lathe.mjs` 重新构建。 |
