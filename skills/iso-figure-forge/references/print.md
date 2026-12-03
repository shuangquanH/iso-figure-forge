# 可打印页面（A4）

完成的图形也可以打印出来：一份 A4（或 US Letter）PDF，在纸上讲解这台机器，绘制它的页面和模型与实时图形完全相同。只有当用户要求可打印的东西时才制作：讲义、海报、PDF、A4 或 Letter 单页、用于教室墙面或活页夹的材料。

`scripts/print.mjs` 负责这项工作。它在无头 Chrome 中打开构建好的浅色页面，播放你列出的姿态，并把每个姿态冻结为矢量 SVG（WebGL 图层则冻结为 2× PNG）。然后它把静态图按三种格式之一排版，并用 Chrome 打印出 PDF。

```bash
node scripts/print.mjs examples/raptor-engine/sheet.mjs                 # poster, A4
node scripts/print.mjs examples/raptor-engine/sheet.mjs --format all --png
node scripts/print.mjs examples/arcade-cabinet/sheet.mjs --format detailed --letter
```

它会在 spec 文件旁生成 `<out>-<format>-a4.pdf` 和 `.html`（使用 `--letter` 时为 `-letter`），并在使用 `--png` 时额外生成预览 `.png`。当某种格式超出其页数时，它会以退出码 1 结束。

## 三种格式

| 格式 | 页数 | 上面有什么 | 用途 |
|---|---|---|---|
| `poster`（默认） | 1 | 大号显示的名称、问题和简短导语、一列大数字、带编号标记的图形，然后每个部件配一行说明其作用 | 墙面张贴、封面页、初次浏览 |
| `drawing` | 1 | 带编号的制图标题栏、带标记的图形、零件列表、规格表、另一个姿态的小插图，然后是一排步骤，其中工作部件高亮 | 技术讲义 |
| `detailed` | 2 | 第 1 页：带标记和字母标注的局部放大标记的图形、问题、导语、数字、每个部件的说明行，以及图形下方的圆形特写。第 2 页：每个步骤作为一张大型高亮静帧，配两到三句话、原理说明和规格表 | 作业、活页夹、想透彻理解的人 |

三种格式都极简，黑白打印效果良好：细线分隔线、正文只用一种无衬线字体、标签只用等宽大写字母、黑色标记，以及白纸上浅色主题的图形。

## spec 文件

单页是示例旁边的一个模块 `sheet.mjs`，其默认导出说明页面在哪里、要捕获什么以及要说些什么。其中的每个数字和句子都必须来自图形的模型或图注，遵循与图形本身相同的真实性规则。

```js
export default {
  page: "raptor-engine-light.html",             // the built light page, relative to this file
  out: "raptor-engine",                         // output base name
  layers: ".rp-stage > svg.rp-back, .rp-stage > svg.rp-front", // the SVG layers to freeze, back to front
  rasterSelector: ".rp-stage",                  // the box that WebGL shots are cropped from
  strip: [".rp-deckglow"],                      // elements to drop from every still
  reduced: true,                                // emulate reduced motion (calm, no tour); false to catch animation
  views: {                                      // poses, captured in this order, each after its actions
    rest: {},
    apart: { actions: [["key", " "], ["wait", 2500]], reset: [["key", " "], ["wait", 2500]] },
    firing: { actions: [["key", "i"], ["wait", 3500]], raster: { region: [250, 150, 432, 530] } },
  },
  name, title, number, tagline, question, lead, quote,
  numbers: [["230", "tf", "thrust at sea level"]],
  spec: [["Chamber", "300 bar"]],
  why: { title: "Why full flow?", text: "…" },
  parts: [{ id: "otp", name: "Oxygen turbopump", say: "…", select: '.it[data-piece="otp"]', at: [x, y] }],
  main: { view: "apart", crop: [x, y, w, h], layers: [1], hide: ["stand"] },
  inset: { label: "Assembled", view: "rest", crop: [x, y, w, h] },
  steps: [{ view: "apart", title: "…", text: "…", focus: ["otp", "ftp"] }],
  details: [{ title: "…", text: "…", around: ["otp"], focus: ["otp"] }],
};
```

