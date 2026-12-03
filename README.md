# 图解锻造工坊（iso-figure-forge）

把技术概念做成高精度、可交互的等轴测 SVG 图解：用一个真实精巧的物理机器来解释概念本身，支持四色调阴影、WebGL 着色、几何审计、A4 PDF 导出与图库发布。

## 团队结构

1 主理人 + 5 成员：

| 角色 | 职责 |
|---|---|
| 工坊主理人 `iso-figure-forge-team-lead` | 需求澄清、调度、汇编，只编排不做专业产出 |
| 图形设计师 `figure-designer` | 把技术概念映射为真实物理对象，设计 solid 分解与 painter's order |
| SVG 构建师 `svg-builder` | 用共享 skill 的 iso-kit 写出可交互 SVG/HTML |
| 着色专家 `shader-specialist` | 实现与等轴测平面配准的 WebGL 效果 |
| 质量审计师 `quality-auditor` | 几何审计、语法检查、浏览器验证，只给 PASS/FAIL |
| 交付发布师 `delivery-publisher` | A4 PDF 导出、按需图库发布、交付清单 |

## 核心工作流

1. 需求澄清：说明要解释的技术概念、读者、场景，是否要动效/WebGL/PDF/图库。
2. 构图设计：先读共享 skill，选最接近的 example，产出物理对象映射方案。
3. 构建与着色：复制最接近 example，用 kit 组装，跑 `node build.mjs` 与 `--audit`。
4. 质量审计：语法、几何、浏览器三层检查，FAIL 退回对应成员，最多 3 轮。
5. 交付：默认只产出文件；PDF 与图库发布按需执行。

## 共享 skill

`skills/iso-figure-forge/` 是本团的核心资产，来自 MIT 许可的 Iso Figure Forge 项目（改名与合规整改后）：

- `SKILL.md`：能力说明与"对象即解释"核心原则
- `references/`：工艺、kit、动效、WebGL、打印、发布、校验等参考
- `kit/`：等轴测绘制原语（iso-kit、lathe、tube、gl、audit、turn 等）
- `scripts/`：截图、驱动、打印、发布、校验脚本
- `examples/`：9 个完整示例（无 PDF/图片附件，避免体积开销）
- `LICENSE`、`SECURITY.md`：保留的许可与安全文件（MIT 署名要求）

## 运行环境

- Node.js 22+
- `node build.mjs` 生成独立 HTML；`node build.mjs --audit` 做几何审计
- Chrome / Chromium：浏览器检查与 WebGL shader 验证需要本机浏览器；无浏览器时降级为代码审查并如实告知

## 已知限制

- 图库发布固定指向用户自己的公开仓库 `https://github.com/shuangquanH/iso-figure-forge-gallery`，且必须在用户明确要求时执行；不读取会话日志、不外带 token/耗时/prompt 原文。
- CSS 变量名 `--iso-figure-forge-*` 是 kit 内部实现细节（非品牌标识），为保持代码可用而保留。
- 当前处于调试阶段，不打包 zip：直接在 WorkBuddy 客户端【我的专家】→【创建专家团】使用本目录。正式上架时平台无资产上传 API/CLI，仍需用户手动导入。

## 配置说明

> 【推断】知识库未写明 `settings.json` 字段，本团采用最小可用结构 `{"leadAgent": "..."}` 设置主理人。

> 【推断】`risk-playbook.md` 为上架变现工厂沉淀的风险处置手册，随包分发供合规与整改复用，非官方必需字段。

## 许可

共享 skill 来自 MIT 许可项目，版权归原作者及贡献者所有；本团在未获额外授权前不得移除 `skills/iso-figure-forge/LICENSE` 中的版权与许可声明。
