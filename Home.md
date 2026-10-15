# 文档发布框架逻辑

## 一、概述

本系统是一套基于 **MkDocs + GitHub Actions + AI** 的企业级文档自动化发布平台，实现了文档编写、风格检查、自动翻译、多语言站点部署、PDF 生成的全流程自动化。

核心设计理念：**AI 辅助、人工审核、持续集成、一键发布**。

---

## 二、整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                     创作层 (Developer)                        │
│  VS Code / 编辑器 → git commit → push 分支 → 开 PR → Review  │
└──────────────────────────┬──────────────────────────────────┘
                           │ push / merge
┌──────────────────────────▼──────────────────────────────────┐
│                CI/CD 层 (GitHub Actions · 7 个工作流)         │
│                                                              │
│  PR 阶段 · 自动门禁              PR 阶段 · 按需               │
│  ┌─────────────────┐  ┌────────────────┐ ┌───────────────┐  │
│  │ pr-check.yml    │  │ lint.yml       │ │ ai-style-     │  │
│  │ mkdocs --strict │  │ Vale + Lychee  │ │ check.yml     │  │
│  │ 语法/内链硬校验 │  │ 确定性规则检查  │ │ AI 语义审阅   │  │
│  │ (阻塞)          │  │ (advisory)     │ │ (手动, advisory)│ │
│  └────────┬────────┘  └───────┬────────┘ └───────────────┘  │
│           │                   │                              │
│  merge 到 main 后（自动）      手动                           │
│  ┌─────────────────┐  ┌────────────────┐ ┌───────────────┐  │
│  │ deploy.yml      │  │ auto-          │ │ release.yml   │  │
│  │ 部署站点 +      │  │ translate.yml  │ │ 正式发版      │  │
│  │ PDF构建(EN-ZH   │  │ 增量翻译→开 PR │ │ 打 tag + 双   │  │
│  │ 同步门禁)       │  │ (人工审核合并)  │ │ 语 PDF 附件   │  │
│  └────────┬────────┘  └───────┬────────┘ └───────────────┘  │
│           ▼                   ▼                              │
│    GitHub Pages 更新    翻译 PR → 人工审核 → 合并             │
│   PDF 变化 → 开 PR → 人工审核 → 合并                        │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                     发布层 (GitHub Pages)                     │
│  静态站点: https://tiffany3222900.github.io/knowledge...    │
│  PDF 下载: 仓库根目录 EN/ZH + GitHub Release 附件            │
│  中英文一键切换 / 暗色模式 / 站内搜索 / 代码复制              │
└─────────────────────────────────────────────────────────────┘
```

> 另有 `ai-style-fix.yml`（手动触发，AI 自动修英文文档并开 PR），不参与日常 PR 门禁。全部自动产物（PDF、翻译、修复）均以开 PR 方式提交，main 受保护、人工审核后合并。

---

## 三、技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 文档格式 | Markdown | 轻量标记，开发者友好 |
| 站点生成 | MkDocs + Material 主题 | 静态站点，支持 i18n、搜索、暗色模式 |
| 多语言 | mkdocs-static-i18n | suffix 模式（`index.zh.md`） |
| CI/CD | GitHub Actions | 7 个工作流并行协作；全部 actions 已升级至 Node 24 运行时（checkout@v5、setup-python@v6、upload-artifact@v6、download-artifact@v7、configure-pages@v6、upload-pages-artifact@v5、deploy-pages@v5、action-gh-release@v3），消除 Node 20 弃用警告 |
| 依赖管理 | requirements.txt | 核心构建与 PDF 依赖锁版本；支持 pip 缓存加速 CI |
| AI 模型 | 智谱 GLM-4-Flash | 免费额度，用于风格检查和翻译 |
| PDF 生成 | Playwright + mkdocs-print-site | 无头浏览器渲染打印页 |
| PDF 归一化 | pikepdf | 固定时间戳 + 确定性文件 ID，实现可复现构建 |
| 托管 | GitHub Pages | 静态站点托管 |

---

## 四、CI/CD 工作流详解

系统共有 **7 个工作流**，各司其职：

### 4.1 部署工作流 (`deploy.yml`)

**触发条件**：push 到 main，且变更了 `docs/**`、`mkdocs.yml`、`export_pdf.py` 或 workflow 文件

**三个 Job（并行 + 复用构建产物）**：

| Job | 职责 | 输出 |
|-----|------|------|
| build-site | `mkdocs build` → 上传 `site` artifact | 站点构建产物（供部署复用） |
| deploy-site | 下载 `site` artifact → 部署到 GitHub Pages | 在线网站更新 |
| build-pdf | **先过 EN-ZH 同步门禁** → `export_pdf.py en` + `export_pdf.py zh` → 上传 PDF artifact | 双语 PDF 更新 PR |

**EN-ZH 同步门禁**：build-pdf 在构建前检查每个 `docs/*.md` 是否都有对应的 `*.zh.md`，且英文文件的最后提交时间**不早于**其中文翻译（即中文已包含英文最新变更、翻译 PR 已合并）。只要有任一英文文件比中文新、或缺中文翻译，整个 PDF build 直接跳过（exit 0）。只有中英文内容同步后，才一起构建 EN+ZH 双语 PDF——保证 PDF 与网站上实际发布的中英文内容一致。Checkout 使用 `fetch-depth: 0`（全历史）以可靠比较提交时间。

**PDF 更新方式**：build-pdf 生成两个 PDF 后，与仓库中现有 PDF 对比；若无变化（可复现构建保证字节一致）则跳过，有变化则创建 `auto/pdf-update-时间戳` 分支，通过 `gh pr create` 开 PR，人工审核后合并。不直接 push 到 main。

**可复现构建**：Chromium 原生会在 PDF 中写入随机时间戳与文件 ID，导致内容未变也产生不同二进制。`export_pdf.py` 导出后用 `pikepdf` 归一化（固定 CreationDate/ModDate + 确定性文件 ID），内容不变时构建结果字节级一致，CI 不再开冗余的"等价 PDF 更新 PR"。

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

**触发条件**：手动触发（workflow_dispatch）——选择目标分支即可；可选填 PR 号，留空则自动查找该分支的 open PR

**设计演进**：原为 PR 自动触发（触碰 `docs/**/*.md` 即跑）；引入 Vale 确定性门禁后改为**按需手动触发**，避免每次 PR 都贴一份 AI 报告造成噪音。Vale 管硬规则，AI 作为可选的整体质量复核。

**核心逻辑**：

1. 获取 PR 中变更的 `.md` 文件（**自动跳过 `*.zh.md` 中文文件**——中文由人工审核，AI 不干预）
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

1. 读取所有 `docs/*.md` 文件（**自动跳过 `*.zh.md` 中文文件**，修复过中文被 AI 污染的 bug）
2. 逐个调用 AI 按 Style Guide 自动修正
3. 创建 `ai-style-fix/时间戳` 分支
4. 通过 PyGithub 开 PR，标题 `[AI] Style Fix (时间戳)`
5. PR body 包含变更文件列表和审核清单

**人工审核要点**：技术内容是否保留、句意是否改变、有无意外删除。

### 4.5 发行工作流 (`release.yml`)

**触发条件**：手动触发（workflow_dispatch，需填 tag 名）或 push tag（`v*`）

**核心逻辑**：

1. **手动触发时自动创建并推送 tag**（若 tag 已存在则复用；tag push 触发则跳过此步）
2. 构建站点并导出双语 PDF（`export_pdf.py en` + `zh`，同样经过 pikepdf 归一化）
3. 通过 `softprops/action-gh-release` 上传 `Printer_Maintenance_Manual_EN.pdf` + `Printer_Maintenance_Manual_ZH.pdf`
4. 生成 GitHub Release，附带双语 PDF 下载与自动 changelog

用于正式版本发布，与日常文档站点更新分离。

**已验证**：`v1.0.0`、`v1.0.1` 已成功发布，Release 页面附 EN/ZH 两个 PDF，author 为 github-actions[bot]。

### 4.6 PR 构建严格检查工作流 (`pr-check.yml`)

**触发条件**：Pull Request 创建或更新（变更 `docs/**`、`mkdocs.yml`、`requirements.txt` 或工作流自身）

**核心逻辑**：

1. 检出分支并安装锁定版本的构建依赖（`pip install -r requirements.txt`，启用 pip 缓存）
2. 运行 `mkdocs build --strict` 自动化严格门禁校验
3. 在 PR 合并前拦截死链（404 links）、未定义的跨页面引用、Markdown 语法错误与 YAML 配置异常

**作用**：防止破坏性文档改动合入 `main`，确保主分支始终保持可构建与可发布状态。

---

### 4.7 确定性文档门禁 (`lint.yml`)

**触发条件**：Pull Request 创建或更新（变更 `docs/**`、`*.md`、`.vale.ini`、`.lycheeignore`），或手动触发

**核心逻辑**（两个 job，均为 **advisory 不阻塞**模式）：

1. **Vale Style Check**（`vale-cli/vale-action@v3.0.0`，Node 24）：
   - 使用 **Microsoft 官方规则集**（`.vale.ini` 中 `Packages = Microsoft`，运行时自动同步）
   - 对变更文件做确定性写作风格检查，通过 PR annotations 标注问题
   - `fail_on_error: false` → 只建议不阻塞合并
   - `*.zh.md` 通过 `.vale.ini` 的 `[*.zh.md]` 段跳过（中文由人工审校）
2. **Lychee Link Check**（`lycheeverse/lychee-action@v1`）：
   - 扫描 `docs/**/*.md` 与 `README.md` 中的外链/内链，报告断链到 PR 评论
   - `fail: false` → 只报告不阻塞
   - `.lycheeignore` 排除 Material 主题生成的 GitHub raw/edit 链接

**与 AI 门禁的分工**：AI 做语义/风格审阅（主观判断），Vale/Lychee 做确定性规则检查（客观可复现）——两者互补，都是"提建议 → 人工审核 → 合并"模式。

**已知边界**：Vale 严格解析 frontmatter；文档首行多余的 `---` 会触发 E201 前置错误（已通过 PR #45 清理历史污染）。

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
- PR 自动门禁：`pr-check.yml`（严格构建，阻塞）+ `lint.yml`（Vale/Lychee，advisory）
- 需要整体质量复核时，手动触发 `ai-style-check.yml`（advisory，不阻塞）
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

站点按语言隔离构建打印页，避免中英文混入同一 PDF：

```
python export_pdf.py en
    ↓
