# MiniGit：自建簡易 Git 平台（部門內部專案）

> 給 Codex 的專案說明與工作規則。請先完整讀完本檔再開始動手。

## 1. 專案目的

做一個類似 GitHub 的簡易程式碼託管網站，**主要目的是練習完整、正規的軟體開發流程**。
功能可以簡單，但每一步都必須照第 3 節的流程走，不可跳步。

- 這是**公司內部專案**，完成後部署在公司內網，供部門使用。
- 程式碼只放在公司內部環境，**不可推送到 GitHub 或任何外部服務**。
- 帳號、密碼、API Key、正式環境連線字串**不可 commit 進 repo**。
- 開發環境：Windows + Visual Studio（版本不限，需能建置 .NET Framework 4.5 專案）。
- 部署目標：Windows Server + IIS + SQL Server（.NET Framework 4.5，不可升級版本）。

## 2. 技術選型（固定，不可自行更換）

| 項目 | 選擇 |
| --- | --- |
| 語言 / 框架 | C#，ASP.NET MVC 5，**.NET Framework 4.5** |
| IDE / 建置 | Visual Studio（版本不限）＋ MSBuild；目標框架固定為 **.NET Framework 4.5** |
| 資料庫 | SQL Server；開發時用 **SQL Server LocalDB** |
| ORM | Entity Framework 6（Code First + Migrations） |
| Git 操作 | 呼叫系統的 `git.exe`（`System.Diagnostics.Process`），封裝在 `GitService` 類別 |
| 測試 | MSTest（Visual Studio 內建），用 `vstest.console.exe` 執行 |
| 套件 | 只用 Visual Studio MVC 範本離線附帶的套件（MVC 5、EF6、Newtonsoft.Json、jQuery、Bootstrap），見下方「離線環境限制」 |
| CI | 先用本機建置腳本 `build.ps1`；平台具備 PR 功能後，改由平台自己觸發（見 #2） |

### 離線環境限制（最重要）
開發機與伺服器**都無法連外網**：
- **不可新增需要從 nuget.org 下載的套件**。只能用 Visual Studio 建立 MVC 專案時離線附帶的套件，以及 .NET Framework 4.5 內建類別庫。需要其他套件時，**停下來問使用者**，不要自行嘗試下載。
- `packages/` 資料夾**要 commit 進 repo**（沒有套件來源可還原）。
- 網頁**不可引用任何 CDN**（jQuery、Bootstrap、字型、圖表庫等），一律使用專案內的本地檔案。圖表用 HTML/CSS 或內嵌 SVG 自行繪製。
- 不可在程式或腳本中呼叫任何外部網址；唯一允許的對外呼叫是設定檔中指定的公司內部 LLM API。
- 若某個步驟因為無法連網而失敗，記錄錯誤並回報使用者，不要嘗試繞過。

### 設定值預留（#1 就要建好）
所有和環境有關的值都**不可寫死在程式碼裡**，集中在設定檔，開發與正式環境各用各的：

| 設定 | 放哪裡 | 開發機預設 | 正式環境 |
| --- | --- | --- | --- |
| 資料庫連線 `MiniGitDb` | `connectionStrings.config`（`Web.config` 以 `configSource` 引用） | LocalDB | 伺服器上的檔案，由使用者填寫 |
| repo 根目錄 `ReposRoot` | `appSettings.config`（`Web.config` 的 `appSettings file=` 引用） | `C:\MiniGitData\repos` | 站台目錄以外的路徑 |
| git 執行檔 `GitExePath` | 同上 | `git`（走 PATH） | 伺服器上 git.exe 完整路徑 |
| LLM 設定 `Llm:*` | 同上 | 空白（功能停用） | 公司內部 API |
| 發行輸出路徑 | `FileSystem.pubxml` 的 `publishUrl` | `C:\MiniGitPublish` | 由使用者在本機設定，不 commit |