- **Actions（动作）**是 `drive.mjs` 的动作。`["slow", 0.03]` 后接 `["until", js]` 可以精确捕捉动画中的某一刻（街机中滑道里的硬币）；`reset` 在下一个视图之前把页面恢复原状。
- **Parts（部件）**是针对实时 SVG 的 CSS 选择器，因此任何图形都适用：Raptor 的组件是 `.it[data-piece]` 组，街机的组件则是来自其记录器名称的 `[data-name^="mech"]` 前缀。没有 `name` 的部件不会被列出或加标记，但步骤仍可以高亮它（`coin`）或隐藏它（`stand`）。标记位于部件最大形状的中心；当该位置落在空白处时，用 `at`（viewBox 单位）指定。彼此拥挤的标记会散开，并画一条细线连回其指向点。
- **Focus（聚焦）**会高亮列出的部件（黑线），并把其他一切——无论是否标注——变灰。**Hide（隐藏）**会把某个部件从该静帧中移除：隐藏挡在特写前面的东西（街机中挡在机构前的投币门）。
- **Crops（裁剪）**以图形的 viewBox 单位表示。不指定时，主视图会裁剪到其绘制内容；步骤和特写围绕其焦点或 `around` 部件裁剪，宽度绝不低于主裁剪宽度的 42%。
- **Rasters（栅格图）**仅用于 WebGL。用要拍摄的 viewBox `region` 把视图标记为 `raster`；羽流会作为 2× PNG 打印在矢量页面内。
- **Text（文本）**必须放得下：步骤标题不超过五个词，每个部件一行，每个步骤两到三句话。当某种格式溢出到另一页时，脚本会失败。

## 检查

1. 先构建浅色页面（`node build.mjs --light`）。
2. 用 `--format all --png` 运行，并逐张查看 PNG。留意落在空白处的标记、显示错误部件的特写、被其他部件遮挡的高亮部件，以及页脚被截断的文字。
3. 把 PDF 或 HTML 放大到 4× 查看（在 `<name>.html?print` 上用 `drive.mjs` 的 `["shot", out, ".ps", 4, [x, y, w, h]]`）：线条必须是清晰锐利的矢量，高亮部件在步骤静帧的尺寸下必须醒目。
4. 如果可以，打印一页。浅灰色的尺寸标注和细线在办公室激光打印机上必须仍然清晰可读。

## 图形上的 PDF 链接

`kit/pdf-button.mjs` 导出了 `pdfButton(href)`：一个位于卡片右上角、带图标的小“PDF”链接，它自带 CSS，因此没有它的页面不会改变。把它放在 plate 主体内的最前面，并且仅当文件存在时才放置（`examples/push-button/build.mjs`）。顺序：先构建浅色页面，再打印，然后重新构建使按钮出现。

## 更长的 detailed 单页

`detailed` 生成 2–4 页，由 spec 决定：

1. 概览（始终有）：带标记的图形、数字、每个部件一行说明、圆形特写（`details`）。
2. 工作原理：每页六个步骤，`why` 占最后一个位置；更多步骤会流到另一页。
3. 组件（当 spec 含有 `assemblies` 时）：每页最多四个，每个 `{ title, text, parts: [ids] }` 绘制为一张大型高亮特写，带有自己的标记和部件编号。对于有十个以上部件的图形，分成三到四组。
4. 规格表放在最后一页收尾。

`maxPages`（2–4，默认 4）限制页数：首先舍弃组件页，而步骤太多超出上限则是错误。`examples/raptor-engine/sheet.mjs`（3 页）是参考范例；`push-button` 和 `arcade-cabinet` 保持为 2 页。
