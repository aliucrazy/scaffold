# 任务范式：H5 格式闸门（小红书离线 H5 / prettier）

> 适用场景：给小红书离线 H5 小工具项目或模板补统一格式标准的 prettier 闸门——只加格式闸门，不动打包/容器约定。
> 使用方式：复制本文件，把「目标仓库」等占位改成实际仓库名与路径，先按现状核对再执行。

## 背景标准（owner 拍板，不可改）

- 前端四端统一 prettier，参数固定：**semi=false / singleQuote=true / printWidth=100**（标准源：vue3-web-template 的 .prettierrc.json，照抄）。
- pre-commit/CI 强制 `prettier --check`。

## 任务内容

1. **核实现状**：package.json 依赖与 scripts、.pre-commit-config.yaml 现有 hook、CI 现有步骤、源码目录结构与构建产物位置（用于 .prettierignore）。
2. **加 prettier**：devDependencies 加 prettier 3.5.3；新建 .prettierrc.json 照抄标准源；加 .prettierignore（构建产物/zip 输出等）。
3. **scripts**：package.json 加 `format`（prettier --write .）与 `format:check`（prettier --check .），命名风格适配本仓库。
4. **本地拦截**：.pre-commit-config.yaml 接入 prettier hook（pre-commit 官方 prettier 镜像写法，与现有 config 风格一致），改完 pre-commit run --all-files 全绿。
5. **CI**：加 prettier --check 步骤。
6. **存量一次性格式化**：prettier --write 全量（JS/CSS/HTML/JSON/MD）；跑现有检查/构建脚本证明无行为变化（贴摘要）。
7. commit + push origin main + CI 绿，worker_done 汇报：改动清单、CI 链接、实测输出摘要。

## 禁止

- 不擅自改 prettier 参数。
- 不动 minitool 打包规范与容器约定。
- 不动业务代码语义。
- 不碰其它模板仓库。
- 不 merge、不开 PR（直接 main）。