規則：
- repo 內只放範本：`connectionStrings.example.config`、`appSettings.example.config`；真正的 `connectionStrings.config`、`appSettings.config` 加入 `.gitignore`。README 說明「第一次執行請複製範本並改名」。
- 啟動時檢查必要設定是否存在、`ReposRoot` 是否可讀寫，缺少時顯示清楚的錯誤頁，而不是丟出例外。
- 資料庫優先使用 **Windows 整合驗證**（`Integrated Security=True`，以 IIS 應用程式集區帳號登入），連線字串裡就不會有密碼；公司不允許時才改用 SQL 帳號。
- 發行設定 `DeleteExistingFiles` 必須為 `false`，且兩個實際設定檔**不列為發行內容**，確保重新發行不會覆蓋或刪掉伺服器上的設定。

### 注意事項
- 專案使用傳統格式 `.csproj`（ASP.NET MVC 5 on .NET Framework 不支援 SDK 格式的 Web 專案）。**傳統 `.csproj` 不會自動加入新檔案**：新增任何 `.cs`、`.cshtml`、`.config` 檔，都要同步加進 `.csproj`，否則建置不會包含。
- 目標框架固定 `v4.5`，**不可自行升級**；只能使用 .NET 4.5 內建的 API。
- C# 語法以目前安裝的編譯器為準，但**不可使用需要額外套件的語法**（例如 tuple 需要 `System.ValueTuple`，離線無法取得）。不確定時用 C# 6 相容寫法。
- 連線字串放在 `Web.config` 的 LocalDB 設定；正式環境的連線字串**不可寫進 repo**，部署時用 `Web.Release.config` 轉換或 IIS 設定處理。
- 呼叫 `git.exe` 時一律用參數陣列，**不可把使用者輸入直接拼成指令字串**。

## 3. 開發流程規則（必須遵守）

1. **一次只做一張 Issue**（見第 5 節）。開始前先確認驗收標準。
2. **不直接改 `main`**。每張 Issue 開新分支：`feature/<issue編號>-<簡短英文描述>`，例如 `feature/3-list-repos`。
3. **Commit 訊息**使用 Conventional Commits：`feat:`、`fix:`、`test:`、`docs:`、`refactor:`、`chore:`。一個 commit 只做一件事。
4. **每個功能都要有測試**。送 PR 前在本機確認：
   ```
   msbuild MiniGit.sln /p:Configuration=Debug /p:TreatWarningsAsErrors=true
   vstest.console.exe MiniGit.Tests\bin\Debug\MiniGit.Tests.dll
   ```
   （若 `msbuild` / `vstest.console.exe` 不在 PATH，請使用 Visual Studio 的「開發人員命令提示字元」，或改跑 `build.ps1`。）
5. **開 PR**：平台本身還沒有 PR 功能前，完成分支後把 PR 標題與說明寫在 `docs/pr/<分支名>.md`，由使用者 review 後在本機合併；v0.3 完成後，改用本平台自己的 PR 功能（用自己做的系統管理自己）。PR 說明格式：
   - 對應 Issue（`Closes #N`）
   - 做了什麼（條列）
   - 資料庫是否有 Migration
   - 怎麼測試
   - 需要 reviewer 特別看的地方
6. **不要自己合併 PR**。等使用者 review 後再合併。
7. 每完成一個版本，更新 `CHANGELOG.md` 並打 tag（如 `v0.1.0`）。
8. 遇到需求不清楚、或要做的事超出目前 Issue 範圍，**停下來問使用者**，不要自行擴充。

## 4. 版本路線圖

| 版本 | 功能 | 練習重點 |
| --- | --- | --- |
| v0.1 | 列出 repo、瀏覽檔案樹與檔案內容、commit 紀錄 | 專案骨架、呼叫 git、測試與 CI |
| v0.2 | commit 的 diff 顯示、使用者登入、repo 讀寫權限 | 驗證、資料庫設計、EF Migration |
| v0.3 | 建立 PR（來源/目標分支）、留言、合併 | 狀態流程、資料一致性、衝突處理 |
| v0.4 | LLM 接口模組（見第 6 節）＋ token 與耗時統計頁；PR 建立時觸發 AI 自動 review 並留言 | 外部 API 整合、非同步、可觀測性 |
| v1.0 | 檔案系統發行（File System publish）＋ IIS 部署文件、資料庫與 repo 備份 | 部署與維運 |

