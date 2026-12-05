# 任务范式：小程序格式闸门（Taro / prettier）

> 适用场景：给 Taro 小程序项目或模板补统一格式标准的 prettier 闸门——只做格式闸门，不换栈、不改业务。
> 使用方式：复制本文件，把「目标仓库」等占位改成实际仓库名与路径，先按现状核对再执行。

## 背景标准（owner 拍板，不可改）

- 前端四端统一 prettier，参数固定：**semi=false / singleQuote=true / printWidth=100**（标准源：vue3-web-template 的 .prettierrc.json，照抄）。
- eslint 只查语义、格式全交给 prettier。
- pre-commit/CI 强制 `prettier --check`。

## 任务内容

1. **核实现状**：package.json（eslint 版本）、.eslintrc.js、.husky 现有 hook 形式、CI 现有步骤。
2. **加 prettier**：devDependencies 加 prettier 3.5.3 + eslint-config-prettier（与仓库 eslint 主版本兼容的版本）；新建 .prettierrc.json 照抄标准源；.eslintrc.js 最后挂 eslint-config-prettier 关掉格式类规则；加 .prettierignore（node_modules/dist/构建产物等）。
3. **scripts**：package.json 加 `format`（prettier --write .）与 `format:check`（prettier --check .），按仓库脚本命名风格适配。
4. **本地拦截**：把 prettier --write 接入现有 .husky 的 staged 机制（lint-staged 或现 hook 形式，保持机制一致，不新造）。
5. **CI**：加一步 prettier --check（npm ci 之后）。
6. **存量一次性格式化**：prettier --write 全量（TS/SCSS/JSON，按 ignore 排除产物）；跑现有 type-check/build 脚本证明无行为变化（贴摘要）。
7. commit + push origin main + CI 绿，worker_done 汇报：改动清单、CI 链接、实测输出摘要。

## 禁止

- 不擅自改 prettier 参数。
- eslint 语义规则不动（只挂 config-prettier 关格式冲突）。
- 不动业务代码语义。
- 不碰其它模板仓库。
- 不 merge、不开 PR（直接 main）。
