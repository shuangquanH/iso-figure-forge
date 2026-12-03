# 将图形发布到图形画廊

图形画廊就是仓库 `shuangquanH/iso-figure-forge-gallery`。人们在那里分享纯 HTML 图形：一个构建脚本，像本 skill 的示例那样，把独立页面写到自身旁边，可以是任意主题。React 和 Next.js 图形无法提交。

仅在用户要求分享或发布图形时才发布。未经他们明确同意，绝不发送任何东西。

## 步骤

1. **检查图形已完成。** 它的页面已构建且为最新，线条检查通过，若含管道、线缆或圆形零件则 `--audit` 通过，并且开启减少动效时保持单一静止姿态。画廊也会检查所有这些。
2. **向用户索取只有他们才能提供的信息：**
   - 他们的 GitHub 用户名（作者）；`gh api user --jq .login` 可显示 GitHub CLI 当前登录的用户；
   - 标题（最多 80 个字符）和一个简短的 kebab-case id；
   - 许可证：MIT（默认）或 CC-BY-4.0；
   - 确认这是他们自己的作品，并愿意分享。
   - 图形的简短描述（最多 600 个字符），由你撰写或粘贴。本 skill 绝不读取你的对话历史来填充此项。
3. **获得画廊的本地克隆，** 如果他们还没有：`gh repo clone shuangquanH/iso-figure-forge-gallery -- --single-branch`（只有 `main`：预览分支保存了所有图片，会变得很大）。克隆主仓库即可：如有需要，提交步骤会为他们创建一个 fork。
4. **展示计划，** 但不做任何操作：
   ```sh
   node <skill>/scripts/publish.mjs <figure folder> --into <clone> --id <kebab-id> \
     --title "..." --author <github user> --prompt "..." \
     [--agent "Claude Code"|OpenCode|Codex|Antigravity|Other] --model "..." \
     [--license MIT|CC-BY-4.0] \
     [--tags a,b] [--audit] [--pages a.html,b.html] --submit --dry-run
   ```
   为你正在运行的智能体传入 `--agent`，为你的模型传入 `--model`（画廊要求填写，如 `claude-opus-5-5` 或 `gpt-5-codex`）。**本 skill 绝不读取你的本地会话日志，也绝不向画廊发送计时、token 计数或对话提示。** 这些字段不会被收集或传输；完全不要填写。把计划读给用户听：它说明了 fork（如有）、分支、它添加的文件夹，以及拉取请求发往何处。
5. **仅在用户说是之后，** 运行同一命令，把 `--dry-run` 换成 `--yes`。它只把图形源码复制到 `figures/<author>/<id>/src/`，将其 kit 导入指向克隆中的 `.skill/` 链接，记录 kit 指纹，检查构建，把预览保存到 `shots/<author>-<id>/preview.png`，然后只提交该文件夹、推送，并打开拉取请求。把打印出的链接给用户。
   - 如果它提示某个文件超出了图形文件夹和 skill 的范围，把该文件所需的内容复制进图形文件夹，重新构建，再发布一次。
   - 如果它无法判断哪些页面属于该图形，传入 `--pages`。
   - 若要稍后发送更新版本，用 `--force` 再运行一次；它会更新同一个拉取请求。
6. **不带 `--submit`** 时，脚本在准备好文件夹后停止，改为打印 git 和 `gh` 命令；如果用户更想自己发送，就用这种方式。

没有终端的人也可以通过画廊的 **Submit a figure** issue 表单提交，附上一个存有图形源码的 GitHub Gist 链接。

## 画廊会拒绝的内容

- 网络调用或外部地址；
- `eval` 或 `new Function`；
- 框架、cookie，或触碰图形周围的页面；
- 除 skill、图形自身文件以及 `node:fs`、`node:path`、`node:url`、`node:crypto` 或 `node:process` 之外的构建导入；
- 读取环境变量；
- `src/` 下除源码文本以外的文件，或提交已构建的页面；
- 构建时写出页面以外的任何内容，或两次运行之间结果不一致；
- 开启减少动效时仍持续运动的图形。

如果用户打算分享图形，就从一开始就按这样的方式编写。
