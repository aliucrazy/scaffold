# 统一代码格式标准

2026-12-05 owner 拍板。适用范围：4 个模板仓库，以及现有项目回填/重调时对齐。

## 总则

- **标准源头只在模板**：项目 config 一律原样复制，项目级不许改参数；要调风格只改模板再机械下发。
- **执行靠闸门不靠自觉**：每端 pre-commit + CI 加 format --check，格式化不过即拦/红。

## Python（服务端）：ruff

标准源：flask-server-template `pyproject.toml` 现行值。一套参数固定：

- line-length = 100
- 双引号
- select = E, F, W, I, UP, B

闸门：pre-commit 的 ruff hook（lint + format 两个）+ CI `ruff check` + `ruff format --check`。

## 前端四端（vue / taro / h5 + 现有项目）：prettier

标准源：vue3-web-template `.prettierrc.json` 现行值。一套参数固定：

- semi: false
- singleQuote: true
- printWidth: 100

eslint 只查语义：格式类规则全部关闭交给 prettier（挂 eslint-config-prettier / @vue/eslint-config-prettier）。

闸门：pre-commit/lint-staged 对 staged 文件跑 prettier --write + CI `prettier --check`。

## 不可拆长行的处置模式（E501 等）

真实代码优先手工包；确实不可拆的长行按行的归属处置：

| 行归属 | 处置 | 实例（glomio_studio 重调） |
|---|---|---|
| 纯数据文件 | per-file-ignores 豁免 + 注释写明原因 | 18 个数据文件 |
| 零星个别行 | noqa | 6 处 |
| 真实代码 | 手工包 | 10 处手工包 + SQL 串内换行 |

## 版本钉死策略

- prettier：钉死 3.5.x（模板接入统一 3.5.3），不擅自换版本。
- ruff：沿用模板现有 pinned 方式，不换版本策略。

## 参数变更流程

1. 只改模板仓库里的 config（标准源）。
2. 需要时机械下发：各项目原样复制。
3. 项目内禁止就地调参。
