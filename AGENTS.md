# MiniGit：自建簡易 Git 平台（部門內部專案）

> 給 Codex 的專案說明與工作規則。請先完整讀完本檔再開始動手。

## 1. 專案目的

做一個類似 GitHub 的簡易程式碼託管網站，**主要目的是練習完整、正規的軟體開發流程**，並**用 C# 自己實作 Git 的核心功能**。
功能可以簡單，但每一步都必須照第 3 節的流程走，不可跳步。

- 這是**公司內部專案**，完成後部署在公司內網，供部門使用。
- 程式碼只放在公司內部環境，**不可推送到 GitHub 或任何外部服務**。
- 帳號、密碼、API Key、正式環境連線字串**不可 commit 進 repo**。
- 開發環境：Windows + Visual Studio（版本不限，需能建置 .NET Framework 4.5 專案）。**開發機沒有安裝 git.exe。**
- 部署目標：Windows Server + IIS + SQL Server（.NET Framework 4.5，不可升級版本）。**伺服器不安裝任何額外軟體。**

## 2. 技術選型（固定，不可自行更換）

| 項目 | 選擇 |
| --- | --- |
| 語言 / 框架 | C#，ASP.NET MVC 5，**.NET Framework 4.5** |
| IDE / 建置 | Visual Studio（版本不限）＋ MSBuild；目標框架固定為 **.NET Framework 4.5** |
| Git 核心 | **純 C# 自行實作**，放在類別庫 `MiniGit.Core`；**不呼叫 git.exe、不使用 LibGit2Sharp 或任何外部 Git 函式庫** |
| 資料庫 | SQL Server；開發時用 **SQL Server LocalDB** |
| ORM | Entity Framework 6（Code First + Migrations） |
| 測試 | MSTest（Visual Studio 內建），用 `vstest.console.exe` 執行 |
| 套件 | 只用 Visual Studio MVC 範本離線附帶的套件（MVC 5、EF6、Newtonsoft.Json、jQuery、Bootstrap），見下方「離線環境限制」 |
| CI | 先用本機建置腳本 `build.ps1`；平台具備 PR 功能後，改由平台自己觸發 |

### Git 核心實作原則
- 對外只暴露介面 `IGitRepository`（及相關介面），網站只依賴介面，不直接碰檔案格式。未來若要改用其他實作，網站不用改。
- 只用 .NET 4.5 內建類別：
  - SHA-1：`System.Security.Cryptography.SHA1`
  - zlib：`System.IO.Compression.DeflateStream` 只處理 raw deflate，**需自行處理 zlib 的 2 位元組標頭與 Adler-32 結尾**（讀取時略過標頭，寫入時補上標頭與 Adler-32）
- 必須與標準 Git 格式**完全相容**：Visual Studio 建立的 repo 要能被 MiniGit 讀取；MiniGit 寫出的 repo 要能被 Visual Studio 開啟。
- 檔案格式以 Git 官方文件為準（`gitformat-pack`、`gitprotocol-http`、`gitrepository-layout` 等）；**不確定格式細節時停下來問使用者，不要猜**。
- 所有 repo 名稱、分支名、路徑都要驗證，防止路徑穿越（`..`）；Git 物件內容一律視為不可信資料處理（長度上限、格式錯誤要有清楚例外）。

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
| LLM 設定 `Llm:*` | 同上 | 空白（功能停用） | 公司內部 API |
| 發行輸出路徑 | `FileSystem.pubxml` 的 `publishUrl` | `C:\MiniGitPublish` | 由使用者在本機設定，不 commit |

規則：
- repo 內只放範本：`connectionStrings.example.config`、`appSettings.example.config`；真正的 `connectionStrings.config`、`appSettings.config` 加入 `.gitignore`。README 說明「第一次執行請複製範本並改名」。
- 啟動時檢查必要設定是否存在、`ReposRoot` 是否可讀寫，缺少時顯示清楚的錯誤頁，而不是丟出例外。
- 資料庫優先使用 **Windows 整合驗證**（`Integrated Security=True`，以 IIS 應用程式集區帳號登入），連線字串裡就不會有密碼；公司不允許時才改用 SQL 帳號。
- 發行設定 `DeleteExistingFiles` 必須為 `false`，且兩個實際設定檔**不列為發行內容**，確保重新發行不會覆蓋或刪掉伺服器上的設定。

