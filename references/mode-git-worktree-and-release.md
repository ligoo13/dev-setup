# 模式规程：`worktree`（多端并行物理隔离）与 `release`（阶段验收发版）

本规程规范 Git 双主干分支模型、多终端并发防踩踏物理隔离，以及里程碑验收发版全流程。

---

## 一、Git 双主干分支与提交规范

### 1. 分支拓扑结构
- **`main`（受保护稳定主干）**：
  - 永远保持已验收、可随时交付/部署的干净状态。
  - **严禁任何 AI 直接在 `main` 上编码提交**；仅接受来自 `develop`（或紧急 `hotfix/*`）且通过 `docs/05-acceptance/` 验收的 `--no-ff` 合并，每次合入必打语义化版本 Tag（如 `v0.1.0`、`v0.2.0`）。
- **`develop`（日常迭代集成主干）**：
  - 项目主目录默认常驻分支。各并行功能分支开发自测完成后，先合入 `develop` 做集成联调与全局状态对齐。
- **工作分支命名规范（全小写英文连字符）**：
  - `feat/<scope-or-slug>`：新功能开发（如 `feat/user-auth`）
  - `fix/<scope-or-slug>`：缺陷修复（如 `fix/token-refresh-race`）
  - `docs/<scope-or-slug>`：纯文档/规范演进
  - `refactor/<scope-or-slug>`：不改变外部行为的内部重构
  - `spike/<agent>-<topic>`：技术预研或原型探索（不直接合入主干）

### 2. Commit Message 标准格式
统一采用 **`<type>(<scope>): <中文简明描述>`**：
- 合法 `<type>`：`feat` | `fix` | `docs` | `refactor` | `test` | `chore` | `perf` | `wip`（仅限临时分支保存现场，合入 `develop` 前需整理干净）
- 示例：
  - `feat(contract): 定义订单创建接口契约与数据表字典`
  - `fix(parser): 修复空输入导致的边界崩溃并补充单元测试`
  - `docs(state): 完成 iter-01 登录模块交接与状态更新`

---

## 二、`worktree` 模式：双轨自适应多终端并发隔离

### 1. 何时使用软锁 vs 何时强制开启 `git worktree`
- **场景 A（同分支软锁）**：仅修改互不重叠的文档，或在单分支下不同 AI 明确划分了完全独立的子目录且**绝不切换分支** → 在 `docs/00-ai-hub/SESSIONS.md` 登记各自锁定的路径边界即可。
- **场景 B（跨分支并行改代码 —— 强制 `git worktree`）**：只要开启第 2 个及以上终端需要**在独立功能分支上并行写代码/跑测试**，严禁在主项目目录直接 `git checkout`（否则会瞬间篡改其他终端的工作区）！必须挂载独立 worktree。

### 2. 一键创建并行工作区（`worktree-add`）
在主项目目录调用脚本开辟位于 `.worktrees/<branch-slug>` 的物理隔离工作区（`.worktrees/` 已被 `.gitignore` 忽略）：