注入 build_only_locale=en（+ 排除 *.zh.md）
    ↓
mkdocs build → 生成 site_pdf_en/print_page/ 纯英文打印页
    ↓
Playwright 无头浏览器打开打印页，调用 page.pdf()
    ↓
pikepdf 归一化（固定时间戳 + 确定性文件 ID）
    ↓
输出 Printer_Maintenance_Manual_EN.pdf
```
```
python export_pdf.py zh
    ↓
注入 build_only_locale=zh
    ↓
mkdocs build → 生成 site_pdf_zh/print_page/ 纯中文打印页
    ↓
Playwright 无头浏览器打开打印页，调用 page.pdf()
    ↓
pikepdf 归一化
    ↓
输出 Printer_Maintenance_Manual_ZH.pdf
```

### 8.2 发布方式

- PDF 生成后与仓库现有文件对比：无变化跳过（可复现构建），有变化则开 PR，人工合并后存入仓库根目录
- 网站导航栏有 **Download PDF (EN)** 和 **Download PDF (ZH)** 两个链接，分别指向两个 PDF 文件
- 每次 main 变更（内容实际变化）都会重新生成 PDF，保持最新
- 正式版本发布通过 `release.yml` 生成 GitHub Release 附件

---

## 九、完整发布流程（一次文档变更的生命周期）

```
1. 开发者修改 docs/faq.md
       ↓
