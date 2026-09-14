# 文档发布框架逻辑

## 一、概述

本系统是一套基于 **MkDocs + GitHub Actions + AI** 的企业级文档自动化发布平台，实现了文档编写、风格检查、自动翻译、多语言站点部署、PDF 生成的全流程自动化。

核心设计理念：**AI 辅助、人工审核、持续集成、一键发布**。

---

## 二、整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                     创作层 (Developer)                        │
│  Oxygen / VS Code  →  Git commit →  Pull Request             │
└──────────────────────────┬──────────────────────────────────┘
                           │ push / merge
┌──────────────────────────▼──────────────────────────────────┐
│                   CI/CD 层 (GitHub Actions)                  │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ AI 风格检查   │  │  自动翻译     │  │  部署 + PDF 构建  │   │
│  │ (PR 触发)    │  │ (push 触发)   │  │  (push 触发)     │   │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘   │
│         │                 │                    │             │
│         ▼                 ▼                    ▼             │
│   贴评审报告到 PR     开 PR (翻译结果)    部署到 GitHub Pages │
│   (advisory)        (人工审核合并)        开 PR (PDF 更新)   │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                     发布层 (GitHub Pages)                     │
│  静态站点: https://tiffany3222900.github.io/knowledge...    │
│  PDF 下载: 仓库根目录 Printer_Maintenance_Manual.pdf         │
│  中英文一键切换 / 暗色模式 / 站内搜索 / 代码复制              │
└─────────────────────────────────────────────────────────────┘
```

---

## 三、技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 文档格式 | Markdown | 轻量标记，开发者友好 |
| 站点生成 | MkDocs + Material 主题 | 静态站点，支持 i18n、搜索、暗色模式 |
| 多语言 | mkdocs-static-i18n | suffix 模式（`index.zh.md`） |
| CI/CD | GitHub Actions | 4 个工作流并行协作 |
| AI 模型 | 智谱 GLM-4-Flash | 免费额度，用于风格检查和翻译 |
| PDF 生成 | Playwright + mkdocs-print-site | 无头浏览器渲染打印页 |
| 托管 | GitHub Pages | 静态站点托管 |

---

## 四、CI/CD 工作流详解

系统共有 **4 个工作流**，各司其职：

### 4.1 部署工作流 (`deploy.yml`)

**触发条件**：push 到 main，且变更了 `docs/**`、`mkdocs.yml`、`export_pdf.py` 或 workflow 文件

**两个并行 Job**：

| Job | 职责 | 输出 |
|-----|------|------|
| Deploy Site to GitHub Pages | `mkdocs build` → 上传 artifact → 部署到 Pages | 在线网站更新 |
| Build PDF Manual | `mkdocs build` → Playwright 导出 PDF → 开 PR | PDF 更新 PR |

**PDF 更新方式**：生成新 PDF 后，创建 `auto/pdf-update-时间戳` 分支，通过 `gh pr create` 开 PR，人工审核后合并。不直接 push 到 main。

### 4.2 自动翻译工作流 (`auto-translate.yml`)

**触发条件**：push 到 main，且变更了 `docs/**`（跳过自身翻译提交）

**核心逻辑（增量翻译）**：

1. `git diff HEAD~1 HEAD` 找出本次变更的英文 `.md` 文件（排除 `.zh.md`）
2. 逐个调用智谱 GLM API 翻译成简体中文
3. 写入对应的 `.zh.md` 文件（如 `faq.md` → `faq.zh.md`）
4. 如果翻译结果与现有文件相同，跳过
5. 创建 `auto/translate-时间戳` 分支，commit 后通过 GitHub API 开 PR
6. 人工审核翻译质量后合并

**防循环机制**：翻译提交的 commit message 包含 `[skip translate]`，工作流通过 `if` 条件跳过自身触发的运行。

**翻译 Prompt 规则**：
- 保留所有 Markdown 格式（标题、加粗、代码块、链接、表格、admonition）
- 不翻译代码块内容、URL、文件路径、品牌名、技术缩写
- admonition 类型关键词（warning/caution/note）保留英文

### 4.3 AI 风格检查工作流 (`ai-style-check.yml`)

**触发条件**：Pull Request 创建或更新

**核心逻辑**：

1. 获取 PR 中变更的 `.md` 文件
2. 逐个发送给智谱 GLM，按预设 Style Guide 评审
3. 生成评审报告（评分、优点、问题列表、修改建议）
4. 将报告作为 comment 贴到 PR 上

**模式**：**Advisory（建议模式）**——AI 只提意见，不直接修改，不阻塞合并。人工决定是否采纳。

**Style Guide 涵盖**：
- 语气与语态（专业、客观、第二人称）
- 术语一致性（toner cartridge、paper jam、control panel）
- 安全警告格式（!!! warning admonition）
- 格式规范（按钮加粗、命令用 code）
- 完整性（每步骤有前提/步骤/预期结果）

### 4.4 AI 自动修复工作流 (`ai-style-fix.yml`)

**触发条件**：手动触发（workflow_dispatch）

**核心逻辑**：

1. 读取所有 `docs/*.md` 文件
2. 逐个调用 AI 按 Style Guide 自动修正
3. 创建 `ai-style-fix/时间戳` 分支
4. 通过 PyGithub 开 PR，标题 `[AI] Style Fix (时间戳)`
5. PR body 包含变更文件列表和审核清单

**人工审核要点**：技术内容是否保留、句意是否改变、有无意外删除。

---

## 五、AI 门禁体系

### 5.1 模型选型历程

| 提供商 | 模型 | 结果 |
|--------|------|------|
| OpenAI | GPT-4 | 无额度（401） |
| Google Gemini | gemini-pro | Key 格式不对（AQ. 开头是 OAuth token，非 API Key） |
| Groq | llama-3.3-70b | 模型已弃用（404） |
| SiliconFlow | 多个模型 | 免费额度用完（402） |
| **智谱 GLM** | **glm-4-flash** | **永久免费，当前使用中** |

### 5.2 API 配置位置

| 配置项 | 位置 |
|--------|------|
| API Key | GitHub Secrets → `ZHIPU_API_KEY` |
| Model 名称 | 每个 workflow 的 `env:` 块 → `ZHIPU_MODEL: glm-4-flash` |
| API Endpoint | 每个 Python 脚本内硬编码 → `https://open.bigmodel.cn/api/paas/v4/chat/completions` |

涉及脚本：`ai_style_check.py`、`ai_style_fix.py`、`auto_translate.py`

### 5.3 人机协作模式

```
AI 提建议 / 自动修改
        ↓
   开 PR（含评审报告）
        ↓
   人工审核改动
   ├─ 采纳 → Merge
   └─ 拒绝 → Close PR
```

AI 永远不直接合并到 main，所有改动必须经过人工审核。

---

## 六、分支保护与协作模式

### 6.1 分支保护规则

- **main 分支禁止直接 push**，必须通过 PR 合并
- 规则对所有人生效，包括 `github-actions[bot]`
- 因此 CI 中的所有自动提交（PDF、翻译）都以 **开 PR** 方式提交

### 6.2 推荐协作模式（GitHub Flow）

```
main (受保护，始终可部署)
  ├── feature/add-hp-printer-guide    ← 每人开分支干活
  ├── fix/paper-jam-typo
  └── docs/translate-safety-zh
```

- 一个需求一个分支，命名 `feature/`、`fix/`、`docs/`
- 分支生命周期 1-3 天，合并后删除
- PR 必须通过 AI 风格检查（advisory，不阻塞）
- 至少 1 人 review 后合并
- 合并后自动触发部署 + 翻译 + PDF

---

## 七、多语言（i18n）机制

### 7.1 文档结构（suffix 模式）

```
docs/
├── index.md              ← 英文
├── index.zh.md           ← 中文
├── getting-started.md    ← 英文
├── getting-started.zh.md ← 中文
└── ... (共 9 对中英文)
```

中英文文件在同一目录，用 `.zh.md` 后缀区分。

### 7.2 插件配置

使用 `mkdocs-static-i18n` 插件：
- `languages` 为列表格式，英文设 `default: true`
- `nav_translations` 放在 zh 语言配置内（非顶层）
- 网站右上角出现语言切换按钮，一键切换中英文

### 7.3 翻译维护

- 英文文档变更 → 自动翻译工作流生成/更新中文翻译 → 开 PR → 人工审核
- 中文翻译质量由人工最终把关

---

## 八、PDF 自动化发布

### 8.1 生成流程

```
mkdocs build (含 print-site 插件)
    ↓
生成 /print_page/ 可打印页面
    ↓
Playwright 无头浏览器打开页面，调用 page.pdf()
    ↓
输出 Printer_Maintenance_Manual.pdf
```

### 8.2 发布方式

- PDF 生成后开 PR，人工合并后存入仓库根目录
- 网站导航栏有 "Download PDF" 链接，指向仓库中的 PDF 文件
- 每次 main 变更都会重新生成 PDF，保持最新

---

## 九、完整发布流程（一次文档变更的生命周期）

```
1. 开发者修改 docs/faq.md
       ↓
2. push 到 feature 分支，开 PR
       ↓
3. AI 风格检查自动运行，贴评审报告到 PR
       ↓
4. 开发者根据 AI 建议修改，同事 review
       ↓
5. 合并到 main
       ↓
6. 三个工作流同时触发：
   ├─ deploy.yml → 部署网站到 GitHub Pages
   ├─ deploy.yml → 生成 PDF，开 PR
   └─ auto-translate.yml → 翻译 faq.zh.md，开 PR
       ↓
7. 人工审核 PDF PR 和翻译 PR，合并
       ↓
8. 网站、PDF、中文翻译全部更新完成
```

---

## 十、文件清单

| 路径 | 作用 |
|------|------|
| `mkdocs.yml` | MkDocs 配置（主题、i18n、插件、导航） |
| `docs/*.md` | 英文文档源文件 |
| `docs/*.zh.md` | 中文翻译文件 |
| `export_pdf.py` | PDF 导出脚本（Playwright） |
| `.github/workflows/deploy.yml` | 部署站点 + 构建 PDF |
| `.github/workflows/auto-translate.yml` | 增量自动翻译 |
| `.github/workflows/ai-style-check.yml` | AI 风格检查（PR 触发） |
| `.github/workflows/ai-style-fix.yml` | AI 自动修复（手动触发） |
| `.github/scripts/ai_style_check.py` | AI 风格检查脚本 |
| `.github/scripts/ai_style_fix.py` | AI 自动修复脚本 |
| `.github/scripts/auto_translate.py` | 自动翻译脚本 |
| `Printer_Maintenance_Manual.pdf` | 生成的 PDF（CI 自动更新） |