### 注意事項
- 專案使用傳統格式 `.csproj`（ASP.NET MVC 5 on .NET Framework 不支援 SDK 格式的 Web 專案）。**傳統 `.csproj` 不會自動加入新檔案**：新增任何 `.cs`、`.cshtml`、`.config`、測試資料檔，都要同步加進 `.csproj`，否則建置不會包含。
- 目標框架固定 `v4.5`，**不可自行升級**；只能使用 .NET 4.5 內建的 API。
- C# 語法以目前安裝的編譯器為準，但**不可使用需要額外套件的語法**（例如 tuple 需要 `System.ValueTuple`，離線無法取得）。不確定時用 C# 6 相容寫法。

## 3. 開發流程規則（必須遵守）

開發機**沒有 git.exe**，所以版本控管操作由使用者在 **Visual Studio 的 Team Explorer** 進行，Codex 負責程式與文件。

| 步驟 | 誰做 | 怎麼做 |
| --- | --- | --- |
| 開分支 | 使用者 | Team Explorer 從 `main` 建立 `feature/<issue編號>-<簡短英文描述>` |
| 寫程式與測試 | Codex | 一次只做一張 Issue |
| 本機驗證 | Codex | 執行 `build.ps1`，建置與測試都要通過 |
| PR 說明 | Codex | 寫在 `docs/pr/<分支名>.md` |
| commit | 使用者 | 依 PR 說明檔中建議的 commit 訊息，在 Team Explorer commit |
| review 與合併 | 使用者 | review 說明檔與變更後，在 Team Explorer 合併回 `main` |
| 版本 tag | 使用者 | 在 Team Explorer 建立 tag（如 `v0.1.0`） |

規則：
1. **一次只做一張 Issue**（見第 5 節）。開始前先確認驗收標準與目前所在分支（請使用者告知）。
2. **不要嘗試執行任何 git 指令**，也不要自行下載或安裝 git。
3. **每個功能都要有測試**。送 PR 前確認 `build.ps1` 通過（若無法執行，改用 Visual Studio 的「開發人員命令提示字元」執行 msbuild 與 vstest，並回報原因）。
4. **PR 說明檔格式**（`docs/pr/<分支名>.md`）：
   - 對應 Issue
   - 做了什麼（條列）
   - 建議的 commit 訊息（Conventional Commits：`feat:`、`fix:`、`test:`、`docs:`、`refactor:`、`chore:`；變更較多時拆成數個，並列出各自包含的檔案）
   - 資料庫是否有 Migration
   - 怎麼測試
   - 需要 reviewer 特別看的地方
5. **不要自行合併或宣稱已合併**，等使用者 review。
6. 每完成一個版本，更新 `CHANGELOG.md`。
7. 遇到需求不清楚、或要做的事超出目前 Issue 範圍，**停下來問使用者**，不要自行擴充。
8. 平台具備 push 與 PR 功能（v0.4）後，改用平台本身管理這個專案的程式碼（用自己做的系統管理自己）。

## 4. 版本路線圖

