# 风险处置手册

此文件是专家团内置知识，随专家团包分发，不受本机知识库路径限制。每次合规审查前必须由主理人和合规审查员 Read；风险成功解决后由主理人追加新条目，不得重复记录同类方案。

## 条目格式

新增条目必须严格套用以下固定模板，七个字段缺一不可：

```
### <风险名称>
- 风险类别：【不可整改/致命】或【可整改】
- 触发条件：（什么样的项目/代码/文档会触发）
- 根因：（违反哪条规则，引用知识库文件名与行号）
- 解决步骤：（编号列出，可执行到文件与操作）
- 验证方法：（如何确认已解决，Grep/Read/运行命令）
- 适用范围：（哪些项目可复用，哪些不可）
- 首次解决记录：（日期 + 项目名）
```

## 已验证条目

### 精简阶段误删许可文件
- 风险类别：不可整改/致命（但可预防，属于流程缺陷）
- 触发条件：Phase 0.5 精简时删除了 `LICENSE`/`LICENSE*`/`COPYING*`/`NOTICE`/`AUTHORS`/`PATENTS`/`SECURITY.md` 或第三方包自带许可证
- 根因：MIT 许可证要求「The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software」（`LICENSE:12-13`）；公约 2.7.1 要求使用第三方代码遵守开源许可证（`developer-agreement.txt`）。删除许可文件后无合法再分发依据。
- 解决步骤：
  1. 从用户原始项目复制许可文件回 `output/<新名字>-work/`；
  2. 确保第三方包内自带许可证一并保留；
  3. 精简报告改为「许可文件保留清单」；
  4. 合规审查员复核确认。
- 验证方法：`find output/<新名字>-work -iname 'license*' -o -iname 'copying*' -o -iname 'notice*'` 有输出且数量与原始项目一致。
- 适用范围：所有含第三方开源代码的 A 类项目。
- 首次解决记录：2026-12-03，anatomy 项目实测。

### 占位符空壳资产
- 风险类别：不可整改/致命
- 触发条件：脚本中大量 `TODO` + `return None` / `return null`，或使用 `api.example.com` 等假地址
- 根因：公约 2.3.1 禁止以空壳、虚假功能、无实质内容的占位资产冒充可用服务（`developer-agreement.txt:23`）
- 解决步骤：此类不是「整改」而是「替换实现」——若用户能提供真实 API 与密钥（不得硬编码），由项目架构师重写脚本；否则终止流程，不可上架。
- 验证方法：Grep 搜索 `TODO|FIXME|example\.com|return None|return null`，命中数须为 0，且每个宣称能力有对应实现代码。
- 适用范围：所有 A 类项目。
- 首次解决记录：2026-12-03，agentkit-multimedia-shopping 项目实测（未能解决，判定终止）。

### 第三方品牌标识与品牌词（Anthropic / Linear / SpaceX Raptor 等）
- 风险类别：可整改
- 触发条件：代码或文档中出现第三方公司/产品商标，如 `Anthropic mark`、`hello, claude`、`Linear-style`、`SpaceX Raptor 2`，尤其当资产用于付费上架时，易被判为暗示官方背书或侵犯商标权。
- 根因：公约 2.2.4 / 2.2.1 禁止无授权使用第三方品牌与暗示官方背书；2.7.1 要求知识产权合规。技术兼容性如实说明允许，但示例文案、logo 绘制、标题不得使用他人商标。
- 解决步骤：
  1. Grep 全工作区（含 `.mjs`/`.md`/`.html`/`.json`）定位品牌词与行号；
  2. 描述性文案改为中性技术描述（如 `Anthropic mark` → `glowing prompt mark`，`Linear-style` → `clean`）；
  3. 若代码中有实际绘制品牌 logo 的图形路径，改为通用几何符号（菱形、圆点），保留周围 SVG 逻辑；
  4. 示例 HTML 若不重新构建会内嵌旧品牌词，必须用改后的 build.mjs 重新生成所有受影响的 HTML；
  5. 客观技术参数（压力、推力、混合比等）保留，它们不是品牌背书。