- **Windows**：
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>/scripts/bootstrap.ps1" `
    -Action worktree-add -TargetDir "<TARGET_DIR>" -Branch "feat/<slug>" -BaseBranch "develop"
  ```
- **macOS / Linux / Git Bash**：
  ```bash
  sh "<SKILL_DIR>/scripts/bootstrap.sh" \
    --action worktree-add --target-dir "<TARGET_DIR>" --branch "feat/<slug>" --base-branch "develop"
  ```

### 3. 并行开发期间的「零冲突三原则」
1. **先锁契约再分头写**：前后端或跨模块多 AI 并行前，必须在主目录 `develop` 分支先把 `docs/03-contracts/API-000-全局接口契约总表.md` 与 `DATA-000-核心数据模型与字典.md` 定稿提交（同步刷新其元信息卡与文末修订记录），再各自拉出 worktree 开发。
2. **主目录登记全局锁**：开辟 worktree 时，在主目录的 `docs/00-ai-hub/SESSIONS.md` 登记该 worktree 路径、分支名、负责的 AI 与锁定的业务模块。
3. **子分支免冲突纪律**：在 `.worktrees/<slug>` 内部专注修改所属业务模块、测试与增量 `handoffs/`/`reviews/` 文件，**不在并行子分支内频繁改写全局 `STATE.md`**，避免多分支合回 `develop` 时产生状态文件冲突。

### 4. 并行任务合入与安全清理（`worktree-remove`）
1. 在 `.worktrees/<slug>` 内跑通全部自测验证命令并提交干净代码；
2. 回到主工作区（`develop` 分支），执行合并：`git merge --no-ff feat/<slug> -m "feat(<scope>): 合入 <功能描述>"` 并跑通集成验证；
3. 在主工作区统一刷新 `docs/00-ai-hub/STATE.md`，清除 `SESSIONS.md` 中的活跃锁；
4. 调用脚本安全移除子工作区并删除已合并临时分支：
   - **Windows**：
     ```powershell
     powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>/scripts/bootstrap.ps1" `
       -Action worktree-remove -TargetDir "<TARGET_DIR>" -Branch "feat/<slug>"
     ```
   - **macOS / Linux / Git Bash**：
     ```bash
     sh "<SKILL_DIR>/scripts/bootstrap.sh" \
       --action worktree-remove --target-dir "<TARGET_DIR>" --branch "feat/<slug>"
     ```

---

## 三、版本编号规则与多端协同版本规范

### 1. 语义化版本号（`vX.Y.Z`）与测试版后缀判定标准

| 版本类型 | 格式示例 | 触发升降条件 | 归属分支要求 |
| :--- | :--- | :--- | :--- |
| **早期孵化版** | `v0.1.0` → `v0.2.0`... | 项目从 0 到 1 构建期（尚未正式定型投产，首位保持 `0`）；首次正式投产升为 **`v1.0.0`** | 验收后合入 `main` |
| **大版本 (`X` Major)** | `v1.x.y` → **`v2.0.0`** | 底层技术框架更换、整体架构重构、库表或接口发生**不兼容旧版**的破坏性改造（后两位归零） | 验收后合入 `main` |
| **次版本 (`Y` Minor)** | `v1.1.x` → **`v1.2.0`** | 新增功能模块、新页面、新定时任务，或兼容旧版的明显业务增强（末位归零） | 验收后合入 `main` |
| **修订版 (`Z` Patch)** | `v1.2.0` → **`v1.2.1`** | 纯缺陷修复（Bugfix）、性能优化、文案样式微调、安全小补丁（无新增功能模块） | 验收后合入 `main` |
| **测试 / 预发布版** | **`v1.2.0-alpha.1`**<br/>**`v1.2.0-beta.1`**<br/>**`v1.2.0-rc.1`** | 代码需先部署至测试/预发环境联调，但**尚未完成最终验收定版**：<br/>- 内部冒烟联调用 `-alpha.N` 或 `-beta.N`（修复问题后递增 `.2`、`.3`）<br/>- 准正式候选预演用 `-rc.N`<br/>- **最终验收通过后去掉后缀，合入 `main` 打正式 `v1.2.0` Tag** | **仅在 `develop` 打测试 Tag，严禁合入 `main`！** |

### 2. 多端 / 多模块 / 多服务共存时的版本策略
- **默认采用「全项目统一版本号」（Unified Lockstep Versioning）**：
  - 无论仓内同时包含前端、后端 API、定时任务 Worker 还是服务器部署脚本，**全项目默认共用唯一版本号 `vX.Y.Z`**，确保任意时刻所有端的代码、接口与数据库表结构处于绝对对齐的同一快照，彻底避免跨端版本配对混乱。
  - 若某次升级仅修改了部分端（例如仅更新后端与定时任务，前端未动），全仓发版仍统一递增版本号，并在 `CHANGELOG.md` 中使用 **`[前端]`、`[后端]`、`[定时任务]`、`[运维/配置]`** 等模块标签标明实际改动范围（单模块简单项目无需加端标签，保持轻量）。
- **独立子版本例外（仅限外部平台强制要求时启用）**：
  - 仅当某子端受外部平台强制独立管理版本（如移动端 iOS/Android App 商店审核包、对外独立发布的 SDK 包）时，才允许额外使用 `<端名>-vX.Y.Z`（如 `mobile-v1.0.5`、`sdk-v0.4.0`）独立前缀 Tag，并在 `ARCH-000` 中简要注明与主版本的兼容对应关系。

---

## 四、`release` 模式：测试预发布与正式验收发版规程

### 场景 A：发布测试 / 联调预览版（在 `develop` 分支操作，不进 `main`）
当用户需要将当前阶段成果先推至测试服务器联调时：
1. 运行 `secret-scan` 确保无秘钥或敏感数据泄露，确认测试构建通过；
2. 在 `develop` 分支直接打预发布 Tag（如 `git tag -a v0.2.0-beta.1 -m "Pre-release v0.2.0-beta.1: <联调说明>"`），同步更新 `STATE.md` 当前联调版本标记并按需推送到远端。

### 场景 B：正式验收发版（合入 `main` 稳定主干，严格按以下 6 步闭环）

1. **执行健康巡检（`audit`）**：确认无未清理 `.tmp` 外泄垃圾、无未释放并行 worktree、无秘钥泄露、无遗漏的 `WIP` 或违规假数据 `MOCK_TEMP`。
2. **真实验收核验**：打开对应的 `docs/05-acceptance/ACCEPT-XX-vX.Y.Z-*.md`，在终端**逐条实跑**构建、Lint、自动化测试与核心场景验证命令，如实填写验收结果（`PASS`/`FAIL`）与执行角色署名，验收全部通过后将该验收单及对应 `ITER-XX` 迭代单的顶部状态由 `ACTIVE` 更新为 `COMPLETED`，并追加文末修订记录；若有未通过项，立即阻断发版并退回修复。
3. **全仓文档与各子端配置文件版本号对齐（防版本号分裂！）**：
   - 检查 `README.md`、`docs/00-ai-hub/ROADMAP.md`（勾选已完成大模块）、`ARCH-000`、`03-contracts/` 是否与最新代码一致；检查是否有已被替代的旧草案需改为 `SUPERSEDED` 并移入 `docs/99-archive/`；
   - **子端版本号同步**：扫描根目录及各子端目录中的清单文件（如 `package.json`、`pyproject.toml`、`Cargo.toml`、`version.*`、`README.md`），将其中的版本号统一更新对齐为目标 `X.Y.Z`（独立发版例外子端除外）；
   - 更新 `CHANGELOG.md`：按 SemVer 规则确定新版本号标题，归档本次 Added / Changed / Fixed 内容（多端项目按 `[前端]` / `[后端]` / `[定时任务]` 等标签标明涉及端）；
   - 更新 `docs/00-ai-hub/STATE.md` 当前版本号与里程碑状态，在 `develop` 提交归档 Commit：`chore(release): 完成 vX.Y.Z 验收归档与各端版本号同步`。
4. **合入稳定主干 `main` 并打正式 Tag**（合入前向用户简要展示验收摘要并确认版本号）：
   ```bash
   git checkout main
   git merge --no-ff develop -m "chore(release): 发布正式版本 vX.Y.Z"
   git tag -a vX.Y.Z -m "Release vX.Y.Z: <里程碑简述>"
   ```
5. **切回 `develop` 开启下一周期**：
   ```bash
   git checkout develop
   git merge --ff-only main
   ```
   按需在 `docs/04-iterations/` 与 `docs/05-acceptance/` 创建下一轮迭代与验收文档骨架，并在 `STATE.md` 更新下一阶段目标。
6. **自动化安全扫描与按节点聚合推送（Batched Push with Secret Guard）**：
   - 日常开发遵循**「本地高频 `commit` 存断点，本地自测通过且到达功能闭环 / `handoff` 交接 / 提 PR / `release` 发版节点时再集中 `git push`」**，严禁改几行推一次或拿远端 CI 当调试器反复试错。
   - 推送前经由 `secret-scan` 或本地 Git 安全钩子核验无敏感泄露后，AI 可自主执行推送；任何情况下一旦触发安全钩子报错，**严禁使用 `--no-verify` 强行跳过**！

---

## 五、云端 CI/CD 工作流省流参考规范（按需配置时必遵）

当项目需要编写或修改 GitHub Actions（`.github/workflows/*.yml`）等云端流水线时，必须遵循以下防烧额度模板结构：

```yaml
on:
  push:
    branches: [main, develop]          # 禁止对 feat/** 日常碎推重复触发重型 CI
    tags: ['v*']
    paths-ignore:                      # 纯文档与 AI 状态更新免跑代码构建测试
      - 'docs/**'
      - '*.md'
      - '.cursor/**'
  pull_request:
    branches: [main, develop]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - '.cursor/**'
  workflow_dispatch:

concurrency:                           # 连续推送时自动秒杀同分支/PR 未跑完的旧任务
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}

jobs:
  check:
    runs-on: ubuntu-latest             # 日常检查优先用 1x 倍率 Linux；Windows(2x)/macOS(10x) 仅在 main/tag 发版按需启用
    timeout-minutes: 15                # 必须显式设置硬超时上限，防止挂死跑满默认 360 分钟
```
