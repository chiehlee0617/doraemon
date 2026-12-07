# Jarvis 課級 AI Engineering Platform 規劃

## 1. 專案定位

Jarvis 不應只是一個統一申請與使用 LLM API Key 的平台，而應逐步發展成為：

> **課級 AI Engineering Platform：協助工程師完成日常工作、累積團隊知識，並在安全可控的邊界內持續改善。**

核心價值分成四個方向：

| 核心方向 | 目標 | 說明 |
|---|---|---|
| Assist | 協助日常工作 | 搜尋程式碼、查詢系統資訊、分析問題及整理資料 |
| Accumulate | 累積團隊知識 | 將個人經驗、問題處理紀錄及 SOP 轉成可重複使用的知識 |
| Improve | 持續改善 | 從使用回饋與失敗案例中找出知識缺口，改善 Skill / Workflow |
| Governance / Boundary | 管理使用邊界 | 控管資料、工具、權限、執行動作、版本及稽核紀錄 |

**核心原則：共用平台、分開管理、知識共享、權限隔離。**

---

## 2. 整體 Roadmap

建議分成 Phase 0 至 Phase 3。Governance / Boundary 不應等到後期才處理，而是��有階段都要具備的橫向能力。

| 階段 | 名稱 | 主要目標 | 主要產出 |
|---|---|---|---|
| Phase 0 | Workflow Discovery | 找出值得導入 AI 的真實工作流程 | 訪談紀錄、Workflow Inventory、Opportunity Matrix、MVP 清單 |
| Phase 1 | AI Enablement | 將高價值工作導入 AI | MCP、Skill、Agent、Workflow |
| Phase 2 | Knowledge Accumulation | 將個人經驗轉成團隊可重用知識 | Knowledge Base、Skill Registry、Feedback / Review 流程 |
| Phase 3 | Self-learning / Improvement | 根據使用情況持續改善 | 知識缺口分析、Skill 改善建議、Workflow 優化 |

### Phase 0：Workflow Discovery

**目標：先了解工程師實際怎麼工作，再決定要開發什麼 AI 功能。**

不要直接問「你想要什麼 AI 功能」，而是請受訪者描述最近一次真實執行的工作，找出其中重複、耗時且可驗證的步驟。

#### 2.1 訪談對象與方式

- 建議先訪談 5–8 位不同工作類型的工程師。
- 每位約 30 分鐘。
- 涵蓋 DevOps、系統開發、資料庫、系統維運及跨系統支援等工作。
- 盡量請受訪者展示最近一次實際操作，而不是只描述理想情境。

#### 2.2 訪談問題

**工作內容**
1. 每天或每週有哪些固定工作？
2. 最近一次執行這���工作的情況是什麼？
3. 這項工作通常由什麼事件觸發？
4. 多久執行一次？每次大約花多少時間？

**操作流程**
5. 執行時會使用哪些系統、工具或資料來源？
6. 通常會依照哪些步驟處理？
7. 是否有 SOP 或固定判斷方式？
8. 哪些步驟每次都要重複做？

**痛點與 AI 機會**
9. 哪個步驟最花時間，或最容易出錯？
10. 是否需要在多個系統間切換、複製或整理資料？
11. 哪些步驟可以交給 AI 查詢、比對、分析或產生報告？
12. 哪些步驟仍然需要工程師判斷或核准？

**結果驗證**
13. 怎麼知道這次處理結果是正確的？
14. 是否有歷史案例、標準答案或 Owner 可以確認？
15. 如果 AI 給出錯誤結果，會造成什麼影響？

#### 2.3 Workflow Inventory

訪談後應建立統一的 Workflow Inventory，不要只留下訪談逐字稿。

| 欄位 | 說明 |
|---|---|
| Workflow | 工作流程名稱 |
| Trigger | 觸發條件 |
| Frequency | 執行頻率 |
| Time per Run | 每次執行時間 |
| Systems / Data Sources | 使用的系統及資料來源 |
| Steps | 實際操作步驟 |
| Output | 最終產出 |
| Pain Points | 目前痛點 |
| Repetition | 重複程度 |
| Standardization | 流程標準化程度 |
| Verifiability | 結果是否可驗證 |
| Estimated Time Saving | 預估可節省工時 |
| Data Accessibility | 所需資料是否容易取得 |
| Risk | AI 判斷或執行錯誤的風險 |
| Priority | 導入優先順序 |

#### 2.4 AI Opportunity 評估

先用以下五個面向評估，每項 1–5 分：