- 验证方法：`grep -rniE 'anthropic|hello, claude|linear-style|raptor 2|spacex raptor' --include='*.mjs' --include='*.md' --include='*.html' --include='*.json' .` 命中数为 0；受影响的 build.mjs 可正常运行。
- 适用范围：所有含第三方 logo 绘制或品牌词示例的 A 类项目。注意区分「技术兼容性如实说明」（允许）与「品牌背书」（禁止）。
- 首次解决记录：2026-12-03，anatomy 项目实测，复审通过。

### 会话日志读取与数据外带
- 风险类别：可整改
- 触发条件：脚本默认读取 `~/.claude/projects` 等本机会话日志，提取 prompt/token/耗时并推送到公开 GitHub PR、远端 API 或任何第三方。
- 根因：公约 2.8 数据合规要求告知数据用途与最小必要；未经明示同意读取本地会话内容并外带到公开平台违反该条。
- 解决步骤（采用「移除自动读取与外带」方案）：
  1. `session.mjs` 删除 `homedir()` 默认根目录，改为必须显式传目录；删除 `fromThisSession()` 自动读取当前会话的入口；
  2. `publish.mjs` 移除 `session.mjs` 引用，不再写入 `prompt`/`minutes`/`tokens` 到产物，PR body 改为固定文案；旧 flag 仅兼容吞值不存储；
  3. 同步修改 `references/publish.md`，删除 `--minutes`/`--tokens` 示例与「会话日志自动读取」说明，改为「本 skill 从不读取本地会话日志、从不发送耗时/token/对话内容」；
  4. 若 SKILL.md 有相关描述一并修正（注意与其他并行任务协调，避免同时 Edit）。
- 验证方法：`grep -rniE 'fromThisSession|CLAUDE_CODE_SESSION_ID|readFileSync.*\.claude|--minutes|--tokens 1\.2M' scripts/ references/ SKILL.md` 命中数为 0（`capture.mjs`/`drive.mjs` 中查找 Playwright 缓存的 `homedir()` 属正常行为，不算命中）；`node --check scripts/publish.mjs && node --check scripts/session.mjs` 通过；核心发布链路仍可用。
- 适用范围：所有附带统计/发布脚本的 A 类项目。若项目核心功能依赖会话数据，改用「显式同意 + 本地限定」方案（用户传 `--allow-session-data` 且 PR 前逐字段确认）。
- 首次解决记录：2026-12-03，anatomy 项目实测，复审通过。

### 环境版本表述不实
- 风险类别：可整改
- 触发条件：SKILL.md 声明的最低运行环境（Node 版本、浏览器依赖）低于实际需要。
- 根因：公约 2.3.2 / 2.5.1 要求如实说明使用条件，不得虚假宣传。
- 解决步骤：实测确认真实依赖版本，直接修正 SKILL.md 的 compatibility 字段（如 `Node.js 20.10+` → `Node.js 22+`），并补充隐含依赖说明（如 WebGL 检查需本地 Chrome/Chromium）。
- 验证方法：Read SKILL.md 的 compatibility 行，与代码中实际使用的 API/依赖比对；Grep 旧版本号零命中。
- 适用范围：所有 A 类项目的 SKILL.md 与环境相关文档。
- 首次解决记录：2026-12-03，anatomy 项目实测，复审通过。

