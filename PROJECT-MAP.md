# GigaNexus 全專案架構地圖與彼此對應關係 (PROJECT-MAP)

> **最後更新**：2026-12-18(開發方向改以內部資安、資訊為主,另繼續 giga-MES;員工入口網 giga-Portal 停止實作,改架在其他平台、由其他工程師負責,測試區維持現況;甘特圖 W5 暫停)。2026-10-30(NetOps 資訊網通管理系統納入工作區:規劃接入 Gateway〔`/netops/`、`netops-api` :51292〕,前後端分離、登入改單一入口,第一版資料存檔案、未來改由服務寫入資料庫;見 NetOps/docs/ARCHITECTURE.md;甘特圖 W12)。2026-10-28(RustIt P7 軟體派送收尾文件:程式全部合併 RustIt develop 並上測試區〔P7-1~P7-6、收尾 !56 / !57、Agent 0.9.2、0.9.3;migration 0009 套件 `timeout_sec`、0010 撤回套件釋放安裝檔路徑,皆已套用〕,軟體庫與版本檔目錄測試 / 正式分開〔NAS `RustIT\test\`、`RustIT\prod\`〕;Agent 0.9.3 已上 pilot 環、VM 重驗進行中;Gateway ENDPOINT-AGENT-GUIDE v0.13 補批次清單 `GET /batches`、`timeout_sec`、`deferred`、`installed_version`、`INSTALL_BUSY`)。2026-10-22(RustIt P7 軟體派送部分上測試區:P7-1 後端〔軟體目錄、兩人覆核、批次第二人核可、套件下載 API〕與 P7-2 / P7-3 Agent 0.9.0〔software.install / uninstall、電池 / 計量網路延後、system.reboot 與取消、本機重開機上限、`[software]` 信任清單〕已合併;P7-4 NAS 掛載待帳密、P7-5 GigaItApp 畫面與 VM 驗收進行中;RUNBOOK 加軟體派送失敗處理與簽章者換新;Gateway ENDPOINT-AGENT-GUIDE v0.12)。2026-10-21(RustIt P6 升級測試區完成:版本登錄與發佈環、Watchdog 升級 Agent / Agent 替換 Watchdog、自動還原、主機 2 Windows Runner + 人工簽章,Agent 0.8.2 / Watchdog 0.3.2 已發佈;GigaItApp「Agent 版本」頁;Gateway ENDPOINT-AGENT-GUIDE v0.11)。2026-10-20(RustIt P5 監測測試區完成:P5-2 Watchdog 0.1.0 / Agent 0.6.0 VM 驗收通過;P5-3 GigaItApp 監測畫面〔健康欄、健康與 Agent Tab、告警 Tab、關閉告警〕上測試區;Gateway ENDPOINT-AGENT-GUIDE v0.10)。2026-10-19(RustIt P5 監測:P5-1 健康摘要、資產變更事件、告警上測試區;P5-2 Watchdog(`RustAgent/crates/watchdog`,與 Agent 互相看守、監控 MSI 含兩個服務)待 VM 驗收;P5-3 GigaItApp 告警畫面暫停)。2026-10-16(RustIt E6 資料範圍依公司上測試區:端點管理 API 依內部 Token 的 `cos` 只看所屬公司的電腦,範圍外回 404;全部公司角色 `ENDPOINT_SCOPE_ALL_ROLES`〔測試區 it-admin〕;電腦所屬公司依憑證 FQDN / 回報網域自動判定或 IT 指定〔`PUT /api/endpoint/devices/{id}/company`〕;migration 0005;Gateway ENDPOINT-AGENT-GUIDE v0.8;GigaItApp 公司欄待做;見 RustIt/docs/E6-COMPANY-SCOPE-DESIGN.md;甘特圖 W6-16)。2026-10-16(RustIt P3 資料呈現上測試區:電腦清單分頁與篩選〔關鍵字、軟體、作業系統、在線、退役〕、詳情 7 個 Tab〔概要 / 硬體 / 網路 / 軟體 / 安全與周邊 / 事件 / 指令〕、下載資產 JSON、停用 / 退役 / 合併疑似同一台〔endpoint.command.admin,GigaItApp 按鈕 it.endpoint-device.admin,停用→啟用與退役→改回使用中實測正常〕;Agent 0.4.1 日誌 zip 檔案時間正常;Gateway ENDPOINT-AGENT-GUIDE v0.7;待 VM 改名重簽憑證驗證合併與依公司過濾〔E6〕;見 RustIt/docs/HANDOFF.md;甘特圖 W6-16)。2026-10-15(RustIt P2、P4 完成:本機加密暫存與離線補傳;指令通道 6 種 basic 指令(含遠端診斷、收集日誌並下載、日誌等級)、GigaItApp 電腦詳情「指令」Tab 與「指令紀錄」,測試區 VM 驗證通過;見 RustIt/docs/HANDOFF.md;甘特圖 W6-15、W6-17)。2026-10-14(RustIt P1 常駐完成:Agent Windows 服務、監控 MSI(WiX v5、靜態連結 C 執行階段)、Windows 憑證存放區、`rustit-common`,主機 2 Hyper-V 測試 VM 驗證通過;見 RustIt/docs/HANDOFF.md;甘特圖 W6-14)。2026-10-13(RustIt 第二階段框架 `RustIt/docs/PLATFORM-PLAN.md` 定案:監控服務與使用者端程式分開、本機持久化與離線紀錄、指令 / 監測 / 升級 / 軟體派送,階段 P1–P8)。2026-10-12(員工入口網 giga-Portal 框架對齊 GigaItApp 並通過測試區驗收:選單目錄 `portal.group.*`、Tab 權限、一頁一碼、`it-admin` 可查看入口網、通知鈴鐺與首頁最新公告、web-kit 改 npm Registry;下一階段 portal-api,見 giga-Portal/docs/HANDOFF.md)。2026-10-08(附件服務 giga-file-service 測試區上線:F1 上傳 / 下載 / 綁定 / 刪除(上傳經 Nginx 直送,單檔 30 MB)、F2 NAS 備份、F6 BPM 附件(測試區 191 / 正式區 190)、GigaItApp「Gateway 管理 › 檔案管理」三個 Tab;Gateway 修正 X-Forwarded-For 順序;甘特圖 W11。2026-10-07:通知中心 N1–N3 測試區實測通過:BFF 公告 API / 廣播 / Email、web-kit 0.3.0、GigaItApp 通知中心;公告對象限分階段開放公司;見 giga-api-gateway-bff/docs/NOTIFY-PLAN.md §11.3–§11.4。RustIt 測試區接通:Agent 經 :9443 回報 ItAgentBack,GigaItApp 電腦清單可見;見 RustIt/docs/INTEGRATION-PLAN.md M4)  
> **涵蓋專案**：`giga-api-gateway-bff` (網關與身分中心)、`giga-Portal` (員工入口網,2026-12-18 起停止實作)、`GigaItApp` (IT 部門管理系統)、`RustIt` (端點資產與控管平台)、`giga-file-service` (附件服務,規劃中)、`NetOps` (資訊網通管理系統,規劃接入)  
> **上位規範**：本工作區所有專案之架構、通訊、身分、權限與介面規範以 [`giga-api-gateway-bff/docs/`](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/) 為唯一上位標準（PRD v0.7）。

---

## 1. 總覽架構圖

```mermaid
flowchart TB
    %% ======================= 用戶端層 =======================
    subgraph Clients ["用戶端 (Clients)"]
        BrowserUser["一般員工瀏覽器<br/>(Portal 登入 / 個人首頁 / 待辦)"]
        BrowserIT["IT 管理員瀏覽器<br/>(GigaItApp 管理台)"]
        RustTray["RustIt 托盤 (Tray)<br/>(使用者設備自查 / 報修單 / 公告)"]
        RustAgent["RustIt Agent (Windows 服務)<br/>(200+ 台電腦 / SYSTEM 權限)"]
        ExtWebhook["外部系統回呼<br/>(BPM / LINE 暫緩)"]
    end

    %% ======================= 閘道網關層 =======================
    subgraph Gateway ["Nginx Gateway (地端唯一入口主機 IP)"]
        direction TB
        N_HTTPS[":443 HTTPS / HTTP/2 入口<br/>• SPA 靜態託管 (/srv/www/*/current)<br/>• 業務 API 反代 (/api/*)<br/>• IT 專用 API (/it/api/*，v0.7 規劃轉 /api/it/*)<br/>• 串流 WebSocket (/ws/endpoint/*)"]
        N_MTLS[":9443 Agent 專用通道<br/>• mTLS 強制驗證 (ssl_verify_client on)<br/>• HTTPS 回報 + WebSocket 指令 (長連線)"]
    end

    %% ======================= 身分與政策中心 =======================
    subgraph BFF_Cluster ["Node.js BFF (Fastify 5 叢集)"]
        AUTH["Auth 認證模組<br/>• AD 3 網域 / 本機帳號 (Argon2id)<br/>• httpOnly JWT Cookie (Access/Refresh)<br/>• 登入即時補查 BPM/LOS"]
        RBAC["動態 RBAC 核心 (6 種 kind)<br/>app / group / menu / tab / button / api<br/>畫面節點綁定 API(授予即取得)<br/>角色 ∪ 部門 ∪ 個人"]
        ROUTER["動態路由與聚合<br/>• SQL Server 路由表 + Redis 快取<br/>• 斷路器 / 限流 / GET 快取<br/>• 附加 X-Internal-Token (60s)"]
        ADMIN_API["BFF Admin API<br/>• /api/admin/* (供 GigaItApp 動態維護)<br/>• 後端自動註冊與草稿匯入<br/>• 既有路由查詢 CLI"]
        NOTIFY["通知模組<br/>Email / 站內通知 / 公告(全公司廣播、已讀回條)<br/>/ws/notify 即時推播(NOTIFY-PLAN)"]
        SYNC["人事同步模組<br/>現行登入即時向 BPM/LOS 補查<br/>(排程同步 Worker 規劃中)"]
    end

    %% ======================= 前端 SPA 專案 =======================
    subgraph Frontends ["前端 SPA (發佈至 /srv/www)"]
        PortalSPA["giga-Portal (/)<br/>員工入口網 / 單一登入頁<br/>Vue 3 + Vite (:5179)"]
        ItSPA["GigaItApp (/it/)<br/>IT 部門管理系統<br/>Vue 3 + Vite (:5177/:5178)"]
        OtherSPAs["其他業務 SPA<br/>/mes/、/hrm/、/fms/、/bi/"]
    end

    %% ======================= 共用套件層 =======================
    subgraph SharedPackages ["平台共用套件 (giga-api-gateway-bff 提供)"]
        WebKit["@giganexus/web-kit (前端套件)<br/>HTTP Client / CSRF / Token Refresh<br/>路由守衛 / /api/auth/me 型別"]
        BackendSDK["@giganexus/backend-sdk (後端 SDK)<br/>X-Internal-Token 驗證 / 後端自動註冊<br/>gw-lookup 路由查詢 CLI"]
    end

    %% ======================= 後端與微服務層 =======================
    subgraph Backends ["下游服務群 (Ports 51200–51300)"]
        ItBackend["itapp-api (:51291)<br/>Fastify 5 + TypeScript<br/>現行 /it/api/*，規劃納入 BFF /api/it/*"]
        PortalBackend["portal-api (:51271)<br/>Fastify (規劃中 M4 啟動)"]
        FileService["file-api (:51272)<br/>giga-file-service 附件服務 (測試區上線)<br/>UUID 上傳下載 / NAS 備份 / BPM 附件 191·190 / 舊格式相容層(規劃)"]
        NetOpsApi["netops-api (:51292,規劃)<br/>NetOps 防火牆 / AD log、知識庫"]
        EndpointServer["Endpoint Server (RustIt/ItAgentBack, Node.js + Fastify)<br/>:51240 REST / :51241 HTTPS + WebSocket<br/>端點管理 / 遠端指令 / 螢幕串流"]
        RustDeskServer["RustDesk Server (hbbs/hbbr)<br/>自架內網遠端桌面中繼"]
        MESService["Go MES (:51210)"]
        HRM_FMS["Node HRM (:51220) / FMS (:51230)"]
        BPMAdaptor["BPM 適配層 (:51250)"]
        ERPAdaptor["ERP 適配層 (:51260)"]
        BIService["BI / 報表服務 (:51280)"]
    end

    %% ======================= 端點專案 =======================
    subgraph RustItProject ["RustIt (端點資產與控管平台)"]
        Collector["rustit-collector<br/>WMI / Win32 / 登錄檔蒐集"]
        NativeApp["rustit-native (egui)<br/>原生超高效能介面 (<90MB)"]
        DemoApp["rustit-demo (Tauri)<br/>WebView2 概念展示版"]
    end

    %% ======================= 資料與目錄服務 =======================
    subgraph DataStorage ["資料儲存與目錄服務"]
        DB_GW[("SQL Server 2012<br/>giganexus_gw (路由/權限/稽核)<br/>LOS (EmployeeInfo 人事唯讀)")]
        DB_BPM[("SQL Server 2019<br/>BPM 人事組織與簽核 (唯讀)")]
        RedisCache[("Redis 7<br/>路由快照 / Session / 限流 / 佇列")]
        AD_Domain[("Windows AD (3 網域)<br/>gsc / gsmc / ygdmc")]
        DB_FILE[("附件服務儲存(規劃中)<br/>giganexus_gw schema file_svc<br/>WSL /srv/giga-files + NAS 備份")]
        DB_ITA[("ItAgentBack 儲存(測試區運作中)<br/>SQL Server 2012 giganexus_It_Agent (永久)<br/>MongoDB 7 (快照歷史) / Redis 7 (在線狀態)")]
    end

    %% 連線關係
    BrowserUser -->|"HTTPS :443 (/ & /api/*)"| N_HTTPS
    BrowserIT -->|"HTTPS :443 (/it/* & /it/api/*)"| N_HTTPS
    ExtWebhook -->|"HTTPS :443 (/webhook/*)"| N_HTTPS
    RustTray -.->|"報修 / 查設備"| BrowserUser
    RustAgent -->|"mTLS HTTPS / WSS :9443"| N_MTLS

    N_HTTPS -->|"/ 靜態檔"| PortalSPA
    N_HTTPS -->|"/it/ 靜態檔"| ItSPA
    N_HTTPS -->|"/mes/、/hrm/ 等"| OtherSPAs
    N_HTTPS -->|"/api/*, /ws/notify"| BFF_Cluster
    N_HTTPS -->|"/it/api/* (現況直轉)"| ItBackend
    N_HTTPS -.->|"/ws/endpoint/* (auth_request 驗證)"| EndpointServer
    N_MTLS -->|"proxy_pass (帶憑證 DN/FP)"| EndpointServer

    PortalSPA -.->|"依賴"| WebKit
    ItSPA -.->|"依賴"| WebKit
    Backends -.->|"驗證 Token / 自動註冊"| BackendSDK

    ItBackend -->|"服務帳號呼叫 /api/admin/*"| BFF_Cluster
    BFF_Cluster -->|"動態轉發 (帶 X-Internal-Token)"| Backends
    
    BFF_Cluster --> DB_GW & RedisCache
    AUTH --> AD_Domain
    AUTH -.->|登入即時補查| DB_BPM & DB_GW

    RustAgent --- Collector
    RustAgent -->|守護與設定| RustDeskServer
    EndpointServer <--> RustDeskServer
    EndpointServer --> DB_ITA
    N_HTTPS -.->|"上傳 auth_request 後直送 (規劃)"| FileService
    FileService -.-> DB_FILE
```

---

## 2. 專案矩陣與基本定位

| 專案目錄 | 專案名稱 | 定位與核心職責 | 主要技術棧 | 服務 Port 與 URL 路徑 | 上下游對應關係 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`giga-api-gateway-bff`](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff) | **GigaNexus Gateway & BFF** | • 全集團地端唯一反向代理網關<br/>• 身分驗證中心 (AD/BPM/LOS/本機)<br/>• 資料庫驅動動態路由與權限檢查點<br/>• 內部短效 JWT 發放、通知與審計<br/>• 前後端共用套件提供者 (`web-kit`, `sdk/node`) | Nginx + Node.js 22 (Fastify 5) + Drizzle ORM + Redis 7 + SQL Server 2012 | • `:443` (HTTPS/WSS)<br/>• `:9443` (Agent mTLS)<br/>• 內部叢集容器 (`bff-1`, `bff-2`) | **所有子系統的核心骨幹**<br/>所有前端 SPA 經它託管，所有業務 API 經由它做 RBAC 鑑權與轉發。 |
| [`giga-Portal`](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-Portal) | **GigaNexus 員工入口網**(**2026-12-18 起停止實作**,改架在其他平台;測試區維持現況) | • 集團員工單一登入入口 (`/login`)<br/>• 首頁(待辦事項、個人秘書、最新公告、輪播)、個人資訊、主管專區、ESH 等 7 大項 44 頁(內容 mock)<br/>• 選單 / Tab / 按鈕權限同 GigaItApp(BFF 選單目錄);通知鈴鐺<br/>• 跨應用切換器 (`GAppSwitcher`)<br/>• portal-api (Port 51271):P0~P2-1 測試區驗收,P2-2a~P7 留在工作分支未合併 | 前端: Vue 3 + Vite + TypeScript (科技綠風格)<br/>後端: `portal-api` (測試區,停止實作) | 前端: `:443/` (dev `:5179`)<br/>後端: `:51271` (`/api/portal/*`) | • 依賴 `giga-api-gateway-bff` 登入與 `/me`<br/>• 依賴 `GigaItApp` 設定其選單與按鈕權限<br/>• 包含跳轉至 `GigaItApp` 等系統的導航起點 |
| [`GigaItApp`](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp) | **GigaNexus IT 管理系統** | • IT 部門內部專用管理後台(單一入口)<br/>• Gateway 動態路由清單維護與發佈<br/>• **選單管理**:各應用目錄 / 選單 / Tab / 按鈕與綁定的 API<br/>• **權限設定**:角色 / 部門(職級門檻)/ 個人;權限查詢(唯讀)<br/>• 人員 / 部門 / 稽核 / 端點設備檢視(分頁篩選、詳情 7 個 Tab)、停用 / 退役 / 合併、對端點下指令與指令紀錄<br/>• 畫面權限模型的範本 | 前端: Vue 3 + Vite (深色科技玻璃)<br/>後端: Fastify 5 + TypeScript (`itapp-api`) | 前端: `:443/it/` (dev `:5177`)<br/>後端: `:51291`(`/api/it/*` 經 BFF;過渡期 `/it/api/*`) | • 以使用者身分呼叫 `giga-api-gateway-bff` 的 `/api/admin/*`<br/>• 讀取並管理全平台 RBAC 與 API 路由<br/>• 透過 `/api/endpoint/*` 監控 `RustIt` 端點 |
| [`RustIt`](file:///d:/檔案分享/程式碼/GigaNexusAI/RustIt) | **企業資產管理與端點控管** | • Windows 端點軟硬體資產蒐集 (WMI/Win32)、健康與事件監測(P5:健康摘要、軟硬體變更事件、固定規則告警、Watchdog 互相看守、GigaItApp 告警畫面,測試區完成)<br/>• 固定類型指令(P4 完成:資產蒐集、重啟、訊息、遠端診斷、收集日誌、日誌等級)、軟體背景靜默派送與重新開機(P7:軟體目錄兩人覆核、批次 > 20 台第二人核可、本機簽章者信任清單、套件 `timeout_sec`、版本比對、電池 / 計量網路延後顯示、Windows Installer 忙碌判斷;測試區 Agent 0.9.3 pilot,VM 重驗進行中)<br/>• Agent / Watchdog 分批升級(P6 測試區完成:發佈環 pilot / it / all、簽章驗證與自動還原、Windows Runner 建置 + 人工簽章,`docs/RUNBOOK.md`)<br/>• 本機加密持久化與離線紀錄(P2 完成)<br/>• 資料呈現:清單分頁篩選、事件、下載資產、裝置合併 / 退役(P3 完成);資料範圍依公司(E6)<br/>• 使用者端程式(托盤):我的電腦、公告、報修、嵌入應用<br/>• 第二階段計畫 `docs/PLATFORM-PLAN.md`(P1–P8) | `RustAgent/`:Rust Cargo workspace(`collector`、`agent` [Windows 服務 + 監控 MSI,測試區運作,P1 / P2 / P4 完成]、`common` [Agent / Watchdog 共用:設定、連線、服務控制、具名管道]、`watchdog` [Windows 服務 GigaNexusWatchdog,P5-2,與 Agent 同一個監控 MSI;P6 升級 Agent,自己由 Agent 替換]、`demo` [Tauri,P8 改為使用者端 `desktop`];`native` [egui] 已移除);`ItAgentBack/`:Node.js + Fastify Endpoint Server(測試區運作;SQL Server `giganexus_It_Agent` + MongoDB + Redis;指令派送與日誌附檔 volume;健康 / 告警 / Watchdog 上報;版本登錄、發佈環、升級檔下載) | Agent: `:9443` (mTLS, HTTPS + WebSocket)<br/>串流: `:443/ws/endpoint/*`<br/>後端目標: `:51240`, `:51241` | • Agent 透過 Gateway `:9443` 上報資料至 Endpoint Server<br/>• 資產資料呈現於 `GigaItApp` 設備清單<br/>• 使用者端程式以使用者登入經 `:443` 嵌入 `giga-Portal`、收 BFF 公告 |
| [`giga-file-service`](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-file-service) | **GigaNexus 附件服務**(測試區上線 2026-10-08,W11) | • 共用附件上傳 / 下載 / 清單 / 綁定 / 軟刪除,對外只用 UUID(✅)<br/>• WSL 存放 + NAS 排程備份、SHA-256 驗證、還原 CLI(✅)<br/>• BPM 表單附件唯讀代理(NaNa + 5144;測試區 191 / 正式區 190,✅)<br/>• 舊系統(filebackend / SMBbackend / 166 PortalSolar)UUID 對照、同步與舊格式相容層(F4 / F7 規劃) | Fastify 5 + TypeScript + Drizzle ORM + SQL Server 2012(`giganexus_gw` schema `file_svc`) | 後端: `file-api` `:51272`(`/api/file/*` 經 BFF;上傳經 Nginx `auth_request` 直送) | • 依賴 `giga-api-gateway-bff` 路由、內部 Token、backend-sdk<br/>• 畫面在 `GigaItApp`「Gateway 管理 › 檔案管理」<br/>• 舊前端(BPM `FileUpload.vue` / `SPfileUpload.vue`)改打 `/api/file/compat/*` |
| [`NetOps`](file:///d:/檔案分享/程式碼/GigaNexusAI/NetOps) | **資訊網通管理系統**(舊版部署於 IIS;接入 Gateway 已上測試區,W12) | • PA-560 防火牆 log:流量總覽、安全事件、明細查詢<br/>• PA 即時監控(規劃:pan-os-python + Redis,log 保留 2 天,第一版只讀)<br/>• AD 事件總覽與明細<br/>• 網通知識庫<br/>• AI 問答與分析(規劃搬進新版,直連 AI 主機 `10.10.130.46`;AI 中控台已取消) | 現行: Vue 3 + Express 5 + IIS<br/>目標: Vue 3 + TypeScript + Fastify 5 + Python(`netops-pa`)+ Redis;資料存檔案,不寫資料庫 | 現行: IIS `/NetOps`<br/>目標: `:443/netops/`、`netops-api` `:51292`(`/api/netops/*` 經 BFF) | • 目標依賴 `giga-api-gateway-bff` 登入、路由、web-kit、backend-sdk<br/>• 權限由 `GigaItApp` 設定<br/>• 資料來源 FTP `10.10.130.66`、PA-560(規劃);AI 主機 `10.10.130.46`(`10.10.130.45` 備用) |

---

## 3. 彼此對應關係詳解 (Cross-Project Inter-Relationships)

### 3.1 網路路由與流量入口對應 (Network & URL Routing Map)

瀏覽器與系統以 **DNS 名稱**(測試區 `giganexus-test.gigasolar.com.tw`、正式區 `giganexus.gigasolar.com.tw`)進入 `:443`;Agent 以 **主機 IP** 進入 `:9443`：

```
[客戶端瀏覽器 / 外部系統]
        │
        ├── HTTPS :443 (HTTP/2)
        │     ├── /                     ──▶ /srv/www/portal/current (giga-Portal 員工入口網 SPA)
        │     ├── /it/                  ──▶ /srv/www/it-admin/current (GigaItApp IT 管理系統 SPA)
        │     ├── /mes/、/hrm/、/fms/   ──▶ 各業務系統前端 SPA (/srv/www/<app>/current)
        │     ├── /it/api/*             ──▶ [現況] itapp-api:51291 (由 Nginx 直接轉發)
        │     │                             [v0.7 規劃] 改為 /api/it/* 經 BFF 動態路由
        │     ├── /api/auth/*           ──▶ BFF (Fastify 登入驗證、Token 簽發、密碼重設)
        │     ├── /api/admin/*          ──▶ BFF (BFF 管理 API，供 GigaItApp 動態維護路由與權限)
        │     ├── /api/portal/*         ──▶ BFF ──(動態路由+內部Token)──▶ portal-api:51271
        │     ├── /api/endpoint/*       ──▶ BFF ──(動態路由+內部Token)──▶ endpoint-api:51240
        │     ├── /api/mes/* 等         ──▶ BFF ──(動態路由+內部Token)──▶ go-mes:51210、HRM:51220 等
        │     ├── /ws/notify            ──▶ BFF (通知 WebSocket 握手)
        │     └── /ws/endpoint/*        ──▶ Nginx [auth_request 詢問 BFF] ──▶ Endpoint Server (串流/遠端)
        │
[200+ 台 Windows 端點 Agent]
        │
        └── mTLS HTTP/1.1 :9443
              └── (HTTPS 回報 + WebSocket 長連線) ──▶ Nginx [驗證裝置憑證] ──(proxy_pass)──▶ endpoint-agent:51241
```

- **下游服務 Port 標準區段 (51200–51300)**：
  - `51201`: `node-sample` (Gateway 平台 Fastify 後端樣本)
  - `51210`: `go-mes` (MES 生產製造)
  - `51220`: `HRM` (人力資源) / `51230`: `FMS` (廠務管理)
  - `51240`: `endpoint-api` (HTTP/REST) / `51241`: `endpoint-agent` (HTTPS / WebSocket over TLS)
  - `51250`: `BPM 適配層` / `51260`: `ERP 適配層`
  - `51271`: `portal-api` (員工入口網，dev 模擬為 51270)
  - `51280`: `BI / 報表`
  - `51291`: `itapp-api` (IT 管理系統後端)
  - `51292`: `netops-api` (NetOps,規劃中)

---

### 3.2 身分驗證與 Token 流向對應 (Auth & Token Flow)

```mermaid
sequenceDiagram
    autonumber
    actor User as 使用者 (瀏覽器)
    participant Portal as giga-Portal (SPA)
    participant Nginx as Nginx Gateway (:443)
    participant BFF as Node.js BFF
    participant AD_DB as AD 3網域 / BPM 人事
    participant ItApp as GigaItApp (:51291)
    participant Endpoint as Endpoint Server (RustIt)

    Note over User,BFF: 1. 全平台單一登入 (SSO)
    User->>Portal: 開啟 /login 輸入工號與密碼
    Portal->>Nginx: POST /api/auth/login
    Nginx->>BFF: 轉發登入請求 (限流 2026-10-01 暫停)
    BFF->>AD_DB: 驗證帳密 (AD ldapts bind) + 即時補查 BPM 部門與職級
    BFF-->>User: 寫入 httpOnly + Secure + SameSite=Strict Cookie (JWT Access & Refresh Token)

    Note over User,ItApp: 2. 存取 IT 管理系統 (現況 vs v0.7 規劃)
    User->>Nginx: 進入 /it/ (GigaItApp)
    alt 現況架構
        User->>ItApp: POST /it/api/auth/login (IT 獨立登入)
        ItApp-->>User: 建立 itapp-api 獨立 Session Cookie
        ItApp->>BFF: GET /api/admin/routes (附帶專用「服務帳號」JWT)
    else PRD v0.7 規劃
        ItApp->>BFF: 直接沿用 Gateway SSO Token 請求 /api/it/*
    end

    Note over User,Endpoint: 3. 業務 API 與端點調用
    User->>Nginx: GET /api/endpoint/devices (Cookie 自動攜帶 Gateway JWT)
    Nginx->>BFF: 轉發至 BFF 驗證 JWT 與 RBAC 權限
    BFF->>Endpoint: 轉發請求 (附帶 60s 短效 X-Internal-Token)
    Endpoint-->>User: 回傳端點電腦資產清單 (來自 RustIt 回報)
```

| 項目 | giga-Portal (員工入口) | GigaItApp (IT 管理台) | RustIt Agent (端點服務) |
| :--- | :--- | :--- | :--- |
| **登入機制** | 使用 Gateway BFF `/api/auth/login` (SSO) | 現行自有登入；**v0.7 規劃改用 Gateway 單一入口** | **免帳號**，採用硬體 X.509 裝置憑證 |
| **憑證儲存** | 瀏覽器 `httpOnly + Secure + SameSite=Strict` Cookie | 瀏覽器獨立 Session Cookie (`itapp_sid`) | Windows 本機 LocalMachine 憑證存放區 |
| **後端認證** | 前端呼叫 `/api/*` 自動帶 Gateway Cookie | 後端以 **服務帳號** 呼叫 BFF `/api/admin/*` | Nginx `:9443` 端點啟用 `ssl_verify_client on` (mTLS) |
| **內部信任** | 經 BFF 驗證後，往下游附加 `X-Internal-Token` (60 秒短效 JWT) | 自行維護 IT 人員角色權限與審計 | Nginx 驗章後傳遞 `x-client-cert-dn`、`x-client-verify` |

---

### 3.3 權限體系與 RBAC 治理對應 (Permission & RBAC Governance)

全平台權限採用 **「BFF 為權限事實來源，GigaItApp 為配置中心，各前端為權限消費者」**：

```mermaid
flowchart LR
    subgraph ConfigCenter ["配置中心 (管理端)"]
        IT_Admin["IT 管理員"]
        GigaItApp_UI["GigaItApp 介面<br/>(角色與按鈕權限 / 路由管理)"]
        ItBackend_API["itapp-api<br/>(後端邏輯 / 服務帳號)"]
    end

    subgraph SourceOfTruth ["權限事實中心"]
        BFF_RBAC["Gateway BFF RBAC 核心<br/>(PRD v0.7: 5 種 kind)"]
        SQL_GW[("SQL Server: giganexus_gw<br/>gw.role / gw.role_rule<br/>gw.permission / gw.api_route")]
        Redis_Snap[("Redis 7<br/>RBAC & 路由快照 + Pub/Sub")]
    end

    subgraph Consumers ["權限消費端 (執行端)"]
        Portal_App["giga-Portal 員工入口<br/>(依 me.permissions 隱藏選單與切換器)"]
        Other_SPAs["MES / HRM / FMS 前端<br/>(依權限控制功能模組)"]
        Gateway_Proxy["Nginx + BFF 代理<br/>(API 請求即時 RBAC 阻擋)"]
    end

    IT_Admin -->|調整權限/發佈路由| GigaItApp_UI
    GigaItApp_UI --> ItBackend_API
    ItBackend_API -->|PUT /api/admin/roles/:role/permissions| BFF_RBAC
    BFF_RBAC -->|寫入事實來源| SQL_GW
    SQL_GW -->|發佈快照| Redis_Snap
    Redis_Snap -->|Pub/Sub 廣播| BFF_RBAC

    Gateway_Proxy -->|驗證每筆 /api 請求| BFF_RBAC
    Portal_App -->|GET /api/auth/me 取得有效權限清單| BFF_RBAC
    Other_SPAs -->|GET /api/auth/me| BFF_RBAC
```

- **PRD v0.7 權限核心概念**：
  1. **角色指派規則 (`gw.role_rule`)**：以工號對應之「公司 + 部門（含下層樹狀結構 `gw.department`）+ 職級（主）+ 職稱（選配）」自動計算角色。
  2. **權限五階分類 (`kind`)**：`app`（應用層）➔ `menu`（第一層選單）➔ `tab`（頁籤）➔ `button`（按鈕）➔ `api`（後端路由）。**按鈕權限 = API 權限**。
  3. **應用登記 (`gw.app`)**：`/api/auth/me` 回傳 `apps` 陣列，供前端 `GAppSwitcher` 顯示使用者有權限存取的應用列表。

---

### 3.4 端點資產控管與遠端協助連動 (RustIt ↔ Gateway ↔ GigaItApp ↔ Portal)

```mermaid
flowchart TD
    subgraph Endpoints ["端點電腦 (200+ 台 Windows)"]
        Agent["RustIt Agent + Watchdog (SYSTEM 服務)<br/>• rustit-collector (WMI/Win32)<br/>• 軟硬體資料 / 30s 心跳 / USB 監聽<br/>• 本機加密持久化(離線紀錄)"]
        Tray["RustIt 使用者端程式 (登入者,與監控分開)<br/>• 我的電腦:電腦名稱 / IP / 登入人員<br/>• 公告通知 / 報修 / 嵌入應用"]
        RDC["RustDesk Client (由 Agent 靜默安裝與守護)"]
    end

    subgraph GatewayChannel ["Gateway 通道"]
        Port9443["Nginx :9443 (mTLS HTTPS / WebSocket 通道)"]
        Port443_WS["Nginx :443 /ws/endpoint/* (螢幕串流)"]
        Port443_API["Nginx :443 /api/endpoint/* (REST API)"]
    end

    subgraph EndpointCore ["端點核心服務 (Ports 51240/51241)"]
        EPS_Agent["Endpoint Server Agent 通道 (:51241)<br/>HTTPS 資產回報 / WebSocket 心跳與指令"]
        EPS_REST["Endpoint Server API (:51240)<br/>提供查詢與指令派發"]
        RDS["RustDesk Server (hbbs/hbbr 自架中繼)"]
    end

    subgraph Consoles ["管理端與入口網"]
        ItDevices["GigaItApp: 端點管理 > 電腦清單<br/>(/it/endpoint/devices)"]
        ItRemote["IT 人員電腦<br/>(後台點擊遠端連線 ➔ 喚起 RustDesk)"]
        PortalUser["giga-Portal: 員工入口網<br/>(查閱 IT 公告 / 送出線上報修)"]
    end

    %% 連線
    Agent -->|"每 60s 心跳 / 開機資產全量上報"| Port9443 --> EPS_Agent
    Agent -.->|"受控端就緒"| RDS

    ItDevices -->|GET /api/endpoint/devices| Port443_API --> EPS_REST
    ItDevices -->|"一鍵遠端協助"| ItRemote
    ItRemote <-->|"P2P 或內網中繼串流"| RDS
    ItRemote -.->|Web 串流模式| Port443_WS

    Tray -.->|"使用者登入 :443(嵌入入口網、報修、公告)"| PortalUser
    Agent -.->|"唯讀管道:Agent 狀態"| Tray
    EPS_REST -->|"派發指令: 軟體安裝/重新掃描"| EPS_Agent -->|WebSocket| Agent
```

1. **資產自動回報**：`RustIt Agent` 執行 `collector`（取得 CPU、磁碟 SMART、主機板 UUID、軟體機碼、USB 狀態），每 30 秒心跳與開機掃描透過 Gateway `:9443` (mTLS) 回傳至 Endpoint Server;連不上時先寫本機加密持久化,連回後補傳並回報離線期間。
2. **IT 設備清單監控**：IT 人員打開 `GigaItApp` 的「端點管理 ➔ 電腦清單」，前端呼叫 `/api/endpoint/devices`，由 BFF 驗證 `endpoint.device.read` 後轉交 Endpoint Server;Endpoint Server 再依內部 Token 的 `cos`(所屬公司)只回傳該公司的電腦,IT 主管等「全部公司」角色看得到全部(指南 §8.2、E6)。
3. **RustDesk 遠端整合**：IT 在 `GigaItApp` 點擊「遠端協助」，啟動 IT 電腦上的 RustDesk 並藉由自架伺服器連線到目標端點（密碼由後端動態管理，不直接對使用者暴露）。
4. **服務台整合**：員工從 RustIt 使用者端程式(托盤)看到電腦名稱、IP、登入人員,可一鍵複製回報;送出報修單時自動附帶,連動至 `giga-Portal` 與 IT 服務單池(報修後端屬路線圖)。
5. **監控與使用者操作分開**:Agent / Watchdog(SYSTEM、裝置憑證、`:9443`)與使用者端程式(登入者、`:443`)各自發版,使用者關閉托盤不影響監控;細節見 `RustIt/docs/PLATFORM-PLAN.md`。

---

### 3.5 前端視覺規範與跨應用導航 (UI & Design Tokens)

`giga-Portal` 與 `GigaItApp` 採用同源設計體系與共用邏輯：

| 規範面向 | giga-Portal (員工入口) | GigaItApp (IT 管理台) | 整合方式與演進 |
| :--- | :--- | :--- | :--- |
| **視覺基調** | 綠能色盤、科技綠 (`--color-primary`) | 科技藍/深色色盤 (`--color-primary`) | 均使用 CSS Design Tokens (`tokens.css`)，支援深淺色切換 |
| **材質模式** | 支援 **Liquid Glass (玻璃擬態)** 與 **Flat (現代扁平)** 切換 | 支援 **Liquid Glass (玻璃擬態)** 與 **Flat (現代扁平)** 切換 | `<html data-theme="dark|light" data-style="glass|flat">` |
| **跨應用導航** | 頂列內建 [`GAppSwitcher.vue`](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-Portal/frontend/src/ui/components/GAppSwitcher.vue) | 頂列內建 [`GAppSwitcher.vue`](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp/frontend/src/ui/components/GAppSwitcher.vue) | 依據 `/api/auth/me` 的 `apps` 清單動態顯示已授權系統 |
| **未授權保護** | 若無 IT 權限，從 GAppSwitcher 點擊會被攔截或導回 | 存取受限時以 `/?denied=it` 導回 Portal 首頁並彈出 Toast | 統一的 Query 參數協議 (`?denied=<app_code>`) |
| **共用 UI 庫** | 依賴 `@giganexus/web-kit` 處理 HTTP/Auth | 依賴 `@giganexus/web-kit` 處理 HTTP/Auth | 兩端 UI 元件庫正逐步收斂至平台共用庫 |

---

### 3.6 部署架構與主機拓撲對應 (Deployment Topology)

全系統採用 **Docker Compose + 共享目錄** 進行地端部署：

```
[本機開發 / 測試區主機 2 / 正式區主機 3]
  │
  ├── 共享 Docker 網絡：giganexus-gw (或 gw_net)
  │     ├── nginx (網關容器，掛載 ports :80, :443, :9443)
  │     ├── bff-1, bff-2 (Fastify 叢集容器)
  │     ├── itapp-api (IT 管理系統後端容器，加入同一網絡)
  │     ├── portal-api (M4 啟動，加入同一網絡)
  │     ├── endpoint-server (RustIt ItAgentBack,Node.js;加入同一網絡,自帶 ita-mongo / ita-redis)
  │     └── redis (快取與發佈訂閱容器)
  │
  └── 共享靜態檔案磁碟區：gw_www (/srv/www)
        ├── /srv/www/portal/
        │     ├── releases/<commit-sha>/ (spa-portal 建置產物)
        │     └── current ──(符號連結 symlink)──▶ releases/<當前版本>
        └── /srv/www/it-admin/
              ├── releases/<commit-sha>/ (spa-it 建置產物)
              └── current ──(符號連結 symlink)──▶ releases/<當前版本>
```

- **零停機部署**：前端更新時，SPA 容器將檔案寫入 `/srv/www/<app>/releases/<sha>`，更新 `current` 符號連結即完成更新；若有問題立即將 symlink 指回上一版本實現即時回滾。
- **後端安全隔離**：下游所有微服務（51200–51300）與 `itapp-api` (51291) 均不對外開 port，僅允許在 `giganexus-gw` 容器網路中與 Nginx / BFF 通訊。

---

## 4. 專案內部地圖導航清單 (Project Maps & Documents Navigation)

| 專案 | 內部專案地圖位置 | 核心技術文件 |
| :--- | :--- | :--- |
| **架構圖(資料 + 網站)** | [**architecture/**](GigaNexusAIPlan/architecture/README.md)(JSON,AI 可直接讀) | 工作區入口 [AGENT.md](AGENT.md);網站 `GigaNexusAIPlan/` 執行 `npm run arch` |
| **平台總地圖** | [**本文件 (PROJECT-MAP.md)**](file:///d:/檔案分享/程式碼/GigaNexusAI/PROJECT-MAP.md) | [全域架構圖](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/ARCHITECTURE.md) |
| **giga-api-gateway-bff** | [**Gateway 專案地圖**](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/PROJECT-MAP.md) | • [產品需求說明 PRD.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/PRD.md)<br/>• [後端接入指南 BACKEND-GUIDE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/BACKEND-GUIDE.md)<br/>• [前端接入規範 FRONTEND-GUIDE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/FRONTEND-GUIDE.md)<br/>• [端點 Agent 接入規範 ENDPOINT-AGENT-GUIDE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/ENDPOINT-AGENT-GUIDE.md)<br/>• [資料庫設計 DATABASE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/DATABASE.md)<br/>• [部署與 CI/CD DEPLOYMENT.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/DEPLOYMENT.md)<br/>• [公司環境調整清單 COMPANY-ENV-PLAN.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/COMPANY-ENV-PLAN.md)<br/>• [測試區手動架設手冊 TEST-DEPLOY-RUNBOOK.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/TEST-DEPLOY-RUNBOOK.md) |
| **giga-Portal** | [**Portal 專案地圖**](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-Portal/docs/PROJECT-MAP.md) | • [入口網 PRD.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-Portal/docs/PRD.md)<br/>• [入口網架構 ARCHITECTURE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-Portal/docs/ARCHITECTURE.md)<br/>• [API 規格草案 API.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-Portal/docs/API.md)<br/>• [綠能 UI 規範 UI-GUIDE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-Portal/docs/UI-GUIDE.md) |
| **GigaItApp** | [**IT 管理系統專案地圖**](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp/docs/PROJECT-MAP.md) | • [產品需求說明 PRD.md](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp/docs/PRD.md)<br/>• [架構與設計 ARCHITECTURE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp/docs/ARCHITECTURE.md)<br/>• [API 規格手冊 API.md](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp/docs/API.md)<br/>• [深色 UI 規範 UI-GUIDE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp/docs/UI-GUIDE.md)<br/>• [架構觀測使用手冊 OBSERVE-MANUAL.md](file:///d:/檔案分享/程式碼/GigaNexusAI/GigaItApp/docs/OBSERVE-MANUAL.md) |
| **giga-observe** | [README](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-observe/README.md)(觀測服務,W9) | • [維運手冊 OPERATIONS.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-observe/docs/OPERATIONS.md)<br/>• [接入手冊 INTEGRATION_GUIDE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-observe/docs/INTEGRATION_GUIDE.md)<br/>• [監控計畫 MONITORING-PLAN.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/MONITORING-PLAN.md)<br/>• [後端接入 §11 API 監控 BACKEND-GUIDE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-api-gateway-bff/docs/BACKEND-GUIDE.md) |
| **RustIt** | [**RustIt 專案地圖**](file:///d:/檔案分享/程式碼/GigaNexusAI/RustIt/docs/PROJECT-MAP.md) | • [產品需求說明 PRD.md](file:///d:/檔案分享/程式碼/GigaNexusAI/RustIt/docs/PRD.md)<br/>• [介面效能比較表](file:///d:/檔案分享/程式碼/GigaNexusAI/RustIt/RustAgent/docs/ui-performance-comparison.md)<br/>• [軟體派送架構決策](file:///d:/檔案分享/程式碼/GigaNexusAI/RustIt/docs/decisions/0002-software-deployment.md) |
| **giga-file-service** | [**附件服務專案地圖**](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-file-service/docs/PROJECT-MAP.md)(測試區上線,W11;進度見 [HANDOFF](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-file-service/docs/HANDOFF.md)) | • [產品需求說明 PRD.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-file-service/docs/PRD.md)<br/>• [實作計畫 IMPL-PLAN.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-file-service/docs/IMPL-PLAN.md)<br/>• [API 規格 API.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-file-service/docs/API.md)<br/>• [舊系統盤點 LEGACY-INVENTORY.md](file:///d:/檔案分享/程式碼/GigaNexusAI/giga-file-service/docs/LEGACY-INVENTORY.md) |
| **NetOps** | [**NetOps 專案地圖**](file:///d:/檔案分享/程式碼/GigaNexusAI/NetOps/docs/PROJECT-MAP.md)(規劃接入,W12) | • [架構與決策 ARCHITECTURE.md](file:///d:/檔案分享/程式碼/GigaNexusAI/NetOps/docs/ARCHITECTURE.md)<br/>• [實作計畫 IMPL-PLAN.md](file:///d:/檔案分享/程式碼/GigaNexusAI/NetOps/docs/IMPL-PLAN.md)<br/>• [AI 協作準則 AGENT.md](file:///d:/檔案分享/程式碼/GigaNexusAI/NetOps/AGENT.md) |
