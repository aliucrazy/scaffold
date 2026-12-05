# 提交拦截与 CI 闸门规范

## 拦截模型

统一拦截链（四端一致）：**格式卫生 → lint → 架构规则 → 类型检查 → 测试 → 构建**。

- 本地 pre-commit：提交时即时拦（husky v9 / pre-commit，只拦 staged 文件）。
- GitHub Actions CI：远端兜底，与本地同一套检查，结果以 CI 报告呈现。
- 分支保护：GitHub Free 私有仓库不支持，因此合并不靠分支保护硬禁，靠本地拦截 + CI 报告。

## 四端闸门清单

### flask-server-template（服务端）

- ruff lint + ruff format --check
- import-linter 分层契约
- 单测

### vue3-web-template（Web）

- eslint（只查语义）+ prettier --check
- type-check（vue-tsc）
- UI 契约测试（check:ui-contracts，挂进 build）
- build
- routes-baseline（发布门禁即代码，见下）

### taro-miniapp-template（微信小程序）

- prettier --check
- typecheck
- lint（eslint）
- lint:style（stylelint）
- 单测
- build preflight

### redapp-h5-template（小红书离线 H5）

- pre-commit 全 hook 通过（7/7）
- prettier --check
- 打包审计（audit_package：禁 http/fetch/localStorage/内联脚本/on*）
- 构建 + 体积门禁（zip ≤10MiB，目标 <2MiB）

## 发布门禁即代码

迁移/cutover 场景的通用模式，防漏路由、防旧实现残留：

- 后端：路由清单基线比对 + 零遗留运行时扫描。glomio_studio 实例：check_cutover.py 实测 107/107 路由覆盖、0 残留。
- 前端：check-routes-baseline 模式——从 router 提取路由清单与基线比对，缺失 = FAIL、新增 = WARN（提示先改基线），`--update` 更新基线；挂进 CI 或 build 前置。

## 首次克隆后必装 hook

- **husky 项目（vue/taro）**：husky v9 把 core.hooksPath 指向 `.husky/_`，不往 .git/hooks 复制文件；接线依赖 `npm install` 跑 prepare。**新 clone 用 --ignore-scripts 或换包管理器会永久断线**（swim_mini_app 曾因此断线数月）。模板必须修此坑：README 强制首次 `npm install`，CI 用 `npm ci`。
- **pre-commit 项目（flask/h5）**：首次克隆后执行 `pre-commit install`。
- 模板 README/AGENTS 必须写明首次安装姿势，新 clone 后按说明装 hook。
