# 项目回填 / 反哺记录

## glomio_studio 回填（已完成）

- 脚手架回填 + 统一格式标准重调完成，PR 已合并（merge 13d0938，入 codex/studio-python-only，274 文件）。
- 内容：两端 CI + 前端 husky/eslint + 后端 pre-commit/ruff + 接线 logging.json（修复「文档写了代码没跟上」的最大断档）+ 格式重调（Python 行宽 140→100、前端接 prettier）。
- E501 处置：18 个纯数据文件 per-file-ignores 豁免 + 6 处 noqa + 10 处手工包 + SQL 串内换行。
- 前端 2 处非纯格式改动：PhotoEditPanel handler 提取为方法；契约测试 5 处正则空白容忍化。
- 注记：回填时 husky 给共享仓库 .git/config 写了 core.hooksPath=.husky/_，owner 拍板保留（merge 后自然生效）。

## glomio_studio 二期遗留

- eslint：no-explicit-any 96 warn 待处理。
- 18 个数据文件的 E501 豁免待 SQL 外置后收紧。
- 暂缓档：stylelint 硬编码禁则、dependency-cruiser、blob fetch helper。
- codex/scaffold-backfill 分支暂留未删。

## 反哺已入模板

- vue3-web-template：反哺 3 条好实践（views 禁裸 fetch/axios 契约 + blobFetch/streamFetch helper；启动编排脚本瘦身版；发布门禁即代码）→ commit c4658f2。
- flask-server-template：反哺 2 条（启动断言日志配置已加载；fail-closed 集成枚举）→ commit 2365590。

## 现有项目默认不动

swim（swim_mng / swim_mini_app）、happy_select、calendar-studio：机制只进脚手架，这些项目默认不动，是否回填待 owner 定。

## 测试仓库待删

验收用的 4 个测试仓库 template-verify-{flask,vue,taro,h5} 待删（bot token 无 delete_repo 权限）。owner 可手动 `gh repo delete aliucrazy/<name> --yes`，或 `gh auth refresh -s delete_repo` 后交回删除。

## 模板维护注记

- GitHub Actions Node 20 弃用注记（actions/checkout@v4、setup-node/python），后续模板维护时升级。
