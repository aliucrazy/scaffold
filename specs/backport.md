# 任务范式：好实践反哺模板

> 适用场景：把已评估项目里「模板没有的好实践」反哺进模板仓库（一次反哺选 2~3 条，按评估报告的反哺判断来）。
> 使用方式：复制本文件，把「目标模板」「评估报告」「参考项目」等占位改成实际值。

## 前端反哺三件套（vue3-web-template 实例）

1. **views 禁裸 fetch/axios 契约**
   - eslint 配置加 `no-restricted-globals: fetch`（业务代码禁裸 fetch）。
   - dependency-cruiser 加 forbidden 规则：views/components 禁 import axios/fetch 直达，网络请求只能走 utils/requestUtil.ts 或 api/<域>/。
   - api 层补两个通用 helper：`blobFetch(path)`（下载二进制 blob，走单例 baseURL、带错误处理，返回 Blob）；`streamFetch(path, opts)`（SSE 流式读取封装，fetch + ReadableStream 解析，onEvent 回调，带 abort 控制）。
   - api 域示例（demo）里演示 blobFetch 用法；README 约束清单补两条：① 禁裸 fetch/axios（强制工具名）；② 二进制/流式必须用 blobFetch/streamFetch。
2. **启动编排脚本瘦身版**
   - scripts/start.sh：build 前端 → 起服务（vite preview 或 dev）→ 轮询健康检查（超时失败）→ 输出访问地址；scripts/stop.sh。README 补用法。
3. **发布门禁即代码**
   - scripts/check-routes-baseline.mjs：从 router 提取路由清单，与 scripts/routes-baseline.json 比对：缺失 = FAIL、新增 = WARN（提示先改基线）；`--update` 更新基线。
   - 挂进 CI（或 build 前置）。

## 后端反哺两条（flask-server-template 实例）

1. **启动断言日志配置已加载**（防「配置写了、代码没加载」的死配置）
   - create_app() 里用 dictConfig 配置日志后，立即断言配置生效（例如 root/应用 logger 的 handler 数 >0 且存在自定义 JSON formatter）；断言失败直接 raise 拒绝启动。
   - 加 pytest 单测：正常加载断言通过、配置缺失/错误时启动失败。
2. **fail-closed 集成枚举**
   - config.py 增加「外部集成开关」模式示例（通用命名，如 NOTIFY_ENABLED）：默认关闭；未配置时相关端点明确拒绝（404/503 业务码 + 日志），配置了才接线。
   - README 约束清单补一条：外部集成默认 fail-closed，配置必须走环境变量且 .env 不入库。

## 约束

- 新增文件必须通过现有全部闸门。
- README 约束清单同步更新（每条指向强制工具）。
- commit 走现有钩子（pre-commit/husky），push 后确认 CI 绿。
- 参考素材只读：评估报告与参考项目的对应实现。

完成后 worker_done 汇报：改动清单、CI 链接、实测输出摘要。
