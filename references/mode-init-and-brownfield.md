# 模式规程：`init`（新项目标准初始化 / ⚡ 空白快建 / 存量老项目无损纳管）

当用户要求“初始化新项目”、“快速建好基础目录”或“把这个已有项目纳入标准工程体系”时，严格按以下流程执行。

---

## Step 1：目录安全守卫与状态探测（防误建在父级总目录！）

先用只读命令检查当前工作目录 `<TARGET_DIR>` 的内容：

1. **父级总目录防呆守卫（必检！）**：
   - 若检测到当前目录并非具体项目仓，而是**存放多个独立项目的父级总目录**（例如无根级代码配置，但包含 `01_xxx`、`02_xxx` 等多个独立项目文件夹或多个含独立 `.git` 的子目录）：
     - 若用户已在指令中给出了新项目文件夹名（如“新建 `06_MyApp` 并初始化”），先创建该子目录并将 `<TARGET_DIR>` 指向该新子目录；
     - 若用户未指明新文件夹名称，**立即停手**先简短确认一句：`检测到当前目录似乎是存放多个项目的总目录，请告诉我新项目子文件夹起什么名字，避免把工程文件直接铺在总目录里。`
2. **判定项目形态（Greenfield vs Brownfield）**：
   - **全新项目（Greenfield）**：目标目录为空（尚未创建任何文件夹和文件），或仅有空的 `.git`。
   - **存量项目（Brownfield）**：已存在业务源码、历史 Git 提交或现有 `README.md`（**红线：对存量项目只做外挂式文档与分支补齐，严禁暴力覆盖已有文件或搬移原有业务代码路径**）。

---

## Step 2：智能分流 —— 默认对齐模式 vs ⚡ 空白快建通道

根据用户开局输入的信息量与意图，自动进入以下三条路径之一：

### 路径 A：⚡ 空白快建直达（0 提问秒建基础文件）
- **触发条件**：
  - 用户明确表达“快速初始化 / `init --quick` / 先不用问细节直接建基础目录 / 现在还没想好先把架子搭起来”；
  - 或用户在下方【路径 C】中选择了「跳过 / 先建空白基座」快捷项。
- **执行动作**：**跳过全部业务提问！** 直接以文件夹名作为初始项目标识，调用 Step 3 脚本并传入 `-Blank`（或 `--blank`）参数，1 秒落盘全套标准目录、桥接文件、`TBD / DRAFT` 草稿文档、Git `main`+`develop` 双主干与安全拦截钩子，然后直接跳至 Step 5 轻松收尾。

### 路径 B：连带已有信息开局（智能吸收、免重问）
- **触发条件**：用户在开局对话中已经附带了项目背景、功能想法、参考文档或技术栈偏好。
- **执行动作**：
  1. 先从用户提供的材料中提取定位、功能模块与技术栈，**绝不机械重问用户已经给出的内容**；
  2. 若已有信息足够勾勒初版文档（或用户表示“按这些信息直接建”），直接进入 Step 3 & Step 4 落盘并把已知信息填入对应文档（次要未定项暂标 `TBD`）；
  3. 若仍缺关键决策项，仅追问缺失的 1~2 个问题，且必须附带下方【路径 C】的一键跳过提示。

### 路径 C：默认标准模式（简短提问 + 顶部显眼「一键跳过」快捷项）
- **触发条件**：全新空目录，用户仅发送普通“用 `dev-setup` 初始化”且未附带任何项目信息。
- **执行动作**：发起一次精简提问（控制在 3~4 个问题内：项目定位、技术栈、首期核心功能范围），但**必须提供零负担跳过通道**：
  - **若客户端支持交互式选项工具（如 `ask_question`）**：可在第一题或首选项提供 **`⚡ 暂未想好细节，先一键创建空白基础框架（TBD/DRAFT），后续边聊边补`**；
  - **若使用纯文本提问**：必须在问题列表**最上方第一行**醒目提示：
    > 💡 **快捷跳过通道**：如果项目尚在早期模糊构思阶段、暂不想回答细节，无需填写下方问题——直接回复 **`先建`**（或 **`跳过`**），我将立即用默认草稿（`TBD / DRAFT`）为你一键建好全套标准目录、Git 双主干与安全钩子，后续随聊天逐步补充！