### 精简后文档断链
- 风险类别：可整改
- 触发条件：Phase 0.5 删除 examples 下的 PDF/图片后，SKILL.md 或 references 仍引用这些已删文件。
- 根因：公约 2.3.1 要求资产可用、描述与实际一致；断链属于功能缺陷。
- 解决步骤：Grep 文档中所有 `.pdf`/`.webp`/`.png`/`.jpg` 引用，逐条判断是否指向已删文件；指向已删产物的改为引用对应 `build.mjs` 或 HTML，或删除该链接文字；命令输出路径（如 `--out shots/lines.png`）不是引用，保留。
- 验证方法：`grep -nE '\.pdf|\.webp|\.png|\.jpg' SKILL.md` 逐条人工确认无已删资产引用。
- 适用范围：所有经过 Phase 0.5 精简的 A 类项目。
- 首次解决记录：2026-12-03，anatomy 项目实测，复审通过。

### 发布目标指向第三方仓库
- 风险类别：可整改
- 触发条件：`publish.mjs` / `references/publish.md` / `SKILL.md` 中把发布目标写死为他人的 GitHub 仓库（如 `wheresryan22/anatomy-community`），付费资产运行时会把用户作品推到他人仓库，构成引流与数据外带。
- 根因：公约 2.5.2 禁止违规引流，2.8 要求数据用途明确；用户要求发布目标改为自己的仓库。
- 解决步骤：
  1. 把 skill 包内 `scripts/publish.mjs` 的 `upstream` 默认值、usage、错误信息、PR body、提示命令全部改为用户仓库；fetch/push URL 由 `upstream`/`target` 变量派生，不硬编码；
  2. 同步修改 `references/publish.md` 与 `SKILL.md` 的仓库引用；
  3. 迁移原仓库内容到用户仓库：完整复制（含 LICENSE），替换仓库地址与 CODEOWNERS；
  4. **保留贡献者署名**：`figures/<author>/` 目录名与 `figure.json` 的 `author` 字段中的原作者 ID 不得改，这是 MIT 署名与作品归属；
  5. **区分技术依赖**：`scripts/skill.mjs` 的 `REPO` 指向 kit 来源（原 skill 仓库），用于 fingerprint 校验，不是发布目标，不得盲目替换成用户仓库（用户仓库通常无 `kit/` 目录，会导致校验失败）；
  6. 提交并 push 到用户仓库，重新 clone 验证关键文件存在。
- 验证方法：`grep -rniE 'anatomy-community' scripts/publish.mjs references/publish.md SKILL.md` 零命中；`node --check scripts/publish.mjs` 通过；远端 `git ls-remote` HEAD 更新，重新 clone 后 `LICENSE`、`scripts/validate.mjs`、`figures/` 存在。
- 适用范围：所有带第三方发布/同步脚本的 A 类项目。
- 首次解决记录：2026-12-03，anatomy 项目实测，复审通过。


### 改名导致绘图几何回归（文本长度敏感）
- 风险类别：可整改
- 触发条件：批量改名把插画/图中显示的文字替换成更长的字符串（如 `ANATOMY`→`ISO FIGURE FORGE`），改变了绘制边界
- 根因：文本长度变化会影响 SVG 的路径/包围盒记录，导致 audit 的 stand-in shapes 检查失败；这不是品牌问题而是功能回归
- 解决步骤：1) 改名后对所有含显示文本的示例跑 `node build.mjs --audit`；2) 对比原项目同命令结果确认是否引入回归；3) 将显示文字改为短等价词（如 `FORGE`）使其长度 ≤ 原名；4) 同步修改生成产物与源脚本；5) 重跑 audit 直到 passed
- 验证方法：`node examples/<name>/build.mjs --audit` 输出 `stand-in shapes: 0` 且 `audit passed`
- 适用范围：所有含图上文字的绘图/插画类 A 类项目；纯代码标识符改名无此风险
- 首次解决记录：2026-12-03，anatomy→iso-figure-forge 改名实测，arcade-cabinet 修复后复审通过

## 写入规则

- 只由主理人在风险成功解决并复审通过后追加。
- 每条必须含完整 7 个字段（风险类别、触发条件、根因、解决步骤、验证方法、适用范围、首次解决记录）。
- 禁止写入未验证方案。
- 禁止删除已有条目。