| 評估面向 | 1 分 | 5 分 |
|---|---|---|
| Frequency | 很少執行 | 每天或每週固定執行 |
| Repetition | 每次流程差異很大 | 大部分步驟固定重複 |
| Standardization | 沒有明確流程 | 有 SOP 或固定判斷方式 |
| Verifiability | 很難確認正確性 | 有明確標準或可由 Owner 確認 |
| Time Saving | 幾乎無法節省時間 | 預期可大幅減少人工時間 |

資料取得難度與風險建議另外列為導入門檻，不要只看總分。即使分數高，如果資料無法安全取得或錯誤風險過高，也不適合直接自動化。

#### 2.5 建議優先訪談的工作類型

- **DevOps：** Alert Review、Log Analysis、K8s Troubleshooting、部署檢查、週報整理。
- **System Development：** Repo Code Search、API / DAO 查找、相似程式碼搜尋、Impact Analysis。
- **Database：** SQL 查詢、慢查詢分析、DB 連線問題排查、資料字典查詢。
- **System Maintenance：** 定期檢查、異常追蹤、問題重現及維運 SOP。
- **Knowledge Sharing：** 跨系統查詢、文件搜尋、新人接手、歷史問題查詢。
- **Reporting：** 定期資料彙整、狀態報告、問題追蹤與跨團隊通知。

#### 2.6 Phase 0 交付成果

1. Interview Guide：統一訪談方式。
2. Workflow Inventory：課內工作流程清單。
3. AI Opportunity Matrix：工作流程評分及排序。
4. MVP Shortlist：第一批適合導入 AI 的工作。
5. Shared Capability Map：辨識不同團隊是否有相同需求，以規劃共用 MCP / Skill。

---

### Phase 1：AI Enablement

**目標：讓 Jarvis 開始協助工程師完成實際工作。**

優先選擇 Phase 0 中高頻率、重複性高、流程固定且結果可驗證的工作。

#### 3.1 可優先發展的能力

| 類別 | AI 能力 | 範例 |
|---|---|---|
| Code Assistant | 程式碼理解與搜尋 | 搜尋 API、DAO、相似實作、分析變更影響 |
| DevOps Assistant | 維運問題調查 | 查詢 Pod 狀態、Events、Logs、Metrics |
| Database Assistant | 資料庫協助 | SQL 解釋、慢查詢分析、資料表欄位查詢 |
| Knowledge Search | 內部知識搜尋 | 搜尋 SOP、系統架構、部署文件及歷史問題 |
| Reporting Assistant | 自動整理報告 | Alert 週報、問題追蹤、工作摘要 |

#### 3.2 MCP、Skill、Agent 的分工

| 元件 | 責任 | 例子 |
|---|---|---|
| MCP | 提供系統資料與操作工具 | Prometheus MCP、Kubernetes MCP |
| Skill | 定義特定工作的知識、步驟與判斷方式 | K8s OOM Investigation |
| Agent | 根據任務決定如何使用工具與 Skill，整合結果 | Alert Investigation Agent |
| Workflow | 定義完整任務的觸發、執行及交付流程 | 每週自動產生 Alert 週報 |

**簡單理解：MCP 提供工具，Skill 定義做法，Agent 負責調度與整合，Workflow 負責串起完整流程。**

#### 3.3 建議的第一批 MCP

| MCP | 主要資料或能力 |
|---|---|
| Kubernetes MCP | Pod、Deployment、Events、Container Status、Logs |
| Prometheus MCP | Instant Query、Range Query、CPU、Memory、Restart |
| Loki MCP | 查詢及篩選系統 Logs |
| Git MCP | 查詢 Commit、程式碼變更及相關 Repo |
| CI/CD MCP | 查詢部署紀錄、Pipeline 狀態 |
| Database MCP | 依權限查詢資料庫資訊及指定資料 |

MCP 應以獨立服務及清楚的權限範圍管理，避免每個人各自實作相同功能。

---

### Phase 2：Knowledge Accumulation

**目標：讓 AI 使用過程中產生的有效知識能夠被保留下來，成為團隊資產。**

#### 4.1 Knowledge Base

建議累積以下知識：

- **Troubleshooting Cases：** 問題現象、調查過程、根因及解法。
- **SOP：** 經人工確認的標準操作流程。
- **System Knowledge：** 系統架構、服務關係、API、DAO、資料表及欄位說明。
- **Business Knowledge：** 業務名詞、規則、判斷條件。
- **Skill Knowledge：** Skill 的用途、輸入、輸出、限制及使用範例。