---

## Step 3：运行确定性脚手架脚本生成标准外壳

调用 `scripts/bootstrap.ps1`（Windows）或 `scripts/bootstrap.sh`（macOS/Linux/Git Bash）执行 `init`：

### 1. 标准模式调用（已知项目信息）
```powershell
# Windows
powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>/scripts/bootstrap.ps1" `
  -Action init -TargetDir "<TARGET_DIR>" `
  -ProjectName "<项目名称>" -Summary "<一句话定位>" -TechStack "<核心技术栈>" -Author "<当前AI客户端标识>"
```
```bash
# macOS / Linux
sh "<SKILL_DIR>/scripts/bootstrap.sh" \
  --action init --target-dir "<TARGET_DIR>" \
  --project-name "<项目名称>" --summary "<一句话定位>" --tech-stack "<核心技术栈>" --author "<当前AI客户端标识>"
```

### 2. ⚡ 空白快建模式调用（零信息模糊开局，加 `-Blank` / `--blank`）
```powershell
# Windows
powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>/scripts/bootstrap.ps1" `
  -Action init -TargetDir "<TARGET_DIR>" -Author "<当前AI客户端标识>" -Blank
```
```bash
# macOS / Linux
sh "<SKILL_DIR>/scripts/bootstrap.sh" \
  --action init --target-dir "<TARGET_DIR>" --author "<当前AI客户端标识>" --blank
```
*(传入 `-Blank` / `--blank` 时，脚本自动以文件夹名作为项目名、定位设为“待探索定义（随项目推进逐步明确）”、技术栈设为 `TBD`，并将初始需求/架构/契约/迭代/验收文档状态自动渲染为 `DRAFT` 草稿态。)*

---

## Step 4：按已知信息填充文档（空白快建模式可跳过此步）

- **若走了标准/带资料路径**：结合用户提供的信息（或 Brownfield 存量代码扫描结果），实质性完善 `ROADMAP.md`、`README.md`、`AGENTS.md`（已知命令）、`PRD-000`、`ARCH-000`、`ADR-0001`、`ITER-01`、`ACCEPT-01` 与 `STATE.md`。
- **若走了空白快建路径（`-Blank`）**：保持脚本生成的清爽 `DRAFT / TBD` 探索草稿即可，无需强行编造虚假需求填充。

---

## Step 5：初始化 Git 双主干、安全钩子与巡检交付

运行 `git-setup` 与 `audit` 完成闭环：

```powershell
# Windows
powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>/scripts/bootstrap.ps1" -Action git-setup -TargetDir "<TARGET_DIR>"
powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>/scripts/bootstrap.ps1" -Action audit -TargetDir "<TARGET_DIR>"
```
```bash
# macOS / Linux
sh "<SKILL_DIR>/scripts/bootstrap.sh" --action git-setup --target-dir "<TARGET_DIR>"
sh "<SKILL_DIR>/scripts/bootstrap.sh" --action audit --target-dir "<TARGET_DIR>"
```

**收尾汇报话术要求**：
- 确认 `audit` 全部通过（`FAIL=0`），简明展示已就位的核心目录与当前分支（`develop`）；
- **若是空白快建开局**：自然告知用户*“基础工程目录、Git 双主干、秘钥拦截钩子与 `DRAFT` 草稿框架已全部就绪！现在你可以随时按自己的节奏跟我聊初步想法（想到哪说到哪），我们会在项目从模糊到明朗的过程中顺手把 `ROADMAP.md` 和各文档逐步补齐。”*