### 部署方式（沿用使用者現行做法）
- 使用 Visual Studio 的**檔案系統發行**：發行設定檔 `Properties/PublishProfiles/FileSystem.pubxml`，Release 組態，輸出到本機資料夾，再複製到 IIS 站台目錄。
- 同時提供命令列版本（寫在 `publish.ps1`）：`msbuild MiniGit.Web\MiniGit.Web.csproj /p:Configuration=Release /p:DeployOnBuild=true /p:PublishProfile=FileSystem`，發行前先跑 `build.ps1`，測試沒過就不發行。
- 正式環境設定用 `Web.Release.config` 轉換；秘密設定檔（API Key、連線字串）**只放在伺服器上**，發行時不可覆蓋。
- repo 根目錄（`ReposRoot`）**放在站台目錄之外**，避免重新發行時被清掉，也避免被當成網頁直接存取。
- 部署文件要寫明：IIS 應用程式集區（.NET CLR v4.0、整合式管線）、集區帳號對 `ReposRoot` 的讀寫權限、伺服器需安裝 Git for Windows。

目前只做 **v0.1**。後面版本等 v0.1 發佈後再拆 Issue。

## 5. v0.1 的 Issue 清單

### #1 建立專案骨架
- 方案 `MiniGit.sln`，包含：
  - `MiniGit.Web`：ASP.NET MVC 5 專案（.NET 4.5）
  - `MiniGit.Tests`：MSTest 單元測試專案
- `.gitignore`（排除 `bin/`、`obj/`、`.vs/`、`*.user`、秘密設定檔；**不排除 `packages/`**）
- `README.md`：需求環境、如何用 Visual Studio 開啟與執行、如何跑測試
- 一個健康檢查頁 `/Health`，回傳 JSON `{"status":"ok"}`
- **驗收**：Visual Studio 開啟方案可直接 F5 執行；命令列建置與測試都通過；README 照著做能跑起來。