#### 4.2 Skill Registry

所有共用 Skill 建議具備基本管理資訊：

| 欄位 | 說明 |
|---|---|
| Skill Name | 名稱 |
| Description | 功能及適用情境 |
| Owner | 維護負責人 |
| Version | 版本 |
| Input / Output | 輸入及輸出格式 |
| Required MCP | 依賴的 MCP |
| Permission Scope | 所需權限 |
| Status | Draft / Review / Published / Deprecated |
| Last Reviewed | 最近審查時間 |

#### 4.3 Knowledge Contribution

建議建立人工確認流程：

1. AI 完成調查或產生建議。
2. 工程師或系統 Owner 確認結果。
3. 將已確認的 Root Cause、Resolution、Preventive Action 整理成知識。
4. 經 Review 後加入 Knowledge Base。
5. 後續相似問題可檢索並引用此案例。

不要直接把 AI 未經驗證的推論寫成正式知識。

---

### Phase 3：Self-learning / Self-improvement

**目標：讓 Jarvis 能從使用情況中發現改善機會，而不是只被動等待工程師提需求。**

可發展的方向：

- 分析常見問題及使用者反覆詢問的主題。
- 找出目前 Knowledge Base 缺少的內容。
- 找出經常失敗或需要人工介入的 Skill。
- 根據使用者回饋提出 Skill 修改建議。
- 找出多個團隊重複開發的 MCP / Skill。
- 主動提出可以自動化的工作流程。

建議採用受控改善流程：

**收集使用紀錄與回饋 → 分析失敗案例 → 提出改善建議 → Owner Review → 測試 → 發布新版本**

Self-learning 不代表 AI 可以自行修改正式 Skill、權限或系統設定。正式變更仍需經過負責人審核。

---

## 3. Governance / Boundary：跨階段治理

治理機制必須從 Phase 1 開始設計，而不是等到平台成熟後才補上。

| 管理面向 | 建議規範 |
|---|---|
| Data Boundary | 定義 AI 可以讀取哪些資料、Repo、Namespace 及資料庫 |
| Tool Permission | 每個 MCP 使用獨立身分與最小權限 |
| Action Boundary | 區分 Read、Write、Execute；高風險動作需要人工核准 |
| Knowledge Scope | 定義知識適用的系統、團隊及使用範圍 |
| Skill Ownership | 每個正式 Skill 都要有 Owner |
| Version Control | MCP / Skill 要有版本及變更紀錄 |
| Review Process | 正式發布前需經過測試及審查 |
| Audit Log | 記錄使用者、Agent、工具呼叫及執行結果 |
| Cost Management | 追蹤 LLM Token、API 使用量及成本 |

### 建議的權限分級

| 等級 | 能力 | 建議 |
|---|---|---|
| Level 1 | Read | 可查詢資料、讀取 Logs、Metrics |
| Level 2 | Analyze | 可分析資料、產生診斷與建議 |
| Level 3 | Write | 可建立工單、更新指定紀錄；需授權 |
| Level 4 | Execute | 可重啟服務、修改資源或執行部署；需明確人工核准 |

初期應以 Read-only MCP 為主。不要一開始就讓 Agent 自動重啟 Pod、修改資源或執行部署。

---

## 4. MVP 示範：Weekly Prometheus Alert Investigation

這是一個適合拿來驗證 Jarvis 價值的 DevOps 場景。

### 4.1 現況與痛點

值班人員每週需要：

1. 回顧過去一週的 Prometheus Alerts。
2. 整理 Alert 發生時間、次數及影響系統。
3. 逐一聯絡系統 Owner，請 Owner 協助確認原因。
4. 整理 Owner 回覆。
5. 產生每週 Alert Report。

目前的痛點：

- 需要人工查詢及整理大量 Alert。
- 需要切換 Prometheus、Kubernetes、Loki 等系統。
- 每個 Alert 都可能需要人工追查。
- Owner 回覆分散，難以累積成歷史知識。
- 同類型問題可能每週重複調查。

### 4.2 預期 AI 流程

```text
Weekly Scheduler
       |
       v
Collect Alerts (Past 7 Days)
       |
       v
Normalize / Deduplicate / Group
       |
       v
Identify System Owner
       |
       v
Alert Investigation Agent
       |
       +------ Prometheus MCP
       |
       +------ Kubernetes MCP
       |
       +------ Loki MCP
       |
       +------ Git / CI-CD MCP
       |
       +------ Historical Knowledge
       |
       v
Generate Investigation Result
       |
       +------ Confirmed
       |
       +------ Suspected
       |
       +------ Unknown
       |
       v
Generate Weekly Alert Report
       |
       v
Owner Review / Follow-up
       |
       v
Human-confirmed Root Cause
       |
       v
Knowledge Base
```

