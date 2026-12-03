# 安全

## 范围

Iso Figure Forge 由一组说明、一个绘图工具包和本地 Node 脚本构成。启动 Chrome 的脚本（`capture.mjs`、`drive.mjs`、`lines.mjs`、`turn-check.mjs`）会用一次性配置文件和 `--allow-file-access-from-files` 以无头模式运行它，而 `drive.mjs` 会在页面中执行你传给它的 JavaScript。只把它们指向你信任的页面。

安全问题指本仓库中任何可能让页面、提示词或文件在用户未要求的情况下运行代码、读取文件或访问网络的情况：可能出现在工具包、脚本、构建好的示例页面中，也可能出现在 `SKILL.md` 和 `references/` 中会引导 Claude 做出不安全行为的说明里。

## 支持的版本

仅支持 `main` 分支上的最新提交。

## 报告漏洞

请勿为安全问题公开提交 issue。请通过 GitHub 针对本仓库的[私密漏洞报告](https://github.com/wheresryan22/anatomy/security/advisories/new)功能私下报告。如果该链接不可用，请在 X 上给 [@wheresryan22](https://x.com/wheresryan22) 发私信请求私密沟通渠道，不要附带细节。

请包含你发现了什么、如何复现，以及它可能让他人做到什么。