| 版本 | 功能 | 練習重點 |
| --- | --- | --- |
| v0.1 | Git 物件讀取（loose object、packfile、refs）；網頁列出 repo、瀏覽檔案、commit 紀錄 | 專案骨架、檔案格式解析、測試 |
| v0.2 | diff 顯示（自行實作 Myers 演算法）、使用者登入、repo 讀寫權限 | 演算法、驗證、資料庫設計、EF Migration |
| v0.3 | Smart HTTP 協定：讓 Visual Studio 能 **clone / fetch**（upload-pack，產生 packfile） | 網路協定、串流處理 |
| v0.4 | Smart HTTP 協定：讓 Visual Studio 能 **push**（receive-pack，解析 packfile 與 delta）；建立 PR、留言、fast-forward 合併 | 協定、資料一致性、狀態流程 |
| v0.5 | 無衝突的三方合併（有衝突時拒絕並提示在本機解決）；LLM 接口與統計（第 6 節）；PR 建立時 AI 自動 review；PR 觸發 `build.ps1` 並顯示結果 | 演算法、外部 API 整合、非同步 |
| v1.0 | 檔案系統發行 ＋ IIS 部署文件、資料庫與 repo 備份 | 部署與維運 |

### 部署方式（沿用使用者現行做法）
- 使用 Visual Studio 的**檔案系統發行**：發行設定檔 `Properties/PublishProfiles/FileSystem.pubxml`，Release 組態，輸出到本機資料夾，再複製到 IIS 站台目錄。
- 同時提供命令列版本（寫在 `publish.ps1`）：`msbuild MiniGit.Web\MiniGit.Web.csproj /p:Configuration=Release /p:DeployOnBuild=true /p:PublishProfile=FileSystem`，發行前先跑 `build.ps1`，測試沒過就不發行。
- 正式環境設定用 `Web.Release.config` 轉換；秘密設定檔（API Key、連線字串）**只放在伺服器上**，發行時不可覆蓋。
- repo 根目錄（`ReposRoot`）**放在站台目錄之外**，避免重新發行時被清掉，也避免被當成網頁直接存取。
- 部署文件要寫明：IIS 應用程式集區（.NET CLR v4.0、整合式管線）、集區帳號對 `ReposRoot` 的讀寫權限。**伺服器不需安裝 git。**

目前只做 **v0.1**。後面版本等 v0.1 完成後再拆 Issue。

## 5. v0.1 的 Issue 清單

### #1 建立專案骨架
- 方案 `MiniGit.sln`，包含：
  - `MiniGit.Core`：類別庫（.NET 4.5），Git 核心
  - `MiniGit.Web`：ASP.NET MVC 5 專案（.NET 4.5），參考 `MiniGit.Core`
  - `MiniGit.Tests`：MSTest 單元測試專案
- `.gitignore`（排除 `bin/`、`obj/`、`.vs/`、`*.user`、秘密設定檔、`artifacts/`；**不排除 `packages/`**）
- 設定檔範本（見「設定值預留」）
- `README.md`：需求環境、如何用 Visual Studio 開啟與執行、如何跑測試、如何用 Team Explorer 操作分支
- 一個健康檢查頁 `/Health`，回傳 JSON `{"status":"ok"}`
- **驗收**：Visual Studio 開啟方案可直接 F5 執行；命令列建置與測試都通過；README 照著做能跑起來。