### 4.3 Investigation Skills 範例

| Skill | 調查方向 |
|---|---|
| `k8s-oom-investigation` | 查詢 OOM、Container 狀態、Memory Metrics、Events、Logs |
| `high-cpu-investigation` | 查詢 CPU 使用趨勢、Pod 負載及相關 Logs |
| `pod-restart-investigation` | 查詢 Restart Count、Events、Container Termination Reason |
| `http-error-investigation` | 查詢 HTTP Error Rate、相關服務 Logs 及近期部署 |
| `latency-investigation` | 查詢 Response Time、流量及相關依賴服務 |
| `disk-usage-investigation` | 查詢磁碟使用率及容量變化 |

### 4.4 調查結果格式

每個 Alert 的 AI 調查結果建議包含：

| 欄位 | 說明 |
|---|---|
| Alert | Alert 名稱及標籤 |
| System / Owner | 所屬系統及負責人 |
| Time Range | 發生及持續時間 |
| Summary | 異常摘要 |
| Findings | AI 調查發現 |
| Evidence | 支持判斷的 Metrics、Logs、Events、部署紀錄 |
| Possible Root Cause | 可能根因 |
| Confidence / Status | Confirmed、Suspected 或 Unknown |
| Recommendation | 建議後續檢查或處理方式 |
| Owner Follow-up | 是否需要 Owner 協助確認 |

**重要：AI 的推論不能直接當成已確認根因。**  
沒有足夠證據時，應標示為 Suspected 或 Unknown，並清楚列出還缺少哪些資訊。

### 4.5 每週報告內容

建議報告包含：

1. Overall Summary：本週整體 Alert 狀況。
2. Alert Trend：發生次數、持續時間及趨勢。
3. Top Alerts：最常發生或影響較大的 Alert。
4. AI Investigation：調查摘要及可能原因。
5. Evidence：支持 AI 判斷的證據。
6. Owner Follow-up：需要系統 Owner 協助確認的項目。
7. Unresolved Issues：尚未釐清或持續發生的問題。
8. Knowledge Update：本週新增或更新的已確認案例。

### 4.6 分階段實作

| 階段 | 功能 | 驗證目標 |
|---|---|---|
| MVP 1 | 收集過去一週 Alerts、去重、分類及產生統計 | 資料完整性及報表正確性 |
| MVP 2 | 串接 Prometheus / Kubernetes，針對指定 Alert 自動調查 | AI 是否能找到有用證據 |
| MVP 3 | 加入 Loki、Git、CI/CD 及歷史案例 | 是否能縮短人工調查時間 |
| MVP 4 | 整合 Owner 回覆及知識庫 | 是否能累積可重用的確認案例 |

建議先用過去真實的 OOMKilled 案例做 MVP，將 AI 調查結果與工程師或 Owner 最後確認的根因比對，評估準確度與節省工時。

### 4.7 必須先確認的資料問題

Alertmanager 的當前 firing / resolved 狀態不一定能完整回溯七天歷史。實作前要確認：

- 是否有 Alert 歷史資料儲存機制。
- 是否將 Alert event 寫入資料庫、Loki 或其他系統。
- 是否能取得每筆 Alert 的開始、結束、Labels 及持續時間。
- Prometheus 是否有集中式查詢入口，或各 Kubernetes Cluster 各自部署。
- 若有 Thanos、VictoriaMetrics 或 Mimir，是否可作為跨 Cluster 的統一查詢來源。

---

## 5. Kubernetes MCP 與 Prometheus MCP 設計原則

### 5.1 Kubernetes MCP

建議使用 Kubernetes Python Client。

連線方式：

- MCP 部署在 Kubernetes Pod 內：使用 In-cluster Config。
- 本機開發：使用 kubeconfig。

可先提供以下 Read-only Tools：

| Tool | 功能 |
|---|---|
| `list_pods` | 列出指定 Namespace 的 Pods |
| `get_pod_status` | 取得 Pod 狀態 |
| `get_pod_events` | 查詢 Pod 相關 Events |
| `get_pod_logs` | 取得 Container Logs |
| `get_deployment` | 查詢 Deployment 狀態 |
| `get_container_status` | 查詢 Container 狀態及終止原因 |

權限原則：

