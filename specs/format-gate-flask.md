# 任务范式：后端格式闸门（Python / ruff）

> 适用场景：给 Python 项目或模板补统一格式标准的 ruff 闸门——只做格式闸门，不换栈、不改业务。
> 使用方式：复制本文件，把「目标仓库」等占位改成实际仓库名与路径，先按现状核对再执行。

## 背景标准（owner 拍板，不可改）

- Python 全线 ruff，参数固定：**line-length=100 / 双引号 / select E,F,W,I,UP,B**。
- 标准源：flask-server-template 的 pyproject.toml 现行值；项目 config 原样复制，项目级不许改参数。
- pre-commit + CI 强制 `ruff format --check`，格式化不过即拦/红。

## 任务内容

1. **核实现状**：.pre-commit-config.yaml 里 ruff 是否已有 lint + format 两个 hook；CI 是否已有 `ruff format --check` 步骤。
2. **补缺**：缺哪个补哪个——pre-commit 补 ruff format hook（改完 run --all-files 全绿）；CI 补 `ruff format --check`（与 ruff check 同 job，用 CI 的 python）。
3. **存量一次性格式化**：若 `ruff format --check` 有存量未格式化文件，`ruff format` 全量跑一遍（纯格式）；`ruff check` 存量必须保持全绿；format 后如 check 出现新报错，只修格式引入的最小问题并记录。
4. **本地实测**：pre-commit run --all-files 全绿 + 单测按目标仓库 README 姿势跑通（贴摘要）。
5. commit + push origin main + CI 绿，worker_done 汇报：改动清单、CI 链接、实测输出摘要。

## 存量报错决策规则（回填已有项目时用）

先 `ruff check` 统计存量报错量：**<200 条直接修干净；200~500 条自动 fix + 人工修剩余；>500 条或修复面侵入业务，降级为「仅新代码检查」（最小规则集 E/F + noqa 基线文件），并在 AGENTS.md 记 TODO**。无论哪种，最终 pre-commit run --all-files 必须全绿。

## 禁止

- 不改 ruff 参数（行宽/引号/规则集都是标准，一律不动）。
- 不换 ruff 版本策略（沿用现有 pinned 方式）。
- 不动业务代码语义。
- 不碰其它模板仓库。
- 不 merge、不开 PR（直接 main）。