### #2 建置與測試腳本（CI 的前身）
- `build.ps1`（PowerShell，相容 Windows Server 預設版本）：依序執行 msbuild（警告視為錯誤）→ vstest，任一步失敗即以非 0 結束碼離開；不執行 nuget restore（離線，套件已在 `packages/`）
- 自動尋找 `msbuild.exe` 與 `vstest.console.exe`：先用 `vswhere.exe`（VS2017 以後內建於 `%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\`）找最新版 Visual Studio，找不到再退回 VS2015 的固定路徑；都找不到時印出清楚錯誤
- 結果輸出到 `artifacts/build-log.txt` 與測試結果檔（`.trx`）
- 加入 git `pre-push` hook 範例（`tools/hooks/pre-push`），push 前自動跑 `build.ps1`
- 之後平台有 Webhook（v0.4）時，由平台在 PR 建立／更新時呼叫此腳本，並把結果顯示在 PR 頁面
- **驗收**：`.\build.ps1` 成功時結束碼為 0；故意讓測試失敗時結束碼非 0，且 log 指出失敗的測試。不要降低檢查標準來讓它通過。

### #3 列出 repo
- `Web.config` 的 `appSettings` 設定 `ReposRoot`（repo 根目錄）；底下每個 bare repo（`*.git`）就是一個專案
- 首頁列出所有 repo 名稱
- **驗收**：測試中用暫存資料夾建立 bare repo（`git init --bare`），首頁能列出；根目錄不存在時顯示清楚的錯誤訊息。

### #4 瀏覽檔案樹與檔案內容
- `/{repo}/tree/{branch}/{*path}`：列出資料夾內容
- `/{repo}/blob/{branch}/{*path}`：顯示檔案內容（純文字；二進位檔顯示「無法預覽」）
- **安全要求**：repo 名稱、分支名、路徑都要驗證，防止路徑穿越（`..`）與指令注入
- **驗收**：正常瀏覽有測試；惡意輸入（`../`、特殊字元、以 `-` 開頭的分支名）有測試且被擋下。

### #5 commit 紀錄
- `/{repo}/commits/{branch}`：列出 commit（hash 前 7 碼、作者、時間、訊息），每頁 30 筆、可分頁
- **驗收**：測試涵蓋空 repo、多頁分頁。

### #6 發佈 v0.1.0
- 更新 `CHANGELOG.md`、README 使用說明
- 打 tag `v0.1.0`
- **驗收**：使用者 review 後合併並發佈。

> v0.1 還不需要資料庫；SQL Server / EF6 從 v0.2（使用者與權限）開始導入。

## 6. LLM 接口與使用統計（v0.4 實作，先了解設計）

### 6.1 接口設計
- 定義介面 `ILlmClient`，方法：`Task<LlmResult> ChatAsync(LlmRequest request)`。
- 實作 `OpenAiCompatibleClient`：用 `HttpClient` 呼叫 **OpenAI 相容的 Chat Completions API**（`POST {BaseUrl}/chat/completions`），預設對接公司內部的 OpenAI Web API；實際網址與格式差異以使用者提供的公司 API 文件為準。
- 設定放在 `Web.config` 的 `appSettings`：`Llm:BaseUrl`、`Llm:Model`、`Llm:ApiKey`、`Llm:TimeoutSeconds`。
  - repo 裡只放空白或假的值；真正的 API Key **絕對不可 commit**，用 `Web.config` 外部檔（`appSettings file="Llm.secret.config"`）並把該檔加入 `.gitignore`。
- .NET 4.5 預設可能不啟用 TLS 1.2：在 `Application_Start` 加上 `ServicePointManager.SecurityProtocol |= SecurityProtocolType.Tls12;`。
- 所有呼叫一律用 `async`/`await`，設定逾時；失敗時記錄錯誤但不讓整個頁面掛掉。
- 單元測試**不可呼叫真實 API**：用假的 `ILlmClient` 或攔截 `HttpMessageHandler` 回傳固定 JSON。

### 6.2 token 與耗時統計
每一次 LLM 呼叫都要寫一筆紀錄到 SQL Server 資料表 `LlmCallLog`（EF6 Migration 建立）：

| 欄位 | 說明 |
| --- | --- |
| `Id` | 主鍵 |
| `CalledAt` | 呼叫時間（UTC） |
| `Feature` | 哪個功能呼叫的，例如 `PrReview` |
| `UserName` | 觸發的使用者（若有） |
| `Model` | 實際使用的模型（取 API 回應中的 `model`） |
| `PromptTokens` | 回應 `usage.prompt_tokens` |
| `CompletionTokens` | 回應 `usage.completion_tokens` |
| `TotalTokens` | 回應 `usage.total_tokens` |
| `DurationMs` | 用 `Stopwatch` 量的總耗時（含網路） |
| `Success` | 是否成功 |
| `ErrorMessage` | 失敗原因（截斷至 500 字） |

- token 數**以 API 回傳的 `usage` 為準**，不要自己估算；若回應沒有 `usage`，欄位留 `NULL` 並在 PR 說明。
- **不要記錄 prompt 與回應的完整內容**（可能含程式碼或敏感資料），只記錄統計數字。
- 用裝飾者模式實作：`LoggingLlmClient : ILlmClient` 包住真正的 client，負責計時與寫紀錄，業務程式碼不用管統計。

### 6.3 統計頁 `/Admin/LlmUsage`
- 可選日期區間，顯示：呼叫次數、總 token（prompt / completion 分開）、平均與 P95 耗時、失敗率
- 依 `Feature`、`Model`、`UserName` 分組的表格
- 每日 token 用量的簡單長條圖
- 只有管理員能看（v0.2 的權限機制）

## 7. 每次開工時

1. `git pull` 取得最新 `main`
2. 告訴使用者這次要做哪張 Issue、預計怎麼做
3. 照第 3 節流程完成，最後回報：分支名稱、PR 連結或說明檔位置、建置與測試結果
