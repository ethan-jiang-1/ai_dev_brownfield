# Vocus — 實戰教學：在 AI 終端機完美結合 OpenSpec 與 Superpowers 開發工作流

- **原始 URL**：https://vocus.cc/article/699e6bf2fd8978000156935e  
- **作者**：Josh（@aibasil）  
- **發佈**：2026-02-25  
- **與 OpenSpec 協同**：**五階段 CLI 對話劇本**——以「網站深色模式」為例，示範 **Superpowers（brainstorm、worktree、writing-plans、TDD、finishing branch）** 與 **OpenSpec（`/opsx:new`、`/opsx:ff`、`/opsx:archive`）** 的**先後順序與上下文衛生（Context Hygiene）**。

## 核心分工敘事（原文）

> 在理解了 **OpenSpec（負責規格）** 與 **Superpowers（負責紀律）** 的完美分工後……透過「標準 Shell 指令」、**OpenSpec 專屬指令（以 `/` 開頭）** 以及自然語言指令的混合使用，來推動整個專案。

## 五階段流程（濃縮）

### 準備

- `openspec init`

### 階段一：需求釐清與規格制定（Clarify & Define）

1. 自然語言觸發 Superpowers **`brainstorming`**  
2. `/opsx:new add-dark-mode` 建立 `openspec/changes/add-dark-mode/`  
3. `/opsx:ff` 生成 `proposal.md`、`specs/`、`design.md`、`tasks.md`（文中為對話效果描述，實際命令以當前 OpenSpec CLI 為準）

### 階段二：隔離環境（Isolate Environment）

- 觸發 Superpowers **`using-git-worktrees`**，建立分支與 worktree、確認基線測試綠燈

### 階段三：任務拆解（Deconstruct Tasks）

- 讀取 `openspec/changes/.../tasks.md`  
- 呼叫 **`writing-plans`**，將大任務拆成 **2–5 分鐘**可完成的微型步驟

### 階段四：紀律化實作（Disciplined Implementation）

- **先清空對話 / 新 Session**（上下文衛生）  
- 要求 AI 只依 `design.md` 與微型計畫開發  
- 觸發 **`test-driven-development`**，嚴格 Red-Green-Refactor

### 階段五：審查與收尾（Review & Finalize）

- 對照 `openspec/changes/.../specs/` 做 Code Review  
- **`finishing-a-development-branch`** 合併與清理 worktree  
- `/opsx:archive` 歸檔（文中寫歸檔至 `openspec/changes/archive/` 並更新全域規格——具體目錄以專案 OpenSpec 版本為準）

## 可複用的治理啟發

1. **腦力激盪與固化分離**：先 Superpowers 發散，再 OpenSpec 固化為可審 delta。  
2. **實作前清上下文**：避免長對話污染 TDD 步驟。  
3. **規格目錄為審查依據**：收尾時顯式比對 `changes/.../specs/` 與實作。

## 交叉引用

- GitHub 官方整合現狀：`community-openspec-superpowers-integration-issues.md`（#780 / #831）  
- 對比框架敘事：`kol-bswen-openspec-vs-superpowers.md`  