- 使用專用 ServiceAccount。
- 使用最小化 RBAC。
- 只授予必要的 `get`、`list` 權限。
- 讀取 Pod Logs 需要對 `pods/log` 授予 `get` 權限。
- 限制可存取的 Namespace。
- 不使用 `cluster-admin`。

### 5.2 Prometheus MCP

透過 Prometheus HTTP API 提供查詢能力：

- `/api/v1/query`：Instant Query。
- `/api/v1/query_range`：Range Query。

可先提供：

| Tool | 功能 |
|---|---|
| `query_instant` | 查詢單一時間點的 Metric |
| `query_range` | 查詢一段時間的 Metric |
| `get_pod_memory` | 查詢 Pod Memory 使用量 |
| `get_pod_cpu` | 查詢 Pod CPU 使用量 |
| `get_pod_restart` | 查詢 Pod Restart 次數 |

安全及穩定性原則：

- Prometheus Endpoint 由平台設定，不讓 LLM 任意指定 URL。
- 對 Namespace、Pod、Cluster 設定允許範圍。
- 限制查詢時間區間、Step、資料量及 Timeout。
- 對輸入 Label 做驗證及安全處理。
- 避免直接開放不受限制的任意 PromQL。
- 加入 Authentication、Retry 及 Audit Log。
- 多 Cluster 環境應有 Cluster / Prometheus Endpoint Registry。

### 5.3 MCP 部署與整合

建議 MCP 作為獨立服務部署，再由 Jarvis 的 MCP Registry 管理與註冊。

- MCP Layer：提供工具及資料存取。
- Skill Layer：定義調查方法。
- Agent Layer：決定調用哪些工具與 Skill，整合調查結果。
- Jarvis Platform：管理使用者、權限、註冊、版本及稽核。

若 MCP 要部署為遠端服務，應使用 Jarvis 支援的遠端 MCP Transport；不要將本機 STDIO 模式直接當成 Kubernetes Service 使用。

---

## 6. 建議執行順序

| 順序 | 工作 | 產出 |
|---|---|---|
| 1 | 訪談課內工程師 | Interview Notes |
| 2 | 整理工作流程 | Workflow Inventory |
| 3 | 評估導入價值及風險 | AI Opportunity Matrix |
| 4 | 選定 1–2 個 MVP | MVP Scope |
| 5 | 確認資料來源及權限 | Data / Permission Design |
| 6 | 開發必要 MCP | MCP Services |
| 7 | 建立對應 Skill 與 Agent Workflow | 可執行的 AI 工作流程 |
| 8 | 用真實案例驗證 | Accuracy、節省工時、人工介入率 |
| 9 | 建立知識回饋流程 | Knowledge Base / Skill Registry |
| 10 | 擴大到其他團隊與工作情境 | Jarvis 共用能力 |

## 7. 成效衡量指標

不要只用使用次數衡量 Jarvis 的價值，建議同時觀察：

| 面向 | 指標 |
|---|---|
| 使用情況 | 活躍使用者數、每週任務數、Skill 使用次數 |
| 效率 | 平均任務完成時間、節省工時、人工操作步驟減少量 |
| 品質 | AI 結果正確率、證據充分率、人工修正率 |
| 自動化 | 無需人工介入即可完成的任務比例 |
| 知識累積 | 新增已確認案例數、知識重用次數 |
| 共用程度 | 跨團隊共用 MCP / Skill 數量 |
| 治理 | 權限違規事件、未經核准的寫入或執行事件 |

---

## 8. 給管理層的重點摘要

Jarvis 的規劃不應從「要開發哪些 AI 功能」開始，而應先盤點課內工程師的實際工作流程，找出高頻率、重複性高、流程固定且結果可驗證的工作，再逐步導入 AI。

整體發展分成四個階段：

1. **Workflow Discovery：** 了解工程師工作，找出 AI 導入機會。
2. **AI Enablement：** 透過 MCP、Skill、Agent 將 AI 導入日常工作。
3. **Knowledge Accumulation：** 將已確認的調查結果與處理經驗累積成團隊知識。
4. **Self-improvement：** 從使用紀錄及回饋中找出改善機會，持續優化 Skill 與 Workflow。

而 Governance / Boundary 必須橫跨所有階段，確保資料、工具、權限及 AI 執行動作都在可控範圍內。

**最終目標：讓 Jarvis 從單純的 LLM 使用平台，逐步成為能協助工程師工作、共享團隊知識，並持續改善工程效率的課級 AI Engineering Platform。**
