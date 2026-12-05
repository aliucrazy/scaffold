# 脚手架规范中枢

本仓库沉淀「脚手架 + 拦截机制」的规范：新项目起手自带日志、模块划分、目录结构、样式/脚本抽取方案与闸门拦截，团队只写业务逻辑。**文档只做索引，规则落在拦截器和 demo 里。**

## 四端模板索引

| 端 | 模板仓库 | 技术栈 |
|---|---|---|
| 服务端 | [flask-server-template](https://github.com/aliucrazy/flask-server-template) | Flask |
| Web 前端 | [vue3-web-template](https://github.com/aliucrazy/vue3-web-template) | Vue 3 |
| 微信小程序 | [taro-miniapp-template](https://github.com/aliucrazy/taro-miniapp-template) | Taro 4 + React 18 + SCSS |
| 小红书离线 H5 | [redapp-h5-template](https://github.com/aliucrazy/redapp-h5-template) | 纯 JS ES2017（Chrome 61 基线，zip ≤10MiB） |

四个模板均为私有仓库、template 标记，新项目从对应模板起手。

## 核心原则

- **每端独立模板仓库**（非 monorepo）。
- **新项目默认技术栈**：服务端 Flask；Web 前端 Vue 3；微信小程序 Taro 4 + React 18 + SCSS；小红书离线 H5 单独一套。
- **骨架自带五件事**：分层、日志、请求/错误封装、闸门（拦截器）、OpenSpec 变更记录；demo 统一为极简「待办事项」示例，不绑真实业务。
- **拦截双层**：本地 pre-commit 即时拦 + GitHub Actions CI 远端兜底（CI 报告）。GitHub Free 私有仓库不支持分支保护，因此合并不靠分支保护硬禁，靠本地拦截 + CI 报告。
- **文档只做索引**：规范的单权威位置是模板仓库里的配置与脚本，README/本文档都只做索引。

## 本仓库目录导航

- [docs/format-standard.md](docs/format-standard.md) — 统一代码格式标准：Python ruff / 前端 prettier 参数、执行方式、不可拆长行处置、版本钉死、变更流程
- [docs/gates.md](docs/gates.md) — 提交拦截与 CI 闸门规范：拦截模型、四端闸门清单、发布门禁即代码、首次克隆接线
- [docs/template-map.md](docs/template-map.md) — 四端模板能力对照表（分层 / 日志 / 封装 / 闸门 / OpenSpec / 格式标准）
- [docs/project-record.md](docs/project-record.md) — 现有项目回填与反哺模板的记录、二期遗留、测试仓库清理
- [specs/](specs/) — 可复用任务 spec 范式：四端格式闸门、项目回填、反哺，复制后按目标仓库改占位