### #2 建置與測試腳本
- `build.ps1`（PowerShell，相容 Windows Server 預設版本）：依序執行 msbuild（警告視為錯誤）→ vstest，任一步失敗即以非 0 結束碼離開；不執行 nuget restore
- 自動尋找 `msbuild.exe` 與 `vstest.console.exe`：先用 `vswhere.exe`（VS2017 以後內建於 `%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\`）找最新版 Visual Studio，找不到再退回 VS2015 的固定路徑；都找不到時印出清楚錯誤
- 結果輸出到 `artifacts/build-log.txt` 與測試結果檔（`.trx`）
- **驗收**：成功時結束碼為 0；故意讓測試失敗時結束碼非 0，且 log 指出失敗的測試。不要降低檢查標準來讓它通過。

### #3 Git 物件基礎：zlib、雜湊與 loose object
- `Zlib`：解壓（略過標頭、驗證 Adler-32）與壓縮（補標頭與 Adler-32）
- `ObjectId`：40 字元十六進位 SHA-1 的表示、解析、比較
- 讀取 loose object（`objects/xx/yyyy…`），解析物件標頭（類型、長度）
- 解析 `commit`（tree、parents、author、committer、message）、`tree`（模式、名稱、ObjectId）、`blob`
- **測試工具 `TestRepoBuilder`**：在暫存資料夾寫出標準格式的 repo（loose object、`HEAD`、`refs/heads/*`），讓後續測試不必依賴 git.exe
- **驗收**：用 `TestRepoBuilder` 建立 repo 再讀回，內容與雜湊一致；已知內容的 blob 雜湊與標準 Git 計算結果相同（例如空 blob 的雜湊為 `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391`）；損壞的物件會丟出清楚的例外。

### #4 refs 與 packfile 讀取
- refs：`HEAD`（含 symbolic ref）、`refs/heads/*`、`refs/tags/*`、`packed-refs`
- packfile：`.idx`（version 2）查找、`.pack` 讀取，支援 `OFS_DELTA` 與 `REF_DELTA`
- 統一的物件讀取：先找 loose object，再找 packfile
- 測試資料：packfile 無法用 `TestRepoBuilder` 簡單產生時，**停下來請使用者提供**——由使用者在 Visual Studio 建立一個小 repo、用 Team Explorer clone 一份（clone 會產生 packfile），再把該 `.git` 資料夾複製到 `MiniGit.Tests/Fixtures/`
- **驗收**：能完整讀出使用者提供的 fixture repo 中所有 commit、tree、blob；delta 物件還原內容正確。

### #5 列出 repo 與瀏覽檔案
- 首頁列出 `ReposRoot` 底下所有 bare repo（`*.git`）
- `/{repo}/tree/{branch}/{*path}`：列出資料夾內容
- `/{repo}/blob/{branch}/{*path}`：顯示檔案內容（純文字；二進位檔顯示「無法預覽」；超過 1 MB 顯示「檔案過大」）
- **安全要求**：repo 名稱、分支名、路徑都要驗證，防止路徑穿越
- **驗收**：正常瀏覽有測試；惡意輸入（`../`、特殊字元）有測試且被擋下；`ReposRoot` 不存在時顯示清楚錯誤。

### #6 commit 紀錄
- `/{repo}/commits/{branch}`：從分支頂端沿第一個 parent 往回列出 commit（hash 前 7 碼、作者、時間、訊息），每頁 30 筆、可分頁
- **驗收**：測試涵蓋空 repo、多頁分頁、merge commit。

### #7 整合驗證與 v0.1 收尾
- 使用者把 Visual Studio 建立的真實 repo（bare）放進 `ReposRoot`，在網頁上完整瀏覽
- 更新 `CHANGELOG.md`、README 使用說明
- **驗收**：使用者手動驗證通過後，由使用者建立 tag `v0.1.0`。

> v0.1 還不需要資料庫；SQL Server / EF6 從 v0.2（使用者與權限）開始導入。

## 6. LLM 接口與使用統計（v0.5 實作，先了解設計）

### 6.1 接口設計
- 定義介面 `ILlmClient`，方法：`Task<LlmResult> ChatAsync(LlmRequest request)`。
- 實作 `OpenAiCompatibleClient`：用 `HttpClient` 呼叫 **OpenAI 相容的 Chat Completions API**（`POST {BaseUrl}/chat/completions`），預設對接公司內部的 OpenAI Web API；實際網址與格式差異以使用者提供的公司 API 文件為準。
- 設定放在 `appSettings.config`：`Llm:BaseUrl`、`Llm:Model`、`Llm:ApiKey`、`Llm:TimeoutSeconds`。真正的 API Key **絕對不可 commit**。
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
- 每日 token 用量的簡單長條圖（HTML/CSS 或 SVG）
- 只有管理員能看（v0.2 的權限機制）

## 7. 每次開工時

1. 請使用者確認：已在 Team Explorer 取得最新 `main`，並切到這次 Issue 的分支
2. 告訴使用者這次要做哪張 Issue、預計怎麼做
3. 照第 3 節流程完成，最後回報：PR 說明檔位置、建置與測試結果、需要使用者手動做的步驟（commit、提供測試資料等）