2. push 到 feature 分支，开 PR
       ↓
3. 自动化 PR 门禁并行运行：
   ├─ pr-check.yml: mkdocs build --strict 校验死链与语法（严格阻塞）
   ├─ lint.yml: Vale 风格标注 + Lychee 断链报告（advisory）
   └─ ai-style-check.yml: 按需手动触发 AI 语义审阅（advisory）
       ↓
4. 开发者根据反馈修改，同事 review 通过
       ↓
5. 合并到 main
       ↓
6. 合并到 main 后自动触发：
   ├─ deploy.yml → build-site → deploy-site 部署网站到 GitHub Pages
   ├─ deploy.yml → build-pdf 生成双语 PDF（EN-ZH 同步门禁，内容变了才开 PDF 更新 PR）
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
| `requirements.txt` | 核心文档构建与 PDF 导出依赖锁版本 |
| `requirements-ci.txt` | CI 自动化脚本（AI 评审、翻译）依赖锁版本 |
| `export_pdf.py` | PDF 导出脚本（Playwright + pikepdf 可复现构建；参数 en/zh） |
| `.vale.ini` | Vale 配置（Microsoft 规则集；`*.zh.md` 跳过） |
| `.lycheeignore` | Lychee 排除规则（Material 主题 github raw/edit 链接） |
| `.github/workflows/pr-check.yml` | PR 严格构建门禁（`mkdocs build --strict`，阻塞） |
| `.github/workflows/lint.yml` | PR 确定性门禁：Vale 风格 + Lychee 断链（advisory） |
| `.github/workflows/deploy.yml` | push main 后：build-site / deploy-site / build-pdf（EN-ZH 同步门禁） |
| `.github/workflows/auto-translate.yml` | push main 后：增量翻译英文 → 开翻译 PR |
| `.github/workflows/ai-style-check.yml` | AI 语义审阅（**手动触发**，advisory，按需跑） |
| `.github/workflows/ai-style-fix.yml` | AI 自动修复英文文档（手动触发，开 PR） |
| `.github/workflows/release.yml` | 正式版本发布（手动打 tag 或 push tag `v*`，附带双语 PDF） |
| `.github/scripts/ai_style_check.py` | AI 风格检查脚本 |
| `.github/scripts/ai_style_fix.py` | AI 自动修复脚本 |
| `.github/scripts/auto_translate.py` | 自动翻译脚本 |
| `Printer_Maintenance_Manual_EN.pdf` | 生成的英文 PDF（CI 自动更新） |
| `Printer_Maintenance_Manual_ZH.pdf` | 生成的中文 PDF（CI 自动更新） |
| `serve.bat` / `build.bat` / `build-pdf.bat` | 本地便利脚本（预览 / 构建 / 导出 PDF） |
