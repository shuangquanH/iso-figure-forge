# React 与 Next.js

## 一个图形的文件布局
```
components/iso/                 the kit: iso-kit.ts, iso.css, react/draw.tsx, react/live.tsx
components/figures/rig/
  model.ts       pure model: true numbers, springs, readout text (no DOM)
  view.ts        world layout constants, the projection P (fitProjection), helpers like at(point)
  geometry.ts    every static path, computed once at module load
  frame.ts       paths for the parts that change shape: frameOf(state) -> { glass, coils, needle, ... }
  art.tsx        server component: static parts as JSX constants, passed to the live component
  live.tsx       "use client": refs, loop, pointer and keyboard, aria, writes the readout
  rig.css        scoped tokens and styles (e.g. .rig { … })
  figure.tsx     <Plate fig title hint readout keys caption><RigArt /></Plate>
```
`examples/test-rig/` 遵循这一布局。它使用 `rig.ts`、`view.ts`、`geometry.ts`、`pose.ts`、`art.tsx`、`live.tsx` 和 `figure.tsx`。

## 服务端/客户端的划分
- 几何代码是纯 TypeScript，因此它在服务端运行，客户端接收的是现成的路径字符串。除非某个运动部件需要每帧重建，否则不会向客户端发送几何代码。需要时，`frame.ts` 会被 `live.tsx` 导入并发送到客户端。
- `art.tsx` 把静态部件构建为 JSX（`<Solid paths={BASE_ART.slab} tone="mid" />` 等），并作为元素 props（如 `base`、`rail`、`carriage` 和 `dial`）传给 `"use client"` 的实时组件。实时组件按绘制顺序（painter's order）放置它们，并把会移动的部件包在 `<g ref>` 里。
- 只有实时组件和 `kit/react/live.tsx` 是客户端代码。`draw.tsx` 对服务端是安全的。

## 大页面上的 key 警告陷阱
在大页面上，服务端负载很大，React 会把某些元素 props 作为延迟（lazy）块流式传输。客户端在兄弟节点中渲染 `{props.dial}`。它无法把一个 lazy 标记为已检查 key，因此一旦该 lazy 解析为一个没有 key 的元素，React 就会记录 "Each child in a list should have a unique key"，指向你的实时组件或 `IsoFigure`。同一个图形在小测试页面上不会记录任何内容，因此一次只检查一个图形会漏掉它。

有两个修复方法，你应该从一开始就两者都做：

1. **给每个元素 prop 的根元素一个稳定的 key：** `const DIAL = (<g key="dial">…</g>)`，对于 fragment 则用 `<React.Fragment key="sled">`。给单个元素加 key 没有任何代价。
2. **让 `"use client"` 组件远离服务端构建的图稿。** 服务端树中的每一个客户端组件元素都会变成 lazy 引用，从而使其所有祖先也变成 lazy。如果图稿的某些部分需要交互（例如悬停高亮），就把它们做成普通的 `<g data-part="…">`，并在实时组件中通过事件委托来处理事件。

任何用 `.map` 构建的数组都照常需要 key。

## 样式
- 只导入一次 `iso.css`，全局导入或在图形中导入。在一个包裹元素（或 `<body>`）上设置 `className="iso"` 以获得 tokens，浅色主题再加上 `data-theme="light"`。
- 把每个图形的 tokens 限定在图形的类里（`.rig { --rig-glass-top: … }`），只有当卡片需要时才在 `.iso-plate` 内覆盖 kit 的 tokens。
- 不要把图形 tokens 放在 `:root` 上。

## 读数（Readout）
`useReadout()` 会从它的 `anchor` 找到最近的 `.iso-plate [data-readout]`，而 `say(text)` 无需重新渲染就能写入它。在服务端渲染静止状态的文本，使其在水合（hydration）之前就是正确的。

## Hydration（水合）
在服务端和客户端的首次渲染中都渲染静止姿态；只在 effects 中启动运动。渲染时不要读取 `window`。`asksForStillness()` 是安全的，因为它只在 effects 和循环中被调用。
