# 任务范式：现有项目脚手架回填

> 适用场景：把一个已有项目回填对齐脚手架（两端 CI + 前端 husky/eslint + 后端 pre-commit/ruff + 评估报告里的缺口修复）。**不换栈、不重构。**
> 使用方式：复制本文件，把「目标项目」「评估报告」等占位改成实际值；存量报错按下方决策规则走。

## 前置注意

- 若共享目录里有其他 agent 的在途工作（未提交改动/未推送提交），**绝不读写共享目录**，一切工作只在独立 worktree 里做（读共享目录的文件内容做参考可以，绝不能写）。
- 分支流程：以 origin 上的主分支远端版本为 base 建新分支（不要 base 到未推送的本地提交）；提交 → push → 开 PR（PR 描述注明冲突时按回填优先、在途业务改动绕行）→ 盯 CI 直到绿。**不 merge PR、不删分支、不碰其它分支。**

## 先读（只读）

1. 目标项目的评估报告（缺口清单与实测命令姿势）。
2. 闸门配置参考：flask-server-template（pre-commit/ruff/import-linter 写法）与 vue3-web-template（husky/eslint/CI 写法）——只读参考，不照搬业务规则。

## 交付内容

### 1. 后端（pre-commit + ruff + CI）

- .pre-commit-config.yaml：官方 5 项卫生（trailing-whitespace / end-of-file-fixer / check-yaml / check-added-large-files / check-merge-conflict）+ ruff（lint + format）。
- ruff 配置写进 pyproject.toml（若没有就建）；参数用统一标准（line-length 100 / 双引号 / E,F,W,I,UP,B）。存量报错按下方决策规则处理。
- CI：按目标项目技术栈建 workflow——装依赖 + ruff + 单测（必须用目标项目 README 的测试姿势，别换成会 ImportError 的直调方式）+ 发布门禁脚本（如有）。
- 本地 venv：按目标项目 README 姿势建，装依赖与 lint 工具到该 venv。

### 2. 前端（husky + eslint 基线 + CI）

- husky 9 + lint-staged（ts/vue → eslint --fix），package.json 加 `"prepare": "husky"`，pre-commit 可执行位；README/AGENTS 注明首次必须 npm install。
- eslint 基线：复用 vue3-web-template 的 flat config 骨架，适配目标项目 tsconfig/别名。存量报错同后端决策规则。**本轮不做 stylelint 硬编码禁则与 dependency-cruiser（暂缓档）。**
- CI：装依赖 + eslint + 类型检查 + 现有测试脚本 + 构建。按仓库现有 package.json scripts 的实际名称来。

### 3. 缺口修复（按评估报告）

- 评估报告里「文档写了、代码没跟上」的断档逐条接线（实例：logging 配置是死文件 → 运行时真正加载 + 启动断言配置成功（失败即启动失败）+ 单测断言生效）。
- 与模板对齐但需按项目现状定制的部分，先评估再动手（实例：紧凑单包项目的 import-linter 契约不能照搬 routes→services→repositories，需按实际模块组定制）。

### 4. AGENTS.md 补「发布闸门」小节

- pre-commit 怎么装、CI 检查什么、lint 基线 TODO（如有）。

## 存量报错决策规则

先跑 lint 统计存量报错量：**<200 条直接修干净；200~500 条自动 fix + 人工修剩余；>500 条或修复面侵入业务，降级为「仅新代码检查」（最小规则集 + 基线文件），并在 AGENTS.md 记 TODO**。无论哪种，最终 pre-commit run --all-files 必须全绿。

## 验收（报告贴证据）

1. 后端：pre-commit install 后 run --all-files 全绿；ruff 全绿；单测与发布门禁实测通过（贴输出摘要）。
2. 前端：安装依赖后 eslint 全绿（或按基线策略全绿）；类型检查 0 错；测试与契约检查实测通过；故意违规 commit 被拦的证据（可选：贴一次拦截输出）。
3. 缺口修复：启动（或单测）验证修复生效的断言证据。
4. PR 链接 + CI 状态 + 改动文件清单 + 存量报错处理结果（多少条、怎么处理的）。

## 禁止

- 不读写共享目录（除只读参考外）；不修改模板仓库；不 merge；不 push 到主分支本身（只 push 新分支）；不安装业务新依赖（如必须加 dev 依赖，报告后仅加必需的 lint 工具）。
- PR 由执行者负责盯到 CI 绿、review 意见答完为止。

完成后 worker_done 汇报：PR 链接、交付清单、验收证据、遗留问题。
