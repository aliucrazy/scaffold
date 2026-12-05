# 四端模板能力对照表

来源：模板设计基线为方案 v1.1（owner 确认）；「已落地/已内置」标注以 glomio_studio 评估报告的反哺判断与落地记录为准。

## 对照表

| 维度 | flask-server-template | vue3-web-template | taro-miniapp-template | redapp-h5-template |
|---|---|---|---|---|
| 技术栈 | Flask 3.1 + SQLAlchemy 2 + PyMySQL + gunicorn + APScheduler + pytest | Vue 3 + Vite + TS + Pinia + vue-router + Element Plus + axios + vue-i18n | Taro 4 + React 18 + TS + SCSS + jest | 纯 JS ES2017（IIFE）+ Chrome 61 基线 + Python 构建审计 + redapp CLI |
| 分层 | routes→services→repositories→models 单向依赖 + base/errors/db/constants/middleware/utils；migrations 有序 SQL、禁 create_all | api 按域 / components / composables / stores / views 等目录规范 | pages/packages → hooks → service/api → model/base；transport 是 Taro.request 唯一出口 | src/ 唯一进包（design/docs/scripts 不打包）；页面/公共 util 分层；每文件一个 IIFE |
| 日志 | dictConfig → stdout 结构化 JSON（白名单字段）+ request_id 前缀；请求不记 body；SQL 慢查询 >1s 告警 | —（前端无服务端日志层） | 五级 logger：缓冲 500 条 + 1s 防抖落盘 + error/audit 5s 批量上报 + 敏感信息双重脱敏 | — |
| 封装 | @handle_exceptions 唯一边界 + BusinessError 六子类 + ErrorCode 枚举 + 统一响应信封；单 Config 类 + 全环境变量 + 启动期安全检查（生产禁 mock 认证、SECRET_KEY 缺省拒绝启动）+ .env 不入库 | 单 axios 实例 + {code,msg,data} 信封（200 放行/401 登出）+ api 按域全类型化；design-system.css 唯一入口 + 两层 token + Element Plus 桥接；登录弹窗 + 守卫 + v-auth + 登录回跳净化 | taroClient（traceId/重试/耗时打点）；eslint 全局禁 Taro.request；styles 是 token 唯一来源 | storage 单点封装（key 版本前缀）；容器桥三层防护（能力检测 → buildVersion 门槛 → try/catch 降级） |
| 闸门 | pre-commit（文件卫生 5 项 + ruff lint/format）+ import-linter 分层契约 + 单测（pytest）+ CI | husky + lint-staged + eslint（只查语义）+ stylelint + prettier --check + vue-tsc + UI 契约测试挂进 build + routes-baseline + CI | husky 9（修接线坑）+ lint-staged + prettier --check + typecheck + eslint + lint:style + 单测（jest）+ build preflight + 业务向 audit 泛化 + CI | pre-commit 全 hook（7/7）+ prettier --check + 打包审计（禁 http/fetch/localStorage/内联脚本/on*）+ 构建与体积门禁（zip ≤10MiB）+ CI |
| OpenSpec | 四端一致：新项目初建默认带 openspec/ 骨架（中文工件、SHALL/MUST 等结构性关键词保留英文）+ AGENTS.md「项目变更记录」节 + 项目内 skill；新增需求/跨模块/接口或数据模型变更先写 proposal → design → tasks → specs 四件套再实现，例行小修复不强制，一个功能一个 change | — | — | — |
| 格式标准 | ruff：line-length 100 / 双引号 / E,F,W,I,UP,B（标准源）。已落地：核实完备，另补 ruff-format auto-fix 说明（8b6cb6f） | prettier：semi:false / singleQuote:true / printWidth:100（标准源）。已落地：CI 加 prettier --check + lint-staged | prettier 同标准源参数。已落地：加 prettier + eslint-config-prettier + CI + lint-staged | prettier 同标准源参数。已落地：新建最小 package.json 接 prettier + pre-commit + CI |
