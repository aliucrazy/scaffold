# 任务范式：前端格式闸门（Vue 3 / prettier）

> 适用场景：给 Vue 3 项目或模板补统一格式标准的 prettier 闸门——只做格式闸门，不换栈、不改业务。
> 使用方式：复制本文件，把「目标仓库」等占位改成实际仓库名与路径，先按现状核对再执行。

## 背景标准（owner 拍板，不可改）

- 前端四端统一 prettier，参数固定：**semi=false / singleQuote=true / printWidth=100**（标准源：vue3-web-template 的 .prettierrc.json，照抄）。
- eslint 只查语义：格式类规则全部关闭交给 prettier。
- pre-commit/CI 强制 `prettier --check`；项目里不许改参数。

## 任务内容

1. **核实现状**：eslint 配置是否已启用 prettier（如 @vue/eslint-config-prettier）；本地拦截机制（husky/lint-staged）现状；CI 现有步骤。
2. **eslint ↔ prettier 接顺**：确保 eslint 格式类规则全部关闭/交给 prettier，eslint 只报语义问题。
3. **CI 加格式闸门**：加一步 `prettier --check`；package.json 加 `format:check` script（`prettier --check .`），`format` 保持 `prettier --write`；加 .prettierignore 排除 node_modules/dist 等。
4. **本地拦截**：按现有 husky/lint-staged 机制把 prettier 接进 staged 文件（若无 husky 则按模板现有拦截的最小形式补，别引入冲突机制）。
5. **存量一次性格式化**：`prettier --write` 全量跑一遍，git diff 只允许格式类改动；跑 type-check + build + 现有检查全绿证明无行为变化。
6. commit + push origin main + CI 绿，worker_done 汇报：改动文件清单、CI 链接、prettier --check 实测输出摘要。

## 禁止

- 不改 .prettierrc.json 参数。
- 不换 prettier 版本（保持 3.5.x）。
- 不动业务代码语义。
- 不碰其它模板仓库。
- 不 merge、不开 PR（直接 main）。
